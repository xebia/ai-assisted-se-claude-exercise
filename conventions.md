# Conventions for the BookStore exercise repo

Read this before editing an exercise or a skill, so all four language
versions and all eight sessions keep behaving as one course.

## Repo layout: source on `main`, one package per language branch

Four projects — `bookstore-go`, `bookstore-kt`, `bookstore-py`,
`bookstore-ts` — implement the same API with the same deliberate bugs.
Participants pick one language for the whole course. Each project carries
`exercises/session1.md … session8.md`, a `README.md` (build/run) and `preparation.md` (install checklist).
Coaching skills live once, at the repo root, in `.claude/skills/`.

Participants never see this layout. `scripts/package.sh` (run by
`.github/workflows/package.yml` on every push to `main`, or by hand with
`just package <lang>`) builds one flat package per language and publishes it
to the branch of that name (`go`, `kt`, `py`, `ts`). Participants clone one
branch into a folder named `bookstore`:

```
bookstore/                 <- bookstore-<lang>/: code, tests, CLAUDE.md, README.md
  .claude/skills/          <- the root .claude/skills/ (coaches, verifier, helpers)
  exercises/session1.html … session8.html, exercises/starters/
  preparation.html
  web/                     <- bookstore-web/ (sessions 6 and 7)
  mcp-sqlite/server.py     <- mcp-sqlite/ (session 4)
  bookstore-plugin/        <- bookstore-plugin/ (session 4 bonus)
  headless/                <- headless/ (session 5: gate, fix run)
```

Rules that follow from this:

- **Paths in sheets, skills and READMEs are package paths.** The backend is
  "the `bookstore` folder", the frontend is `web`, the server is
  `mcp-sqlite/server.py`, the plugin is `bookstore-plugin`. Never write
  `bookstore-go/...` or `../bookstore-web` in participant-facing text; the
  package build (`STRICT=1`) fails on such paths.
- **Sheets ship as HTML pages only.** The Markdown is the source; the
  package renders each sheet to one self-contained page in the Xebia style
  (`scripts/render-sheets.sh` with `scripts/sheet-template.html`,
  `sheet.css`, `sheet-copy.js`, `sheet-logo.svg` and the Inter font in
  `scripts/fonts/`) and rewrites `preparation.md` / `exercises/sessionN.md`
  mentions to `.html`. Participants open a sheet with a double-click; it
  works offline. Do not commit rendered sheets.
