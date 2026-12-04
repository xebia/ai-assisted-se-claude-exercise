# Exercise 7: An Agent Team Builds Your Frontend

**Session**: 7 — Agentic Workflows\
**Duration**: 45 minutes, plus a 5-minute closing round\
**Project**: `web`, the frontend you specified in Exercise 6.

## Goal

You learn when several agents working together are worth the extra cost,
and how to keep them out of each other's way. You write no application
code in this exercise. Your work is the prompt that sets up an agent
team, and the check of what the team built.

## Start here

- **Terminal 1**: the `web` folder inside `bookstore`. Is Claude still
  open there? Close it with `/exit`, because the setup changes a setting
  that Claude reads only when it starts.
- **Terminal 2**: `bookstore`, for the backend. If the backend
  is not running, start it with `python3 main.py`
- **Terminal 3**: `web`, a plain shell for the frontend.
- Training mode is off in `web`, so your prompts need no `[Direct]` tag.

## Setup

1. Agent teams are experimental and off by default (slide: *Who Starts
   the Team?*). Open `.claude/settings.json` in `web` in your editor and
   add the line below directly after the first `{`:

   ```
   "env": { "CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS": "1" },
   ```

   Save the file, then start `claude` in terminal 1.
2. Pick a spec. Your own from Exercise 6 will do if
   `specs/001-*/tasks.md` exists and has two or three user stories. Is
   the file missing, or are you not sure? Then paste the prompt below
   into Claude to get a finished spec with two user stories:

   ```
   Copy the folder `specs-reference/001-browse-books` to `specs/001-browse-books`. If `specs/` already holds another folder, move that folder to `specs-old/` first. Then commit with the message "spec: reference spec for exercise 7".
   ```
3. Now the foundation. That is Phase 1 and Phase 2 of `tasks.md`: the
   files that every user story needs, such as the file that calls the
   BookStore API. One Claude session builds them, before any team
   exists. Paste this prompt into Claude without changes:

   ```prompt
   Read `specs/001-*/tasks.md` and `.specify/memory/constitution.md`.

   First fix the task list. If a user-story task writes a file that more than one story needs (page shell, stylesheet, API client, router), or two stories write the same file, move that work into Phase 2. Give each story its own page file, created as a stub in Phase 2, so no story edits the router. Tell me what you moved.

   Then implement Phase 1 and Phase 2, and nothing from any user story. Tick each task off in `tasks.md` when it is done.

   Then commit everything with the message "foundation" and add the git tag `foundation`.

   When you finish, list the files you created, and for each story the one file it owns.
   ```

   The run takes one to three minutes, so read the start of task 1 while
   you wait. Claude ends with a report that lists the foundation files
   and the one file that each user story owns. You use that file list
   in task 1. Why should these shared files be finished before two
   builders start?
4. Start the frontend in terminal 3:

   ```bash
   npm run dev
   ```

   Open http://localhost:5173 in your browser. You should see a page
   with a header, no books yet, and no errors in the browser console.

**Done when**: Phase 1 and Phase 2 are ticked off in `tasks.md`, and the
page with the header loads in your browser.

---

## Tasks

### 1. The team prompt: who does what

With the foundation built, the user stories can be built at the same
time. One prompt makes your Claude session the **lead** of an agent
team, and you write it.

The team has one **builder** per user story, and one **reviewer** that
writes no code (slide: *Agent Teams: Teammates Message Each Other*). The
reviewer sends every problem it finds, called a finding, directly to the
builder of that story. Two **house rules** go to the reviewer only. A
development team agreed on them and they are not in the spec, so you
will probably see a finding go from the reviewer to a builder.

