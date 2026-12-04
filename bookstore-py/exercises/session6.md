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

You need three terminals.

- Terminal 1: go to the folder `web` inside `bookstore` and start
  Claude. With `--add-dir ..` it can also read your backend code.

  ```bash
  claude --add-dir ..
  ```

- Terminal 2: go to `bookstore` and start the backend.

  ```bash
  python3 main.py
  ```

- Terminal 3: go to `web`. This one is for `git` and `curl`, without
  Claude. Check the backend and Spec Kit first:

  ```bash
  curl http://localhost:8080/api/books
  specify check
  ```

  If `specify check` reports a problem, do the Spec Kit steps of the
  course preparation again (`bookstore/preparation.md`), and restart
  Claude.
- Training mode is off in `web`, so Claude answers directly.

## Tasks

### 1. From one sentence to a spec

The BookStore API has no user interface yet. So nobody has decided what
a visitor sees when a list is empty, or when a request fails. A spec is
where such decisions go.

1. In terminal 1, paste the command below into Claude, exactly as
   written. `/speckit-specify` writes a spec from one sentence of
   intent.

   ```text
   /speckit-specify A web UI for the BookStore API. Users can browse books and open a book to see its details and its author. The API is already running behind `/api`.
   ```

   It takes a minute or two. You get a folder such as
   `specs/001-browse-books/` in `web`, with the file `spec.md` in it.
   Spec Kit picks the folder name, so this sheet writes `specs/001-*/`.
2. When Claude reports that `/speckit-specify` is finished, open
   `specs/001-*/spec.md` and read the section **Assumptions** at the
   end. It lists what Spec Kit decided by itself. Nobody has checked
   these against your running backend, so each one is still a guess.
3. Now read the section **Requirements** with three questions in mind:

   - How does a visitor reach page 2 of a long list of books?
   - What does the list show when a page has no books?
   - What does the page show for a book id that does not exist?

   Does the spec answer each one in a way that you could check in a
   browser? Point at the line, or conclude that there is none. In
   exercise 7 agents build this page from the spec. Where the spec is
   silent, who decides?

### 2. Spec Kit's questions, and your guesses

`/speckit-clarify` asks you about what the spec leaves open, and writes
your answers into `spec.md`. You will not know every answer.

1. First mark the current version of the spec, so that you can see
   later what your answers changed. In terminal 3:

   ```bash
   git add specs
   ```
2. In terminal 1, type `/speckit-clarify`. Claude asks up to five
   questions, one at a time. Most come with a few options, and you can
   also give your own answer of at most five words.
3. Answer quickly; a first version of the spec is enough. One rule:
   when you guess, add the word "guess" to your answer, for example
   `B (guess)` or `20 per page (guess)`.

If `/speckit-clarify` reports that it has no questions, go on with
task 3.

### 3. What your answers did to the spec

Your answers are in the spec now, and not only where you would expect:
`/speckit-clarify` also rewrites the requirements, user stories and
edge cases that an answer touches. The next command is slow, which
gives you time to look.

1. In terminal 1, type `/speckit-plan`. It writes the plan, which says
   how the frontend gets built, as several files in `specs/001-*/`.
   That takes a few minutes. Do not edit `spec.md` in that time,
   because `/speckit-plan` is reading it.
2. While it runs, look in terminal 3 at what `/speckit-clarify` changed:

   ```bash
   git diff -- specs
   ```

   The new section `## Clarifications` near the top lists each question
   with your answer.
3. Pick one answer with the word "guess" in that section, or any answer
   if you did not guess. Further down in the diff, find the requirement
   or edge case that Spec Kit wrote from it. Does it still say that
   your answer was a guess? The agents that build the frontend in
   Exercise 7 read every requirement as a fact.

If `/speckit-clarify` asked no questions, the diff is empty. Go on with
task 4 when `/speckit-plan` is finished.

**Done when**: Claude reports that `/speckit-plan` is finished, and you
can name one line of the spec that your answers added or removed.

### 4. The plan against your running backend

`/speckit-plan` wrote down what it believes about the API, in the file
`research.md` and in the folder `contracts/`. Exercise 7 builds the
frontend from them. The project also has a constitution, written for
you: `.specify/memory/constitution.md` in `web` holds the rules for
every spec and plan. Its principle II says that the contract is what a
running backend does. Your backend is running, so ask it.

