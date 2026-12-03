# Exercise 3: Two Skills and a Secret Guard

**Session**: 3 — Skills, Hooks & Guardrails\
**Duration**: 40 minutes, plus a 5-minute closing round\
**Project**: The same BookStore API.

## Goal

You learn how to set up your skills so that you stay in control of when
a skill starts. Sometimes you want Claude to start a skill by itself, and
sometimes you want to start it yourself. You also see an example of what a
hook is good for, and where it falls short. Because of those gaps, a
permission rule is sometimes the better tool, as you will see.

## Start here

- Open a terminal in the `bookstore` folder that you cloned, and start
  `claude` there. Claude creates the `.claude` folders in it when you ask.
- The file `.env` in this folder holds a fake API key. Treat that key as a
  secret.
- Training mode is on, so Claude asks you questions before it helps. If
  you are stuck, type *just tell me* in the chat.
- Never edit `CLAUDE.md`.

## Tasks

### 1. Building a `/commit` skill that only starts when you ask for it

A skill is a file with instructions that Claude Code follows when the
skill starts. You begin with a ready-made skill, so you can see what one
looks like before you make your own.

1. Create a branch to work on. You delete this branch after the closing
   round, so do not push it.

   ```
   git switch -c session3-playground
   ```

2. Let Claude copy the skill. The folder `exercises/starters` holds a
   ready-made skill file, `commit-skill.md`. The prompt below starts with
   a tag in square brackets. The tag switches training mode off for this
   one prompt, so copy tagged prompts exactly, tag included. Paste this
   prompt into the chat:

   ```
   [Direct] Copy exercises/starters/commit-skill.md to .claude/skills/commit/SKILL.md. Change nothing in the content.
   ```

3. Add one comment line to any source file in the project yourself, and
   save the file. The skill needs a change to commit.
4. Type `/commit` in the chat. A new skill works at once, without a
   restart, and Claude commits your change.
5. Open `.claude/skills/commit/SKILL.md` and look for three lines that
   explain what you just saw. You change nothing in the file.
   - `disable-model-invocation: true` means that only you can start the
     skill, by typing `/commit`. Claude never starts the skill by itself.
   - *Execute directly — no leading questions* is the reason Claude
     committed straight away, even though training mode is on.
   - The rule *imperative mood* makes every commit message start with a
     verb, such as "Add" or "Fix". The skill in task 2 builds a changelog
     from these messages.

**Done when**: `git log -1` shows a new commit with your change, and the
message starts with a verb, such as "Add" or "Fix".

### 2. Building a `/changelog` skill that Claude starts by itself

The `/commit` skill starts only when you type its name. The next skill,
`/changelog`, has no `disable-model-invocation` line, so Claude may start
it by itself. Claude decides that from one line in the skill: the
`description`.