<figure class="xb-figure">
<svg viewBox="0 0 640 280" role="img" aria-labelledby="team-title" xmlns="http://www.w3.org/2000/svg" style="max-width:100%;height:auto;font-family:inherit">
<title id="team-title">The agent team: the lead, your Claude session in terminal 1, starts two builders and one reviewer. Each teammate is a row in the agent panel of terminal 1. The builders work at the same time, each on its own files. Each builder sends its file list to the reviewer, and the reviewer sends findings back.</title>
<defs>
<marker id="team-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0 0L10 5L0 10z" fill="#621563"/></marker>
<marker id="team-arrow-grey" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0 0L10 5L0 10z" fill="#78787d"/></marker>
</defs>
<rect x="240" y="8" width="160" height="46" rx="8" fill="#831b84"/>
<text x="320" y="28" text-anchor="middle" font-size="15" font-weight="600" fill="#fff">Lead</text>
<text x="320" y="45" text-anchor="middle" font-size="11.5" fill="#fff">Claude in terminal 1</text>
<line x1="320" y1="54" x2="320" y2="92" stroke="#78787d" stroke-width="1.5" stroke-dasharray="5 4" marker-end="url(#team-arrow-grey)"/>
<text x="330" y="78" font-size="11.5" fill="#78787d">starts the team</text>
<rect x="14" y="94" width="612" height="178" rx="10" fill="#f5f5f5" stroke="#c8c8cd" stroke-dasharray="6 4"/>
<text x="28" y="114" font-size="11.5" fill="#78787d">Agent team: the teammates, each a row in the agent panel of terminal 1</text>
<rect x="40" y="126" width="210" height="50" rx="8" fill="#fff" stroke="#831b84" stroke-width="1.5"/>
<text x="145" y="147" text-anchor="middle" font-size="14" font-weight="600" fill="#150027">Builder, story 1</text>
<text x="145" y="164" text-anchor="middle" font-size="11.5" fill="#78787d">edits only its own files</text>
<text x="145" y="194" text-anchor="middle" font-size="11.5" font-style="italic" fill="#621563">work at the same time</text>
<rect x="40" y="206" width="210" height="50" rx="8" fill="#fff" stroke="#831b84" stroke-width="1.5"/>
<text x="145" y="227" text-anchor="middle" font-size="14" font-weight="600" fill="#150027">Builder, story 2</text>
<text x="145" y="244" text-anchor="middle" font-size="11.5" fill="#78787d">edits only its own files</text>
<rect x="430" y="161" width="170" height="60" rx="8" fill="#fff" stroke="#831b84" stroke-width="1.5"/>
<text x="515" y="187" text-anchor="middle" font-size="14" font-weight="600" fill="#150027">Reviewer</text>
<text x="515" y="204" text-anchor="middle" font-size="11.5" fill="#78787d">writes no code</text>
<line x1="254" y1="153" x2="426" y2="181" stroke="#621563" stroke-width="1.5" marker-start="url(#team-arrow)" marker-end="url(#team-arrow)"/>
<line x1="254" y1="229" x2="426" y2="201" stroke="#621563" stroke-width="1.5" marker-start="url(#team-arrow)" marker-end="url(#team-arrow)"/>
<text x="340" y="187" text-anchor="middle" font-size="11.5" fill="#621563">file list →</text>
<text x="340" y="203" text-anchor="middle" font-size="11.5" fill="#621563">← findings</text>
</svg>
<figcaption>The team your prompt describes. It all runs in terminal 1. The builders work at the same time. The reviewer and a builder send messages to each other directly, without the lead.</figcaption>
</figure>

