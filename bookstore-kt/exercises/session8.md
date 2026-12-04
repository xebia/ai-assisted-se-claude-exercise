# Exercise 8: A Harness Roadmap for Your Team

**Session**: 8, Bringing It All Together\
**Duration**: 23 minutes, plus a 10-minute closing round\
**Project**: None. You think about one real team that you know well.
You need a text file or a sheet of paper, nothing else.

## Goal

You learn how to decide what your team should improve first in how it
works with coding agents. That is often not the problem that feels
biggest. You leave with a short roadmap and one first step for back at
work.

## Start here

- Pick one real team: the one you work in after this course, or your
  last one. Don't take your whole company, because its teams work in
  different ways.
- Write in a text file or on paper, with the name of the team at the
  top. The notes are yours, and nobody collects them.
- Work alone. Only you know this team.

## Tasks

### 1. What your team has on each layer

The table repeats the five layers of the harness pyramid, with one
question per layer.

| Layer | What belongs here | Question |
| --- | --- | --- |
| 1. Ground rules | The team's own agreements on working with agents | Has the team agreed on:<br>• which coding agent(s) to use<br>• work procedures, like small steps and frequent commits, PR review<br>• you can explain what you commit (no blind commits)<br>• repeated corrections go on a shared list<br>• other rules? |
| 2. Guides | What steers the agent before it acts: `CLAUDE.md` or `AGENTS.md`, specs and plans, MCP servers, skills | Does the agent find your build commands, conventions and specs before it starts? |
| 3. Sensors | What checks the agent after it acts: hooks, tests, quality gates, review | Does the agent hear about a failure before a person finds it? |
| 4. Distribution | How guides and sensors reach every teammate: a plugin or a marketplace | Does a new teammate or project get the required guides and sensors with one install? |
| 5. Proof | How you show that a harness change helped: a number you track, or a benchmark repo | Can you show that last month's harness change helped? |

1. Answer each question for your team, and write the layer with a score
   in your notes:

   - **in place**: the answer is yes for most of the team.
   - **partly**: the answer is yes for some people or some repos, but
     not for most.
   - **missing**: the answer is no for the whole team.

   The score follows your answer to the question. The middle column
   only lists what a layer can hold. A team has tests and PR review,
   and both are listed under sensors. Is that layer in place for them?

   The question for ground rules lists several agreements. With three or
   four of them your team is **in place**, with one or two **partly**.
2. After each score, add a few words on what your team has on that layer
   or lacks there. A score should rest on something you can point at.
   For example: *2. Guides: partly. One repo has a `CLAUDE.md`, the
   other two repos have nothing.*

**Done when**: your notes hold five lines, one per layer, each with a
score and a few words on what your team has or lacks.

### 2. Where your team starts

Five scores don't tell you where to begin. The pyramid slide did: build
from the base up (slide: *A Real Roadmap: One Team's Harness Pyramid*).

1. Read your scores from 1. Ground rules to 5. Proof, and stop at the
   first layer that is not **in place**. **Partly** counts as not in
   place too. Write "start here" after the score of that layer. If all
   five are in place, mark the layer that you trust least.

   Why this layer, and not the one that feels like the biggest problem?
   Think of a team that builds a plugin and has no guides yet. What
   does the plugin install?
2. Under the line that you marked "start here", write one sentence that
   begins with "Why:". It names what goes wrong in your team now because
   this layer is not in place. For example: *Why: the agent starts every
   session without our conventions, so every review repeats the same
   comments.* Write it about your own team. Your teammates will ask what
   work on this layer does for them.

**Done when**: one layer in your notes is marked "start here", and the
"Why:" sentence under it names a problem that your team has now.

### 3. Your roadmap and your first step

Your teammates will also ask what comes after the "start here" layer.
The roadmap answers that with one line per layer, and you add one first
step that you take yourself.

1. Under each of the five layers in your notes, add a line that begins
   with "Next:" and says what your team adds on that layer. Every
   "Next:" line names a file, a repo, a person or a number. Compare it
   with "better docs": who would start on that, and when? A layer that
   is **in place** gets "Next: no change", unless it is your "start
   here" layer. The lines for the layers with a higher number than your
   "start here" layer may be rough, because your team gets to those
   later.
2. Under the "Next:" line of your "start here" layer, add a line that
   begins with "First step:". It says the first thing you do yourself
   back at work. Keep it small enough to fit in one morning, so that it
   still gets done in a busy first week. For ground rules, a first step
   can be a one-page proposal for the next team meeting.

Your notes now look like this example from a payments team:

```
Team: payments

1. Ground rules: in place. We agreed on the coding agent, small commits,
   no blind commits and a shared list of corrections.
   Next: no change.
2. Guides: missing, start here. No repo has a CLAUDE.md or an AGENTS.md.
   Why: the agent starts every session without our conventions, so every
   review repeats the same comments.
   Next: an AGENTS.md in the payments repo, with the build command and
   the two rules we repeat in every review.
   First step: write the AGENTS.md for the payments repo on my first
   morning back.
3. Sensors: partly. One developer has a hook that runs the linter.
   Next: a hook in the payments repo that runs the linter after every edit.
4. Distribution: missing. Everyone copies files by hand.
   Next: a plugin in our team marketplace, owned by Sanne.
5. Proof: missing. We track no number.
   Next: count the PRs that come back from review with changes, for
   three months.
```

**Done when**: every layer in your notes has a "Next:" line that names a
file, a repo, a person or a number, or says "no change", and your "start
here" layer has a first step that fits in one morning.

## Closing round

A team starts at the lowest layer that is not yet in place, also when a
higher layer feels like the bigger problem: every layer needs the layers
below it. Your roadmap gives your team the order of the work, and your
first step is small enough to do in your first week back.
