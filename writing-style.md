<!-- Generated file: do not edit it here. -->

> This file is a copy. The guide comes from the training kit
> (`xebia/xst-training-kit`) and the last part, *What this course adds*,
> from `writing-style.md` in the trainer repo (`ai-assisted-se-claude`).
> Change it there, then run `just sync-style` in the trainer repo.
> Where the guide names `course.yml`, it means the file in the trainer repo.

# Writing style guide for course material

For all exercises, slides and handouts of a course. A course adds its own
words, ban-list entries and hand-written examples in the file that
`style_additions` in `course.yml` names. This file is installed by the
training kit and overwritten by every update, so never edit it.

## The goal

An exercise sheet is easy to follow, sounds like the trainer helping the
participant along, and leaves the thinking to the participant. It hands
people what they need to make a connection, and then lets them make it.

Three principles carry the rest of this guide:

1. **Mechanics are exact.** Which folder, which file, which command,
   which terminal: the reader never has to guess these.
2. **Thinking is left open.** What a result means, which option fits,
   why two runs differ: the sheet asks, and does not answer in the next
   sentence.
3. **It sounds like a person.** A trainer at someone's desk varies their
   sentences, says "it", skips what is obvious, and gives a reason when
   the listener would otherwise wonder.

## The litmus test

> Could a tired reader with B1 English read each sentence once and know
> what it says?

Reading must cost no effort. Thinking may. A reader who has to read a
sentence twice found a defect. A reader who has to think about an answer
is doing the exercise.

## The reader

- **Their English is B1 to C1.** Write for B1. `reader.persona` in
  `course.yml` says who they are.
- **They are professionals.** `reader.knows` in `course.yml` lists what
  they already know. For developers that is git, a shell, tests, JSON,
  HTTP and their editor. Do not explain any of it, and do not describe
  output they can read themselves.
- **They are new to this session's concepts.** They heard them ten
  minutes ago, for the first time. They know the words the slides used,
  and nothing from design notes, earlier drafts or this repo.

## What to spell out and what to leave open

Spell out:

- where the reader works (folder, terminal, which session of a tool),
  when that changes;
- the exact command or prompt, in a code block, in the step that runs it;
- the name of a file before the reader creates or edits it;
- what to do when a known failure happens, as its own paragraph after
  the steps;
