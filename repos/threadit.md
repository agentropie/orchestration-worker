# Threadit

Label: `repo:threadit`.

## Repo

| Label | Repo | GitHub owner for `gh` | Reference checkout (read-only) |
|---|---|---|---|
| `repo:threadit` | https://github.com/tobalsan/threadit.git | `tobalsan` | `~/code/threadit` |

## Rules

- Follow the repo's `AGENTS.md`. It covers commands (`uv sync`, `uv run pytest`), architecture, the docs that must stay in sync with routes, and tests.
- A real board runs from the reference checkout on `http://127.0.0.1:8000` against `~/code/threadit/threadit.db` (real data). Never read from, write to, or restart it. For a live run, start your own server from your workspace with a temp DB and a free port: `THREADIT_DB=<tmp>/threadit.db THREADIT_PORT=<free port> uv run python -m threadit`.
- Don't post on the live board. If a feature request came from a board thread, the issue description has what you need; ask through `Needs Human` if it doesn't.
