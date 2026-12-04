# Exercise 1: How Claude Code Works Under the Hood

**Session**: 1 — First Steps & Core Concepts\
**Duration**: 25 minutes\
**Project**: "BookStore API" — a Python 3 REST API using only the stdlib
(`http.server`, `sqlite3`).

## Goal

You learn what Claude really does behind one answer: it searches, reads
files and runs commands in a loop. A bigger question means more of that
work, so more time and more cost. Back at work, this helps you judge how
big you make a question, and when you check Claude's work yourself.

## Start here

This part holds for every exercise of the course. Later sheets do not
repeat it.

- Open a terminal in the `bookstore` folder that you cloned, and start
  `claude` there. Prompts and commands go in Claude's chat, unless a
  step names another place.
- Open a second terminal in the same folder. You run a test there in
  task 2.
- Training mode is on in this project: the file `CLAUDE.md` tells Claude
  to ask you a question before it helps. Are you stuck? Type *just tell
  me* in the chat, and Claude answers directly.
- Some prompts on a sheet start with the tag `[Direct]`. The tag
  switches training mode off for that one prompt, so Claude does the
  work at once. Copy such a prompt exactly, tag included.
- Leave `CLAUDE.md` as it is, in every exercise. It holds training mode.
- Keep paper or a text file ready for your guesses and counts.
- Every exercise ends with a closing round. The trainer leads it with
  questions for the whole group, so you prepare nothing.

## Tasks

### 1. The work behind one explanation

How much work is one explanation? You ask Claude to explain one function
of the book store, `search()`, and you count what Claude needs before it
answers.

1. Open the trace with the command below. `/xtrace` opens a pane next to
   the chat. After each message you send, it shows one row for each step
   of Claude's work on that message. No pane? Read the paragraph after
   step 5.

   ```
   /xtrace tools model pane
   ```

2. Guess first, and write it down: how many tool calls will Claude need
   to explain `search()`, and how many cycles? A tool call is one
   search, read, edit or command, and its row in the pane starts with
   `tools`. A cycle is one call to the model. Its row starts with
   `model`.
3. Paste this prompt into the chat:

   ```
   [Direct] Explain step by step what search() in the book store does
   ```

4. When Claude has answered, count the `tools` rows and the `model`
   rows. Is a count far from your guess? Then read the rows: what did
   Claude do that you did not expect?
5. Under the rows is a line that starts with `Total:`. It gives the time
   the answer took, a number of requests, and after the `≈` sign the
   cost at list price. Which of your two counts is the number of
   requests? Write the time and the cost next to your counts. Task 3
   needs these four numbers again.

If no pane opened in step 1, type `/trace` in the chat after each answer
instead. It lists the tool calls of the last answer, without cycles,
time or cost. You then guess and count tool calls only, in task 3 too,
and your notes hold two numbers per question in place of four.

**Done when**: your notes hold four numbers for the `search()` question:
tool calls, cycles, time and cost.

### 2. A change to the code, and whether it was tested

So far Claude only read code. A change can break something, so somebody
has to check it. `create_review()` in the file
`bookstore/handler/review.py` has no input checks yet. The project
already has tests for them, and those fail until the checks exist.

1. Type `/clear` in the chat, so that Claude starts without the code it
   read in task 1.
2. Write down *yes* or *no*: after Claude has changed the code, will it
   run a test on its own change, without being asked?
3. Paste the prompt below. It has no tag, so Claude will probably ask
   you something first. Answer in your own words, or type *just tell
   me*. When Claude asks for permission to edit a file or to run a
   command, choose *Yes*.

   ```
   Add input validation to create_review in a separate validate_review() function: rating must be 1-5, review_text must be between 10 and 500 characters
   ```

4. When Claude says that the change is done, look at the rows in the
   pane. They belong to your last message. Find the `Edit` row. What did
   Claude do after it? A `Bash` row is a command that Claude ran, and
   the row shows which one. Is a test command among them? Check your
   *yes* or *no* from step 2. Without a pane, `/trace` lists the same
   tool calls.
5. Now run the tests yourself, in your second terminal:

   ```
   python3 -m unittest tests.handler.test_review -v
   ```

   These tests send reviews that the new checks must refuse. Does the result fit what Claude told
   you about its change? A failed test is also a result, and you do not
   need to fix the code.

**Done when**: you know whether Claude tested its own change, and you
saw in your second terminal whether the *validation* tests pass.

### 3. The whole API in one question

Tasks 1 and 2 were each about one function. The next question is about
every endpoint of the API. You measure it the same way as the `search()`
question in task 1, so only the size of the question changes.

1. Go back to the Claude chat and type `/clear`.
2. Look at your four numbers from task 1 and write down a guess: how
   many tool calls will a question about the whole API take, and how
   long will the answer take?
3. Paste the prompt below. It asks which HTTP status codes the API
   returns, and which of them break the rules for a REST API.

   ```
   [Direct] What HTTP status codes does this API return, and which ones violate REST conventions?
   ```

4. Count the `tools` rows again and read the `Total:` line. Write the
   four numbers of this answer (tool calls, cycles, time, cost) under
   the four of task 1.
5. Compare the tool calls and the time with your guess from step 2. Then
   compare the two questions. How many times more tool calls did the
   whole API take? Did the time and the cost grow by the same factor?
   The slide *What Grows With Every Cycle?* helps with the last one.

**Done when**: your notes show tool calls, cycles, time and cost for the
`search()` question and for the whole-API question.

## Closing round

Behind one answer, Claude searches, reads files and runs commands in a
loop, and the trace shows every step. A bigger question takes more tool
calls and more cycles, so it takes longer and costs more. How big you
make a question is your choice. And when Claude changes code, the trace
tells you whether a test really ran, so you know when to run one
yourself.
