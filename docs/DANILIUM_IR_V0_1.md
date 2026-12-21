# Danilium IR v0.1

**Status:** design proposal; not implemented and not yet a language guarantee.

This document proposes an intermediate representation between the checked AST
and future execution backends. It is based on the v0.3 interpreter and
[`SPEC_V0_3.md`](SPEC_V0_3.md). Its purpose is to make the translation and
execution contracts reviewable before an IR interpreter, bytecode format, or
VM is implemented.

The proposal does not change Danilium source semantics. Where the current
implementation has an inconsistency or an underspecified edge case, this
document records it as an open semantic decision instead of silently choosing
a new behavior.

## 1. Goals and non-goals

The v0.1 IR should:

- represent every construct in the v0.3 supported subset;
- separate source parsing and type checking from execution;
- make values, bindings, scopes, control flow, and function calls explicit;
- retain source locations so runtime diagnostics can point back to Danilium;
- be executable by a future reference IR runner and lowerable to bytecode;
- support differential checks against the tree-walk interpreter.

The first version does not add source-language features. It does not define
modules, closures, first-class functions, generics, exceptions, concurrency,
native code, or a stable serialized/binary format. It also does not require the
existing interpreter to be rewritten.

## 2. Proposed pipeline

```text
Danilium source
  → lexer
  → parser
  → AST
  → semantic/type checking
  → typed AST
  → IR lowering
      ├─ reference IR runner (useful during development)
      └─ bytecode lowering → VM (later)
```

IR lowering must run only after successful type checking. Lowering a rejected
program is an internal compiler error, not a user-visible runtime result.
Each emitted operation retains the source span of the AST node that produced
it. Initially, a span may be only a one-based line and column; the format
should allow a future end position without changing instruction meaning.

## 3. IR shape

The proposal is a typed, virtual-register, control-flow IR. Functions consist
of labeled basic blocks. Each instruction produces at most one SSA-like
temporary value; mutable Danilium variables remain named environment bindings
and are not converted to immutable SSA variables in v0.1. Basic blocks end in
an explicit terminator.

Illustrative notation (the exact textual syntax is not yet a parser contract):

```text
function @main() -> void {
entry:
  %0:list[int] = list.new [10, 20, 30]      ; source 1:11
  env.store "numbers", %0                   ; source 1:1
  %1:list[int] = env.load "numbers"         ; source 2:1
  %2:int = const.int 1                      ; source 2:9
  %3:int = const.int 99                     ; source 2:14
  list.set %1, %2, %3                       ; source 2:1
  %4:list[int] = env.load "numbers"         ; source 3:5
  %5:int = const.int 1                      ; source 3:13
  %6:int = list.get %4, %5                  ; source 3:5
  call.builtin @run(%6)                     ; source 3:1
  return.void
}
```

The notation is for design discussion and may change before an implementation
is merged. It is not a promised `.dil` file format.

### 3.1 Types on IR values

Every temporary has a type known to the type checker:

```text
int | float | string | bool | void | any | list<T>
```

Although `void` is the static result type of built-ins such as `run`, `append`,
and `remove`, the current interpreter produces `None` at runtime. The type
checker currently permits some void-valued calls to be assigned or passed to
another built-in. To preserve observed behavior, IR v0.1 represents that
result as a typed unit value; whether the source language should reject storing
or consuming `void` is an open language-design question. `any` preserves the
current gradual/dynamic boundary: static checking may accept an operation
whose runtime value still needs validation. An IR verifier must check that
instruction operands and results agree with the IR type rules, including list
element types.

Types are annotations on IR values, not a second source of inferred language
semantics. If typed AST and IR disagree, compilation fails verification.

## 4. Runtime value and binding model

### 4.1 Values

The IR runner and VM must represent the current runtime values:

| IR type | Runtime representation |
|---|---|
| `int` | integer value |
| `float` | floating-point value |
| `string` | string value |
| `bool` | boolean value |
| `list<T>` | reference to a mutable heap list with element type `T` |
| `any` | a runtime value plus its runtime type identity |
| `void` | the unit result of a call that has no useful result; represented by Python `None` today |

Boolean values must remain distinct from integers even on runtimes where the
host language represents booleans as integer subtypes.

### 4.2 Bindings and scopes

`env.load name` searches the active scopes from innermost to outermost and
then the global scope. `env.store name, value` updates the nearest existing
binding; if none exists, it creates the binding in the current scope.
`scope.enter` creates a child scope and `scope.exit` discards it.

At top level there is one persistent global scope. `if`, `elif`, `else`, and
each `while` iteration execute in a child scope. A function call creates one
local function scope containing its parameters and function-local bindings;
its visible environment is that scope plus the global scope. It does not
capture caller block scopes or local variables from the declaration site.
This preserves the current implementation's global-only function visibility,
not lexical closures.

