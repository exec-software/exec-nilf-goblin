# NIL-0335 — Evaluate the pure subset, and refuse every effect

- Status — Accepted
- Date — 2027-01-02
- Applies to — `goblin` (the Anomalous shell)
- Builds on — Anomalous decision 0010 and its architecture spec, Execute decision 0002

## Context

Goblin's front end was finished and nothing executed. The lexer, the parser for
the minimum slice, the tagged AST and its canonical rendering all worked, with
86 passing checks; name resolution, the type checker, the effect checker and the
evaluator were all unstarted. A shell that cannot run a command is a parser.

The obvious next move was an evaluator that could list a directory — it is what
a terminal is for, and `scripts/build.sh` already ships a VM bundle rather than
a native binary *because* `dir.*` has no native lowering and "the shell it is
becoming will" walk a tree. Everything pointed at `fs.list`.

**Anomalous decision 0010 says not yet, and says it in its own implementation
sequence.** Step 3 is the front end "without any system effects". Step 4 is
"type checking, pure structured values, result propagation, evaluation budgets,
and property or fuzz tests". Step 5 is "the first observation rite schemas and a
mock control plane". Step 7 is "preview and commit against the real policy path".

So the rite comes two steps after the evaluator, and it arrives against a *mock*
before it ever touches a real policy path. Writing `fs.list` now would have
skipped the two steps that exist to make a rite safe to add.

## Decision

**Goblin evaluates the pure subset. `invoke`, `preview` and `commit` have their
authority checked and are then refused.**

- `goblin eval <file>` runs a program and prints each value.
- The value model is a flat heap of tagged cells — `int`, `text`, `bytes`,
  `bool`, `list`, `record`, `field`, `error` — with no handle to anything. There
  is deliberately nowhere in the shape to put a file, a socket or a sigil.
- Errors are ordinary values under `result<T, error>`, carrying a stable code
  and a safe summary. Postfix `?` is *only* transparent propagation, exactly as
  the spec says: it does not catch, default, log or convert.
- An error value travels a pipeline untouched rather than being fed to the next
  stage.
- Budgets bound both the heap (100,000 values) and the step count (200,000), and
  a fresh budget begins with each program.
- A name is bound once. Re-binding is refused rather than shadowed.
- Integer literal overflow is refused at evaluation, per the spec's error list.

**The authority clause is checked before the effect is refused, and the order is
the decision.** An `invoke` whose `with` clause names an undeclared binding is
denied; one naming a binding its `requires` block does not declare for that rite
is denied; and only a clause that passes both reaches the refusal that says no
rite exists. A `requires` block is read where it stands rather than hoisted, so
authority declared after it is presented does not count.

That ordering is the whole reason this is worth committing. The alternative —
refuse every effect at the door and read the clause later, when a rite exists —
would mean writing the authority check against no tests, on the day the first
rite made it urgent. Checking first makes a denial a real, tested path today.

**Nothing is faked.** `invoke fs.list(...)` does not return an invented
directory listing. A shell that answered a question about the filesystem with a
plausible guess would be the worst failure available to it.

## Consequences

- 31 new checks, 117 in total, all passing. The authority checks are the load
  bearing ones: one program passes the gate and stops at the missing rite, which
  is the only way to show the gate is not refusing everything that reaches it.
- **The type checker is still owed.** Step 4 names it in the same sentence as
  these values and it is not written. Kinds are checked where a builtin reads
  one, which catches the same mistakes one call later and with a worse message
  than a checker would give. This is the largest gap in this record.
- **Property and fuzz tests are still owed**, and are named in the same step.
- The builtins are `path`, `text.parse_i64`, `list.length`, `records.select` and
  `records.sort`, plus `sort_order.ascending` and `.descending` as predefined
  names. Small on purpose: every one is a transformation of values into values,
  and `goblin.eval` imports `nil.std.core` and `nil.std.text` and nothing else,
  which is the check exec-lambda's ADR 0015 ran on itself.
- Text sorts by **bytes**. `nil.std.text` has no compare, so the ordering is
  written here; it is an ordering and not a collation, and a user sorting names
  in their own language will not get their language's order from it.
- `records.sort` is stable, because sorting twice is how sorting by two keys is
  spelled and an unstable sort would make that silently wrong.

## A reading this record had to make

The grammar's comment says "a stage names the parameter it is receiving, or it
is not a stage", while the spec's own example writes
`entries |> records.select(fields: [...])` — which names `fields` and does not
name the subject. Both cannot be read the same way.

**Implemented: a stage must be written as a call, and the piped value arrives as
its implicit subject.** The refusal is of a *bare name* as a stage, which is the
implicit "call it with one argument" conversion decision 0010 rejects. A call
standalone takes its sole positional argument as the subject instead.

This is a reading, not a measurement, and it is the one thing here most likely
to need correcting upstream. A stage that also supplies a positional argument is
refused rather than guessed at.

## Corrections, from the first review

Eight findings, all upheld, all fixed in the same branch before merge. They are
listed because each was a path that nothing ran, which is one cause rather than
eight, and because one of them was this record overstating its own tests.

- **A rendered value emitted control bytes raw.** `goblin.form::quoted` escapes
  them and says why — "a rendering is read in a terminal" — and `show` did not.
  `goblin eval` on a value holding `\u{1b}]0;…\u{7}` retitled the reader's
  window, while `goblin form` on the same file was safe. A value renderer is as
  much a terminal boundary as a tree renderer.
- **An exhausted value budget could be reported as success.** `eval-node`
  checked the flag only on entry to the *next* node, and `add-cell` answers slot
  0 once exhausted, so a program whose last allocation filled the heap printed
  the integer 0 and exited 0.
- **`text.parse_i64` had no overflow guard** while the integer-literal path had
  two, and could not produce the most negative 64-bit value. It now accumulates
  the magnitude negative, which is the only way to reach it.
- **An unknown argument label was silently dropped.** `records.sort(field: "n",
  ordr: sort_order.descending)` sorted *ascending* and said nothing. The parser
  refuses a duplicate label and a duplicate record field; an unknown one now
  gets the same treatment. Answering a different question than the one asked is
  worse than refusing.
- **The sort key's kind was only checked against a row already placed**, so it
  never ran for the first row: a one-row list sorted by a list-valued key
  reported success, and two such rows reported "mixed kinds" when neither was
  mixed. The kind is now checked per row, and unorderable is distinct from
  mixed.
- **A binding declared twice in one `requires` block silently lost the second
  rite list** — fail-closed, but silent, and the denial blamed the rite.
- **An effect's arguments were never evaluated**, so a fault inside them hid
  behind the missing-rite refusal. They are evaluated now, for this record's own
  reason for checking authority before refusing: a fault with no evaluated path
  has no tested path either.
- **The step budget counted source size, not work.** `spend` was reached only
  from `eval-node`, and `eval-pipeline` reaches its stages through `eval-call`,
  so a stage cost nothing and a long list cost nothing. This record's claim that
  both budgets were "tested by making them fire" was true of the value budget
  and false of the step budget. A step is now charged per node, per call and per
  row, and both budgets have a firing check.

The review is the reason the caps are adjustable downward. Watching exhaustion
happen on a real program had needed a source file with a hundred thousand
literals in it — too slow to run and too large to commit — so that path went
untested and a swallowed budget shipped. A cap can be lowered and never raised:
a caller that can widen its own bound does not have one.

## What this record does not claim

That Goblin can run a command. It cannot: no rite exists, and this evaluator
performs no system effect of any kind. It also does not claim a type checker, a
canonical machine encoding, a formatter, or the property and fuzz tests that
step 4 asks for alongside this work.
