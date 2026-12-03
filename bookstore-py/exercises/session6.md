# Exercise 6: Spec-Driven Development with Spec Kit

**Session**: 6 — Real Development Workflows\
**Duration**: 40 minutes, plus a 5-minute closing round\
**Project**: `web`, a new frontend for the BookStore API you already know.

## Goal

You learn to agree with Claude on what to build before any code exists,
and to catch the guesses in a spec and a plan while they are still cheap
to fix. Spec Kit is the framework you practise with here, because it
shows every step; your team's version can be much lighter. Exercise 7
builds what you specify here.

## Start here

- Terminal 1: go to the folder `web` inside `bookstore`, which holds
  the frontend project, and start Claude. The `--add-dir ..` part lets
  Claude also read your backend code.

  ```bash
  claude --add-dir ..
  ```

- Terminal 2: go to `bookstore` and start the backend.

  ```bash
  python3 main.py
  ```

- Terminal 3: go to `web`. This terminal is for `git` and `curl`
  commands, without Claude. Check the backend and Spec Kit first:

  ```bash
  curl http://localhost:8080/api/books
  specify check
  ```

  The `curl` command prints JSON, and `specify check` reports no
  problems. If `specify check` fails, do the Spec Kit steps of the
  course preparation again (`bookstore/preparation.md`), and restart
  Claude.
- Training mode is off in `web`, so Claude answers directly.

## Tasks

### 1. Turning one sentence into a spec and finding what it leaves open

The BookStore API has no user interface yet, so nobody has decided what
a visitor sees when a list is empty or when a request fails. A spec
holds such decisions. Spec Kit writes the spec from one sentence, and
you look for what the sentence did not decide.

1. In terminal 1, paste the command below into Claude, exactly as
   written. `/speckit-specify` is the Spec Kit command that writes a spec
   from one sentence of intent.

   ```text
   /speckit-specify A web UI for the BookStore API. Users can browse books and open a book to see its details and its author. The API is already running behind `/api`.
   ```

   The command creates a folder such as `specs/001-browse-books/` in
   `web`, and writes the file `spec.md` in that folder. Spec Kit picks
   the folder name, so this sheet writes `specs/001-*/`. The command
   needs one to two minutes.
2. When Claude reports that `/speckit-specify` is finished, open
   `specs/001-*/spec.md` and read the section **Assumptions** at the
   end. Spec Kit lists in that section what it decided by itself.
   Nobody has checked these assumptions against your running backend,
   so each one is still a guess.
3. Now read the section **Requirements** of `spec.md` with three
   questions in mind:

   - How does a visitor reach page 2 of a long list of books?
   - What does the list show when a page has no books?
   - What does the page show for a book id that does not exist?

   For each question, decide whether the spec gives an answer that you
   could check in a browser. When the spec gives no answer, the agent
   that builds the page decides for you.

**Done when**: for each of the three questions of step 3, you can point
at the line of the spec that answers the question, or you know that no
line does.

### 2. Answering Spec Kit's questions and labelling every answer that is a guess

The spec from task 1 still holds assumptions and open questions.
`/speckit-clarify` is the Spec Kit command that asks you about what the
spec leaves open, and then writes your answers into `spec.md`. Some of
your answers will be guesses, so you label each guess for the people
and agents who read the spec later.

1. First mark the current version of the spec, so that you can see
   afterwards what your answers changed. In terminal 3, run:

   ```bash
   git add specs
   ```
2. In terminal 1, type `/speckit-clarify`. Claude asks up to five
   questions, one at a time. Most questions come with a few options to
   pick from, and Claude also accepts your own answer of at most five
   words.
3. Answer each question quickly, because a first version of the spec is
   enough. Follow one rule: when you guess, add the word "guess" to
   your answer, for example `B (guess)` or `20 per page (guess)`.

If `/speckit-clarify` reports that it has no questions, Spec Kit found
nothing open in your spec, and you go on with task 3.

**Done when**: Claude reports that `/speckit-clarify` is finished, and
every answer that was a guess has the word "guess" in it.

### 3. Reviewing what your answers changed in the spec while Spec Kit plans

Your answers are in the spec now, but you have not seen where:
`/speckit-clarify` also rewrites the requirements, the user stories and
the edge cases that an answer touches. The next command,
`/speckit-plan`, needs a few minutes, and you use that time to review
what changed.

1. In terminal 1, type `/speckit-plan`. This Spec Kit command writes the
   plan, which says how the frontend gets built, as several files in
   `specs/001-*/`. The command runs for two to four minutes. Do not
   edit `spec.md` during that time, because `/speckit-plan` is reading
   `spec.md`.
2. While `/speckit-plan` runs, show in terminal 3 what `/speckit-clarify`
   changed in the spec:

   ```bash
   git diff -- specs
   ```

   The new section `## Clarifications` near the top lists each question
   with your answer. A removed line further down is an old sentence
   that Spec Kit took out, because one of your answers says something
   different.
3. Find one answer with the word "guess" in the Clarifications section,
   or any answer if you did not guess. Then look further down in the diff for the requirement or the edge
   case that Spec Kit wrote from that answer. Does that requirement
   still say that your answer was a guess? The agents that build the
   frontend in Exercise 7 read every requirement as a fact.

If `/speckit-clarify` asked no questions, the diff is empty, and you go
on with task 4 when `/speckit-plan` is finished.

