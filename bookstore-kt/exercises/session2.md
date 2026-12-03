# Exercise 2: Give Claude Your Team's Decisions

**Session**: 2 — Steering Claude\
**Duration**: 34 minutes, plus a 4-minute closing round\
**Project**: The BookStore API from exercise 1.

## Goal

You learn how to get your team's way of working into Claude's context, so
that Claude follows it without being told each time. You see which choices
Claude makes on its own when a prompt leaves them open, and which of those
choices belong in a prompt and which in a rule file. You also learn how to
check that Claude followed your team's decisions.

## Start here

- Open a terminal in the `bookstore` folder. The commands
  that start with a slash, such as `/save-changes`, came with the project.
- Training mode is on, so Claude asks you questions before it helps. If
  you are stuck, type *just tell me* in the chat.
- Never edit `CLAUDE.md`, because that file holds training mode for the
  rest of the course.
- Keep paper ready, or a text file outside the project, for short notes.

## Your team's decisions

In this exercise, your team's way of working is the three decisions
below. Your team made these decisions in a meeting, and nobody wrote
them in the project. Most code in the project is older and shows the old way.

1. **Test kit.** "We built a test kit: `src/test/kotlin/bookstore/testkit/TestKit.kt`.
   New handler tests use the test kit. We do not rewrite the old tests."
2. **Bad input.** "Bad input gives a 400, never a 500. New endpoints do
   this. We fix the old endpoints later, in a separate change."
3. **Small changes.** "A change touches only the files the task needs. No
   extra changes."

A handler is the code that answers a request, and the test kit is a file
with helper functions for tests. A 400 answer means that the request was
wrong, and a 500 answer that the server failed.

## Tasks

### 1. Running a short prompt to see which choices Claude makes alone

A short prompt leaves many choices open, and Claude has to make them to
finish the work. You run a short prompt without your team's decisions, and
then you ask Claude which choices it made.

1. Commit what the project holds now. If a Claude session is still open
   in your terminal, close that session with `/exit` first, and then run
   the two commands below. A later step removes
   Claude's changes from the project, and this commit keeps your own work
   from exercise 1 safe. If git answers that there is
   nothing to commit, go on.

   ```
   git add -A .
   git -c user.name=student -c user.email=student@example.com commit -m "start of session 2"
   ```

2. Start Claude again by running `claude` in the same terminal. In this
   sheet you always close Claude and start it again before a run, so
   that every run begins the same way.
3. Run the short prompt below. The prompt starts with a tag in square
   brackets, and the tag switches training mode off for this one prompt,
   so copy tagged prompts exactly, tag included. When Claude asks for
   permission to change a file or to run a command, allow it, and wait
   until Claude is done. A failing test is also a result, so you do not
   need to fix anything.

   ```
   [Direct] Add a DELETE /api/reviews/{id} endpoint to the BookStore API, with tests.
   ```

4. Ask Claude in the same session which choices it made. Claude answers
   with a short list.

   ```
   [Direct] List the choices you made that my prompt did not state. One line each, five lines at most.
   ```

5. Sort the choices on Claude's list. On your paper, write one word per
   choice, in the order of the list. Write *task* when the choice matters
   for this endpoint only, because a choice like that belongs in the
   prompt. Write *team* when your team wants the same answer for every
   endpoint, because a choice like that belongs in a rule file (slide:
   *Once or Every Turn?*). For an "edit your profile" endpoint, *Which
   fields may a user change?* is *task*, and *Do we log every change?* is
   *team*.
6. Save the first run with `/save-changes before`. This course command
   saves everything Claude changed in the file `session2-before.diff` and
   then removes those changes from the project, so that the second run
   starts from the same code. If the command ends with an error, ask the
   trainer. Then close Claude with `/exit`.

**Done when**: the file `session2-before.diff` exists, and your paper has
the word *task* or *team* for every choice on Claude's list.

### 2. Writing your team's decisions where Claude reads them

A choice you marked *team* comes back with every new endpoint, and a
short prompt leaves it open again. Your three team decisions are choices
of that kind, and Claude could not know them in the first run. Now you
put each decision in a file that Claude loads. Decisions 1 and 2 are
about handler code only, so each goes in a rule file with a `paths:`
line. Decision 3 holds for every file, so it goes in `CLAUDE.local.md`.

1. Start `claude` and let Claude create the rule file for decision 1,
   `.claude/rules/testing.md`, by pasting the whole text below as one
   message.
   The two lines with three dashes belong to the file, and the `paths:`
   line makes Claude load the rule when it reads or edits a handler test
   (slide: *Rule Discovery: With or Without Paths*).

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

