# NIL-0201: Preserve executable build and test scripts

- **Status:** Implemented
- **Scope:** `exec-nilf-goblin` at `goblin`

## Context

The original framework tracked both shell scripts as executable. Their
contents survived the source split, but Git recorded mode 100644.
The commands in the [guide](../../README.md) then failed before the
compiler ran.

## Decision

Restore mode 100755 for `scripts/build.sh` and `scripts/test.sh`.
Retain the original shell, SDK selection and loose NIL output.

## Tradeoffs

A Git checkout on a POSIX file system supports direct invocation.
Consumers that copy only the bytes can invoke the scripts with `sh`.
The scripts still require a compatible SDK.

## Verification

Set `NIL_SDK` to the installed development SDK and run from the unit root.

```sh
test -x scripts/build.sh && test -x scripts/test.sh
./scripts/build.sh
./scripts/test.sh
"$NIL_SDK/nilinterpreter" --no-ai --strict-bounds build/goblin.nil check samples/01-read-only.goblin
```

On Linux x86-64, framework revision `7666887` passed all 86 tests and
parsed four top-level statements in the sample.
