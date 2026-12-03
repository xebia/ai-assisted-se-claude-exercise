# Exercise 1: How Claude Code Works Under the Hood

**Session**: 1 — First Steps & Core Concepts\
**Duration**: 25 minutes\
**Project**: "BookStore API" — a Python 3 REST API using only the stdlib
(`http.server`, `sqlite3`).

## Goal

You learn what Claude really does behind one answer: Claude searches,
reads files and runs commands in a loop. You also learn that a bigger
question means more of that work, so more time and more cost. Back at
work, this helps you judge how big you make a question, and when you
check Claude's work yourself.

## Start here

- Open a terminal in the `bookstore` folder that you cloned, and start
  `claude` there. You type your prompts and commands in Claude's chat.
- Open a second terminal in the `bookstore` folder, because you run a
  test there in task 2.
- Training mode is on: the file `CLAUDE.md` tells Claude to ask you a
  question before it helps. If you are stuck, type *just tell me* in the
  chat, and Claude answers directly.
- Never edit `CLAUDE.md`, because training mode is set in that file.
- Keep paper or a text file for your guesses and counts.

## Tasks

### 1. Counting the work behind one explanation

You ask Claude to explain one function of the book store, `search()`,
and you count the tool calls and cycles that Claude needs before it
answers.

1. Open the trace by typing the command below in the chat. The course
   command `/xtrace` opens a pane next to the chat. After each message
   you send, the pane shows one row for each step of Claude's work on
   that message. If no pane opens, read the paragraph after step 5.

   ```
   /xtrace tools model pane
   ```

2. Before you ask anything, write down your guess for two questions. How
   many tool calls will Claude need to explain `search()`? And how many
   cycles? A tool call is one search, read, edit or command, and its row
   in the pane starts with `tools`. A cycle is one call to the model, and
   its row starts with `model`.
3. Now paste the prompt below into the chat. The prompt starts with the
   tag `[Direct]`, which switches training mode off for this one prompt,
   so Claude answers at once. Copy a tagged prompt exactly, tag included.

   ```
   [Direct] Explain step by step what search() in the book store does
   ```

4. When Claude has answered, count the `tools` rows and the `model` rows
   in the pane, and compare the two counts with your two guesses.
5. Now read the line that starts with `Total:` under the rows. The line
   shows how long the answer took, then the number of requests, which is
   the number of cycles, and after the `≈` sign what the answer cost at
   list price. Write the time and the cost next to your two counts,
   because task 3 compares these four numbers with a bigger question.

If no pane opened in step 1, type `/trace` in the chat after each answer
instead. The course command `/trace` lists the tool calls of the last
answer, without cycles, time or cost. In that case you guess, count and
compare only tool calls, in task 3 too.

**Done when**: you compared your two guesses with your counts of `tools`
rows and `model` rows, and the time and the cost are in your notes.

### 2. Letting Claude change code, and finding out whether it was tested

In task 1 Claude only read code. Now Claude changes code, and a change
can break something. You ask Claude to add input checks to the function
`create_review()` in the file `bookstore/handler/review.py`. The project
already has tests for these checks, and the tests fail now, because the
checks do not exist yet.

1. Type `/clear` in the chat to start a new, empty conversation, so that
   Claude no longer has the code from task 1.
2. Before you ask, write down *yes* or *no* as your guess: after Claude
   has changed the code, will Claude run a test to check its own change,
   without being asked?
3. Paste the prompt below into the chat. This prompt has no tag, so
   Claude will probably ask you a question before it writes code. Answer
   Claude's question in your own words, or type *just tell me*. When
   Claude asks for permission to edit a file or to run a command, choose
   *Yes*.

   ```
   Add input validation to create_review in a separate validate_review() function: rating must be 1-5, review_text must be between 10 and 500 characters
   ```

4. When Claude says that the change is done, look at the rows in the
   pane, which belong to your last message. A row with `Edit` is the
   change to the file. A row with `Bash` after the `Edit` row means that
   Claude ran a command, and the row shows which command. Did Claude run
   a test command after the edit? Compare with your guess from step 2.
5. Now run the tests yourself, so that you see the result with or
   without a test run by Claude. Type the command below in your second
   terminal, where no Claude is running:

   ```
   python3 -m unittest tests.handler.test_review -v
   ```

   The output says for each test whether it passed or failed. Look at
   the tests with *validation* in their name, because those tests send
   reviews that the new checks must refuse. A failed test is also a
   result, and you do not need to fix the code.

**Done when**: you know whether Claude ran a test without being asked,
and you saw in your second terminal whether the *validation* tests pass.

### 3. Asking about the whole API, and measuring what a bigger question costs

Tasks 1 and 2 were each about one function. The next question is about every
endpoint of the API, and you measure the answer as you did in task 1, so
that you can compare the two questions.

1. Go back to the Claude chat and type `/clear`, so that Claude starts
   without the conversation of task 2.
2. Before you ask, look at your notes from task 1 and write down your
   guess for two questions. How many tool calls will Claude need for a
   question about the whole API? And how long will the answer take?
3. Paste the prompt below into the chat. The prompt asks which HTTP status
   codes the API returns, and which of those codes break the rules for a
   REST API. The tag `[Direct]` is there again, so that Claude answers
   at once.

   ```
   [Direct] What HTTP status codes does this API return, and which ones violate REST conventions?
   ```

4. When Claude has answered, count the `tools` rows and read the `Total:`
   line. Write the four numbers of this answer under the four numbers
   of task 1: tool calls, cycles, time and cost.
5. Compare the tool calls and the time with your two guesses from step 2,
   and then the four numbers of the whole-API question with the four
   numbers of `search()`.

**Done when**: your notes show tool calls, cycles, time and cost for the
`search()` question and for the whole-API question, and you can say how
many times more tool calls the whole-API question took.

## Closing round

Behind one answer, Claude searches, reads files and runs commands in a
loop, and the trace shows every step. A bigger question
takes more tool calls and more cycles, so the answer takes longer and
costs more, and you choose how big you make a question. When Claude
changes code, the trace tells you whether a test really ran, so you know
when to run one yourself.

The trainer leads this round with questions for the whole group, so you
prepare nothing.
