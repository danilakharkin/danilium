# Danilium v0.4 — Semantic foundations and IR boundary

**Status:** draft release scope. No source-language changes are approved by
this document. The v0.3 interpreter remains the execution backend.

## Goal

Make the current language contract explicit enough that a future IR lowering
pass can rely on it. The deliverable is a reviewed semantic baseline and a
boundary design for v0.5, not a VM or a new syntax release.

## Baseline

The current contract is described by [v0.3](SPEC_V0_3.md), the historical
[v0.2 audit](SEMANTIC_AUDIT_V0_2.md), and the regression tests. Where they
disagree, record the source program, checker result, runtime result and intended
decision before changing any behavior.

| Area | Current behavior to preserve or clarify |
| --- | --- |
| Bindings | Assignment updates the nearest existing binding or creates one in the current scope; `let` is assignment syntax. |
| Blocks | `if` branches and each `while` iteration have their own scope. New bindings do not escape. |
| Functions | Named calls use a fresh local scope and globals; functions are not first-class values or lexical closures. |
| Types | First assignment infers a fixed type; unannotated function parameters and results can be `any`. |
| Lists | Mutable, shared references; nonempty homogeneous literals, integer indexes, checked writes and built-ins. |
| Conditions | The checker accepts `bool` and `any` in conditions; runtime uses truthiness. `not` also accepts non-booleans. |
| Errors | Static rejection precedes execution; CLI diagnostics go to stderr and `run` output to stdout. |

## Decisions required before freezing the IR boundary

1. **Division:** `5 / 2` is inferred as `int` but evaluates to `2.5`.
   Choose a consistent rule, document compatibility impact, and update the
   specification and regression expectations together.
2. **Runtime failures:** division by zero can escape as a host exception.
   Decide the diagnostic category and location, then normalize failures.
3. **Dynamic values:** specify what happens when `any` reaches arithmetic,
   list construction, indexing, mutation, or a condition. Define checks before
   mutation and preserve evaluation order.
4. **Truthiness:** specify the accepted static types and the runtime truth
   table independently, including `void` where it can currently flow.
5. **Function declarations in blocks:** define visibility and execution-time
   registration, including declarations in branches that never execute.

Each decision needs a small example, an expected result or diagnostic, and a
regression test. Changes to the v0.3 baseline must be called out explicitly.

## Proposed boundary

The front end owns parsing, name resolution and type checking. A future
lowerer accepts only a successfully checked program and emits typed operations
with source locations. A verifier checks IR structure before execution. The
lowerer must preserve evaluation order, short circuiting, scope cleanup,
shared list references and function visibility. The current checker does not
yet produce a typed AST; producing one is a future implementation task.

The [IR v0.1 proposal](DANILIUM_IR_V0_1.md) supplies the instruction families,
value model and control-flow design. Its notation is provisional. Compiler
verification failures are internal errors; source diagnostics remain separate.

## Conformance contract

For each reference program record source, exit status, stdout, and diagnostic
category and location on failure. Future backends must match the reference
interpreter after agreed semantic decisions are applied. Compare observable
results, not register names or internal traces.

Start with arithmetic and division, short circuiting, block scope, global
assignment from functions, early return, list aliases and failed mutations,
invalid indexes, static type errors, and `return` outside a function.

## Release gate

- Resolve the five decisions above with specification changes and regression
  cases, or explicitly defer a case and block IR use of that construct.
- Review the IR proposal against every supported AST construct.
- Keep the current interpreter working and the existing CI matrix green.
- Publish the semantic baseline and conformance expectations before starting
  the v0.5 IR implementation.

Modules, closures, first-class functions, bytecode, VM and native compilation
remain outside v0.4.
