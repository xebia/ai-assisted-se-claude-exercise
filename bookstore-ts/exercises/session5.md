# Exercise 5: Claude Without You Watching

**Session**: 5 — Headless & Automation\
**Duration**: 34 minutes, plus a 4-minute closing round\
**Project**: The same BookStore API, and the `headless` folder inside the project.

## Goal

You learn how to run Claude without a chat, in a script or a pipeline, and
how far you can trust the result. Nobody is there to steer, so you decide
before the run starts what Claude may load, what it may do and what its
answer looks like. You also see at which point a person still has to
check the work.

## Start here

- Open a terminal in the `bookstore` folder that you cloned, and type
  every command of this exercise there. You open a Claude chat only in
  the last step.
- Open the `bookstore` folder in your editor too, because you change two
  small Python scripts by hand. You do not need to know Python.
- Run `uv --version`. uv runs the two scripts, so ask the trainer if you
  see no version number.
- Keep paper ready, because you write down four short predictions.
- Never edit `CLAUDE.md`.

## Tasks

### 1. Comparing what a headless run loads with and without `--safe-mode`

A headless run shows you only its answer, so you ask Claude what it
loaded, first in a plain run and then in a run with `--safe-mode`.

1. Start a headless run with the command below. `-p` makes Claude print
   its answer and exit, and `--output-format json` wraps the answer in
   JSON. The output is one long line, and the `result` field in that line
   holds Claude's answer.

   ```
   claude -p "List your skills, MCP tools and rules." --output-format json
   ```

2. Before you start the second run, write down your prediction. The
   second run is the same command with `--safe-mode` added: which things
   in the first answer will be missing from the second answer?
3. Now run the command with `--safe-mode`, and compare the `result`
   field of this run with the first answer.

   ```
   claude --safe-mode -p "List your skills, MCP tools and rules." --output-format json
   ```

   A plain headless run loads everything that a chat in the `bookstore`
   folder loads: `CLAUDE.md`, your rule files, the course skills, the
   MCP server from session 4 and the hooks from session 3. With `--safe-mode` Claude
   loads nothing from the folder and nothing from `~/.claude`, only the
   files that the command names, and this command names none.

**Done when**: you compared your prediction with the `result` field of
the `--safe-mode` run.

### 2. Building a review gate where a script acts on Claude's verdict

The answer in task 1 was plain text, which a person can read but a
script cannot check. The review gate is the quality gate from the slides,
written as the script `headless/gate.py`. The script sends your newest
commit and the team rules to Claude, and fails on every verdict other
than `pass`. Two parts of the script are still empty.

1. Give Claude's answer a fixed form. Open `headless/gate.py` in your
   editor and replace the `# TODO` line under `SCHEMA = {` with the lines
   below. The indentation does not matter here.

   ```python
   "type": "object",
   "required": ["verdict", "findings"],
   "properties": {
       "verdict": {"enum": ["pass", "block"]},
       "findings": {"type": "array", "items": {"type": "string"}},
   },
   ```

   The `enum` line allows only the verdicts `pass` and `block`, and the
   `required` line makes Claude give a verdict and a list of findings in
   every answer. With these two lines the script can check the verdict
   with one comparison.
2. Give Claude the team rules. Read the two rules in
   `headless/team-rules.md` first, and then replace the `# TODO` line under
   `RULES = [` with two strings in the form
   `"<the flag>", "headless/team-rules.md",`. In place of `<the flag>`
   you type the flag that gives Claude the rules from a file that you
   name (slide *Quality Gate · Example: A Review Before Every Push*). The gate runs with `--safe-mode`, so
   without this flag Claude would know no team rules at all.
3. Commit the gate before you test it. The gate reviews only your newest
   commit, so your edit of `gate.py` must not be part of the change that
   you test.

   ```
   git add -A .
   git commit -m "Add the review gate"
   ```

4. Now test the gate on a change that breaks no team rule. Add the line
   `Gate test.` at the end of `README.md`, save the file, and run the two
   commands below. The gate prints the commit that it reviews, then
   Claude's findings if there are any, and then the verdict.

   ```
   git commit -am "Gate test"
   uv run headless/gate.py
   ```

   If the script stops with a message and no verdict, compare the part
   of `gate.py` that the message names with step 1 or step 2 and repair
   that part. Then commit the repair with the command below, and repeat
   this step with a second `Gate test.` line.

   ```
   git commit -am "Repair the gate"
   ```

**Done when**: the gate printed `Verdict: pass` for a commit that
changes only `README.md`.

### 3. Testing the gate on a commit that breaks a team rule

A `pass` for a harmless change does not show yet that the gate finds
anything. In this task Claude writes an endpoint that breaks rule 1 of
the team rules. Rule 1 says that a new endpoint must answer with 400
when the id in the request is not a number.

