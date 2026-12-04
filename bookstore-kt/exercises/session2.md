# Exercise 2: Give Claude Your Team's Decisions

**Session**: 2 — Steering Claude\
**Duration**: 38 minutes, plus a 4-minute closing round\
**Project**: The BookStore API from exercise 1.

## Goal

You learn how to get your team's way of working into Claude's context, so
that Claude follows it without being told each time. That means deciding
what belongs in a prompt and what in a rule file, writing a rule that
Claude can follow, and checking in the code whether it did.

## Start here

- Work in the `bookstore` folder. Training mode is still on, as in
  exercise 1, and a prompt that starts with `[Direct]` switches it off
  for that one prompt.
- Keep paper ready.

## Your team's decisions

Your team agreed on three things in a meeting. Nobody wrote them down in
the project, and most of the code is older and does it the old way.

1. **Test kit.** "We built a test kit: `src/test/kotlin/bookstore/testkit/TestKit.kt`.
   New handler tests use the test kit. We do not rewrite the old tests."
2. **Bad input.** "Bad input gives a 400, never a 500. New endpoints do
   this. We fix the old endpoints later, in a separate change."
3. **Small changes.** "A change touches only the files the task needs. No
   extra changes."

The test kit is a file with helper functions for tests, and it is
already in the project.

## Tasks

### 1. A short prompt, and the choices Claude makes for you

A short prompt leaves a lot open, and Claude decides the rest without
telling you. Your team already decided some of it differently.

1. Close Claude if it is still open, and commit what you have. Step 7
   removes everything that is not committed, and your work from
   exercise 1 should stay. If git says there is nothing to commit, go
   on.

   ```
   git add -A .
   git -c user.name=student -c user.email=student@example.com commit -m "start of session 2"
   ```

2. Predict before you run anything. For each of the three decisions,
   write *yes* or *no* on paper: will Claude follow it without being
   told? Claude has two things to go on, your prompt and the code that
   is already in the project.
3. Start `claude` and send the prompt below. Allow the edits and commands
   it asks for, and let it finish. Leave the result as it is, also when
   a test fails. This exercise is about what Claude does with the
   prompt.

   ```
   [Direct] Add a DELETE /api/reviews/{id} endpoint to the BookStore API, with tests.
   ```

4. Check your predictions yourself. Run `git status` in a second
   terminal to see which files Claude changed or added, and open them
   in your editor.

   - Decision 1: do the new tests use the helpers from
     `src/test/kotlin/bookstore/testkit/TestKit.kt`, or do they set up their requests the way the older tests
     do?
   - Decision 2: read the new handler. What does it answer to
     `DELETE /api/reviews/abc`?
   - Decision 3: is there a changed file, or a changed line, that the
     task did not need?

   Mark each prediction *right* or *wrong*.
5. Those were three choices that you knew to look for. Ask Claude which
   other ones it made.

   ```
   [Direct] List the choices you made that my prompt did not state. One line each, five lines at most.
   ```

6. Go through Claude's list and mark each choice on paper as *task* or
   *team*. A *task* choice matters for this endpoint only. A *team*
   choice should come out the same for every endpoint your team builds.
   For an "edit your profile" endpoint, *which fields may a user change?*
   is *task*, and *do we log every change?* is *team*. Where would you
   put each kind, so that Claude gets it right next time? (slide: *Once
   or Every Turn?*)
7. Save this run with `/save-changes before`. It writes Claude's changes
   to `session2-before.diff` in the `bookstore` folder and removes them
   from the project. The second run then starts from the same code.
   Close Claude with `/exit`.

If `/save-changes` ends with an error, ask the trainer.

**Done when**: `session2-before.diff` exists, and your three predictions
are marked.

### 2. Your decisions, in files that Claude loads

Your three decisions are *team* choices, and nothing told Claude about
them in the first run. Decisions 1 and 2 only matter in handler code, so
each gets a rule file with a `paths:` line (slide: *Rule Discovery: With
or Without Paths*). Decision 3 is about every file, and goes in a file
that Claude loads in every session.

