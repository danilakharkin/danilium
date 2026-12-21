# From Danilium source to output

This walkthrough follows one real Danilium program through the current
implementation. The source is also available as
[`architecture_walkthrough.dnl`](architecture_walkthrough.dnl).

Run it from the repository root:

```bash
python danilium.py docs/architecture_walkthrough.dnl
```

On systems where Python 3 is invoked as `python3`, use that command instead.

## The program

```danilium
numbers = [10, 20, 30]
numbers[1] = 99
run(numbers[1])
run(len(numbers))
```

It creates a list, changes its second element, prints that element, then prints
the list length.

## 1. Lexer: characters become tokens

The lexer reads each character and produces typed tokens. Omitting newline and
EOF tokens for readability, the current lexer produces:

```text
line 1: IDENTIFIER(numbers) EQUALS(=) LBRACKET([) NUMBER(10) COMMA(,) NUMBER(20) COMMA(,) NUMBER(30) RBRACKET(])
line 2: IDENTIFIER(numbers) LBRACKET([) NUMBER(1) RBRACKET(]) EQUALS(=) NUMBER(99)
line 3: IDENTIFIER(run) LPAREN(() IDENTIFIER(numbers) LBRACKET([) NUMBER(1) RBRACKET(]) RPAREN())
line 4: IDENTIFIER(run) LPAREN(() IDENTIFIER(len) LPAREN(() IDENTIFIER(numbers) RPAREN()) RPAREN())
```

At this stage the lexer recognizes shapes such as identifiers, numbers,
brackets, and `=`. It does not decide whether an index is valid or whether a
list can contain a particular value.

## 2. Parser: tokens become an AST

The parser groups tokens into statement and expression nodes. A shortened,
readable view of the resulting AST is:

```text
Program
├── Assignment: numbers
│   └── ListLiteral
│       ├── NumberLiteral: 10
│       ├── NumberLiteral: 20
│       └── NumberLiteral: 30
├── IndexAssignment
│   ├── collection: Identifier(numbers)
│   ├── index: NumberLiteral(1)
│   └── value: NumberLiteral(99)
├── FunctionCall: run
│   └── IndexExpr(numbers, 1)
└── FunctionCall: run
    └── FunctionCall: len
        └── Identifier(numbers)
```

The AST represents the program's structure; it is not a formatted copy of the
source text. The implementation currently has no user-facing AST dump command,
so the tree above is a readable view of the actual node types.

## 3. Type checker: types and language rules

The type checker walks the AST before execution. For this program it infers:

| Expression or binding | Type |
| --- | --- |
| `10`, `20`, `30`, `99`, `1` | `int` |
| `numbers` | `list[int]` |
| `numbers[1]` | `int` |
| `len(numbers)` | `int` |
| `run(...)` | `void` |

It confirms that the list elements and replacement value have the same type,
the index is an integer, and built-ins satisfy their arity and list-specific
type rules. The checker does not prove that index `1` is within the list's
current bounds; that check needs the runtime list value.

## 4. Interpreter: the AST runs

The interpreter evaluates the AST directly. It creates a mutable list with
element type `int`, changes its element at index `1` from `20` to `99`, then
evaluates the two calls to `run`.

Output:

```text
99
3
```

If an integer index is outside the list's bounds, the program passes the type
check but the interpreter raises a runtime diagnostic. A value can therefore
be type-correct and still fail when the program runs.

## The current pipeline

```text
source text → lexer → tokens → parser → AST → type checker → interpreter → output
```

There is no bytecode or VM stage yet. This separation makes it possible to
study each layer and to test the rules that connect them.

## Explore the implementation

- [`lexer.py`](../lexer.py) turns source characters into tokens.
- [`parser.py`](../parser.py) builds AST nodes.
- [`ast_nodes.py`](../ast_nodes.py) defines those nodes.
- [`type_checker.py`](../type_checker.py) checks types and scopes.
- [`interpreter.py`](../interpreter.py) evaluates the AST.
- [`test_collections.py`](../test_collections.py) checks list behavior.
