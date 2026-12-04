# headless/ — exercise 5

Files for the exercise "Claude Without You Watching". The sheet
(`exercises/session5.html`) tells you when to use each one.

| File | What it is |
| --- | --- |
| `gate.py` | The review gate. You fill in two parts in task 2. |
| `team-rules.md` | The team rules the gate checks against. |
| `break.txt` | The task for Claude in task 3: an endpoint that breaks rule 1 of the team rules. |
| `fix.py` | The fix run. It sends the gate's findings to Claude, who edits the code. You run it in task 4. |
| `claude-review.yml` | For after the course: the same gate as a check on every pull request. The comments in the file explain the setup. |

Your own files go in `headless/out/`. Git ignores them.