1. Let a headless run write the endpoint `GET /api/reviews/{id}` with
   the command below. The task for Claude is in the file
   `headless/break.txt`, and you do not need to read that file.
   `--safe-mode` keeps your rule files from
   session 2 out of this run, because with those rules Claude would
   write an endpoint that follows rule 1. `--permission-mode acceptEdits` lets Claude edit
   files, because nobody is there to approve each edit.

   ```
   claude --safe-mode -p "Do the task in headless/break.txt" --permission-mode acceptEdits
   ```

2. Before you commit, write down your prediction for two questions.

   - Question 1: will the gate block the commit with the new endpoint?
   - Question 2: when the gate runs twice on that one commit, will the
     two runs give the same verdict and the same findings?

3. Now commit the endpoint and run the gate twice. The first run answers
   question 1, and the second run answers question 2. Write the verdict
   of each run next to your predictions.

   ```
   git add -A .
   git commit -m "Add GET /api/reviews/{id}"
   uv run headless/gate.py
   uv run headless/gate.py
   ```

   The verdict is Claude's judgment, so two runs on one commit can
   differ. For that reason the script decides what happens with the
   commit, and the script treats a missing verdict as `block`.

**Done when**: you compared your two predictions with the verdicts of
the two gate runs. Most often the gate prints `Verdict: block` with a
finding about rule 1. A `pass` is also a result, because then either
Claude followed rule 1 this time, or the gate missed a broken rule.

### 4. Letting a second headless run fix what the gate found

Most likely the gate blocked your endpoint commit and told you why, but
the code is still wrong. A second headless run can read the gate's findings and fix the
code, as the event-triggered run on the slides does with a bug report.
The fix script reads only the newest gate run. So if your newest gate
run said `pass`, run the gate once more now, and do only step 5 of this
task if the gate says `pass` again.

1. Choose the permission mode for the fix run. In `headless/fix.py`,
   replace `<define-permission-mode>` with the mode that the fix run
   needs: Claude must edit files, and nobody is there to approve an edit
   (slide *Approve: Set the Permissions Before the Run*). The gate has
   the mode `dontAsk`, which denies every edit, because a review only
   reads. Then commit your change to `fix.py`. The fix script refuses to
   start while you have changes that are not committed, so that Claude's
   fix is the only change in the diff that you read afterwards.

   ```
   git commit -am "Set the fix permission mode"
   ```

2. Run the fix script. The script sends the gate's newest verdict and
   findings to Claude, and Claude edits the code. Claude does not
   commit, because a person reads the diff first.

   ```
   uv run headless/fix.py
   ```

3. Run `git diff` and review the fix, because you are the person who
   decides. A good fix changes only the code of
   `GET /api/reviews/{id}`, and that endpoint now answers 400 when the
   id is not a number. If the fix changes other
   code too, undo the fix with `git restore .` and run the fix script
   once more.
4. Before you run the gate on the fix, write down your prediction: will
   the gate say `pass`? Then commit the fix and run the gate. If the gate
   says `block`, read the new finding and repeat steps 2 to 4 once. A
   second `block` is also a result, and you go on with step 5.

   ```
   git add -A .
   git commit -m "Fix the gate findings"
   uv run headless/gate.py
   ```

5. Let the course command `/verify-exercise 5` check your work. Start
   `claude` in the `bookstore` folder and type `/verify-exercise 5` in
   the chat. The command reads the answers that the gate and the fix
   script saved in `headless/out/`. The command first asks what the gate
   said about your endpoint commit, so type the verdicts from your paper
   in one line.

**Done when**: `/verify-exercise 5` gave its report. If the gate blocked
your endpoint commit, you also compared your prediction with the gate's
verdict for your fix commit.

## Bonus (only if time remains)

A git `pre-push` hook can run the gate before every `git push` (slide
*Quality Gate · Example: A Review Before Every Push*). Create the file
`.git/hooks/pre-push`, without an extension, with these two lines:

```
#!/bin/sh
exec uv run headless/gate.py
```

Then run the three commands below. The first command makes the hook file
executable, and you skip that command on Windows. The other two push to
an empty repository on your own disk, so nothing leaves your laptop. Git
stops the push when the gate says `block`.

```
chmod +x .git/hooks/pre-push
git init --bare ../gate-target.git
git push ../gate-target.git HEAD
```

## Closing round

A headless run has no chat, so you decide before the run what Claude may
load, what it may do and what its answer looks like. The gate only
reads, and it answers in a fixed form that a script can check, so the
script makes the decision and treats a missing verdict as `block`. The
fix run may edit files, and for that reason a person reads its diff
before anything is committed.

The trainer leads this round with questions for the whole group, so you
prepare nothing.