2. Create the rule file for decision 2 yourself, in your editor: the
   file `.claude/rules/handlers.md`, next to `testing.md`, with the
   content below. The last line sets the limit of the rule, because
   without that line Claude may also change the old endpoints.

   ```
   ---
   description: Bad input in handlers
   paths:
     - "src/main/kotlin/bookstore/handler/**/*.kt"
   ---
   New endpoints answer bad input, such as an id that is not a number, with 400.
   Do not change an existing handler function, even when it answers bad input with 500.
   ```

3. Create the file `CLAUDE.local.md` next to `CLAUDE.md`, in your
   editor, or open the file if it exists already. In your own project,
   the two lines below would go in your team's `CLAUDE.md`, which you
   must not edit here. Put the two lines at the top of the file.

   ```
   Before you write or edit a file under src/test/kotlin/bookstore/handler/ or src/main/kotlin/bookstore/handler/, read .claude/rules/handlers.md. Before you write a test, read .claude/rules/testing.md.
   A change may touch only the files of the endpoint it adds, the file that registers its route, and their tests.
   ```

   The first line is there because a rule with `paths:` can arrive too
   late: when Claude creates a new file, the rule may load after the code
   is written (slide: *Path Rules: When Do They Arrive in Time?*). Claude
   reads `CLAUDE.local.md` at every session start, so the first line
   sends Claude to both rule files in time. The second line is
   decision 3.

**Done when**: the files `.claude/rules/testing.md`,
`.claude/rules/handlers.md` and `CLAUDE.local.md` exist, and you did not
change `CLAUDE.md`.

### 3. Running the same prompt again with your decisions in context

Your three files hold the team's decisions, but Claude loads
`CLAUDE.local.md` only when a session starts. So you restart Claude and
send the same prompt as in the first run, and the three files are the
only difference between the two runs.

1. Close Claude with `/exit` and start `claude` again, so that the new
   session loads `CLAUDE.local.md` and starts with an empty chat.
2. Send the same prompt as in the first run, tag included. While
   Claude works, the chat shows a line for every file that Claude reads.
   Watch whether Claude reads the test kit file
   `src/test/kotlin/bookstore/testkit/TestKit.kt` before it writes a test, because
   that read is the first sign that your rules reached Claude.

   ```
   [Direct] Add a DELETE /api/reviews/{id} endpoint to the BookStore API, with tests.
   ```

3. Save the second run with `/save-changes after`. The command saves
   Claude's changes in `session2-after.diff` and removes those changes
   from the project. Your two rule files and `CLAUDE.local.md` stay,
   because the `.gitignore` file lists them.
   Then close Claude with `/exit`.

**Done when**: the file `session2-after.diff` exists next to
`session2-before.diff`.

### 4. Comparing the two diffs to see whether Claude followed your decisions

Both runs gave you an endpoint with tests, but working code says nothing
about your team's decisions. A course command reads the two saved diffs
for you, and then you look up one of its results in a diff yourself.

1. Before you start the comparison, write down what you expect of the
   two runs. You have not read the code of either run, so each answer is
   a guess, and Claude sometimes follows a decision without being told.
   Answer the first three questions with *yes* or *no*.

   - Question 1: did the first run, without your rules, write its new
     tests with the test kit?
   - Question 2: did the first run answer bad input with 400?
   - Question 3: did the first run change only the files the task needs?
   - Question 4: did the second run, with your rules, break a decision?
     Write *1*, *2* or *3* for the decision, or *none*.

2. Start `claude` and type `/verify-exercise 2`. This course command
   reads `session2-before.diff` and `session2-after.diff`. Before the
   command compares the two diffs, it asks you question 4, so type your
   answer to that question.
3. Read the table in the report, which gives each decision a result for
   the first run and for the second run: *followed*, *broken* or *not
   tested*. *Not tested* means that the run wrote no code that could break
   the decision. Now write *confirmed* or *wrong* next to each of your
   four answers: a *yes* is confirmed by *followed*, and your answer to
   question 4 goes with the three results of the second run. Leave an
   answer unmarked when the result is *not tested*.
4. Check one result in the diff yourself, because at work no course
   command reads a diff for you. Next to each result, the report quotes
   the line of the diff that decided the result. Open
   `session2-after.diff` in your editor and search for one of the lines
   that the report quotes for the second run.

**Done when**: you compared each of your four answers with the report,
and you found one line that the report quotes in `session2-after.diff`.

## Closing round

Claude follows your team's way of working only when that way of working
is in Claude's context. A choice that matters for one task goes in the
prompt, and a decision that holds for every task goes in a file that
Claude loads by itself, such as a rule file or `CLAUDE.md`. To know whether Claude
followed a decision, you read the diff, because passing tests say nothing
about your team's decisions.

The trainer leads this round with questions for the whole group, so you
prepare nothing.
