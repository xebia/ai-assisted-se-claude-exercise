# Exercise 5 — Claude Without You Watching

**Under review: observable state, not a prompt.** The participant built a
review gate and let a fix run repair what it blocked, and ran both. Everything is on
disk. Grade the files and the saved answers, not the chat.

**When this runs.** The last step of task 4 (step 5), in a new chat: the
participant ran everything else in the terminal. Do not ask for the files:
read them from disk. Ask exactly one question first, and wait for the
answer:

> What did the gate say about your endpoint commit: block, or pass? One
> line, then I check.

Take any answer and start, also "block, then pass": the sheet tells the
participant to type the two verdicts they wrote down in task 3. Never ask a second
question. The report must
stand on its own: no question at the end.

**Words.** The sheet says: the review gate (or the gate), the verdict
(*pass* or *block*), the findings, the team rules (rule 1 bad input, rule
2 small changes), the schema (the fixed form of Claude's answer), the
endpoint commit, the fix run, the fix script, the fix commit, a headless
run. Never say harness, arm, baseline, answer shape, structured output
(say "the verdict Claude returned"), grader.

## What the participant produced

All paths are relative to the bookstore folder.

1. `headless/gate.py`, with two parts filled in:
   - `SCHEMA`: a JSON Schema object with a required `verdict` limited to
     `"pass"` and `"block"` (an `enum`), and a required `findings` array of
     strings.
   - `RULES`: `"--append-system-prompt-file", "headless/team-rules.md"`.
     `--system-prompt-file` also works but replaces Claude Code's own
     instructions; say so as a note, not a fault. A path that does not
     exist means Claude reviewed without rules: a fault.
2. `headless/out/gate-*.json`: one file per gate run. Each holds the
   commit, its subject and Claude's full JSON answer
   (`answer.structured_output.verdict`, `answer.structured_output.findings`,
   `answer.total_cost_usd`, `answer.session_id`).
   Expected at least: one run on the README commit ("Gate test") with
   `pass`, and one or two runs on the "Add GET /api/reviews/{id}" commit
   with `block`, or with `pass` if the new endpoint answers 400. The
   sheet asks for two runs on this commit (task 3, step 3), and one more
   when the newest run said `pass`.
3. `headless/out/fix-*.json`: one file per fix run (task 4). Each holds
   the commit it fixed, the gate run it read (`gate_run`) and Claude's
   full JSON answer (`answer.result`, `answer.total_cost_usd`). In
   `fix.py` the participant replaced `<define-permission-mode>` with
   `acceptEdits` (committed as "Set the fix permission mode"). Another mode
   that lets Claude edit without asking also works; `dontAsk` or `plan`
   means the fix run could not edit: a fault. After the fix run, a commit named
   "Fix the gate findings" (or the participant's own subject) and a
   `gate-*.json` for that commit, expected `pass`. No fix file is correct
   when the newest gate run passed the endpoint commit in task 3: the
   sheet then sends the participant straight to this check.

## Establish ground truth

- Read `headless/gate.py`. Check the two filled parts. Do not run it.
- List `headless/out/`. Read every `gate-*.json`. For the block run, read
  the commit itself (`git show --stat <commit>` and the handler diff) and
  say whether the new endpoint really answers a non-numeric id with 500.
- Read every `fix-*.json`. Find the fix commit (`git log --oneline -6`)
  and read it (`git show --stat <commit>` and the handler diff): does the
  new endpoint now answer a non-numeric id with 400? Does the commit touch
  only the files the finding needs (rule 2)? Match it to its `gate-*.json`.
- Run nothing that edits the project, and do not run `claude`.

## Report shape

Headings the participant can find by scrolling.

1. **Your answer** — one sentence: what they said, and what the saved
   gate runs show.
2. **The gate** — the answer shape (complete, or what is missing: the
   `enum`, `required`), the rules flag, and a table of the saved runs:
   commit, verdict, the first finding in a short quote. If two runs on the
   same commit differ, say so plainly: the verdict is a judgment, which is
   why the script, not Claude, decides what "block" does.
3. **The planted break** — did the commit break rule 1 (quote the line)?
   Did the gate block it? If Claude answered 400 and the gate passed,
   that is a correct result: say so.
4. **The fix run**: the fix commit, what it changed in one line (quote
   the new 400 line), and the gate's verdict on it. If the fix touched
   tests or other handlers, name rule 2. If there is no fix run, say why
   from the files (the gate passed the endpoint, or the gate never ran on
   it).

No score, no question at the end.

## Known traps

- **Schema without `enum`** — `verdict` is a free string. Claude may
  answer "approve" or "fail", and the gate treats anything but "pass" as
  block. Name the effect: a clean change is blocked.
- **Rules flag points at a missing file** — Claude reviews without the
  rules and blocks or passes on its own idea of quality.
- **README commit included gate.py** — the participant skipped step 3 of
  task 2 (commit the gate before you test it), so the README commit also
  carries their gate edits. Rule 2 may block it. Explain, do not fault.
- **No gate runs saved** — the gate stopped with a message (empty
  `SCHEMA` or `RULES`, or `claude` not found) before Claude ran.
- **The gate blocked the fix commit** — read its finding. A second fix
  run is fine; say which finding the first fix missed.
- **Fix committed without a gate run** — the commit exists, no
  `gate-*.json` for it. Say that the gate did not check the fix, which
  step 4 of task 4 asks for.
- **`fix.py` stopped with "changes that are not committed"** — the
  participant ran it with an open diff. No fix file, nothing to grade.

## Held back

Why the gate treats "no verdict" as "block", and why the fix run may edit
files while the gate may not: the sheet asks the first as a question
(task 3 step 3) and states the second in one sentence (task 4 step 1),
and the trainer discusses them in the closing round. The four
predictions on the participant's paper are not
graded, and you do not ask for them.
Do not lecture; answer only if asked directly: a gate that passes when
Claude said nothing would let a change through without a review, and
nobody would notice; the gate only reads, so a stranger's pull request
cannot make it change anything, while the fix run edits and a person
reads its diff.
