# Writing Style Guide — Course Materials

> This file is a copy of `writing-style.md` in the trainer repo
> (`ai-assisted-se-claude`). Change it there, then copy it here.

For all exercises, slides, and handouts in this course. The audience is
professional developers, many of them Dutch, with English between B1 and C1.
Assume B1 for anything that matters.

## The litmus test

> Could a tired reader, at the end of a training day, with B1 English,
> do the task correctly after reading each sentence once, and say why
> they are doing it?

If a sentence fails this test and it carries an instruction, rewrite it.
If it fails and it's decoration, cut it or move it out of the way.

## The reader

Write every exercise for this person, and no one more experienced:

- They heard the session's concepts ten minutes ago, for the first time.
  Session 2 example: they have just learned that `CLAUDE.md` exists.
- They know only the words the slides used. Nothing from the trainer's
  design notes, nothing from earlier drafts, nothing from this repo.
- Their English is B1. They read each sentence once.
- They do not know what folder they are in, what a "fresh session" is, or
  where a file should go, unless the sheet says so.

Added 2026-09-04 after lead-trainer feedback on the session 2 sheet
(Urs Peter): the sheet was written for someone who already knew the
design. Concretely, it failed on all four points above.

## Vocabulary rules

- **No invented words.** Every term in a sheet comes from the slides of
  that session, or it is replaced by a plain phrase. "Arm", "bank", "bait
  run", "freeloader" are examples of words that failed: none is on a slide,
  three are English idioms. Write "the clean session", "save the diff",
  "the weak prompt", "a line that is not worth its tokens".
- **A glossary is a warning sign.** If a sheet needs a word list before
  the tasks, the tasks use words they should not. Command names
  (`/save-changes`, `/context-coach`) are the exception: explain each command
  once, in one sentence, where it is first used.
- **Explain the setup before the tasks.** One section, plain words: what
  the project's `CLAUDE.md` does (training mode), what that changes in
  Claude's answers, how to switch it off when needed, and why the file
  must not be edited. A participant who has not read this section cannot
  understand the exercise.
- **Say where.** Every sheet names the folder to open a terminal in, and
  defines "fresh session" once. Every task that creates or edits a file
  names the file before the steps, not after.
- **Slide references carry the point.** Do not write "use the test from
  *Which CLAUDE.md Line Is Worth Its Tokens?*". Write the test itself, in
  one sentence, and add the slide title after it in parentheses.
- **Worked example first.** When a task asks for several rules, prompts or
  steps, give the first one fully written. Then ask for the rest.

## The two-tier rule

Every piece of text is one of two tiers:

**Tier 1 — load-bearing.** Steps, requirements, definitions, commands,
success criteria. Rules: B1 words, no idioms, no irony, no inversion.
Write full sentences, the way a trainer explains things at the
participant's desk: what to do, what the reader will see, and why. A
reason of one clause belongs in the same sentence as the instruction
("..., because the guard only reads what you type"). Split a sentence
when it holds two actions, or a clause inside a clause. Do not split it
only because it is long: there is no word limit per sentence.

History (2026-12-02): this tier used to say "sentences under ~18 words,
one idea per sentence", and the lint flagged every sentence over 22
words. Sheets turned into strings of short orders without reasons.
Participants said they read "like someone asked AI to be limited to a
certain length, and now it compresses everything". The B1 reader still
stalls on nested clauses, so the rule now targets nesting, not length.

**Tier 2 — flavor.** Asides, closers, encouragement, humor. Rules: B2
maximum, and always *skippable* — a reader who skips all flavor loses zero
instructions. Flavor never carries information. At most one flavor line per
section.

## Voice

- Direct address: "you", "your prompt", "decide before you prompt".
- Honest and a little dry — but warmth comes from directness and candor
  ("Sometimes you'll be right"), **not from idioms**.
- Technical jargon is fine when the audience shares it (sub-agent,
  middleware, table test). English idioms are not jargon — they are the
  actual language barrier. Avoid: "earned its keep", "off the hook",
  "goldmine", "buys you nothing", "ship it" *unless defined first*.
- Some AI-typical phrasing is acceptable — this is an AI course — but never
  at the cost of a second read.
