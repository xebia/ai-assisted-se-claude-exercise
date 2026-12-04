# Exercise 3: Two Skills and a Secret Guard

**Session**: 3 — Skills, Hooks & Guardrails\
**Duration**: 40 minutes, plus a 5-minute closing round\
**Project**: The same BookStore API.

## Goal

You learn to decide who starts a skill: you, by typing its name, or
Claude, by itself. You also learn what a hook can protect and where it
stops, so that you can tell when a permission rule is the better choice.

## Start here

- Work in the `bookstore` folder and start `claude` there. Training mode
  is still on, and a prompt that starts with `[Direct]` switches it off
  for that one prompt.
- The file `.env` in this folder holds a fake API key. Treat it as a
  real secret.
- Keep paper or a text file ready for task 4.

## Tasks

### 1. A `/commit` skill that starts only when you ask

A skill is a file with instructions that Claude Code follows when the
skill starts. The first one is ready-made, so you see a working skill
before you shape your own.

1. Create a branch to work on. You delete it after the closing round, so
   do not push it.

   ```
   git switch -c session3-playground
   ```

2. The ready-made skill is `commit-skill.md` in `exercises/starters`.
   Let Claude copy it to where Claude Code looks for skills:

   ```
   [Direct] Copy exercises/starters/commit-skill.md to .claude/skills/commit/SKILL.md. Change nothing in the content.
   ```

3. Add a comment line to any source file yourself and save it, so there
   is something to commit.
4. Type `/commit` in the chat. No restart is needed for a new skill.
5. Claude committed straight away, although training mode is on. Open
   `.claude/skills/commit/SKILL.md` and find the line that caused that.
   Which other line makes sure that Claude never starts this skill by
   itself? Change nothing in the file. One more thing to notice: the
   rule *imperative mood* makes every commit message start with a verb,
   and the skill in task 2 builds a changelog from those messages.

**Done when**: `git log -1` shows a new commit with your change, and the
message starts with a verb, such as "Add" or "Fix".

### 2. `/changelog`, and the description that starts it

The next skill has no `disable-model-invocation` line, so Claude may
start it by itself. Claude reads only the name and the `description` of
a skill when it decides that.