Writes from a function to an existing global binding update that binding.
Bindings created within a block are discarded when that block exits. The
lowerer must emit scope entry and exit on every normal path. Return and runtime
error unwinding must also discard scopes and restore the caller frame.

### 4.3 Lists and aliasing

`list.new` allocates a heap object containing its element type and values.
Copying a list value copies its reference; it does not clone the elements.
`list.get`, `list.set`, `list.append`, `list.remove`, and `list.len` operate on
that shared object. The object retains its element type after removals,
including when it becomes empty.

The source type checker currently rejects empty list literals, so an empty
runtime list can only arise after removing every element from a valid list.
This does not make `[]` source syntax valid.

## 5. Instruction set proposal

This is the smallest proposed instruction family for the current v0.3 subset.
Instruction spelling is provisional; the stated behavior is the design
contract to review.

### 5.1 Constants, bindings, and scopes

| Instruction | Effect |
|---|---|
| `const.int n` / `const.float n` / `const.string s` / `const.bool b` | Produce a typed constant. |
| `env.load name` | Load the nearest binding or raise an undefined-name diagnostic. |
| `env.store name, value` | Update the nearest binding, or declare in the current scope. |
| `scope.enter` | Push a lexical block scope. |
| `scope.exit` | Pop the current lexical block scope. |
| `drop value` | Discard an unused expression result. |

Parameters enter a function's local scope on call. Globals live for the
program run. Scope operations must remain balanced along every control-flow
path, including early returns.

### 5.2 Operators

| Instruction | Effect |
|---|---|
| `unary.neg value` | Numeric negation. |
| `unary.not value` | Return boolean negation using the current runtime truthiness rule. |
| `binary.add/sub/mul/div lhs, rhs` | Arithmetic; `add` also supports two strings. |
| `binary.eq/ne/lt/le/gt/ge lhs, rhs` | Comparison; produce `bool`. |
| `truthy value` | Convert an `any` value to the runtime branch condition using the current interpreter rule. |

`and` and `or` are lowered to branches, not eager binary operations, so the
right operand is evaluated only when required. Equality currently uses host
value equality; a future language-level equality definition must replace that
implementation detail before it changes.

### 5.3 Lists

| Instruction | Effect |
|---|---|
| `list.new<T> values...` | Allocate a non-empty `list<T>`; construction order is left to right. |
| `list.get list, index` | Read an element after checking the index. |
| `list.set list, index, value` | Replace an existing element after bounds and element-type checks. |
| `list.len list` | Produce the list length as `int`. |
| `list.append list, value` | Append a matching element; produce the `void` unit result. |
| `list.remove list, index` | Remove an existing element; produce the `void` unit result. |

Indexes must be integers and satisfy `0 <= index < length` for get, set, and
remove. Negative indexing and automatic growth are not supported. A failed
mutation must leave the list unchanged. For indexed assignment, the current
interpreter checks the target and bounds before evaluating the replacement
expression; lowering must preserve that evaluation order unless a reviewed
semantic change explicitly revises it.

### 5.4 Calls and function declarations

| Instruction | Effect |
|---|---|
| `function.bind @name` | Make a named function available at the source declaration point. |
| `call.direct @name(args...)` | Call a statically named user function and produce an `any` result (which may contain the unit value). |
| `call.builtin @run(args...)` / `@print` / `@len` / `@append` / `@remove` | Call the corresponding built-in and produce its declared result type, including `void` unit results. |
| `return value` | Return a value from the current function. |
| `return.void` | Return the unit value, including normal fallthrough. |

Functions are declarations, not runtime values. There is no indirect call
instruction in v0.1. Calls evaluate arguments from left to right. The callee
receives a fresh local scope with parameter bindings. A call to a function
that has not been bound at that program point is an unknown-function error;
recursive calls are allowed after the declaration has been bound.

The type checker currently infers user function calls as `any`; unannotated
parameters also have limited checking. IR must preserve that boundary instead
of inventing parameter or return annotations.

### 5.5 Control flow and terminators

| Terminator | Effect |
|---|---|
| `jump label` | Continue at a basic block. |
| `branch.truthy condition, true_label, false_label` | Evaluate runtime truthiness and select a successor. |
| `return value` / `return.void` | Exit the current function. |
| `halt` | Finish the top-level program successfully. |

`if` and `elif` lower into condition blocks and branches. `while` lowers into
a condition block, body block, and back edge. `and` and `or` lower into
short-circuit branches that merge to a boolean result. There is no `break` or
`continue` source construct in v0.3.

Every basic block must end in exactly one terminator. Branch destinations
must exist in the same function. A verifier rejects unterminated blocks,
unknown labels, invalid register use, type mismatches, and scope-stack
underflow before execution.

## 6. Errors and source locations

An IR instruction that can fail carries its originating source location. A
runtime failure stops execution, unwinds active function and block frames,
and becomes one diagnostic; later instructions do not run. The CLI contract
remains: diagnostics to stderr, `run(...)` output to stdout, non-zero exit on
failure.