- **Expect the reader to succeed.** A prediction is a check, and either
  outcome is fine. Never frame a step as if the reader will be wrong ("so
  the test can show you where your idea was wrong"): it reads as being
  set up to fail. Say what the reader compares, and let the result speak
  (trainer feedback, 2026-12-02).
- **Write only what the reader needs.** A sentence that justifies a
  design choice to the trainer or the room ("so the guard works for
  everyone in the room") belongs in the speaker notes. If a fact matters
  to the reader, say what it means for them; otherwise cut it.
- **Talk like a trainer, not a checklist.** Connect the steps with words
  like "now", "before you", "so" and "because". Tell the reader what
  they are about to see before they see it. A run of short orders with
  no reason ("Do this. Then this. Then that.") reads as a prompt for an
  agent, and participants stop reading it as an explanation (trainer
  and participant feedback, 2026-12-01).

## Structure rules

- Define every term of art once, early, before first use.
- Name a list before explaining its items. Never nest rationale inside a
  list item; explain in separate sentences after the list.
- Keep *why it matters* next to *what to do*. A reason of one clause sits
  in the step it explains. A longer explanation gets its own sentence in
  that step, not a note at the end of the task.
- Caveats get their own sentence. No em-dash chains, no nested
  parentheticals in Tier 1 text.
- One aphorism per section maximum, always as a closer, never as the
  primary explanation.

## Do / don't (from real material)

**Don't** (original, ~C2, meaning by implication):
> An unfixed bug whose prompt gap you can name beats a lucky fix you can't
> explain.

**Do** (plain first, aphorism as optional closer):
> The goal is a better prompt, not a fixed bug. If a bug stays unfixed but
> you can name what was missing from your prompt, you've learned more than
> someone who got lucky.

**Don't** (rationale nested inside a semicolon list):
> Techniques in play: paste the exact error output — don't paraphrase it,
> paraphrasing throws away the searchable details; Scope it; Constrain it
> (the tests define what correct means); Define done.

**Do** (bare list, then notes):
> Techniques in play: error context, Scope it, Constrain it, Define done.
>
> Two notes. Paste the error output exactly as it appears — paraphrasing
> strips out the searchable details. And the tests are your constraint:
> correct means they pass.

**Don't** (implication the reader must decode):
> If you didn't ask for proof, the report won't contain any.

**Do** (cause and effect spelled out):
> The sub-agent only sees your prompt — nothing from your chat. So
> everything it needs, including what proof to show, must be in the prompt
> itself.

## Settled decisions

1. **Slide rhythm**: most slides keep the term → example → bold punchline
   pattern for predictability. Roughly every 4–5 slides, one breaks it — it
   ends with a question, a plain sentence, or no punchline at all.
2. **Humor**: one dry aside per section is allowed, written in plain B1
   English. Warmth comes from candor and direct address, never from idioms.
3. **Aphorisms**: at most one per section, always as a closer, always after
   the plain statement of the same point.
4. **Final pass is mandatory.** Every new piece gets a dedicated last check
   before delivery (see below). Rules alone are not enough — idioms are how
   fluent writing naturally drifts.

## AI-tell ban list

Phrases and patterns readers recognize as machine-written. Participants
flagged "that's where the learning lands" almost instantly — this list
exists so those never ship. **It is maintained: when a reader flags a
phrase, add it here.**

Banned phrases, with plain replacements:

| Tell | Write instead |
| --- | --- |
| "that's where the learning lands" | "that's where you learn the most" |
| "let's dive in" / "deep dive" | "let's start" / "a closer look" |
| "here's the thing" / "the magic happens" | delete; start with the point |
| "unlocks" / "unleashes" / "supercharges" | "makes possible" / "speeds up" |
| "leverage" (verb) / "empower" / "elevate" | "use" / "help" / "improve" |
| "seamless" / "robust" / "powerful" / "rich" | name the concrete property |
| "navigate the complexities" / "journey" | "deal with" / "process" |
| "game-changer" / "takes it to the next level" | say what actually changes |
| "this begs the question" | "this raises the question" |
| "crucially" / "importantly" as openers | delete; the sentence should show it |
| "doesn't survive first contact with X" | "breaks the first time it meets X" |
| "full contact" / "battle-tested" | say concretely what happens or was tested |
| "lever", "your lever line" | "where you start", "your first step", "the change that helps most" |
| "harvest" (in participant text) | "closing round" for the end-of-exercise section; "collect answers" for the action. Trainer vocabulary — fine in speaker notes and AGENTS.md |

Banned patterns:

- **Symmetrical antithesis**: "X isn't about A — it's about B", "this
  is X, not Y", "There is no neutral", when it describes an idea by
  what it is not. Banned in exercise sheets and coach output: say what
  the thing is. At most once per deck, and only when the contrast is the
  lesson. A practical pointer that prevents a mistake is fine: "run this
  in your own terminal, not in the Claude chat".
- **Clipped command runs**: three or more short orders in a row with no
  reason ("Open the file. Replace the line. Save it."). Join them into
  sentences that say what happens and why.
- **Headings as step lists or labels**: a heading that strings steps
  together ("Run the guard, find the gap, close it") gets executed as
  an instruction, and people stall on it. An abstract label ("A skill
  that starts only when you type it") says nothing about what the
  participant does. See *Task headings* under *Exercise structure
  patterns*.
- **Adjective triads**: "clear, concise, and actionable". Use two items, or
  one concrete one.
- **Ideas as physical objects**: points that "land", insights that
  "surface", questions that get "unpacked". People remember things, notice
  things, and explain things.
- **Nominalization piles**: "invites a dense information dump", "defines
  review lenses". Name the actor and the consequence: "you get pages you
  will never read".
- **The relentless moral**: every section ending with its own bolded lesson.
  Some sections may simply end.
- **Combat and sports metaphors**: "first contact", "in the trenches",
  "moving the goalposts", "slam dunk". These are real native-speaker idioms
  — which is exactly the problem: they read as borrowed cleverness, AI
  over-uses them, and they are culturally opaque at B1/B2. Note the
  criterion for this whole list: not "did AI invent it" but "did a reader
  stumble".

## Slide copy rules

Proven on the Session 2 deck restyle (2026-09); apply with
`slidev/conventions.md`:

- **Ration the epigrams.** Keep the few that earn their place (course-level
  ideas like "megaphone for your habits"); end other slides plainly, with a
  question, or not at all. The facilitator note can carry the punchline —
  spoken lines land better than bold text. Target: ~5 per deck, not one
  per slide.
- **Verdicts state consequences, not categories.** "You get twenty opinions
  and no priorities" — never "vague criteria and subjective critique".
- **Quiz statements sound like a colleague's opinion**, not an exam item:
  "they are only tests, after all" — not "because they do not affect
  runtime behavior". Wrong claims should be fun to vote on.
- **Facilitator notes are exempt from the flavor budget** but not from the
  ban list — trainers read them aloud.
- **Every "it" is named on the slide.** In a step, question, bullet or
  label, every "it", "this", "they" or "them" points at something the
  room can see on the same slide. If the referent lives only in the
  speaker notes, the slide fails: some trainers do not use the notes.
  Don't: "For the team: add it with `--scope project`." Do: "For the
  team: share the marketplace (in your shell): `claude plugin marketplace
  add <url> --scope project`." Lead-trainer feedback on deck 05
  (2026-10-09).
- **One term per idea, across deck and sheet.** Reuse the word the deck
  already introduced ("agent file"), even when a synonym ("custom agent")
  reads more naturally. A second word makes the room ask whether it is a
  second thing.

## Exercise structure patterns

Proven on Exercise 2; apply to every exercise document:

- **Done when, per task.** Every task ends with a `**Done when**:` line
  stating observable proof (a file exists, a named test passes, a decision
  was made and told to someone). This also makes the document practice what
  it teaches: Define done.
- **Recap box for the core loop.** If tasks share a repeated workflow,
  state it once in full, then add a one-line recap box the reader can jump
  back to mid-exercise. Nobody should re-read prose to find step 3.
- **No minutes on the sheet.** The header's `**Duration**` line is the
  only time a participant sees. No minutes in task headings, on steps, in
  cues ("at minute 10") or in the closing-round heading. Per-task minutes
  live in the deck's speaker notes and `trainer-guide.md`, where the
  budget check (box ÷ 1.1) still uses them. Lead-trainer feedback
  (2026-10-05): minute marks add nothing for participants.
- **No trainer cues on the sheet.** No "the trainer tells you when to
  start task 2" and no "the trainer will call out". Trainers do not call
  out when to move on, so the line promises something that does not
  happen (2026-12-01). Pacing hints for the trainer go in the speaker
  notes.
- **Each action appears once, in the step that does it** (a bonus may
  repeat a prompt; see *Self-contained sentences*). No command,
  slash command, prompt or code block appears before the step that runs
  it: not in a task intro, not in an overview table, not in *Start here*
  (except the setup it runs). A task intro is at most two sentences: what
  the task produces and why, with no instructions in it. Lead-trainer
  feedback (2026-10-05): participants read a preview as an instruction,
  copied the wrong text, and only understood when they reached the real
  step.
- **Task headings.** A heading names what the participant does in the
  task, in the -ing form, with the point of the task as its outcome:
  "Building a `/commit` skill that only starts when you ask for it".
  The -ing form describes the task, so nobody takes the heading for the
  first step; the instructions stay in the numbered steps. Read in
  order, the headings of a sheet tell the story of its goal. Keep a
  heading to one line (about 10 words) and use the names the participant
  sees on screen (`/commit`, the guard, the review gate). In a task with
  a prediction, the heading names what is tested and never the result
  ("Testing what the guard protects", never "Finding what the guard
  misses"). Never a list of steps, never a label without an action, no
  questions (trainer feedback, 2026-12-03).
- **Tasks are numbered steps.** Each task is: a heading (see *Task
  headings*); a short
  intro (see *Self-contained sentences*); numbered steps; then **Done
  when**. A step may be a short paragraph: what to do, the exact
  command, what the reader will see, and why, in the order the reader
  needs them. Bold step labels are optional. Use them only in long tasks
  where people scan back for a step.
- **Write things down only when they are used.** Ask the participant to
  write something only when the same task checks it (a prediction right
  before its result) or when the text is the thing the exercise builds
  (the team rules, the roadmap). Nothing is written "for the closing
  round": trainers do not ask for it there (2026-12-01). A prediction
  can be one word.
- **The closing round has no homework.** It opens with the takeaway in
  two or three sentences and asks nothing. People who did not finish
  had no answers ready, and people who did finish stopped at the last
  task (2026-12-01). The trainer leads the discussion with the questions
  in the deck's speaker notes (`slidev/conventions.md`, *Exercise
  slide*). After the takeaway, every sheet ends the section with the
  same sentence, word for word: "The trainer leads this round with
  questions for the whole group, so you prepare nothing." Readers of
  three sheets asked what they do in a closing round that asks nothing
  (2026-12-03); this sentence answers them and is the only mention of
  the trainer on a sheet.

### Goal and story

Added 2026-11-04 after the lead trainer's feedback on session 2: the goal
is what the participant learns, not what the participant does ("you write
three rules of your team" is a step; the goal is *context engineering*).
His own sheets (embeddings, vector search) show the other pattern: each
exercise answers a question, and each step exists because the step before
it fell short. Six rules, for every sheet:

- **Goal = outcome.** The *Goal* section opens "You learn ..." and names
  what the participant can do or decide back at work, in two to four
  sentences: "You learn how to set up your skills so that you stay in
  control of when a skill starts." It names the judgment, never the
  mechanism or field that carries it ("the `description` field decides
  ...": too specific, trainer feedback 2026-12-03). It may point ahead
  ("as you will see") and name a trade-off ("where a hook falls
  short"). Test: if a participant did every
  step and still did not learn it, the goal is an activity. Rewrite it.
  The steps stay on the sheet; the goal does not list them.
- **Story.** A task intro starts with what the task before it left open
  ("The first run shows what Claude decides when nobody tells it.") and
  then says what this task does about it. The link looks back and names
  its content, so it stays self-contained. Task 1 starts from the goal.
- **Question first.** Each task answers one question, named in its
  intro or its first step (headings use the -ing form, see *Task
  headings*). Open questions come before the work, not after.
- **Predict, then look.** The prediction step sits directly before the
  step that shows the result. Never a task earlier. Write the things to
  predict as questions ("Case 1: does the guard block a prompt with the
  key in it?"), never as a list of actions ("You paste a log line"): a
  skimming reader takes a list of actions for steps and starts doing
  them. Say that nothing is sent yet, and label each case so the later
  step that tests it can name it ("Now test case 1 by sending ..."). The step that shows
  the result does not say what should happen first.
  (Trainer feedback 2026-12-02, session 3 task 4.)
- **Change one thing.** When a task compares two runs, say what stays the
  same and what changes ("the same prompt, only the rules change").
- **Check yourself.** *Done when* gives a check the participant can judge
  alone (a count that must match, a test that must pass, a diff that must
  touch only named files), not only "a file exists".
- **Scope.** Say once what the participant does not need to understand
  ("You do not need to read the code").
- **Takeaway.** The closing round opens with two or three sentences
  that state what the participant learned, in the words of the goal,
  and asks no questions. Trainer
  feedback: a sheet that never states the conclusion leaves the 4C
  *Conclusions* step to the room.

### Self-contained sentences

Added 2026-11-03 after trainer feedback on exercise 1 ("Answer it" — what
is it? "Paste both lines" — which lines? "Write two numbers" — numbers for
what?). Readers were left hanging until a later step explained what an
earlier one meant. The rule, which the slide rule *Every "it" is named on
the slide* already applies to decks:

> Every noun and pronoun in a sentence can be resolved inside that
> sentence. No sentence points ahead or back in the document.

Words that need a check: *it, this, that, these, those, both, them, they,
the same, the numbers, the lines, the counts, above, below, earlier,
later*. Each must name its object, or be replaced by the object.

| Don't | Do |
| --- | --- |
| Answer it. | Claude asks you a question first. Answer that question in your own words. |
| Count the steps. | Count the `model` rows and the `tools` rows in the pane. |
| Write two numbers: … | Write down two numbers for the `Search()` question: the number of tool calls and the number of cycles. |
| Paste both lines. | Paste the two lines below into the chat as one message. |
| Done when: you wrote your prediction and both counts. | Done when: you wrote down your guess of two numbers for `Search()`, the number of `tools` rows and the number of `model` rows. |

Boundaries and consequences:

- A prompt or command in a code block directly below a step belongs to
  that step: "Paste this prompt into the chat:" is self-contained.
- **Order.** Say what a thing is before you tell the reader to use it.
  Define a term in the step that first needs it, not before and not after.
- **Task intro.** Say what the participant does and sees, with only words
  the reader already knows. If that does not fit in two sentences, or only
  repeats the steps, leave the intro out. "You write down a prediction and
  two counts" fails: the reader has not met either yet.
- **Step labels.** Optional. When a step has one, it is a verb with
  its object ("Count the `tools` rows"), never a summary of something
  the reader has not seen ("Look", "Say no").
- **Fallbacks.** A fallback ("no pane opens") is its own paragraph after
  the steps and names its condition and what changes.
- **Repeating is allowed, vagueness is not.** A *Done when* line lists its
  concrete items again. A prompt may appear again in a bonus task if the
  sentence needs it. The rule *each action appears once* still holds for
  the main path.
- **Every step serves the session goal.** A step that teaches something
  else ("say no", "fix the bug", a second terminal for a diff) is cut. If
  a result may be messy, say that it is a result ("A failing test is also
  a result. You do not need to fix it.").
- **Cost.** These sentences are longer. Judge a sheet by questions asked
  and stalls in the room, not by words alone. A sheet has a word
  target of about 44 words per minute of its main box (34 minutes: about
  1,500 words), and 10% more or less is fine when it reads smoother
  (see the `review-exercise` skill). When a sheet is over, cut a step,
  the bonus or the appendix. Never cut the reasons, the connecting words
  or the sentences that say what the reader will see: that is how a
  sheet turns into a compressed list of orders.

### Reference example

A lead trainer rewrote task 1 of session 3 by hand (2026-09-04). It is the
register every task must hit. Before:

> Open a fresh session and run `/context` before typing anything. Note what
> is already spent before your first message: system prompt, tools,
> `CLAUDE.md`. Compare with your neighbor.
> No coaching for this one. It's a reading, not a deliverable.
> Write the number down. Task 4 will make you cite it.

After:

> Open a fresh Claude session and run the `/context` command before typing
> anything.
>
> Note how many tokens are already spent before you type your first
> message, due to the context Claude loads by default, such as the system
> prompt, tools, and `CLAUDE.md`. To which category does `CLAUDE.md`
> belong? Compare the outcome with your neighbor.
>
> In this exercise you don't need the coaching command (`/context-coach`);
> gaining insight into the context window is the goal.
>
> Write down the token count of your clean session. You will re-use this
> number in task 4.

What changed: the command is named in full, the why is in the sentence,
"no coaching" says which command is meant, and every reference ("task 4")
says what for.

A second example (2026-12-02, session 3, the description task). Before:

> **Write the description.** In your editor, open `SKILL.md` and replace
> `(I write this)` with one sentence that has no colon. Claude reads only
> this line when it decides to start a skill on its own. Name the file,
> the format and the moment to act. Then write in your notes which of
> your words start the skill at the right moment, and which could start
> it at the wrong one. You need this for the closing round.

After:

> ### 2. Building a `/changelog` skill that Claude starts by itself
>
> Claude wrote `/changelog` with a description that is far too broad:
> *Use for anything about commits or git history.* Before you fix it,
> send the two requests below and watch whether `changelog` starts. The
> second request has nothing to do with the changelog, but a broad
> description can still make Claude start the skill. Now rewrite the description
> so it names the file and the moment, such as right after a commit, and
> send both requests again.

What changed: the heading names what the reader does and why, the reader
sees the problem before fixing it, the reason sits in the sentence that
needs it, and nothing is written down for later.

## Coach output

The coach skills (`/prompt-coach`, `/context-coach`, `/verify-exercise`,
`/save-changes`) talk to participants live, mid-exercise. Everything a coach
says is Tier 1: the participant reads it once, on a clock, and acts on it.
Every skill's `SKILL.md` carries this block, word for word, under the
heading *How you talk to the participant*:

> - Write B1 English in full sentences, the way a trainer talks to someone
>   at their desk. Put the reason in the same sentence as the advice
>   ("because ...", "so ..."). Split a sentence when it holds two
>   actions, not because it is long.
> - No idioms, no irony, no metaphors. Say the plain thing first.
> - Use the course terms exactly as the slides and exercise sheet name them.
>   Do not invent new terms for the same idea.
> - Every ❌ names the actor and the consequence: "Claude will fix one test
>   and stop." Never a category: "insufficient done-condition."
> - One question per turn. Ask it in one sentence, at the end.
> - Keep the shape the loop asks for. Do not add greetings, praise, summaries
>   of what you are about to do, or a closing lesson.
> - Warmth comes from being direct and fair, not from jokes.

Two things follow from this. The card and check files are quasi-output: the
model paraphrases their nudge banks, predicted defects, and greenlight lines
almost word for word. So those lines follow the same rules. And the skill's
own instruction prose sets the register the model answers in, so it stays
plain too — even where only the trainer reads it.

Terms the exercise sheet defines (coach, greenlight, ship, run it anyway,
bank) may be used without re-defining them. "Ship it" as a closing phrase is
fine only because the sheet defines *ship*.

## Final pass checklist

Run this on every piece before delivering it:

- [ ] Any idioms? ("off the hook", "earned its keep", "buys you nothing")
      → replace with plain words.
- [ ] Read it aloud: does it sound like a trainer explaining, with the
      reason next to the instruction? Any run of short orders with no
      reason, or a sentence with a clause inside a clause?
- [ ] Is every term of art defined before first use?
- [ ] Is all flavor skippable — no instruction hiding inside a joke or
      aphorism?
- [ ] The litmus test: could a tired B1 reader do the task correctly after
      reading each sentence once?
- [ ] Every non-command term appears on a slide of this session? (No
      invented words, no glossary needed.)
- [ ] Slides: every "it", "this", "they" names something visible on the
      same slide, not only in the speaker notes?
- [ ] Does the sheet say which folder, what a fresh session is, and which
      file each task produces — before the steps?
- [ ] No minutes anywhere except the `**Duration**` line?
- [ ] Every command, prompt and code block appears once, in the step that
      runs it, and nowhere before it?
- [ ] Self-contained: does every it/this/that/these/both/the numbers
      name its object inside its own sentence? Run `lint-sheet.py` from
      the `review-exercise` skill and fix each hit.
- [ ] Does every step serve the session goal? Is every bold label (if any)
      a verb with its object?
- [ ] Does any sentence assume the reader will be wrong or fail? Does
      any sentence speak to the trainer or the room instead of the
      reader?
- [ ] Is every task heading one line in the -ing form, with the point of
      the task as its outcome, and no prediction result in it? Do the
      headings, read in order, tell the story of the goal? Does the goal
      name a judgment for back at work, not a field or a mechanism?
- [ ] Is everything the participant writes down used in the same task
      or the thing the exercise builds? No trainer cues, no questions
      to prepare for the closing round?
- [ ] Goal and story: does the goal open "You learn ..." with a concept
      (not a list of steps)? Does each task intro say what the task
      before it left open? Does each prediction sit right before the
      result it is about? Does the closing round open with the takeaway
      and end with the fixed sentence about the trainer?
- [ ] The reader test: someone who has only seen the slides reads the
      sheet once and lists every question they still have. Each question
      is a defect. Zero questions before delivery.
