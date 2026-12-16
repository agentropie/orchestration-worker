# Mage (formerly Yoplai)

The platform was renamed from Yoplai to Mage in ALG-999 (December 2026). The CLI is `mage`, the home is `~/.mage`, env vars are `MAGE_*`. Older issues, comments and code may still say Yoplai or `YOPLAI_*`. The GitHub repos keep their `yoplai` names until they move.

Labels: `repo:mage`, `repo:mage-extensions` (named `repo:yoplai` and `repo:yoplai-extensions` before the rename). The label decides which of the two repos you work in.

## Repos

| Label | Repo | Reference checkout (read-only) |
|---|---|---|
| `repo:mage` | https://github.com/algodynai/mage.git | `~/code/algodyn/mage/platform` |
| `repo:mage-extensions` | https://github.com/algodynai/mage-extensions.git | none: clone from GitHub |

`algodynai/mage-extensions` is the canonical extensions repo and holds the public extensions only. It was `tobalsan/yoplai-extensions` until 2026-12-16 (old URLs redirect). `algodynai/yoplai-extensions` (also seen as `algodynai/aihub-extensions`) is a different, archived repo: never push or open PRs there, even if an older issue or comment points to it.

Client-private extensions live in a separate repo on the client's organization and are out of scope here. Never add client-specific code, names or config to `algodynai/mage-extensions`. If an issue needs a client-private extension, move it to `Needs Input`.

Do not use `~/code/algodyn/mage/extensions` as a reference checkout: clone from GitHub.

## Rules

- Follow the repo's `AGENTS.md`. For user-facing changes, its e2e playbook (`docs/validation_e2e.md`) applies: run it, as the workflow's E2E section requires.
- Run tests with `MAGE_HOME` and `YOPLAI_HOME` unset (`env -u MAGE_HOME -u YOPLAI_HOME pnpm test ...`). Agent shells may inherit them (`YOPLAI_HOME` is still read as a fallback), and tests that override `HOME` would otherwise load the real config.
- A production Mage gateway runs on this machine. Never restart it, never run a second `mage gateway` by hand, and never change the existing `tailscale serve` entries. For a live preview, use `pnpm dev` from your own worktree: it picks free ports.
- Never run `pnpm build` in a reference checkout. Prod loads built extensions from there, so a build there is a production change.