1. The rule for decision 1 is written for you. Start `claude` and let it
   create the file: paste the whole block as one message. The `---`
   lines are part of the file.

   ```
   [Direct] Create .claude/rules/testing.md with exactly this content, nothing added or changed:

   ---
   description: How we write new handler tests
   paths:
     - "src/test/kotlin/bookstore/handler/**/*.kt"
   ---
   New handler tests use the test kit in src/test/kotlin/bookstore/testkit/TestKit.kt.
   Read that file before you write a test. Use this shape: one <Method><Resource>ApiTest class per endpoint, every test wrapped in apiTest { }.
   A new test never uses TestEnv().use or env.request(), even when the tests around it do.
   Never convert an existing test to the kit, also not in a file you edit.
   ```

   Read the rule before you go on, because you write the next one. One
   of its sentences ends with *even when the tests around it do*. Why
   does a rule need to say that?
2. Now write the rule for decision 2 yourself. Create
   `.claude/rules/handlers.md` in your editor and start with the lines
   below. Under them, write the rule in your own words, in two or three
   sentences.

   ```
   ---
   description: Bad input in handlers
   paths:
     - "src/main/kotlin/bookstore/handler/**/*.kt"
   ---
   ```

   Your rule has two readers. Claude reads it every time it edits a
   handler, also when the task is about an old endpoint: what does your
   rule tell it to do there? A colleague checks a diff against your
   rule: would the two of you agree on which line breaks it?
3. Create `CLAUDE.local.md` next to `CLAUDE.md`, or open it if you
   already have one. In your own project these lines would go in the
   team's `CLAUDE.md`, but leave that file alone here: it holds training
   mode. Put the two lines below at the top, above anything that is
   already there:

   ```
   Before you write or edit a file under src/test/kotlin/bookstore/handler/ or src/main/kotlin/bookstore/handler/, read .claude/rules/handlers.md. Before you write a test, read .claude/rules/testing.md.
   A change may touch only the files of the endpoint it adds, the file that registers its route, and their tests.
   ```

   The second line is decision 3. The first line looks unnecessary,
   since both rule files have a `paths:` line. Why tell Claude to read
   them anyway? (slide: *Path Rules: When Do They Arrive in Time?*)

### 3. The same prompt, with your decisions in context

The prompt stays exactly the same. Whatever differs in the result comes
from your three files, and one of them is in your own words.

1. Restart Claude (`/exit`, then `claude`). A new session loads
   `CLAUDE.local.md`.
2. Send the prompt again. The chat shows every file that Claude reads
   while it works. Does it open `src/test/kotlin/bookstore/testkit/TestKit.kt` before it writes a test? Task 4 asks what you saw.

   ```
   [Direct] Add a DELETE /api/reviews/{id} endpoint to the BookStore API, with tests.
   ```

3. Save this run with `/save-changes after`, which gives you
   `session2-after.diff`, and close Claude with `/exit`. Your rule files
   and `CLAUDE.local.md` stay, because `.gitignore` lists them.

**Done when**: `session2-after.diff` exists next to
`session2-before.diff`.

### 4. Checking the two runs against your decisions

Both runs produced an endpoint with tests. You checked the first run by
hand. Now `/verify-exercise 2` reads both diffs, and you find out what
your own rule did.

1. Start `claude` and run `/verify-exercise 2`. It asks one thing first:
   which decision do you think the second run still broke? Answer from
   what you saw in the chat. *None* is a fair answer.
2. The report gives each decision a result per run: *followed*, *broken*
   or *not tested*. *Not tested* means that the run wrote nothing that
   could break the decision. Compare the first run in the report with
   what you found yourself in task 1. Where the two differ, the report
   quotes the line from the diff. Who is right?
3. Now look at decision 2 in the second run. Under *What the rules
   changed*, the report says which sentence of your rule did the work
   and what your rule left open. Do you agree? Change
   `.claude/rules/handlers.md` if you would write it differently now.

## Closing round

Claude follows your team's way of working only when it is in Claude's
context: in the prompt for one task, or in a file that Claude loads by
itself for every task. Passing tests do not tell you whether a decision
was followed. The diff does.
