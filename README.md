# Goblin

Goblin is the command language for Anomalous. It checks `.goblin` files, lists
tokens, renders a canonical syntax tree, and **runs the pure subset**: values,
pipelines of pure transformations, and result propagation. It runs in Matrix on
the NIL interpreter.

It performs **no system effect**. `invoke`, `preview` and `commit` have their
authority checked and are then refused, because no rite exists and none is
faked. [NIL-0335](docs/design/NIL-0335-evaluate-the-pure-subset.md) records why
that is the right order and why a plausible answer would be the worst one.

## Language model

[Anomalous decision 0010](https://github.com/exec-software/exec-anomalous/blob/main/docs/adr/0010-canticle-secure-semantic-command-language.md)
and the [language specification](https://github.com/exec-software/exec-anomalous/blob/main/specs/languages/canticle.md)
describe the design under its earlier name, Canticle. The design includes
typed pipelines that pass structured values without splitting text.

- `requires` declares the capability bindings a program expects. It cannot
  acquire, expand or embed a binding.
- Each system operation explicitly supplies its bindings with `with`.
- Observations use `invoke`. Changes separate `preview` from `commit`.
- Strings are inert. They do not interpolate, substitute commands, expand
  globs, parse options or trigger a second parse.

This example describes a directory listing followed by selection and sorting.
Use the front end to inspect its syntax: its `invoke` names a rite, so it
parses, has its authority checked, and is then refused.

```goblin
goblin 0.1

requires {
    workspace_read: [fs.list]
}

let entries = invoke fs.list(
    at: path("./src"),
    include_hidden: false,
) with [workspace_read]?

entries
    |> records.select(fields: ["name", "kind", "size"])
    |> records.sort(field: "name", order: sort_order.ascending)
```

## Parser coverage

The [grammar](docs/grammar.ebnf) defines the accepted syntax. Its rule for
a single positional argument follows the examples in Anomalous decision
0010 where those examples and the original grammar differ.

| Area | Coverage |
| --- | --- |
| Lexer | Tokens, escapes, inert strings, snake_case checks and diagnostics for misleading Unicode controls |
| Parser | `let`, `requires`, calls, pipelines, lists, records, `invoke`, `preview`, `commit` and `?` |
| Syntax tree | Flat arena with integer edges and canonical S-expressions for testing |
| CLI | `check`, `form`, `tokens` and `eval` with line and column diagnostics and process exit codes |

## Evaluation coverage

Anomalous decision 0010 sets the order of this work in its own implementation
sequence. Step 4 is "type checking, pure structured values, result propagation,
evaluation budgets, and property or fuzz tests". Step 5 adds "the first
observation rite schemas and a mock control plane". Step 7 adds preview and
commit against the real policy path. This is step 4, and it is not all of it.

| Area | State |
| --- | --- |
| Pure structured values | A flat heap of tagged cells: `int`, `text`, `bytes`, `bool`, `list`, `record`, `field`, `error`. No handle to anything |
| Evaluator | Literals, `let`, names, lists, records, pure calls and pipelines |
| Result propagation | Errors are ordinary `result<T, error>` values with a stable code and a safe summary. `?` is transparent propagation and nothing else |
| Evaluation budgets | 100,000 values and 200,000 steps, fresh per program. Both are tested by making them fire, and either cap can be lowered — never raised — for a test that needs exhaustion on a short program. A step is charged per node entered, per call applied, and per row a builtin walks |
| Name resolution | A name is bound once; an unbound name is refused. There are no modules or imports to resolve yet |
| Authority | A `with` clause is checked against its `requires` block. An undeclared binding, and a binding not declared for the named rite, are both denied. A `requires` block is read where it stands, so authority declared after it is presented does not count |
| Effects | Checked, then refused. No rite is installed and none is simulated |
| Pure builtins | `path`, `text.parse_i64`, `list.length`, `records.select`, `records.sort`, and `sort_order.ascending` / `.descending` as predefined names |

**The type checker is the largest remaining gap**, and step 4 names it in the
same sentence as the values above. Today a kind is checked where a builtin
reads one, which catches the same mistake one call later and reports it worse
than a checker would. Property and fuzz tests are owed from the same step.

Rite schemas, a mock control plane, policy evaluation, canonical JSON output,
formatting, completion and interactive rendering remain outside this unit.

Text sorts by **bytes**. `nil.std.text` has no compare, so the ordering is
written here. It is an ordering, not a collation: sorting names in a language
whose alphabet is not ASCII will not give that language's order.

A rendered value escapes control bytes, the way `goblin.form` does for the tree,
because a rendering is read in a terminal. `eval` and `form` are both terminal
boundaries and neither may emit a payload raw.

## Build and inspect a script

Run from this repository's root, mounted at `goblin/` in
[NIL Framework](https://github.com/exec-software/exec-nilf).
The scripts default to the sibling `../sdk`. For a separate checkout,
set `NIL_SDK` to an SDK directory with `nilcompiler`, `nilinterpreter`
and the `nil.std.text` operations `byte_at` and `from_byte`.

Build the front end and run its lexer and parser checks. Replace the
example SDK directory with your installation path.

```sh
export NIL_SDK=/path/to/sdk
./scripts/build.sh
./scripts/test.sh
"$NIL_SDK/nilinterpreter" build/goblin.nil check samples/01-read-only.goblin
"$NIL_SDK/nilinterpreter" build/goblin.nil form samples/02-inert-strings.goblin
"$NIL_SDK/nilinterpreter" build/goblin.nil eval samples/03-pure-pipeline.goblin
```

`samples/03-pure-pipeline.goblin` is the one that runs. `01-read-only.goblin`
names a rite, so `eval` checks its authority and then refuses it.

The build script writes `build/goblin.nil`. The test script runs a separate
suite and returns a nonzero status on failure. For a bundled executable,
use the project manifest from the same directory.

```sh
"$NIL_SDK/nilbuild" check --sdk "$NIL_SDK"
"$NIL_SDK/nilbuild" build --sdk "$NIL_SDK"
```

## Implementation

Goblin keeps the parser in an unprivileged Matrix program, separate from
the kernel and the C++ compiler shared by [Ny](https://github.com/exec-software/exec-nilf/blob/master/ny/README.md) and
[Matrix](https://github.com/exec-software/exec-nilf/blob/master/matrix/README.md). This limits where the shell processes
untrusted input. Matrix handles the string operations directly, so the
parser needs no foreign-function bridge. The parser runs under the interpreter.
[NIL-0185](docs/design/NIL-0185-lexer-escape-byte.md) documents compatibility
with Matrix's reserved words. Published SDK qualification remains separate.

## Layout

```text
src/main.matrix              the check/form/tokens/eval tool
src/goblin/lexer.matrix      source -> tokens
src/goblin/ast.matrix        the tagged node table
src/goblin/parser.matrix     tokens -> arena
src/goblin/form.matrix       arena -> canonical text
src/goblin/value.matrix      pure structured values, a flat heap
src/goblin/eval.matrix       arena -> values, with authority and budgets
docs/grammar.ebnf            what the parser accepts today
samples/                     programs that parse
tests/                       the checks, run by scripts/test.sh
```

A book lives at the path its name spells: `book goblin.lexer` is
`src/goblin/lexer.matrix`.

## Licence

MIT. Copyright 2008–2026 Execute Software.

## Component references

- [NIL-0335: Evaluate the pure subset, and refuse every effect](docs/design/NIL-0335-evaluate-the-pure-subset.md)
- [Executable build and test scripts](docs/design/NIL-0201-executable-scripts.md)
- [NIL-0185: Name the Goblin lexer's escape byte explicitly](docs/design/NIL-0185-lexer-escape-byte.md)

## Source package

[NIL Framework](https://github.com/exec-software/exec-nilf) mounts this
unit at `goblin`. The [Execute project](djinn.nilf-goblin.nildata) and
[version](version) identify the source archive independently of SDK releases.

With the [Execute starter kit](https://github.com/exec-software/exec) CMake
driver installed, set `DJINN` to its `.execute/djinn.an` launcher. Run these
commands from this repository to inspect the unit and package its sources.

```sh
"$DJINN" inspect --project .
"$DJINN" package --project .
```

Find the archive in `.execute/djinn-void/packages/`. For integration testing,
use a framework checkout that pins this revision. The framework build supplies the shared toolchain. This component has no dedicated CMake target.
Run the following from the framework root with its build prerequisites installed.

```sh
python3 scripts/nilf_units.py verify
cmake -S . -B build -DBUILD_TESTING=ON
cmake --build build
ctest --test-dir build --output-on-failure --no-tests=error
```

See the [source packaging decision](docs/design/NIL-0181-version-framework-source-units.md)
for provenance and compatibility checks. Submit source changes here and
update the framework pin in a separate review.

[Contributors](contributors.md) · [MIT license](LICENSE) · [Security](SECURITY.md) · [Support Execute Software on Ko-fi](https://ko-fi.com/execsoftware)
