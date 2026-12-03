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

- You use two terminals, each opened in the `bookstore` folder that you
  cloned. Every task says which terminal it uses.
- Training mode is on, so Claude asks you questions before it helps. If
  you are stuck, type *just tell me* in the chat.
- Never edit `CLAUDE.md`, because that file holds training mode.

## Tasks

### 1. Asking Claude a database question while it has only the code

The BookStore app keeps its books, authors and reviews in the database
file `store.db`. Claude has no connection to that database yet, so you
first see what Claude answers from the source code alone.

1. Open the first terminal in the `bookstore` folder and start `claude`.
   First let Claude add a deny rule that makes Claude Code block every
   `sqlite3` command, so Claude cannot open `store.db` by itself (*MCP
   Permissions: Allow, Ask, Deny*). The prompt starts with a tag in
   square brackets, which switches training mode off for that one
   prompt, so copy tagged prompts exactly. Paste this prompt into the
   chat:

   ```
   [Direct] Add the rule Bash(sqlite3 *) to the deny list under permissions in .claude/settings.json. Keep everything else in that file. Create the file if it does not exist.
   ```

2. Now ask Claude about the data in the database. Paste this prompt into
   the chat:

   ```
   [Direct] How many books are in the bookstore database? Which author has the most books? Write a SQL query that returns all books with their author name and average rating, sorted by rating, highest first.
   ```

3. Read the answer and look for the sentence in which Claude says where
   its answer comes from. Leave this Claude session open, because in
   task 3 you compare a new answer with the answer on this screen.

**Done when**: `.claude/settings.json` holds `Bash(sqlite3 *)` in its
deny list, and Claude's answer about the books is on screen in the first
terminal.

### 2. Connecting Claude to the database with an MCP server

Claude answered from the code because it has no tool that reads
`store.db`. The course package holds a small MCP server with two such
tools, in the file `mcp-sqlite/server.py`, and in this task you tell
Claude Code how to start that server.

1. Open a second terminal in the `bookstore` folder and do not start
   Claude in it yet, because steps 1 and 2 use shell commands. If the
   folder holds no file `store.db`, run `python3 main.py`, wait for the line
   `listening on :8080`, and stop the app with Ctrl+C: the app creates
   the database the first time it runs.

2. Register the server by running this command in the second terminal,
   on one line:

   ```
   claude mcp add --scope project sqlite-bookstore -- uv run mcp-sqlite/server.py store.db
   ```

   The part after `--` is the command that starts the server, and `uv`
   in that command runs the Python file. Because of `--scope project`,
   Claude Code saves the command in the file `.mcp.json` in the
   `bookstore` folder (*Configuring an MCP Server*).

3. Start `claude` in the second terminal. Claude Code asks whether it
   may use the server from `.mcp.json`, because a project file can start
   any program on your computer. Approve the server.

4. Type `/mcp` in the new session to list the MCP servers and their
   state. The server `sqlite-bookstore` should show as connected.

If you answered no to the approval question, type `/exit`, run
`claude mcp reset-project-choices`, and start `claude` again, so that
Claude Code asks once more.

If `/mcp` shows `sqlite-bookstore` as failed, type `/exit` and run
`uv run mcp-sqlite/server.py store.db` in the terminal, because the
server's own command shows the error. When the error says that `uv` is
missing, run `claude mcp remove sqlite-bookstore` and register the server
again with `python3` (on Windows: `python`) in place of `uv run`:

```
claude mcp add --scope project sqlite-bookstore -- python3 mcp-sqlite/server.py store.db
```

**Done when**: `/mcp` in the second terminal shows `sqlite-bookstore` as
connected.

### 3. Asking the same question again to see what the connection changes

The first terminal still shows the answer that Claude worked out from the
code. Now you send the same prompt in the second terminal, where Claude
has the MCP server. Only the connection to the database is new.

1. Before you send anything, decide what you expect for two questions.
   One word per question is enough.

   - Question A: will the number of books be the same as in the first
     terminal?
   - Question B: will the author with the most books be the same as in
     the first terminal?

