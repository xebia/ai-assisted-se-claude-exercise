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

- Open a terminal in the `bookstore` folder. Every command of this
  exercise goes there, and you open a Claude chat only in the last step.
- Open the `bookstore` folder in your editor too. You change two small
  Python scripts by hand, and you do not need to know Python for it.
- Run `uv --version`. uv runs the two scripts, so ask the trainer if you
  see no version number.
- Keep paper ready for four short predictions.

## Tasks

### 1. What a headless run loads, with and without `--safe-mode`

A headless run shows you only its answer. To find out what it loaded,
you ask Claude: once in a plain run, and once with `--safe-mode`.

1. Start a headless run with the command below. The output is one long
   line of JSON, and Claude's answer is in the `result` field.

   ```
   claude -p "List your skills, MCP tools and rules." --output-format json
   ```

2. The second run is the same command with `--safe-mode` added. Before
   you run it, write down which things from the first answer will be
   missing.
3. Now run it, and compare the two `result` fields.

   ```
   claude --safe-mode -p "List your skills, MCP tools and rules." --output-format json
   ```

   The first command named no skill, no MCP server and no rule file.
   Where did that run get them from? (slide: *Steer: Choose What Claude
   Loads Before the Run*)

### 2. A review gate that a script can act on

The answer in task 1 was text for a person, and a script cannot check
it. The review gate is the quality gate from the slides, written as the
script `headless/gate.py`. It sends your newest commit and the team
rules to Claude, and fails on every verdict other than `pass`. Two parts
of it are still empty.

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

   Look at the `enum` line. What could Claude answer without it, and
   what would the gate then do with a change that is fine?
2. Give Claude the team rules. Read the two rules in
   `headless/team-rules.md` first. Then replace the `# TODO` line under
   `RULES = [` with two strings in the form
   `"<the flag>", "headless/team-rules.md",`. Which flag gives Claude
   the rules from a file that you name? You saw it on the slide *Quality
   Gate · Example: A Review Before Every Push*. The gate runs with
   `--safe-mode`, so without this flag Claude knows no team rules at
   all.
3. Commit the gate before you test it. It reviews only your newest
   commit, and your edit of `gate.py` should not be in the change that
   you test.

   ```
   git add -A .
   git commit -m "Add the review gate"
   ```

4. Now test the gate on a change that breaks no team rule. Add the line
   `Gate test.` at the end of `README.md`, save the file, and run the two
   commands below.

   ```
   git commit -am "Gate test"
   uv run headless/gate.py
   ```

   If the script stops with a message and no verdict, the message names
   a part of `gate.py`. Compare that part with step 1 or step 2 and
   repair it. Then commit the repair with the command below, and repeat
   this step with a second `Gate test.` line.

   ```
   git commit -am "Repair the gate"
   ```

**Done when**: the gate printed `Verdict: pass` for a commit that
changes only `README.md`.

### 3. The gate on a commit that breaks a team rule

A `pass` for a harmless change does not show yet that the gate finds
anything. So Claude now writes an endpoint that breaks rule 1 of the
team rules: a new endpoint must answer with 400 when the id in the
request is not a number.

1. Let a headless run write the endpoint `GET /api/reviews/{id}` with
   the command below. The task for Claude is in `headless/break.txt`,
   and you do not need to read that file. This run also gets
   `--safe-mode`. With your rule files from session 2 loaded, what would
   Claude do about a bad id in a new endpoint?

   ```
   claude --safe-mode -p "Do the task in headless/break.txt" --permission-mode acceptEdits
   ```

2. Before you commit, write down your prediction for two questions.

   - Question 1: will the gate block the commit with the new endpoint?
   - Question 2: when the gate runs twice on that one commit, will the
     two runs give the same verdict and the same findings?

3. Now commit the endpoint and run the gate twice. Write the verdict of
   each run next to your predictions.

   ```
   git add -A .
   git commit -m "Add GET /api/reviews/{id}"
   uv run headless/gate.py
   uv run headless/gate.py
   ```

   A run can also end without a verdict, after an error for example.
   The script then treats the commit as blocked. Why not as passed?
   (slide: *Read: Give the Script an Answer It Can Check*)

**Done when**: both verdicts are on your paper. Most often the gate
prints `Verdict: block` with a finding about rule 1. A `pass` happens
too: then either Claude followed rule 1 this time, or the gate missed a
broken rule.

### 4. A fix run for what the gate found

Most likely the gate blocked your endpoint commit and told you why, but
the code is still wrong. A second headless run can read the gate's
findings and fix the code, as the event-triggered run on the slides does
with a bug report.

The fix script reads only the newest gate run. If yours said `pass`,
run the gate once more now. If it says `pass` again, do only step 5 of
this task.

1. Open `headless/fix.py` and replace `<define-permission-mode>`. Which
   mode fits a run that has to edit files with nobody there to approve?
   (slide: *Approve: Set the Permissions Before the Run*) The gate uses
   `dontAsk`, which denies every edit, because a review only reads. Commit the change: `fix.py` does
   not start while you have changes that are not committed, so the diff
   you review later holds only Claude's fix.

   ```
   git commit -am "Set the fix permission mode"
   ```

2. Run the fix script. It sends the gate's newest verdict and findings
   to Claude, and Claude edits the code but does not commit.

   ```
   uv run headless/fix.py
   ```

3. Run `git diff`. You are the person who decides here: does this fix
   follow both rules in `headless/team-rules.md`? If it does not, undo
   it with `git restore .` and run the fix script once more.
4. Before you run the gate on the fix, write down your prediction: will
   the gate say `pass`? Then commit the fix and run the gate. If it says
   `block`, read the new finding and repeat steps 2 to 4 once. After a
   second `block` you go on with step 5.

   ```
   git add -A .
   git commit -m "Fix the gate findings"
   uv run headless/gate.py
   ```

5. Start `claude` in the `bookstore` folder and type `/verify-exercise 5`
   in the chat. It reads the answers that the gate and the fix script
   saved in `headless/out/`. First it asks what the gate said about your
   endpoint commit, so type the verdicts from your paper in one line.

**Done when**: `/verify-exercise 5` gave its report. If the gate blocked
your endpoint commit, the gate also ran on your fix commit.

## Bonus (only if time remains)

A git `pre-push` hook can run the gate before every `git push` (slide:
*Quality Gate · Example: A Review Before Every Push*). Create the file
`.git/hooks/pre-push`, without an extension, with these two lines:

```
#!/bin/sh
exec uv run headless/gate.py
```

Then run the three commands below. The first one makes the hook file
executable, and you skip it on Windows. The other two push to an empty
repository on your own disk, so nothing leaves your laptop. Git stops
the push when the gate says `block`.

```
chmod +x .git/hooks/pre-push
git init --bare ../gate-target.git
git push ../gate-target.git HEAD
```

## Closing round

A headless run has no chat, so you decide before the run what Claude may
load, what it may do and what its answer looks like. The verdict is
still Claude's judgment and can differ between two runs. So a script
decides what a verdict does, and a person reads the diff before a fix is
committed.
