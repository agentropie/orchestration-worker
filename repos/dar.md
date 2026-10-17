# DAR

Labels: `repo:dar`, `repo:dar-extensions`. The label decides which of the two repos you work in.

## Repos

| Label | Repo | GitHub owner for `gh` | Reference checkout (read-only) |
|---|---|---|---|
| `repo:dar` | https://github.com/tobalsan/dar.git | `tobalsan` | `~/code/agentropy/dar` |
| `repo:dar-extensions` | https://github.com/agentropie/dar-extensions.git | `agentropie` | `~/code/agentropy/dar-extensions` |

## Rules

- Follow the repo's `AGENTS.md` (DAR has one at the root; it covers build, test and `example-agent`). Keep `CHANGELOG.md` up to date as it requires.
- You are yourself running on DAR. Never touch the live agents in `~/orchestration/*` or `~/financial-team/*`: no `dar run`, `dar build`, `dar self ...` or `dar doctor --dir` against them, and don't replace or rebuild their `bin/dar`. Build and test only inside your issue workspace; for a live run, use `example-agent` in your own clone.
- `dar run` serves a dashboard (default `:7878`). Pick a free port if you need to run it.