2. Now test questions A and B by pasting the same prompt into the chat
   in the second terminal:

   ```
   [Direct] How many books are in the bookstore database? Which author has the most books? Write a SQL query that returns all books with their author name and average rating, sorted by rating, highest first.
   ```

   The chat shows each tool call with the server name `sqlite-bookstore`.
   Claude Code asks you before it runs a tool of the server for the
   first time. Answer yes, because the two tools of this server only
   read.

3. Put the two terminals next to each other and compare the number of
   books, the author, and what Claude says about where its answer comes
   from. If the two answers are equal, the database still holds the rows
   that the code put in when the app first started. With the server,
   Claude read the rows itself and no longer depends on the code being
   right.

**Done when**: the chat in the second terminal shows tool calls to
`sqlite-bookstore`, and you compared the two answers about the books.

### 4. Building a `security-auditor` subagent that starts by itself and cannot change code

The MCP server can read the database and nothing more, so Claude got
only the rights that the job needs. An agent file does the same for a
subagent: the file says when Claude hands a job to the subagent, and
which tools the subagent may use. You stay in the second terminal.

1. Let Claude copy a ready-made agent file for a security check of the
   BookStore code. The file already holds the instructions for the
   check, so you only rewrite two lines at the top. Paste this prompt
   into the chat:

   ```
   [Direct] Copy exercises/starters/security-auditor.md to .claude/agents/security-auditor.md. Change nothing in the content.
   ```

2. Open `.claude/agents/security-auditor.md` in your editor and rewrite
   the text after `description:`. The file says `Reviews code for
   security issues.`, which names the job but never says when to use the
   agent. Claude reads only the description when it decides whether to
   start an agent. So write in your own words what the agent checks,
   what a user might ask for, and which change in the code should start
   the agent (*Which Subagent Description Invokes Reliably?*). Keep the
   quotes around your text, so that a colon in your sentence does not
   break the file. If you want feedback on your description, save the
   file and type `/mcp-coach 4`, a course command that asks you one
   question about your description.

3. In the same file, rewrite the `tools:` line. The file gives the agent
   `Read, Edit, Write, Bash`, but an agent that only checks code must
   never change code. List only the tools that the agent needs to find
   and read files, separated by commas, as on the slide *An Agent File
   Encodes a Task*. Claude Code enforces the `tools:` line, so the agent
   cannot use a tool that you leave out. Save the file.

4. Type `/exit` and start `claude` again in the second terminal, because
   Claude Code loads agent files only when a session starts. The prompt
   below leaves out the name of the agent on purpose, so that you test
   whether your description starts the agent. When Claude starts the
   agent, the chat shows the name `security-auditor`. Paste this prompt
   into the chat:

   ```
   [Direct] Do a security audit of the bookstore API. Save the full report, exactly as it was produced, to docs/security-audit.md.
   ```

5. Open `docs/security-audit.md` and look near the top for the line
   `**Audited by**: security-auditor`. The agent file tells the agent to
   start its report with that line, so the line shows that the agent did
   the audit.

6. Type `/verify-exercise 4` in the chat. This course command checks
   the deny rule, the server, your agent file and the audit report, and
   asks you whether Claude started `security-auditor` by itself. Answer
   *no* if your prompt had to name the agent, because that answer is
   also a result.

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
and the MCP server (*Plugins: Bundling It All Together*). Type `/exit`
and start Claude with `claude --plugin-dir bookstore-plugin`. Then type
`/help` to see the plugin's skills, such as `/bookstore-plugin:commit`,
next to your own `/commit`.

## Closing round

Claude can work out a lot from the code, but only a connection to the
real system shows what the system holds right now. An MCP server is that
connection. An agent file turns a job that comes back again and again
into a subagent for your whole team: the description decides when Claude
hands over the job, and the `tools:` line limits what the subagent may
do.

The trainer leads this round with questions for the whole group, so you
prepare nothing.