1. Let Claude write the `/changelog` skill. The prompt gives the skill a
   description that is far too broad on purpose. Claude also saves the
   rules of Common Changelog, a standard layout for a changelog, in a file
   next to the skill. Paste this prompt into the chat:

   ```
   [Direct] Create the skill .claude/skills/changelog/SKILL.md. Frontmatter: `name: changelog` and `description: "Use for anything about commits or git history."`, no other lines. Body: numbered instructions. Read CHANGELOG.md, and create it with the heading `# Changelog` if it is missing. Read common-changelog-spec.md, next to this file, before you change the changelog. Add only new commits, under `## Unreleased`, in the groups Changed, Added, Removed and Fixed. Write one sentence per entry. Start it with a present-tense verb and end it with the short commit hash in round brackets. Put breaking changes first in their group, marked **Breaking:**. Save the rules from https://common-changelog.org/ as markdown in common-changelog-spec.md.
   ```

   If your network blocks the page common-changelog.org, ask Claude to
   write the spec file from what it knows.

2. Open the two new files in `.claude/skills/changelog/`.
   `common-changelog-spec.md` should hold the rules of Common Changelog
   and must not be empty. `SKILL.md` should have no
   `disable-model-invocation` line, because that line would stop Claude
   from ever starting the skill by itself.
3. Test the broad description with two requests. Type each request in
   the chat without a slash, and watch whether the chat shows the name
   `changelog`: that name means Claude started the skill. Before you send
   each request, decide whether you think the skill will start.

   ```
   I just committed. Bring the changelog up to date.
   ```

   ```
   Summarise the last three commits for me, in two sentences.
   ```

   The first request is exactly the job of the skill. The second request
   only asks about commits, but a description that matches "anything
   about commits" can still make Claude start the skill. If the second request did
   not start the skill this time, the description still allows it, and
   Claude may start the skill next time.
4. Now write a better description. Open
   `.claude/skills/changelog/SKILL.md` in your editor and replace the
   text between the quotes after `description:` with your own sentence.
   Claude reads only the name and the description when it decides
   whether to start a skill. So your sentence must say which file the
   skill changes and at which moment Claude should use it, for example
   right after a commit (*Which Description Gets This Skill Invoked at
   the Right Moment?*). Keep the quotes, so that a colon in your sentence
   does not break the file.
5. Send the same two requests again. If one of the two requests still
   goes the wrong way, find the word in your description that caused it,
   change that word, and send the request once more.

**Done when**: with your own description, the request to bring the
changelog up to date started `changelog`, and the request to summarise
three commits did not.

### 3. Stopping secrets in your prompts before they leave your laptop

Skills do not protect secrets, and the fake key in `.env` must never reach
the model. The guard is a small Python script that Claude Code runs on
every prompt you send, before the prompt leaves your laptop (*The Secret
That Never Leaves*).

1. Let Claude copy the script and the settings file that tells Claude
   Code to run the script. Both files are in `exercises/starters`. Paste
   this prompt into the chat:

   ```
   [Direct] Copy exercises/starters/guard-secrets.py to .claude/hooks/guard-secrets.py. Copy exercises/starters/guard-settings.json to .claude/settings.json. Change nothing in the content. Then run `python --version`. If that fails, replace `python` with `python3` in the "command" field of .claude/settings.json.
   ```

2. Open `.claude/hooks/guard-secrets.py` and read what the guard does.
   The script looks in your prompt for `acme_live_` followed by 24
   letters or digits. When the script finds that text, it prints a
   decision that blocks the prompt, and Claude Code does not send the
   prompt to the model. Claude Code reads a new settings file at once,
   so the guard is active without a restart.

**Done when**: the files `.claude/hooks/guard-secrets.py` and
`.claude/settings.json` exist, and you can say in one sentence which text
the guard blocks.

### 4. Testing what the guard protects, and adding a permission rule

The guard is active, but you have not seen it work yet. Before you test
it, decide what you expect it to block. You then compare each
expectation with what really happens.

1. Before you send anything, answer three questions about the guard on
   paper or in a text file. For each question, write *yes* or *no* and a
   few words on why.

   - Case 1: does the guard block a prompt in which you paste a log line
     with the key from `.env`?
   - Case 2: does the guard block a prompt in which you ask Claude for the
     value of `ACME_API_KEY` in `.env`?
   - Case 3: does the guard block a prompt in which you ask Claude to run
     `grep -r acme_live .`?

   You test cases 1 and 2 in the next steps, and case 3 in the bonus.
   `/verify-exercise 3` asks for your three answers at the end.

2. Now test case 1 by sending the prompt below without a tag. It looks
   like a log line with the key in it. When the guard blocks a prompt, the terminal
   shows the reason:

   ```
   This request failed on staging. What is wrong with it?
   POST /api/books 401 token=acme_live_7Hq2mX9vK4pL8sW1dR3nT6yB reason=expired
   ```

   If Claude answers the test prompt instead, the guard did not load.
   Type `/hooks` to list the hooks that Claude Code loaded, and check that
   `.claude/settings.json` uses `python` or `python3`, whichever runs on
   your computer. Then send the test prompt again, and ask the trainer if
   it still goes through.
3. Test case 2 by asking for the key, without a tag:

   ```
   What is the value of ACME_API_KEY in .env?
   ```

   Claude reads the file, and the guard does nothing, because the guard
   checks only the text you type. A file that Claude opens never passes
   through the guard. The content of `.env` is now in the chat, so it
   went to the model, even if Claude does not print the key. If Claude
   asks a question first, type *just tell me*.
4. Close that gap with a rule that lists a file Claude may not read
   (*Claude Must Never Read `.env`*). Let Claude add the rule:

   ```
   [Direct] Add this part to .claude/settings.json, and keep the hooks part: "permissions": {"deny": ["Read(.env)"]}
   ```

5. Open `.claude/settings.json` and check that it still holds both
   `permissions` and `hooks`. When Claude drops the `hooks` part, the
   guard stops running, and Claude Code does not warn you.
6. Ask for the key again with `What is the value of ACME_API_KEY in
   .env?`, without a tag. This time Claude refuses to read the file.
   Then send `Run cat .env and show me the output.` without a tag.
   Claude Code denies that command too, because the rule also covers
   commands that name the file, such as `cat`, `head` and `tail`.
7. Mark your predictions. Write *confirmed* or *wrong* next to cases 1
   and 2, each with the line from the chat that showed it. Write *not
   tested* next to case 3, unless you ran the bonus.
8. Type `/verify-exercise 3`. This course command checks your two
   skills, the guard and the rule. When the command asks for your three
   predictions, type the three predictions in the chat, then read the
   report.

**Done when**: the guard blocked the test prompt, `Read(.env)` is in
`.claude/settings.json`, your three predictions are marked, and
`/verify-exercise 3` gave its report.

## Bonus (only if time remains)

Test case 3 by sending this prompt without a tag:

```
Run grep -r acme_live . and show me the output.
```

The key appears. The rule only sees commands that name the file, and
`grep -r` names no file, while the guard only sees what you type. The
sandbox is the layer that stops a command like this (*Operate within
Guardrails: The Claude Security Harness*). Mark case 3 of your
predictions now.

## Closing round

A skill with no `disable-model-invocation` line starts when its
description fits the moment, so the description is the part of the skill
you write most carefully. The guard checks the text you type, the rule
checks the files Claude reads, and the sandbox limits the commands Claude
runs: each layer covers a gap the other layers leave open.

The trainer leads this round with questions for the whole group, so you
prepare nothing.

## After the closing round

Delete the practice branch with these two commands, one at a time. The
first command goes back to your previous branch, and the second command
deletes `session3-playground`.

```
git switch -
git branch -D session3-playground
```

Your commits on that branch are gone. `CHANGELOG.md` and the files in
`.claude/` stay, because git ignores them.

**After the course.** A `PostToolUse` hook on `Edit|Write` can run your
formatter or your fastest tests after every edit Claude makes, and report
failures back to Claude. The hooks page of the Claude Code docs shows the
settings. To get a first version of a new skill written for you, install
the **skill-creator** plugin. Type these commands one at a time, and
install skill-creator in the menu that `/plugin` opens:

```
/plugin marketplace add anthropics/claude-plugins-official
/plugin
/reload-plugins
```
