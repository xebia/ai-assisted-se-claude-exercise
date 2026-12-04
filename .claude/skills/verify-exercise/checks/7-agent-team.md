# Exercise 7 — Agent team built the frontend

**Artifact:** the `web` working tree after the team finished, plus
`specs/001-*/tasks.md`. The commit tagged `foundation` marks where the
team's work started.

**What the participant was asked to produce.** A team prompt: the lead
reads `tasks.md` and spawns one builder per user story plus a reviewer
that writes no code, each with a name the participant chose. Each builder owns its story's file, and the
foundation stays untouched. When a builder's Independent Test passes, it
sends its file list to the reviewer. The reviewer sends its findings back
to that builder, and a story is done only after the reviewer approves it.
The lead waits and reports.

**Under review: the team prompt.** Ask for it verbatim. The code is
evidence about that prompt.

**The sheet's words.** In the report, say "your team prompt", "a
finding" (a problem the reviewer reported), "house rules", "the
foundation files", "the lead" and "the agent panel". Name each rubric
row in a plain sentence, such as "your prompt does not say which files
each builder may edit", because the sheet does not use the row names.
The participant checked the two house rules in the browser (task 3,
step 3), and then three pages (task 3, step 4): page 2 of the book list,
a page past the last one, and a book that does not exist. A finding
about paging or about an error text is something they may have seen
there, so say in one sentence what the page shows and where to see it.

## Rubric — replaces the Session 2/3 technique tables

Grade the prompt against these five. ✅ with what it gave them, ❌ with the
predicted defect.

| Check | Present when the prompt… |
| --- | --- |
| **Source of work** | names `tasks.md` and that story tags decide who does what |
| **Team, not subagents** | says agent team / teammates: one named builder per story, and a named reviewer that writes no code (the participant chooses the names) |
| **File ownership** | names the foundation files as finished; each builder edits only its story's file |
| **Closed review loop** | builder sends its files to the reviewer, the reviewer sends findings back to that builder by name, and a story is done only when its Independent Test passes and the reviewer approves it |
| **Lead waits** | the lead does not implement stories, does not fix findings, and waits for all teammates |

## Establish ground truth

Run these yourself. Do not take the participant's notes on trust.

0. Take the file lists from the participant's own `tasks.md`, not from
   the reference spec. Foundation files are the files Phase 1 and 2
   create. Story files are the files each story phase writes. The setup had
   Claude move shared work into Phase 2, so layouts differ: `src/views/`
   or other names are fine. The reference spec's list (`index.html`,
   `styles.css`, `src/main.js`, `src/api.js`, `src/ui.js`, one file per
   story under `src/pages/`) applies only when they used that spec.
1. `git diff --stat foundation` (from `web`). List every changed
   file. Sort each into: story file (and which story), foundation file,
   or other.
2. `git log --format=%s foundation..HEAD` — did teammates commit? Not
   required, but a commit by the lead touching a story file is the "lead
   waits" defect.
3. Open `specs/001-*/tasks.md`. Count story tasks ticked vs total.
4. `grep -rn "8080\|localhost" src/ index.html` — must print nothing
   (constitution II).
5. Read the story files and the API client, and trace what each page renders
   for: empty array, 404, non-JSON, fetch failure (constitution V). Every
   one of the four must render a fixed sentence, not backend text. Do not
   fetch the pages with curl: the dev server returns the empty shell, the
   pages are rendered by JavaScript in the browser. Say "read the page
   modules" in the report, never "fetched the page".
6. Read the story files for `import` lines. Any import from
   `node_modules` or a CDN is a constitution I violation.
7. House rules (task 1's worked example gives them to the reviewer): each
   page module sets `document.title` for its own page, and every element
   with a click handler is an `<a href>` or a `<button>`, not a `div` or
   `span`. Grep for `document.title` and for `onclick` /
   `addEventListener('click'` on other elements.

8. Ask the participant what the reviewer sent back to a builder, and what
   the reviewer said the builder changed (task 3, step 2). Their answer is
   the only evidence of the loop: you cannot read the teammates'
   transcripts. Compare it with steps 1, 4, 5 and 7. A
   defect that is still in the code after the reviewer approved the story
   means the reviewer missed it, or its finding never reached the builder.

## Known traps

- **Foundation edited.** The most likely defect. A teammate wanted a helper
  and put it in `api.js` or `ui.js`. If the diff or a commit shows it, name
  the file and the teammate. Map it to the File ownership check.
- **Lead built a story.** The lead's transcript or a commit shows story
  code that the lead wrote. Map it to Lead waits.
- **Finding went to the lead.** The reviewer reported to the lead. The
  lead fixed it, or nobody did. Map it to Closed review loop. With
  subagents this is the normal route for a finding. In a team it means the
  prompt has a gap.
- **House rule sent back, not fixed.** The reviewer reported a missing
  tab title or a clickable `div`, but the code still has it. Ask whether
  the builder got the message by name, and whether the prompt said a
  story is done only after approval. Map it to Closed review loop.
- **Approved but broken.** The reviewer approved a story that still shows
  backend text, breaks a house rule, or changed a foundation file. Say which check the prompt
  told the reviewer to run, or that it named none. Browser problems from
  task 3 are expected misses: the reviewer reads code and does not open
  the browser.
- **Ticked but not tested.** Tasks are ticked, but the browser shows "Not
  built yet" or a console error for one story. Map it to Closed review
  loop. The prompt did not require the Independent Test before done.
- **Backend error text on screen.** `#/books/abc` shows "invalid id", or
  the list shows "db error". This breaks constitution V. Usually the page
  module reads `outcome.error`, which the client should drop. Check
  whether the foundation client passes it on, or the story fetches again
  on its own.
- **Page 0.** A page module that starts counting at 0 sends `page=0`. The
  shipped API treats it as page 1, so Next shows page 1 twice (or, if the
  participant changed the backend, it returns an error that the UI shows). Both come from a spec defect in Exercise 6 that became code.
  Report it as a finding either way, and say that a guess in the spec
  of Exercise 6 became code.
- **Subagents, not a team.** The participant sees no panel rows with the
  teammate names from the prompt. This is a prompt defect, not a code
  defect. Map it to Team, not subagents. An empty Ctrl+T task list proves
  nothing. On current models the session has no Task tools, so that list
  stays empty for a real team too.

## Pass bar

- No foundation file in `git diff --stat foundation`
- Every story task ticked, and both stories render in the browser
- The participant can name one finding the reviewer sent to a builder
- Grep clean; all four error paths render a fixed sentence
- Both house rules hold in every story file
- Partial is a normal result on a first attempt. Name which story or which
  boundary failed. Do not call a partial result a pass.

## No retry

No retry. A second team run costs many minutes and tokens, and the
exercise moves on to task 4. Do not offer to re-run the team. Name the
smallest fix as the sentence to take into their next team prompt. End
by telling them to go on with step 6 of task 3: the lead commits the
team's work, because the subagents in task 4 start from the last commit.

## Held back

None for the verifier. The held-back fact for this session lives in the
`/parallel-coach` card for task 1 (nothing enforces file ownership except
the prompt). By the time the verifier runs, the run has already taught it —
say it plainly if the evidence shows it. Add the second half: the reviewer
is the check behind the prompt, and it catches only what it was told to
check.
