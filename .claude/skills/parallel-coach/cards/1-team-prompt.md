# Task 1 — Writing the prompt that tells an agent team who does what

**What they're drafting:** one prompt that makes their Claude session the
lead of an agent team:
it reads `specs/001-*/tasks.md`, spawns one builder per user story and one
reviewer, each with a name the participant chose, and collects the results. The builders and the reviewer send
messages to each other directly. The foundation (Phase 1 and 2) is already
built and committed in the sheet's setup, by the same session, before it
was a lead.

**Slide anchors:** *Same Task, Two Shapes* (the subagents versus agent team
diagram) · *Agent Teams: Teammates Message Each Other* (the builder,
the reviewer and the house rule) · *When Is an Agent Team Worth It?* ·
*Who Starts the Team?* (checkpoint).

**The sheet's words.** Say these, and not the shorthand of this card:

| This card says | Say to the participant |
| --- | --- |
| worked example | the example prompt on the sheet |
| load-bearing check | a part your team prompt needs |
| file ownership | which files each builder may edit |
| closed review loop | the reviewer sends each finding to the builder, and the story is done only after the reviewer approves it |
| the lead waits | the lead builds nothing and fixes nothing |

The sheet calls the draft "your team prompt", a problem the reviewer
reports "a finding", and the list below the prompt input "the agent
panel" with one "row" per teammate. The sheet tells the participant
where the file names are: "the file list in Claude's report from step 3
of the setup, higher up in the chat". Point there when they ask which
files are the foundation; do not list the files for them. The sheet
also says that after *run it anyway* the coach stops and nothing runs
yet, so do not start the team and do not offer to.

**The sheet's worked example** shows three things on purpose: the task
list as source of work, a team with named builders and a reviewer, and
the reviewer's checks (two house rules plus three checks) with the
builder sending its file list to the reviewer. Three things are missing on purpose: file ownership, the
closed review loop (findings go back to the builder, and a story is done
only after the reviewer approves it), and the lead waiting. Do not point
at the example as incomplete until they ask why the coach wants more than
it shows. Then say that the example is a shape, not a full prompt.

**The house rules** (a tab title per page, everything clickable works with
the keyboard) go to the reviewer only, on purpose. They give the reviewer
something real to send back, because the spec does not mention them. Do
not suggest giving them to the builders. If the participant does that
on their own, say what it costs in one line: the reviewer may approve
everything at once, and the loop has nothing to carry.

## Technique applicability

**Load-bearing (5):**

- names the task list as the source of work
- an agent team with one named builder per story and a named reviewer
  that writes no code (the participant chooses every name; placeholders
  such as `<name of builder 1>` left in the draft are not names)
- file ownership per builder, and the foundation files named as finished
- a closed review loop: the reviewer sends its findings to the builder by
  name, the builder fixes them and sends the reviewer a new file list, and
  a story is done only when its Independent Test passes and the reviewer
  approves it
- the lead waits: it does not build stories and does not fix findings

**Optional polish — mention, never count against them:** a model choice
per teammate (a smaller model for the reviewer); a maximum number of
review rounds; a report shape per story; builders telling each other when
they need something from the other story.

**Not applicable:**

- **Extended thinking / `/effort`** — the thinking happened in Exercise 6.
  This prompt distributes work; it does not solve a problem.
- **Examples** — `tasks.md` already is the example. Pointing at it counts
  under "names the task list".

## What a strong draft contains

Nudge toward missing elements from this list. Never paste it as a prompt.

- The path of `tasks.md`, and that its `[Story]` tags decide who does what
- "Spawn an agent team" or "teammates" said explicitly, with one builder
  per user story and a reviewer, each with a name the participant can use
- The foundation files listed by name, marked as finished. No builder
  edits them. A builder that needs a change there stops and reports.
- The loop, in both directions: builder to reviewer when the Independent
  Test passes, reviewer back to that same builder with findings, builder
  back to reviewer after the fix
- Done per story: the Independent Test passes against the running backend,
  its tasks are ticked in `tasks.md`, and the reviewer approved it
- The lead's own job spelled out: wait for all teammates, do not fix
  findings, then report per story

## Nudge bank

- "Your reviewer finds a problem in the list page. Who does it tell?"
- "Your prompt says when the builder sends its files. Is the story done
  if the reviewer then finds a problem?"
- "Your prompt says 'build the user stories in parallel'. What does the
  lead do while the teammates work?"
- "Your prompt says which story a builder owns. Which files may that
  builder edit?"
- "A teammate starts with an empty context. It does not see this chat. How
  does it know that `api.js` is finished?"
- "You wrote 'spawn agents'. Claude may start subagents. A subagent only
  reports to the session that started it. Which word does the slide use?"

## Predicted defects for common gaps

- Loop not closed (no "send findings to the builder") → the reviewer
  reports to the lead. The lead fixes the finding itself, or nobody acts
  on it. The builder never hears about it.
- No "done only after approval" → the builder reports done when its
  Independent Test passes. The reviewer's finding arrives after the
  builder stopped. The lead calls the story finished anyway.
- No "wait" instruction → the lead starts the teammates and then builds
  User Story 1 itself. Two sessions now edit the same page file.
- Foundation not named as finished → one builder adds a helper to the
  shared API client. The other builder adds a different helper. The second
  save overwrites the first, and one story breaks. The reviewer only sees
  this if the prompt asks for `git diff --stat foundation`.
- "Agents" instead of "agent team" or "teammates" → Claude starts
  subagents. No rows with the teammates' names appear in the agent panel.
  There is no reviewer to open or message.
- Teammates not named → the builders cannot send messages to the reviewer.
  The participant cannot ask the lead for the reviewer by name in task 3.

## Ready bar

All five load-bearing checks present, in the participant's own words.

## What to watch

First: the agent panel below the prompt input. A real team shows one row
per teammate within a minute, with the names from the prompt. (With agent
teams on, a subagent that Claude names starts as a teammate.) Rows without
those names are plain subagents. The participant should say "use an agent
team, not subagents". Do not send anyone to Ctrl+T. On current models the
session has no Task tools, so that task list stays empty even for a real
team. Progress shows as ticks in `tasks.md`.

Second: the reviewer's transcript. A message from a builder with a file
list, and a reply to that builder, means the loop works.

Third: the lead's own edits. If the lead edits a story file (under
`src/pages/` in the reference spec), the "wait" defect is happening live.

## After the run

Evidence for the debrief: the reviewer's transcript, the output of
`git diff --stat foundation`, the tick marks in `tasks.md`, and what the
browser shows for each story. Ask which finding went from the reviewer to
a builder, and what the builder changed after it. If every changed file
belongs to exactly one story, connect that to the ownership clause. If a
foundation file changed, ask whether the reviewer reported it and to
whom.

## Held back

**Don't volunteer this.** The file boundary is not enforced by anything.
`tasks.md` says "no story task edits `main.js`", but a builder only obeys
that if it reads that sentence and is told it applies. The prompt protects
the foundation, and the reviewer catches what the prompt did not prevent.
Nudge toward the ownership clause with the questions above. If a
participant asks "does the task list stop them?", say no, and add why:
teammates load the project settings, not the participant's intent, and
not the constitution unless the prompt names it.

Also held back until asked: a lead that is not told to wait will usually
start a story itself, or fix a reviewer finding itself. The exercise sheet
gives the remedy in task 2, after the team has started; the coach lets the
participant find the clause before that without quoting the sheet.