**Done when**: Claude reports that `/speckit-plan` is finished, and you
can name one line of the spec that your answers added or removed.

### 4. Testing what the plan says about the API against your running backend

The plan holds what `/speckit-plan` believes about the API, in the file
`research.md` and in the folder `contracts/`, and Exercise 7 builds the
frontend from them. The project also has a constitution, the file
`.specify/memory/constitution.md` in `web`, which was written for you
and holds the rules for every spec and plan. Principle II of the
constitution says that the contract is what a running backend does. So
you call your backend and compare.

1. Before you call the API in step 2, write down your answers to two
   questions, on paper or in a text file, so that you can compare what
   you expect with what the API does. One or two words are enough.

   - Prediction 1: does `GET /api/books/1` return only the fields of
     the book, or the book together with other data?
   - Prediction 2: is the first page of the book list page 0 or page 1?

2. Now call the API. In terminal 3, run these four commands one at a
   time (on Windows PowerShell, type `curl.exe` instead of `curl`). The
   option `-i` in the last command also prints the status code.

   ```bash
   curl -s "http://localhost:8080/api/books?page=0&size=3"
   curl -s "http://localhost:8080/api/books?page=1&size=3"
   curl -s "http://localhost:8080/api/books/1"
   curl -s -i "http://localhost:8080/api/books/999999"
   ```

   Compare the output for `/api/books/1` with prediction 1. For
   prediction 2, compare the books that `page=0` returns with the books
   that `page=1` returns. Two different sets of books mean that the
   first page is page 0. The same books twice mean that the backend
   treats page 0 as page 1, so page 1 is the first page.
3. Open `specs/001-*/research.md` and the file in `specs/001-*/contracts/`
   that names `/api/books`. Look only at what these two files
   say about the four calls of step 2, because you have no output for
   other calls. Write every difference between the two files and your
   `curl` output next to your predictions. Three questions help you:

   - What does the plan say that `GET /api/books/{id}` returns, and does
     your output for `/api/books/1` look like that?
   - Which page number does the plan call the first page, and what does
     the plan say about page 0?
   - Does the plan name a field or a status code for these four calls
     that your output does not show?

   A list with no differences is fine. You do not need to
   correct the two files now.

**Done when**: you wrote your two predictions before the `curl` commands
of step 2, and you have a list of differences between the plan and your
`curl` output, or you found none.

### 5. Checking the `[P]` marks before agents build from the task list

`/speckit-tasks` is the Spec Kit command that breaks the plan into a
list of small tasks, and marks with `[P]` each task that it thinks can
run in parallel. In Exercise 7 several agents work from this list at
the same time. With a wrong `[P]` mark, two agents write one file and
the last write wins without a warning (slide *Can These Run at the Same
Time?*).

1. In terminal 1, type `/speckit-tasks`. The command needs one to two
   minutes and writes the file `specs/001-*/tasks.md`.
2. Open `tasks.md`. Every task is one line with an ID such
   as `T012`, sometimes the mark `[P]`, and sometimes a story label such
   as `[US1]` for user story 1. The description of a task names the file
   that the task writes. A task without a story label belongs to a phase
   before the stories, such as *Foundational*.
3. Check the `[P]` marks with two questions:

   - Do two `[P]` tasks with different story labels name the same file?
   - Does a task with a story label write a file that more than one
     story needs, such as the API client, the stylesheet or
     `index.html`? Principle IV of the constitution says that shared
     files belong to the *Foundational* phase.

   Write the result next to your list of differences from task 4, as
   *collision: no*, or as *collision: yes* with the name of the file.
   When the result is yes, delete the `[P]` mark of each story task
   that names that file, so that those tasks do not run in parallel.
4. Commit the spec, the plan and the task list, because Exercise 7
   starts from this commit. In terminal 3, run:

   ```bash
   git add specs
   git commit -m "spec: bookstore-web frontend"
   ```

5. In terminal 1, type `/verify-exercise 6`. This course command calls
   your backend itself and compares what your backend returns with your
   plan and your task list. The command asks for the paths of your
   `research.md` and your contract file, such as
   `specs/001-browse-books/research.md`. Then the command asks for your
   list of differences and your collision result, which you type in
   your own words. The report tells you which differences you found and
   which you missed.

**Done when**: `git log -1` shows the commit, you wrote *collision: no*
or *collision: yes* with a file name, and `/verify-exercise 6` gave its
report.

## Bonus (only if time remains)

After the report of `/verify-exercise 6`, type `/speckit-analyze` in
terminal 1. This Spec Kit command reports where `spec.md`, `plan.md` and
`tasks.md` say different things. Does the report name a difference from
your task 4 list? `/speckit-analyze` only compares the three files with
each other, so they can agree and still be wrong about the API.

## Closing round

You agreed with Claude on what to build before any code existed, in a
spec, a plan and a task list. Each of the three can hold a guess that
reads like a fact: your own answer in the spec, what the plan believes
about the API, a `[P]` mark in the task list. Reading the diff and
calling the real API finds such a guess while the fix is still one line
of text.

The trainer leads this round with questions for the whole group, so you
prepare nothing.

## What you should have

```
web/specs/001-*/
  spec.md            what and why, with your clarify answers written in
  plan.md            how the frontend gets built
  research.md        what the plan thinks the API does
  data-model.md      the data the frontend works with
  contracts/         the API contract, as the plan wrote it
  quickstart.md      how to check the finished frontend
  tasks.md           the task list, with [P] marks
```