1. Before you call the API, write down what you expect, on paper or in
   a text file. One or two words each.

   - Prediction 1: does `GET /api/books/1` return only the fields of
     the book, or the book together with other data?
   - Prediction 2: is the first page of the book list page 0 or page 1?

2. In terminal 3, run these four commands one at a time (on Windows
   PowerShell, type `curl.exe` instead of `curl`). The `-i` in the last
   one also prints the status code.

   ```bash
   curl -s "http://localhost:8080/api/books?page=0&size=3"
   curl -s "http://localhost:8080/api/books?page=1&size=3"
   curl -s "http://localhost:8080/api/books/1"
   curl -s -i "http://localhost:8080/api/books/999999"
   ```

   Was prediction 1 right? For prediction 2, compare the books that
   `page=0` returns with the books that `page=1` returns. If they are
   the same books, what does the backend do with page 0, and which
   page is the first one?
3. Open `specs/001-*/research.md` and the file in `specs/001-*/contracts/`
   that names `/api/books`. Look only at what they say about the four
   calls of step 2; you have no output for other calls. Where the
   plan or the contract says something else than your `curl` output,
   write it next to your predictions. This is your list of differences. Three questions help:

   - What does the plan say that `GET /api/books/{id}` returns, and does
     your output for `/api/books/1` look like that?
   - Which page number does the plan call the first page, and what does
     the plan say about page 0?
   - Does the plan name a field or a status code for these four calls
     that your output does not show?

   An empty list is fine. Do not correct the two files now.

**Done when**: your two predictions were on paper before the `curl`
commands of step 2, and you have your list of differences, or you
found none.

### 5. The `[P]` marks in the task list

`/speckit-tasks` breaks the plan into a list of small tasks, and marks
with `[P]` each task that it thinks can run in parallel. In Exercise 7
several agents work from this list at the same time. What happens when
two of them write the same file? (slide: *Can These Run at the Same
Time?*)

1. In terminal 1, type `/speckit-tasks`. It writes the file
   `specs/001-*/tasks.md`.
2. Open `tasks.md`. Each line is one task: an ID such as `T012`,
   sometimes the mark `[P]`, sometimes a story label such as `[US1]`
   for user story 1, and a description that names the file the task
   writes. A task without a story label belongs to a phase before the
   stories, such as *Foundational*.
3. Check the `[P]` marks with two questions:

   - Do two `[P]` tasks with different story labels name the same file?
   - Does a task with a story label write a file that more than one
     story needs, such as the API client, the stylesheet or
     `index.html`? Principle IV of the constitution says that shared
     files belong to the *Foundational* phase.

   Write your collision result next to your list of differences:
   *collision: no*, or *collision: yes* with the name of the file. On
   yes, edit `tasks.md` and delete the `[P]` mark of each story task
   that names that file, so that those tasks do not run in parallel.
4. Commit the spec, the plan and the task list. Exercise 7 starts from
   this commit. In terminal 3:

   ```bash
   git add specs
   git commit -m "spec: bookstore-web frontend"
   ```

5. In terminal 1, type `/verify-exercise 6`. It calls your backend
   itself and compares the answers with your plan and your task list.
   First it asks for the paths of your `research.md` and your contract
   file, such as `specs/001-browse-books/research.md`. Then it asks for
   your list of differences and your collision result; type them in
   your own words. Which differences did you miss?

**Done when**: `git log -1` shows the commit, and `/verify-exercise 6`
gave its report.

## Bonus (only if time remains)

After the report of `/verify-exercise 6`, type `/speckit-analyze` in
terminal 1. It reports where `spec.md`, `plan.md` and `tasks.md` say
different things. Does the report name a difference from your task 4
list? `/speckit-analyze` compares the three files only with each other.
Could it have found what your `curl` commands found?

## Closing round

You agreed with Claude on what to build before any code existed, in a
spec, a plan and a task list. Each of the three can hold a guess that
reads like a fact: your own answer in the spec, what the plan believes
about the API, a `[P]` mark in the task list. Reading the diff and
calling the real API finds such a guess while the fix is still one line
of text.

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
