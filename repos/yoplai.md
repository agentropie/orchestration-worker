# Yoplai

Labels: `repo:yoplai`, `repo:yoplai-extensions`. The label decides which of the two repos you work in.

## Repos

| Label | Repo | GitHub owner for `gh` | Reference checkout (read-only) |
|---|---|---|---|
| `repo:yoplai` | https://github.com/tobalsan/yoplai.git | `tobalsan` | `~/code/algodyn/yoplai/platform` |
| `repo:yoplai-extensions` | https://github.com/tobalsan/yoplai-extensions.git | `tobalsan` | none: clone from GitHub |

Do not use `~/code/algodyn/yoplai/extensions` for extensions work: it tracks a different remote (`algodynai/aihub-extensions`), not `tobalsan/yoplai-extensions`.

## Rules

- Follow the repo's `AGENTS.md`. For user-facing changes, its e2e playbook (`docs/validation_e2e.md`) applies: run it, as the workflow's E2E section requires.
- Run tests with `YOPLAI_HOME` unset (`env -u YOPLAI_HOME pnpm test ...`). Agent shells inherit it, and tests that override `HOME` would otherwise load the real config.
- A production Yoplai gateway runs on this machine. Never restart it, never run a second `yoplai gateway` / `aihub gateway` by hand, and never change the existing `tailscale serve` entries. For a live preview, use `pnpm dev` from your own worktree: it picks free ports.
- Never run `pnpm build` in a reference checkout. Prod loads built extensions from there, so a build there is a production change.