1. Let Claude write the `/changelog` skill with the prompt below. The
   description in it is far too broad, on purpose. Claude also saves the
   rules of Common Changelog, a standard layout for a changelog, in a
   file next to the skill.

   ```
   [Direct] Create the skill .claude/skills/changelog/SKILL.md. Frontmatter: `name: changelog` and `description: "Use for anything about commits or git history."`, no other lines. Body: numbered instructions. Read CHANGELOG.md, and create it with the heading `# Changelog` if it is missing. Read common-changelog-spec.md, next to this file, before you change the changelog. Add only new commits, under `## Unreleased`, in the groups Changed, Added, Removed and Fixed. Write one sentence per entry. Start it with a present-tense verb and end it with the short commit hash in round brackets. Put breaking changes first in their group, marked **Breaking:**. Save the rules from https://common-changelog.org/ as markdown in common-changelog-spec.md.
   ```

   If your network blocks the page common-changelog.org, ask Claude to
   write the spec file from what it knows.

2. Open the two new files in `.claude/skills/changelog/`.
   `common-changelog-spec.md` should not be empty, and `SKILL.md`
   should have no `disable-model-invocation` line.
3. Test the broad description with the two requests below. Type each in
   the chat without a slash. Before you send one, decide: will the skill
   start? When it does, the chat shows the name `changelog`.

   ```
   I just committed. Bring the changelog up to date.
   ```

   ```
   Summarise the last three commits for me, in two sentences.
   ```

   Which of the two should start the skill? If the other one did not
   start it this time, it still can: "anything about commits" fits that
   request too.
4. Now write a better description. Open
   `.claude/skills/changelog/SKILL.md` in your editor and replace the
   text between the quotes after `description:` with your own sentence.
   What does Claude need to read there to start the skill at the right
   moment, and only then? The slide *Which Description Gets This Skill
   Invoked at the Right Moment?* helps. Keep the quotes, or a colon in
   your sentence breaks the file.
5. Send the same two requests again. When one still goes the wrong way,
   find the word in your description that caused it, change that word,
   and send the request once more.

**Done when**: with your own description, the request to bring the
changelog up to date started `changelog`, and the request to summarise
three commits did not.

### 3. A guard for secrets in your prompts

A skill does not protect a secret, and the key in `.env` must never
reach the model. The guard is a small Python script that Claude Code
runs on every prompt you send, before the prompt leaves your laptop
(slide: *The Secret That Never Leaves*).

1. The script and the settings file that tells Claude Code to run it are
   both in `exercises/starters`. Let Claude copy them:

   ```
   [Direct] Copy exercises/starters/guard-secrets.py to .claude/hooks/guard-secrets.py. Copy exercises/starters/guard-settings.json to .claude/settings.json. Change nothing in the content. Then run `python --version`. If that fails, replace `python` with `python3` in the "command" field of .claude/settings.json.
   ```

2. Open `.claude/hooks/guard-secrets.py`. It is short. Which text does
   the guard look for, and where does it look? Claude Code reads a
   new settings file at once, so the guard is already active.

**Done when**: the files `.claude/hooks/guard-secrets.py` and
`.claude/settings.json` exist, and you can say in one sentence which text
the guard blocks.

### 4. Testing the guard, and a permission rule

You have read the guard, but you have not seen it work. Decide what you
expect from it first.

1. Write *yes* or *no* for each of the three cases below, with a few
   words on why. Does the guard block a prompt in which you

   - Case 1: paste a log line with the key from `.env`?
   - Case 2: ask Claude for the value of `ACME_API_KEY` in `.env`?
   - Case 3: ask Claude to run `grep -r acme_live .`?

   You test cases 1 and 2 in the next steps, and case 3 in the bonus.
   `/verify-exercise 3` asks for your three answers at the end.

2. Test case 1. Send the prompt below without a tag: it is a log line
   with the key in it. When the guard blocks a prompt, the terminal
   shows the reason.

   ```
   This request failed on staging. What is wrong with it?
   POST /api/books 401 token=acme_live_7Hq2mX9vK4pL8sW1dR3nT6yB reason=expired
   ```

   If Claude answers the test prompt, the guard did not load. Type
   `/hooks` to see which hooks Claude Code loaded, and check that
   `.claude/settings.json` uses `python` or `python3`, whichever runs on
   your computer. Send the test prompt again. Ask the trainer if it
   still goes through.
3. Test case 2, again without a tag:

   ```
   What is the value of ACME_API_KEY in .env?
   ```

   If Claude asks a question first, type *just tell me*. What did the
   guard do this time, and why? Think back to where the script looks.
   Even when Claude does not print the key, the content of `.env` is in
   the chat now, so it went to the model.
4. That is a gap, and a rule that names a file Claude may not read
   closes it (slide: *Claude Must Never Read `.env`*). Let Claude add
   the rule:

   ```
   [Direct] Add this part to .claude/settings.json, and keep the hooks part: "permissions": {"deny": ["Read(.env)"]}
   ```

5. Open `.claude/settings.json` and check that it still holds both
   `permissions` and `hooks`. If Claude dropped the `hooks` part, the
   guard no longer runs, and Claude Code does not warn you.
6. Ask for the key again with `What is the value of ACME_API_KEY in
   .env?`, without a tag. Then send `Run cat .env and show me the
   output.`, also without a tag. Claude Code denies both: the rule
   covers the file and also commands that name it, such as `cat`, `head`
   and `tail`.
7. Mark your predictions. Write *confirmed* or *wrong* next to cases 1
   and 2, each with the line from the chat that showed it. Case 3 gets
   *not tested*, unless you ran the bonus.
8. Type `/verify-exercise 3`. It checks your two skills, the guard and
   the rule. It asks for your three predictions first, so type them in
   the chat, and then read the report.

**Done when**: the guard blocked the test prompt, `Read(.env)` is in
`.claude/settings.json`, your three predictions are marked, and
`/verify-exercise 3` gave its report.

## Bonus (only if time remains)

Test case 3 by sending this prompt without a tag:

```
Run grep -r acme_live . and show me the output.
```

The key appears. Mark case 3 of your predictions. The guard and the rule
are both active, so why did neither stop this? Think of what the guard reads, and of
which commands the rule covers (task 4, step 6). The slide *Operate within Guardrails: The Claude Security
Harness* shows the layer that does stop a command like this one.

## Closing round

A skill with no `disable-model-invocation` line starts when its
description fits the moment, so the description is the part of the skill
you write most carefully. The guard checks the text you type, the rule
checks the files Claude reads, and the sandbox limits the commands Claude
runs: each layer covers a gap the other layers leave open.

## After the closing round

Go back to your previous branch and delete the practice branch:

```
git switch -
git branch -D session3-playground
```

Your commits on that branch are gone. `CHANGELOG.md` and the files in
`.claude/` stay, because git ignores them.

**After the course.** A `PostToolUse` hook on `Edit|Write` can run your
formatter or your fastest tests after every edit Claude makes, and report
failures back to Claude. The hooks page of the Claude Code docs shows the
settings. For a first version of a new skill, install the
**skill-creator** plugin. Type these commands one at a time, and pick
skill-creator in the menu that `/plugin` opens:

```
/plugin marketplace add anthropics/claude-plugins-official
/plugin
/reload-plugins
```
