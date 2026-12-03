# Exercise 8: A Harness Roadmap for Your Team

**Session**: 8, Bringing It All Together\
**Duration**: 23 minutes, plus a 10-minute closing round\
**Project**: None. You think about one real team that you know well.
You need a text file or a sheet of paper, nothing else.

## Goal

You learn how to decide what your team should improve first in how it
works with coding agents. The best place to start can be a different one
than the problem that feels biggest, as you will see. You leave with a
short roadmap and one first step for back at work.

## Start here

- Pick one real team: the team you work in after this course, or your
  last team. Do not take your whole company, because the teams in one
  company work in different ways.
- Write in a text file or on paper, with the name of the team at the
  top. Your notes are for you, and nobody collects them.
- Work alone, because only you know this team.

## Tasks

### 1. Scoring your team on each layer

Before you can decide where your team starts, you need to know what your
team already has. The table repeats the five layers of the harness
pyramid and asks a question about each layer.

| Layer | What belongs here | Question |
| --- | --- | --- |
| 1. Ground rules | The team's own agreements on working with agents | Has the team agreed on:<br>• which coding agent(s) to use<br>• work procedures, like small steps and frequent commits, PR review<br>• you can explain what you commit (no blind commits)<br>• repeated corrections go on a shared list<br>• other rules? |
| 2. Guides | What steers the agent before it acts: `CLAUDE.md` or `AGENTS.md`, specs and plans, MCP servers, skills | Does the agent find your build commands, conventions and specs before it starts? |
| 3. Sensors | What checks the agent after it acts: hooks, tests, quality gates, review | Does the agent hear about a failure before a person finds it? |
| 4. Distribution | How guides and sensors reach every teammate: a plugin or a marketplace | Does a new teammate or project get the required guides and sensors with one install? |
| 5. Proof | How you show that a harness change helped: a number you track, or a benchmark repo | Can you show that last month's harness change helped? |

1. Answer the question of each layer for your team, and write the layer
   with a score in your notes. The middle column only lists what a layer
   can hold, so score a layer by your answer to its question:

   - **in place**: the answer is yes for most of the team.
   - **partly**: the answer is yes for some people or some repos, but
     not for most.
   - **missing**: the answer is no for the whole team.

   The question for ground rules lists several agreements. Score ground
   rules as **in place** when your team has three or four of the listed
   agreements, and as **partly** when your team has one or two.
2. After each score, write a few words on what your team has on that
   layer or lacks there, so that each score rests on something you can
   point at. For example: *2. Guides: partly. One repo has a
   `CLAUDE.md`, the other two repos have nothing.*

**Done when**: your notes hold five lines, one per layer, each with a
score and a few words on what your team has or lacks.

### 2. Finding the layer where your team starts

Your five scores show what your team has, but not where to begin. The
pyramid gives the order: a team builds from the base up, because each
layer needs the layers below it. Guides that the team never agreed on
get ignored, for example.

1. Read your five scores in the order of the pyramid, from 1. Ground
   rules to 5. Proof, and stop at the first layer that is not **in
   place**. A score of **partly** also counts as not in place. Write
   "start here" after the score of that layer, because the layers with a
   higher number need this layer first. If all five layers are in place,
   mark the layer that you trust least.
2. Under the line that you marked "start here", write one sentence that
   begins with "Why:" and names what goes wrong in your team now because
   this layer is not in place. For example: *Why: the agent starts every
   session without our conventions, so every review repeats the same
   comments.* Write about your own team, because your teammates will ask
   what work on this layer does for them.

**Done when**: one layer in your notes is marked "start here", and the
"Why:" sentence under that layer names a problem that your team has now.

### 3. Writing your roadmap and your first step

Your teammates will also ask what comes after the "start here" layer. A
roadmap answers that question with one line per layer on what the team
adds next, and with one first step that you take yourself.

1. Under each of the five layers in your notes, add a line that begins
   with "Next:" and says what your team adds on that layer. Name a file,
   a repo, a person or a number in every "Next:" line, because nobody
   can plan a line like "better docs", which names nothing. For a layer
   that is **in place**, write "Next: no change", unless that layer is
   your "start here" layer. The "Next:" lines for the layers with a
   higher number than your "start here" layer may be rough, because your
   team reaches those layers later.
2. Under the "Next:" line of your "start here" layer, add a line that
   begins with "First step:" and says the first thing you do yourself
   back at work. Choose a first step that fits in one morning, because a
   step of that size still gets done in a busy first week. For ground
   rules, a first step can be a one-page proposal for the next team
   meeting.

Your notes now have the shape of this example from a payments team:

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

The place to start is the lowest layer that is not yet in place, because
every layer needs the layers below it, even when a higher layer feels
like the bigger problem. Your roadmap gives your team the order of the
work, and your first step is small enough to do in your first week back.

The trainer leads this round with questions for the whole group, so you
prepare nothing.
