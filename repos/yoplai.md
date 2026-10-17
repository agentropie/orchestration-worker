# Yoplai

Labels: `repo:yoplai`, `repo:yoplai-extensions`. The label decides which of the two repos you work in.

## Repos

| Label | Repo | Reference checkout (read-only) |
|---|---|---|
| `repo:yoplai` | https://github.com/tobalsan/yoplai.git | `~/code/algodyn/yoplai/platform` |
| `repo:yoplai-extensions` | https://github.com/tobalsan/yoplai-extensions.git | none: clone from GitHub |

`tobalsan/yoplai-extensions` is the canonical extensions repo and holds the public extensions only. `algodynai/yoplai-extensions` (also seen as `algodynai/aihub-extensions`) is deprecated: never push or open PRs there, even if an older issue or comment points to it.

Client-private extensions live in a separate repo on the client's organization and are out of scope here. Never add client-specific code, names or config to `tobalsan/yoplai-extensions`. If an issue needs a client-private extension, move it to `Needs Human`.

Do not use `~/code/algodyn/yoplai/extensions` as a reference: it still tracks the deprecated remote.

## Rules

- Follow the repo's `AGENTS.md`. For user-facing changes, its e2e playbook (`docs/validation_e2e.md`) applies: run it, as the workflow's E2E section requires.
- Run tests with `YOPLAI_HOME` unset (`env -u YOPLAI_HOME pnpm test ...`). Agent shells inherit it, and tests that override `HOME` would otherwise load the real config.
- A production Yoplai gateway runs on this machine. Never restart it, never run a second `yoplai gateway` / `aihub gateway` by hand, and never change the existing `tailscale serve` entries. For a live preview, use `pnpm dev` from your own worktree: it picks free ports.
- Never run `pnpm build` in a reference checkout. Prod loads built extensions from there, so a build there is a production change.