1. Copy the example prompt below into an empty file in your editor. You
   will paste it into Claude more than once. Then replace every
   `<placeholder>`, starting with the name of your folder under
   `specs/`. Teammates need names to send each other messages: name each
   builder after its user story in `tasks.md`, such as `book-list`, and
   name the reviewer too. `<story 1>` and `<story 2>` are the label and
   the title of a story, such as *US1, Browse the book list*. Three user
   stories in your spec? Add a third builder.

   ```prompt
   Read `specs/<your spec folder>/tasks.md`. Spawn an agent team with these teammates.

   A builder named `<name of builder 1>` for user story `<story 1>`. A builder named `<name of builder 2>` for user story `<story 2>`. Each builder works only on the tasks tagged with its story.

   A reviewer named `<name of reviewer>` that writes no code. When a builder's Independent Test in `tasks.md` passes against the running backend, the builder sends the reviewer the list of files it changed.

   The reviewer first checks our two house rules. One: every page sets its own browser tab title, such as "Book list · BookStore". Two: everything you can click is a real link or button, so it works with the keyboard.

   Then it checks three more things: no foundation file changed (`git diff --stat foundation`), no backend address is in the code (`grep -rn "8080\|localhost" src/ index.html`), and every error path shows a fixed sentence, as principle V in `.specify/memory/constitution.md` says.

   Report per story: files changed, and what the reviewer found.
   ```

   The *Independent Test* is the line in `tasks.md` that says how to
   check one user story. Do not send the prompt to Claude yet, because
   the example leaves a few things out on purpose. A teammate sees your
   prompt and the files it names, and nothing from your chat. Read your
   draft as one of the builders: what do you still not know? Add what
   you find to your draft.
2. Now let the coach check your draft. In terminal 1, type
   `/parallel-coach 1`, where 1 is the number of this task, and paste
   your draft as your next message. The coach names what is still
   missing. Add it in your own words and paste the new version, until
   the coach says that your prompt is ready. When it asks about files,
   use the file list in Claude's report from step 3 of the setup, higher
   up in the chat. If you disagree with the coach, type *run it anyway*:
   the coach then stops, and nothing runs yet.

**Done when**: the coach says that your team prompt is ready, and the
prompt in your editor has no `<placeholder>` left.

### 2. The team builds your frontend

No teammate exists yet. Once you send the prompt, you mostly watch.

1. Paste your team prompt from your editor into Claude in terminal 1.
   The coach is finished, so this time Claude carries out the prompt and
   becomes the lead.
2. Look at the agent panel, the list directly below the prompt input.
   Within a minute it shows one row per teammate, with the names from
   your prompt. Rows with other names are subagents, and those cannot
   send each other messages. If that is what you see, type this to the
   lead: *Use an agent team, not subagents.*
3. Now watch the team work. A tick appears in `tasks.md` for every task
   that a builder finishes, and the stories appear at
   http://localhost:5173 when you refresh the page. To read what one
   teammate does, select its row with the **up and down arrow keys** and
   press **Enter**. The lead's row and **Enter** bring you back. Do not
   press **Escape** while you read a teammate: it interrupts that
   teammate. Every row is a full Claude session with its own
   context. What does that do to the cost of this run, compared with
   one session that builds both stories? (slide: *Why a Team Uses More
   Tokens*) The team is done when the lead reports per story what the
   reviewer found.

While the team works, you type something in two cases only:

- A teammate needs your permission. The question appears in the lead's
  row, so answer it there.
- The lead edits story files itself, or fixes a finding itself. Two
  sessions then edit the same file, so type this to the lead: *Wait for
  your teammates to finish.*

No team at all? Check that `.claude/settings.json` holds the line from
step 1 of the setup. If the line is missing, add it, restart Claude and
paste your team prompt again. If it is there, tell the trainer, skip
task 3 and go on with task 4, which needs no team.

**Done when**: the lead has reported per story what the reviewer found,
and every user story shows in the browser. If a story is missing, go on
with task 3 anyway: the check in task 3 names what went wrong.

### 3. What the reviewer found, and what you find yourself

The lead's report is a summary. The messages between the reviewer and a
builder are still there to read, and the browser shows what a reviewer
that read only the code could not see.

1. The row of a teammate that has no work disappears from the agent
   panel, but the teammate still runs. To get the reviewer's row back,
   type this to the lead, with the name you gave the reviewer:

   ```
   Ask `<name of reviewer>` to list every finding it sent, and to which builder.
   ```

   Then select the reviewer's row and press **Enter**.