The IR should represent at least these categories:

| Category | Examples |
|---|---|
| `NameError` | Undefined variable or function that escaped static checking. |
| `TypeError` | A runtime check for an `any` value or list element fails. |
| `BoundsError` | List index is negative or at least the list length. |
| `RuntimeError` | Division by zero or another defined runtime failure. |

These are IR/runtime diagnostic categories, not catchable Danilium exceptions.
The v0.3 CLI currently prints a common textual format without stable error
codes; the IR proposal does not require user-visible codes in v0.1. The exact
mapping from current Python exceptions (for example division by zero) into
Danilium runtime diagnostics must be settled before a second backend claims
full diagnostic equivalence.

## 7. Lowering and verification

The lowering pass should be deterministic: the same typed AST produces the
same instruction sequence, labels, and source mappings. It must preserve:

- left-to-right evaluation of list elements, call arguments, and ordinary
  binary operands;
- short-circuit evaluation for `and` and `or`;
- the interpreter's block and function visibility rules;
- aliasing and mutation of list references;
- function binding at declaration execution time;
- runtime bounds checks and their source locations;
- `return` values and normal `void` fallthrough.

An IR verifier runs before the IR runner or bytecode lowering. Verification
errors indicate a compiler/lowering defect and must not be confused with a
Danilium source diagnostic.

## 8. Reference examples

### 8.1 Branch and loop

Source:

```danilium
x = 0
while x < 2 do
    x += 1
end
if x == 2 do
    run("done")
end
```

Expected behavior: print `done` once, then exit successfully. The IR must
contain a loop back edge, an integer comparison, and a conditional branch.

### 8.2 Function call and return

Source:

```danilium
fn double(n) do
    return n * 2
end
run(double(4))
```

Expected behavior: print `8` once. The declaration binds `double` before the
call; the call gets a local parameter binding; `return` transfers its result
to the caller.

### 8.3 Shared mutable list

Source:

```danilium
a = [1, 2]
b = a
b[0] = 9
run(a[0])
```

Expected behavior: print `9` once. `a` and `b` hold the same list reference.

## 9. Interpreter/IR/VM equivalence criteria

The test corpus should be a set of small source programs with explicit
expected results. Run each program independently through the tree-walk
interpreter and each available IR/VM backend. For each run, compare:

1. success or failure and process exit status;
2. stdout byte-for-byte;
3. whether stderr is empty on success;
4. on failure, diagnostic category and source line/column;
5. visible mutations and function results, observed through program output.

Diagnostic wording may be normalized during early backend development, but
the category and source location must agree. Once stable diagnostic codes are
introduced, compare those codes as well. Do not compare internal register
numbers, heap addresses, instruction traces, or Python exception text.

The initial corpus should include all three examples above plus regressions
for scope exit, assignment to globals from a function, short-circuit
operators, list mutation through aliases, invalid list indexes, type errors,
runtime errors, and `return` outside a function. The v0.2 audit cases remain
historical tests and should only change when a documented language decision
changes their semantics.

## 10. Known semantic gaps before freezing the IR contract

The current code and tests expose cases that must not be hidden by the IR:

1. **Integer division:** the checker infers `int` for `5 / 2`, while the
   interpreter produces a floating-point `2.5`. The IR needs a reviewed
   decision: preserve both observed results for compatibility, or change the
   language rule and update the specification/tests before multiple backends
   exist.
2. **Runtime error normalization:** some host-language failures, including
   division by zero, are not yet represented by the shared Danilium runtime
   error class. Normalize them before requiring exact diagnostic parity.
3. **Dynamic `any`:** function calls can have type `any`; list construction
   and mutations need runtime checks when static information is insufficient.
   Their precise accepted-value rules should be enumerated in tests.
4. **Truthiness:** `if`/`while` require `bool` or `any` statically, while
   `not` and conditions with `any` use runtime truthiness. The current
   interpreter follows host truthiness; a language-level truth table should
   be specified before another backend is added.
5. **Function declarations in blocks:** function registry behavior for
   declarations in conditional/loop blocks is not fully specified. Decide
   whether declaration visibility is lexical, global, or execution-dependent
   before assigning final `function.bind` semantics.

These gaps do not prevent reviewing the IR shape, but they do prevent treating
this proposal as a frozen semantic contract. Resolve each item with a source
specification and regression test before declaring backend equivalence.

## 11. Proposed implementation order

1. Review this document and resolve the semantic gaps in section 10.
2. Add typed-AST/IR data structures and a verifier without changing runtime
   behavior.
3. Lower a small expression/list/branch/function corpus to readable IR.
4. Add a reference IR runner and differential tests against the interpreter.
5. Design bytecode as a lowering of verified IR; then implement the VM.

No step requires replacing the current interpreter before its behavior and the
new backend can be compared by the same conformance corpus.
