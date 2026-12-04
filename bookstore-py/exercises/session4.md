# Exercise 4: An MCP Server and a Subagent

**Session**: 4 — MCP Servers & External Tools\
**Duration**: 33 minutes, plus a 5-minute closing round\
**Project**: The same BookStore API.

## Goal

You learn when Claude needs a real connection to a system, instead of
working out an answer from the code, and how to give Claude that
connection with an MCP server. You also learn to hand a job that comes
back again and again to a subagent that starts at the right moment and
gets only the tools it needs.

## Start here

- You need two terminals, both in the `bookstore` folder. Each task says
  which one it uses.
- Training mode is still on. Copy the prompts that start with `[Direct]`
  exactly.

## Tasks

### 1. A database question, with only the code

The BookStore app keeps its books, authors and reviews in the database
file `store.db`. Claude has no connection to that database yet, only the
source code.

1. Start `claude` in the first terminal. Before you ask anything, let
   Claude add a deny rule, so that it cannot open `store.db` with the
   `sqlite3` command (slide: *MCP Permissions: Allow, Ask, Deny*).

   ```
   [Direct] Add the rule Bash(sqlite3 *) to the deny list under permissions in .claude/settings.json. Keep everything else in that file. Create the file if it does not exist.
   ```

2. Now ask about the data in the database.

   ```
   [Direct] How many books are in the bookstore database? Which author has the most books? Write a SQL query that returns all books with their author name and average rating, sorted by rating, highest first.
   ```

3. Read the answer. Where does Claude say the numbers come from, and how
   sure is it about them? Leave this session open: in task 3 you put a
   new answer next to this one.

### 2. An MCP server for the database

Claude needs a tool that reads `store.db`. The course package has a
small MCP server with two such tools, `mcp-sqlite/server.py`. You do not
need to read the Python.

1. Open a second terminal in the `bookstore` folder, and do not start
   Claude in it yet. If the folder has no file `store.db`, run
   `python3 main.py`, wait for the line `listening on :8080`, and stop the app
   with Ctrl+C. The app creates the database the first time it runs.

2. Register the server. Run this in the second terminal, on one line:

   ```
   claude mcp add --scope project sqlite-bookstore -- uv run mcp-sqlite/server.py store.db
   ```

   Everything after `--` is the command that starts the server, and `uv`
   runs the Python file. With `--scope project`, Claude Code saves that
   command in `.mcp.json` in the `bookstore` folder (slide: *Configuring
   an MCP Server*).

3. Start `claude` in the second terminal. It asks whether it may use the
   server from `.mcp.json`. In a project that you cloned from someone
   else, what could that file do on your computer? You registered this
   server yourself, so approve it.

4. Type `/mcp`. The server `sqlite-bookstore` should show as connected.

If you answered no to the approval question, type `/exit`, run
`claude mcp reset-project-choices`, and start `claude` again. Claude
Code then asks once more.

If `/mcp` shows `sqlite-bookstore` as failed, type `/exit` and run the
server's own command, `uv run mcp-sqlite/server.py store.db`, in the
terminal to see the error. When the error says that `uv` is missing, run
`claude mcp remove sqlite-bookstore` and register the server again with
`python3` (on Windows: `python`) in place of `uv run`:

```
claude mcp add --scope project sqlite-bookstore -- python3 mcp-sqlite/server.py store.db
```

### 3. The same question, with the connection

The first terminal still shows the answer that Claude worked out from the
code. The second terminal gets the same prompt, and only the MCP server
is new.

1. Predict first. One word per question is enough.

   - Question A: will the number of books be the same as in the first
     terminal?
   - Question B: will the author with the most books be the same as in
     the first terminal?

2. Paste the same prompt into the chat in the second terminal:

   ```
   [Direct] How many books are in the bookstore database? Which author has the most books? Write a SQL query that returns all books with their author name and average rating, sorted by rating, highest first.
   ```

   Claude Code asks before it runs a tool of the server for the first
   time. Answer yes: both tools only read.