- once per sheet, what the reader does not need to understand ("You do
  not need to read the Python").

Leave open:

- what the reader will see, when seeing it is the point of the step;
- the conclusion. Ask the question and stop. The closing round and the
  trainer are there for the answer;
- anything a developer works out alone from a file name, a flag name or
  an error message.

Hand over what the reader needs to answer a question: the fact, the file
to look in, or the slide that explains it. A question that the reader
cannot answer with what is on the sheet and the slides is a defect too.

Give a reason when the reader would otherwise wonder why, or would do
the step wrong without it. Give each reason once. A step that is obvious
needs no reason.

## Vocabulary rules

- **B1 words.** No idioms, no irony, no inversion. Technical jargon is
  fine when the audience shares it (subagent, middleware, table test).
  English idioms are the real language barrier: "earned its keep", "off
  the hook", "buys you nothing".
- **No invented words.** Every term on a sheet comes from the slides of
  that session, or it is replaced by a plain phrase.
- **One term per idea, across deck and sheet.** Reuse the word the deck
  introduced ("agent file"), even when a synonym reads more naturally. A
  second word makes people ask whether it is a second thing.
- **Define a term in the step that first needs it**, in a clause, and
  not again.
- **A glossary is a warning sign.** If a sheet needs a word list before
  the tasks, the tasks use words they should not.
- **Explain a course command once in the course**, where it is first
  used. Later sheets just use it.
- **Trainer words stay off the sheet.** A word the trainers use among
  themselves ("lever", "harvest", "greenlight") is replaced by what it
  means to the participant ("where your team starts", "closing round",
  "the coach says your prompt is ready"). The course keeps its own list
  in its style additions.

## Voice

- **Direct address.** "You", "your prompt".
- **Honest and a little dry.** Warmth comes from candor ("Sometimes you
  will be right"), not from idioms or praise.
- **Expect the reader to succeed.** A prediction is a check, and either
  outcome is fine. Never frame a step as if the reader will be wrong.
- **Write only what the reader needs.** A sentence that justifies a
  design choice to the trainer belongs in the speaker notes. A sentence
  that tells a developer what a developer already knows gets cut.
- **Vary.** No sentence shape, sentence opener or stock sentence three
  times in a row, and no stock sentence on every sheet. Uniform text is
  what readers recognise as machine-written, whether the sentences are
  short or long.
- **Use pronouns.** "Claude asks a question first. Answer it." See
  *Self-contained sentences* for the limit.
- **Mix sentence lengths.** A short order is fine: "Commit the change."
  A run of short orders with no reason anywhere reads as a prompt for an
  agent. A run of long sentences that each end in "because ..." reads as
  a machine explaining itself. Split a sentence when it holds two
  actions, or a clause inside a clause.

### The two-tier rule

**Tier 1** is everything the reader acts on: steps, commands,
definitions, checks. It follows every rule in this guide.

**Tier 2** is flavor: an aside, a dry remark, a word of encouragement.
It is B2 at most and always skippable, so it never carries an
instruction. One flavor line per section at most. A sheet with no flavor
at all reads cold, so use the budget.

## Exercise structure

- **Goal.** See *Goal and story*.
- **Start here.** Exercise 1 explains the setup in full: the folder, how
  the workspace behaves, the escape hatch, which files stay as they are,
  and that the trainer leads every closing round. Later sheets say only
  what is new for that exercise.
- **Tasks.** A heading, an intro of at most two sentences with no
  instruction in it, the steps, and a check where one is needed.
- **Steps.** Number what the reader types, clicks or runs. Write what
  the reader has to think about as a question, inside the step or
  between steps. A step is as long as it needs to be, and steps do not
  all have the same build.
- **Each action appears once, in the step that does it.** No command or
  prompt appears before the step that runs it: not in an intro, not in
  an overview, not in *Start here*. People copy a preview.
- **Done when.** End a task with a `**Done when**:` line when the reader
  cannot tell alone that the task is finished. Give one check the reader
  can judge without help (a test passes, a file exists, a count
  matches). Do not list every step again, and leave the line out when
  the last step makes it obvious.
- **Write things down only when they are used.** A prediction is written
  right before its result, and one word is enough. Nothing is written
  "for the closing round".
- **No minutes and no trainer cues.** The `**Duration**` line is the
  only time on a sheet. Per-task minutes and pacing hints live in the
  deck's speaker notes.
- **Every step serves the session goal.** Cut a step that teaches
  something else.
- **Closing round.** One or two sentences that state what the reader
  learned, in the words of the goal. No questions and no homework: the
  trainer leads the discussion with the questions in the speaker notes.
- **Length.** At most 50 words of prose per minute of the box, bonus
  excluded. This is a ceiling and not a target: a sheet that says what
  it needs in fewer words is better. The exercise sets the duration and the words fit inside it.
  When a sheet is over, cut explanation first, then a step, then the
  bonus. Do not make the box longer to fit the words.

### Task headings

A heading says what the task is about, in the words the reader sees on
screen (`/commit`, the guard, the review gate), in one line. It is never
a list of steps ("Run the guard, find the gap, close it"), because
people execute it. It never gives away the result of a prediction
("Finding what the guard misses"), and it is not a question. The form is
free: do not give every heading on a sheet the same grammar.

### Goal and story

- **The goal is what the reader learns.** It opens "You learn ..." and
  names a judgment the reader can use at work, in two or three
  sentences. It does not list steps, and it does not name the field or
  mechanism that carries the lesson. Test: if a participant did every
  step and still did not learn it, the goal is an activity.
- **Each task answers a question.** Name the question in the intro or
  the first step, before the work.
- **Link tasks where a real link exists.** When a task starts from what
  the previous one left open, say so in a sentence. Do not open every
  task with a recap.
- **Predict, then look.** Where a result may surprise, ask for a
  prediction directly before the step that shows it. Not every task
  needs one. The step that shows the result does not say first what
  will happen.
- **Change one thing.** When a task compares two runs, say what stays
  the same and what changes.

### Self-contained sentences

A reader in the middle of a step must not have to search the sheet.

- A pronoun may point at the sentence before it, inside the same step.
  "It", "this" and "that" are how people talk.
- A sentence does not point at another step or task without saying what
  it means: write "the prompt from task 1 (the DELETE endpoint)", never
  "the prompt from before".
- Counts and objects are named. "Write two numbers" fails. "Write down
  how many tool calls and how many cycles you expect" works.
- A code block directly below a step belongs to that step.

## AI-tell ban list

Phrases and patterns that readers recognise as machine-written. When a
reader flags a new one, add it to the course's style additions. The criterion is "did a reader
stumble", and not "did an AI invent it".

| Tell | Write instead |
| --- | --- |
| "that's where the learning lands" | "that's where you learn the most" |
| "let's dive in" / "deep dive" | "let's start" / "a closer look" |
| "here's the thing" / "the magic happens" | delete; start with the point |
| "unlocks" / "unleashes" / "supercharges" | "makes possible" / "speeds up" |
| "leverage" (verb) / "empower" / "elevate" | "use" / "help" / "improve" |
| "seamless" / "robust" / "powerful" / "rich" | name the concrete property |
| "navigate the complexities" / "journey" | "deal with" / "process" |
| "game-changer" / "takes it to the next level" | say what changes |
| "this begs the question" | "this raises the question" |
| "crucially" / "importantly" as openers | delete |
| "doesn't survive first contact with X" | "breaks the first time it meets X" |
| "full contact" / "battle-tested" | say what happened or was tested |
| "X is also a result" on every task | say it once, in exercise 1 |
| "this course command ..." | name the command and use it |

Patterns:

- **The same shape, again.** Every step built as instruction, "because",
  reason. Every task intro built as "Task 1 did X. Now you do Y." Every
  heading in the same grammar.
- **The repeated noun.** "Run the command. The command asks a question.
  Answer the command's question." Use a pronoun.
- **The explained obvious.** Telling a developer what `git diff` shows,
  or that a test run reports passes and failures.
- **The answer after the question.** A question to the reader, followed
  by a sentence that answers it.
- **Symmetrical antithesis.** "X isn't about A, it's about B." Say what
  the thing is. A practical pointer is fine: "run this in your own
  terminal, not in the Claude chat".
- **Adjective triads.** "Clear, concise and actionable." Use one
  concrete word.
- **Ideas as physical objects.** Points that "land", insights that
  "surface". People remember, notice and explain things.
- **Nominalization piles.** "Invites a dense information dump." Name the
  actor and the consequence: "you get pages you will never read".
- **The relentless moral.** Every section ending with its own lesson.
  Some sections may simply end.
- **Combat and sports metaphors.** "First contact", "in the trenches",
  "slam dunk".
- **Aphorisms** more than once per section, or as the main explanation.
  State the point plainly first.

## Examples

The examples come from a course about a coding agent. The register is
what matters, not the subject.

A lead trainer rewrote this task by hand. It is the register to aim for.
Before:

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
> belong?
>
> In this exercise you don't need the coaching command (`/context-coach`);
> gaining insight into the context window is the goal.
>
> Write down the token count of your clean session. You will re-use this
> number in task 4.

The command is named in full, the one reason sits where it is needed,
there is a question the reader has to answer alone, and "this number"
points at the sentence before it.

Over-explained, every sentence with its reason:

> Choose the permission mode for the fix run. In `headless/fix.py`,
> replace `<define-permission-mode>` with the mode that the fix run
> needs: Claude must edit files, and nobody is there to approve an edit.
> The gate has the mode `dontAsk`, which denies every edit, because a
> review only reads. Then commit your change to `fix.py`. The fix script
> refuses to start while you have changes that are not committed, so
> that Claude's fix is the only change in the diff that you read
> afterwards.

The same step with the thinking left to the reader:

> Open `headless/fix.py` and replace `<define-permission-mode>`. Which
> mode fits a run that has to edit files with nobody there to approve?
> The gate uses `dontAsk`, because it only reads. Commit the change:
> `fix.py` won't start with uncommitted work, so the diff you review
> later holds only Claude's fix.

Implication the reader must decode:

> If you didn't ask for proof, the report won't contain any.

Cause and effect spelled out:

> The subagent only sees your prompt, and nothing from your chat. So
> everything it needs, including what proof to show, must be in the
> prompt.

Add a hand-written passage to the course's style additions whenever a
trainer rewrites one. An example steers a writer more than a rule does.

## Slide copy rules

Apply together with the deck conventions (`decks.conventions` in
`course.yml`).

- **Rhythm.** Most slides keep term, example, bold punchline. Roughly
  every fourth or fifth slide breaks it: it ends with a question, a
  plain sentence, or nothing.
- **Ration the epigrams.** About five per deck. The facilitator note can
  carry the punchline, because a spoken line works better than bold text.
- **Verdicts state consequences, not categories.** "You get twenty
  opinions and no priorities", never "vague criteria".
- **Quiz statements sound like a colleague's opinion**, not an exam item.
  A wrong claim should be fun to vote on.
- **Every "it" is named on the slide.** A slide is read at a glance, so
  every "it", "this" or "they" points at something visible on the same
  slide. Some trainers do not use the notes.
- **Slide references on a sheet.** Either say the point in a sentence
  and add the slide title in parentheses, or point at the slide as the
  place to look when the reader has to apply it.
- **Facilitator notes** are free of the flavor budget, but not of the
  ban list: trainers read them aloud.

## Coach output

The coach and verifier skills of a course talk to participants in the
middle of an exercise. Every such skill's `SKILL.md` carries this block, word for word, under the heading *How you talk to
the participant*:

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

The card and check files are close to output: the model repeats their
lines almost word for word, so those lines follow this guide too. A
coach uses the words of the sheet it belongs to.

## Final pass checklist

Run this on every piece before delivering it.

- [ ] Read it aloud. Does it sound like one person talking to another?
      Any sentence shape, opener or stock sentence three times in a row?
- [ ] Can a B1 reader take in each sentence in one read? Any idiom, any
      clause inside a clause?
- [ ] Is every folder, file, command and terminal exact, and does every
      command appear once, in the step that runs it?
- [ ] Where does the reader have to think? Is there at least one such
      place per task, and does the sheet hold what they need to answer?
      Is any question answered in the next sentence?
- [ ] Does any sentence explain what a developer already knows, or give
      a reason nobody would ask for?
- [ ] Does every term come from the slides of this session, and is it
      the same word everywhere?
- [ ] Is the sheet inside 50 words per box minute?
- [ ] Any phrase or pattern from the ban list?
- [ ] Slides: does every "it" point at something visible on the slide?
- [ ] The reader test: a person or a fresh agent who has seen only the
      slides reads the sheet once. A question about language or
      mechanics is a defect. A question about the answer is the
      exercise working.

## Where these rules come from

Short history from the course this guide was written for, so that a rule
is not undone by accident.

- 2026-09-04, lead trainer on session 2: the sheet was written for
  someone who already knew the design. This gave *The reader*,
  *Vocabulary rules* and the hand-written example.
- 2026-10-05, lead trainer: participants copied a previewed prompt, and
  minute marks added nothing. This gave *each action appears once* and
  *no minutes*.
- 2026-11-03, trainer on exercise 1: "Answer it" and "write two numbers"
  left readers hanging. This gave *Self-contained sentences*. The first
  version banned every pronoun that pointed outside its own sentence,
  and sheets filled up with repeated nouns.
- 2026-11-04, lead trainer on session 2: the goal named steps, not what
  people learn. This gave *Goal and story*.
- 2026-12-01, participants and trainer: short orders read "like a prompt
  for an agent", and a sentence limit read "like the AI was limited to a
  certain length". The fix was full sentences with a reason in each.
- 2026-12-04: the full-sentence version drew the same complaints, and a
  participant refused tasks because the sheet "talks to me like I'm an
  agent". Both versions were uniform and both explained too much. This
  rewrite replaces rules about sentence length with the three principles
  at the top.

# What this course adds

## The reader

Many participants are Dutch. They are professional developers: they know
git, a shell, tests, JSON, HTTP and their editor.

## Words this course does not use on a sheet

"lever" (say "where your team starts"), "harvest" (say "closing round"),
"greenlight" (say "the coach says your prompt is ready").

## Start here on exercise 1

Exercise 1 explains the setup in full: the folder, training mode, the
`[Direct]` tag, `just tell me`, why `CLAUDE.md` stays as it is, and that
the trainer leads every closing round. Later sheets say only what is new
for that exercise.

Where the guide says "which session of a tool", this course means which
Claude session.

## AI-tell ban list

When a reader flags a new phrase, add it here. The criterion is "did a
reader stumble", and not "did an AI invent it".

| Tell | Write instead |
| --- | --- |

## Hand-written examples

Add a hand-written passage here whenever a trainer rewrites one. An
example steers a writer more than a rule does.

## Slide copy

Apply the slide copy rules of the guide together with
`slidev/CONVENTIONS.md`.

## Coach output

The coach skills of this course are `/prompt-coach`, `/context-coach`,
`/mcp-coach`, `/parallel-coach`, `/verify-exercise` and `/save-changes`.
Every one carries the block from *Coach output* in the guide, word for
word.

## Where the rules come from

The guide ends with the short history of its rules. The full versions
are in git and in `sessions/`.