- **Every code block gets a Copy button**, and copying from the page keeps
  a long command or prompt on one line however it wraps on screen, so there
  is no line-length limit for copying. Keep a shell command on one line
  anyway: never split it with `\`, which PowerShell does not accept.
  Indentation in YAML or Python blocks survives the copy.
  A long prompt goes in a block with the language `prompt` (three
  backticks, then `prompt`): write it as short paragraphs with an empty
  line between them. The page shows the paragraphs, and the Copy button
  joins them to one line (`sheet-copy.js`). Session 7 uses it.
- **The header block** (`**Session**`, `**Duration**`, `**Project**`) ends
  the first two lines with `\`, otherwise the three run together on the page.
- **Dry-run in a package, not in the source folder.** `just package go`
  (needs pandoc; `HTML=skip just package go` on a machine without it) writes `dist/bookstore-go`; walk the sheet there, because that is
  the tree participants have. The trainer's plugin demo runs from a package
  too, so the room sees the same paths.
- **`web/` sits inside the backend project.** Claude Code would load the
  backend `CLAUDE.md` and the participant's `CLAUDE.local.md` in every
  session started in `web/`; `bookstore-web/.claude/settings.json` excludes
  them with `claudeMdExcludes`, so sessions 6 and 7 stay in "training mode
  off" as their sheets say. Keep that setting when the file is regenerated.
- **`bookstore-plugin/` sits inside the participant's project.** It holds
  finished versions of what exercises 3 and 4 build. Each project's
  `CLAUDE.md` tells Claude not to read it unless asked about the plugin.

## Evaluating a sheet: `/evaluate-exercise`

`/evaluate-exercise <session> <lang>` (trainer-only; `.claude/commands/`
and `.claude/agents/` are never packaged) dry-runs one sheet the way a
participant meets it. `scripts/evaluate-prepare.sh` builds the package and
copies it to a `bookstore` folder outside this repo. The
`exercise-participant` agent sees only that folder: it follows the sheet,
sends each prompt to a nested headless `claude`, runs key prompts three
times, and writes a run log. That nested Claude runs without permission
prompts, and without the trainer's own plugins, user settings and
personal MCP connectors, so it behaves like a participant's Claude. The
`exercise-reviewer` agent then judges eight criteria (works,
understandable, learning goal, slide coverage, timing, repeatability,
house rules, port drift) and writes
`output/evaluations/<date>-session<N>-<lang>/report.md`. It reports only;
fixes stay Go first, then port. Slide coverage needs the course repo
checked out beside this one as `ai-assisted-se-claude`. A run takes 15 to
40 minutes. Agent time is a lower bound: the Timing rule below
(Exercise-design patterns; expert dry run × 1.3) still needs a human run
before a Duration changes.

## Naming: sessions, not blocks

The teaching units are **sessions** (Session 1–8), in exercise headers, prose,
skills, and slides — decided with the wider trainer group, 2026-09. "Block"
is reserved for the commercial packaging. Artifact identifiers follow the same rule: `session2-*.diff`, the
`session3-playground` branch, and the matching `.gitignore` entries.

## File names

Lowercase kebab-case for every file and folder (`conventions.md`,
`session2.md`, `2-context-files.md`). The only exceptions are names that tools
look up by convention: `README.md`, `CLAUDE.md`, `CLAUDE.local.md`, `SKILL.md`.
Language-specific source files follow their language's convention.

## Editing exercises: Go first, then port

`bookstore-go` is the reference version. Edit it first, then port to
kt/py/ts by substituting the language slots — everything else must stay
word-for-word identical:

- test directory hint (`internal/handler/` table test · Kotlin
  `src/test/kotlin/bookstore/handler/` · py/ts `tests/handler/`)
- test convention phrase (table-driven · custom `@Test` runner · unittest
  · `bun:test`)
- test-output command (`go test ./... -v` · `./mvnw test` ·
  `python3 -m unittest -v` · `bun test`)
- the review handler path and the `paths:` glob for scoped rules
- store-package path, and the test kit path (session 2)
- dependency rule suffix (kt adds "beyond sqlite-jdbc")
- the command that starts the app (`go run .` · `./gradlew run` ·
  `python3 main.py` · `bun run start`; sheets 4, 6 and 7)

Verify a port with a structural diff: every differing line must contain a
language slot. Anything else is drift — fix it.

## Participant tools: `mise.toml`

Each language project has a `mise.toml` that ships as the package root.
`preparation.md` is built around `mise run setup` and `mise run doctor`, with
the manual steps kept as a fallback for laptops where mise is blocked.

- Keep the four files in step: same task names, and the same versions for the
  tools they share. When `min_version` changes, change the minimum in the
  four `preparation.md` files too.
- Keep each file to `min_version`, `[tools]` with plain version strings, and
  `[tasks]`. Anything else makes mise ask the participant to `mise trust` it:
  `[env]`, `[settings]`, tool options, and double braces, even in a comment.
- Check that in a fresh package: `mise ls --current` must not mention trust.
  Run it before any `mise run`, because `mise run` trusts the file and hides
  the problem.

## Writing style

All exercise text follows `writing-style.md` in this repo's root: B1 English
for instructions, exact mechanics, the thinking left to the reader, the
AI-tell ban list, a **Done when** line where a task needs one, and the
final-pass checklist before shipping any doc. The file is a generated
copy: the source is the training kit's style guide plus this course's
additions in the course repo (`ai-assisted-se-claude`). Do not edit it
here. After a change there, run `just sync-style` in the course repo and
commit the new copy in this repo.

## Skills: coach, verifier, save-changes, pollute

- `/prompt-coach` (card 1) and `/context-coach` (card 2): per-task cards
  in `cards/<n>-<slug>.md`, where `<n>` is the number the sheet types
  after the command. Keep it the task number. The exception is a
  bonus-only command, which keeps its own number. Since 2026-12-03
  sheet 2 has no bonus, so neither `/prompt-coach 1` nor
  `/context-coach 2` is on a sheet. Both cards stay, each with a status
  note at the top; put the command back together with a bonus, or delete
  the card. Cards are language-agnostic — they name behaviors and
  layers, never one language's paths. Coach rules (see each SKILL.md):
  never write the artifact for the participant, one nudge per turn, max
  three rounds, participants may overrule, and **held-back answers** (facts
  the run must teach) are marked per card — don't leak them into exercise
  docs or slides either.
- `/verify-exercise <n>`: after-the-fact grading against a rubric in
  `checks/<n>-….md`. Session 2's check runs as the closing task and compares
  `session2-before.diff` with `session2-after.diff`, decision by decision.
- `/save-changes <name>`: saves the working tree as `session2-<name>.diff`
  and resets, with preconditions (right cwd, non-empty status, no silent
  overwrite; never `git clean -x`). Windows-safe: writes the diff with
  `git diff --output=` (PowerShell 5.1's `>` produces UTF-16, which
  `git apply` rejects) and runs one git command per call (no `&&`). Reuse
  it for any exercise that needs evidence to survive a reset. Renamed from
  `/bank-diff` 2026-09-07 ("bank" failed the vocabulary rule).
- **Session 2 test kit** (redesign 2026-10-06): each project ships a small
  test kit for handler tests that no existing test uses
  (`internal/handler/testkit_test.go` · `src/test/kotlin/bookstore/testkit/TestKit.kt`
  · `tests/testkit.py` · `tests/testkit.ts`). Same API in every language:
  a setup wrapper, `aBook`/`anAuthor`/`aReview` builders, get/post/delete
  helpers, `expectStatus`/`expectJson`. The kit header only lists the
  helpers: no team decision, no "use me", no example test. A dry run
  (2026-10-07) showed Claude grepping the kit, reading a "team decision"
  header and following it in the first run; the decision and the shape
  live in the sheet and in the participant's rule only. The exercise gives three team decisions (use the
  kit for new tests; new endpoints return 400 for bad input, old 500s
  stay; no drive-by changes) and has participants put them in context.
  Never make an existing test use the kit: the exercise depends on the
  old tests showing the old way. `/pollute` and the clean-versus-polluted
  experiment were removed in this redesign; strong models ignored the
  pollution.
- **Writing to `.claude/` fails from the desktop bridge.** Stage updated
  skill files in `_move-to-dot-claude-skills/` (mirroring the target
  paths, with a README saying what goes where); a human moves them in and
  deletes the folder.

## Exercise-design patterns (converged over sessions 2–3)

- **Escape hatch**: every exercise doc tells stuck participants to say
  *"just tell me"* — training-mode CLAUDE.md honors it.
- **Experiment tag**: runs that must not be steered by training mode
  start with `[Direct]`, defined in each project's `CLAUDE.md`
  (2026-12-02; it replaced the long line "[Exercise N experiment —
  execute directly, no leading questions.]", which people skipped). Both
  arms of any comparison get it, or the comparison is invalid.
- **Worked examples over blank pages**: when a task asks participants to
  design something (a plan, a prompt), ship a stealable example — copying
  it still teaches, and blank-page paralysis is the bigger enemy.
- **Predict first, in writing**: experiments require a one-sentence
  written prediction before running; a wrong prediction is fine, a missing
  one is the only failure.
- **Verdict-first**: participants commit to pass/fail judgments before the
  coach or verifier gives its own. Never ask them to type ✓/✗ — those
  aren't on keyboards; the coach renders the tally itself.
- **Bank evidence before resets**: diffs are saved to files before any
  revert, and compared as artifacts, not from memory.
- **Overlap waiting time — but never two sessions editing at once**: when
  a build takes several minutes, sequence tasks so the wait overlaps with
  participant work. When a build is short (session 2's endpoint: ~1.5
  min), run sessions one after the other instead; a second terminal that
  might edit the same tree is a bigger risk than a short wait (senior-
  trainer feedback, 2026-09-07).
- **Fresh session means restart**: exercise sheets define "fresh session"
  as closing Claude and starting it again, never as `/clear`. `/clear`
  does not reliably reload a changed `CLAUDE.local.md`.
- **Commit before the first reset**: any exercise that resets the tree
  tells participants to commit what the project holds first. Session 2 does
  this in task 1, step 1, with a plain `git commit` (author set with `-c`,
  so a machine without a git identity does not stall). `/catch-up` did the
  same unattended and was removed 2026-11-05: it needed session 1 finished
  and broke when the prompt had already run. Otherwise the reset removes
  uncommitted fixes that later sessions build on.
- **Timing**: budget ≈ expert dry-run × 1.3. Session 2 measured 30 min
  expert → 40 min box.
- **Sheet length**: a word ceiling per box, 50 words of prose per box
  minute (34 minutes: 1,700). A ceiling and not a target: shorter is
  better when nothing a step needs is lost, and the box is never made
  longer to fit the words. Rule and reasons: the `review-exercise` skill
  in the course repo.
- **Closing**: every sheet ends with a "Closing round" that states the
  takeaway in two or three sentences and asks nothing (2026-12-02). The
  trainer's questions for the room live in the speaker notes of the
  deck's exercise slide. No trainer cues on the sheet.
- **Slide sync**: the exercise doc's Duration is the source of truth; the
  deck's exercise-slide `PhaseBanner timing` must match it, and the slide's
  beats must match the doc's tasks.

## Participant artifacts stay out of git

Every project's `.gitignore` ignores `CLAUDE.local.md`, `.claude/rules/`,
`session2-*.diff` and `headless/out/` — so exercise resets
(`/save-changes`, `git clean`) can never delete a participant's deliverables.
Keep these entries if a `.gitignore` is ever regenerated, and add new
participant-created files to the list when future exercises introduce them.

## Training mode

Each project's `CLAUDE.md` holds course-wide training behavior (teach,
don't answer; investigate like a large codebase) and **must never gain
project facts** — participants write those themselves into
`CLAUDE.local.md` in session 2. Exercises and skills must never instruct
anyone to edit `CLAUDE.md`.