3. Put the two terminals next to each other. Compare the answer in the
   first terminal with the answer in the second terminal: the number of
   books, the author, and what Claude says about where its answer comes
   from. The app filled the database from its own code the first time it
   ran. So when would the two answers differ? And if they are equal
   here, which one would you rely on in a project at work?

**Done when**: the chat in the second terminal shows tool calls to
`sqlite-bookstore`.

### 4. A subagent that starts by itself and cannot change code

The MCP server can read the database and nothing more, so Claude got
only the rights that the job needs. An agent file does the same for a
subagent, and it also says when Claude hands the job over. You stay in
the second terminal.

1. Let Claude copy a ready-made agent file for a security check of the
   BookStore code. The instructions for the check are already in it. You
   only rewrite two of the lines at the top of the file.

   ```
   [Direct] Copy exercises/starters/security-auditor.md to .claude/agents/security-auditor.md. Change nothing in the content.
   ```

2. Open `.claude/agents/security-auditor.md` in your editor and find the
   text after `description:`. Claude reads only the description when it
   decides whether to start an agent. Next week a colleague adds a new
   handler and never mentions security: would `Reviews code for security
   issues.` start the agent? Rewrite it. Say in your own words what the
   agent checks and when to use the agent: what a user might ask for,
   and which change in the code should start it (slide: *Which Subagent
   Description Invokes Reliably?*). Keep the quotes around your text, or
   a colon in your sentence breaks the file. If you want feedback, save
   the file and type `/mcp-coach 4`. It asks you one question about your
   description.

3. Rewrite the `tools:` line in the same file. It gives the agent
   `Read, Edit, Write, Bash`, but an agent that only checks code must
   never change code. The instructions lower in the file already say *Do
   not modify any file*. Why is that not enough? (slide: *Ad Hoc
   Subagent vs. Agent File*) List only the tools that the agent needs to
   find and read files, separated by commas. The slide *An Agent File
   Encodes a Task* shows the tool names. Save the file.

4. Type `/exit` and start `claude` again in the second terminal: Claude
   Code loads agent files only when a session starts. The audit prompt
   below leaves out the name of the agent, so it tests whether your
   description starts the agent. When it does, the chat shows the name
   `security-auditor`.

   ```
   [Direct] Do a security audit of the bookstore API. Save the full report, exactly as it was produced, to docs/security-audit.md.
   ```

5. Open `docs/security-audit.md` and look near the top for the line
   `**Audited by**: security-auditor`. The agent file tells the agent to
   start its report with that line, so it shows who did the audit.

6. Type `/verify-exercise 4` in the chat. It checks the deny rule, the
   server, your agent file and the audit report, and asks whether Claude
   started `security-auditor` by itself. Answer *no* if your prompt had
   to name the agent.

If the `Audited by` line is missing, Claude did the audit itself, and
your description did not start the agent. Change your description, type
`/exit`, start `claude`, and paste the audit prompt again. After two
more tries, add the sentence *Use the security-auditor agent.* to the end of
the audit prompt, so that you still get a report from the agent.

**Done when**: `docs/security-audit.md` holds the `Audited by` line, and
the `tools:` line names no tool that can change a file.

## Bonus (only if time remains)

The folder `bookstore-plugin` in the `bookstore` folder holds what you
built in sessions 3 and 4 as one plugin: the skills, the hook, the agent
and the MCP server (slide: *Plugins: Bundling It All Together*). Type
`/exit` and start Claude with `claude --plugin-dir bookstore-plugin`.
`/help` then lists the plugin's skills, such as
`/bookstore-plugin:commit`, next to your own `/commit`.

## Closing round

Claude can work out a lot from the code, but only a connection to the
real system shows what the system holds right now. An MCP server is that
connection. An agent file turns a job that comes back again and again
into a subagent for your whole team: the description decides when Claude
hands over the job, and the `tools:` line limits what the subagent may
do.