2. Scroll up. Look for the message in which a builder sent its list of
   files, and for the finding that the reviewer sent back to that
   builder. The lead is in neither message. Could two subagents have
   talked like this? (slide: *Same Task, Two Shapes*) Stay in the
   reviewer's row and type the question below, so that it goes to the
   reviewer only:

   ```
   Which builder fixed what you sent back? How did you check the fix?
   ```

   If the reviewer had no findings at all, ask it how it checked the
   two house rules. Then select the lead's row and press **Enter** to
   go back to the lead.
3. Check the two house rules in the browser. Open the page of each user
   story at http://localhost:5173. Does the title in the browser tab
   change when you go to another page? Click once in the page and press
   the **Tab** key a few times: can you reach every link and button with
   the keyboard? A page that fails a check can stay as it is.
4. Check three pages that the spec may have left open. In Exercise 6 you
   looked in the spec for an answer to three questions. Where the spec
   gave no answer, a builder has now decided for you:

   - Go to page 2 of the book list. Do you see other books than on
     page 1?
   - Go on until you are past the last page. What does a page without
     books show?
   - Open a book that does not exist, for example by changing the id in
     the address bar to 999999. Do you see a sentence that was written
     for a visitor, or the raw error text of the backend?

   You do not need to fix what you find.
5. Type `/verify-exercise 7` to the lead, and paste your team prompt
   when it asks for the prompt. It checks your team prompt and the code
   that the team wrote. The report names what to add the next time you
   write a team prompt, so you do not fix the code or run the team
   again.
6. Let the lead commit the team's work. The subagents in task 4 start
   from your last commit.

   ```
   Commit everything with the message "feat: bookstore-web, built by agent team".
   ```

**Done when**: you can name one finding that the reviewer sent to a
builder, `/verify-exercise 7` gave its report, and the lead has
committed.

### 4. Three designs, three worktrees

Three subagents each give the frontend a different look, each in its own
**worktree**: its own branch and its own folder. Why is this a job for
subagents, and not for a team like the one you just ran?

1. Your team can stay as it is. Send the prompt below to Claude in
   terminal 1:

   ```prompt
   Start three subagents, not teammates, each in its own worktree.

   Each one gives the frontend in `web` a new look: one "retro terminal", one "cosy bookshop", one "brutalist".

   They may change the stylesheet and the HTML markup only. They must not change the API client or what any page does.

   Each one commits its work on its own branch. When all three are done, list the three branch names.
   ```

2. For each of the three branch names that Claude lists, type the line
   below to Claude with the branch name filled in, and then refresh
   http://localhost:5173. Detached mode puts the files of that branch
   in your folder only to look at, and step 3 brings you back to your
   own branch.

   ```
   Check out `<branch>` in detached mode.
   ```
3. Merge the design you like most. Type this to Claude, with its branch
   name:

   ```
   Switch back to the branch you started on, and merge `<favourite>`.
   ```

4. Now a second design. Each subagent worked alone in its own worktree.
   Will this one merge without a conflict? Decide first, then send the
   prompt with the branch name of another design:

   ```
   Now also merge `<second branch>`. If there is a conflict, do not solve it. Show me the files with a conflict.
   ```

   Is that what you expected? If Claude reports a conflict, type *Abort
   that merge.* and your branch goes back to your favourite design. If
   there is no conflict, the two designs changed different lines, and
   the merge can stay.

**Done when**: your favourite design is merged, and you know whether the
second merge gave a conflict.

---

## Closing round

An agent team is worth its extra cost when the agents need each other's
answers while they work, as the reviewer and the builders did. When
every agent can work alone, subagents in worktrees are enough. Either
way, the agents stay out of each other's way only when each one has its
own files or its own worktree, and you still check the result yourself.

---

**Before Session 8**: think of one real team that you know well, with
one codebase. Exercise 8 is about that team, and needs no project on
your laptop.
