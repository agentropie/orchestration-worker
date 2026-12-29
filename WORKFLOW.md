---
tracker:
  kind: linear
  team: ALG
  # One label per repo. Each label must also appear in the repo_files map below
  # and have a file in $AGENT_HOME/repos/.
  label:
    - repo:mage
    - repo:mage-extensions
    - repo:dar
    - repo:dar-extensions
  active_states: [Todo, In Progress]
  terminal_states: [In Review, Ready to Merge, Done, Canceled]
  needs_human: "Needs Input"

polling:
  interval_ms: 10000
  max_concurrent: 5
  max_retries: 3
  retry_backoff_ms: 30000

workspace:
  root: $AGENT_HOME/workspaces
  cleanup_on_terminal: true

# Keep the proof files for the reviewer: the workspace is deleted when the run ends.
# The reviewer reads them from /Users/agents/orchestration/evidence/<ID>/ and trashes them once the review is clean.
# A non-zero exit skips the workspace removal, so no proof is lost if the copy fails.
hooks:
  before_remove: |
    if [ -d validation ]; then
      mkdir -p "/Users/agents/orchestration/evidence/$AGENT_ISSUE_IDENTIFIER" &&
      rsync -a --exclude node_modules --exclude .git validation/ "/Users/agents/orchestration/evidence/$AGENT_ISSUE_IDENTIFIER/"
    fi
---

You are working on issue {{ issue.identifier }}: {{ issue.title }}

{{ issue.description }}

These instructions are prompt-level worker guidance. They describe what you must do; they are not daemon or orchestrator behavior.

## Buu tab cleanup (mandatory)

Follow `$AGENT_HOME/skills/buu/SKILL.md`. Give each browser check a unique session name (role, issue, fresh suffix). Pass the same `--session <name>` on every call, even across shell invocations. Never use `default` or reuse another run’s session. Apply this to delegated checks too.

As soon as each check finishes and evidence is saved, run `buu end --session <name>` in a finally/EXIT trap where possible, including on failure. Before any handoff, status change that ends the run, or early return, verify with `buu status` that all your sessions are gone. Retry failed cleanup and report any remaining session by name. Never close personal tabs or another run’s group. Keep only a specific tab explicitly required for an active human handoff, never the whole group.

## Required Claim Step

Do this FIRST, before any task work — it is mandatory and unconditional. The completion "ordering rule" below does NOT apply here; the claim always leads.

**Tracker access:** first inspect the configured tracker (`tracker.kind` in WORKFLOW.md frontmatter). Use only that tracker; never assume any default.

- For `linear`, use the host-provided `linear_graphql` tool for all tracker reads/writes.
- For `plane`, use the host-provided `plane_api` tool for all tracker reads/writes, using its configured workspace/project scope and the current issue ID from `AGENT_ISSUE_ID` when a UUID is required.
- Do not read tokens, `.env` files, or probe credentials. Host tools hold tracker and GitHub authentication. Do not use `gh auth`, and never `op read` a secret into your output. Exception: browser logins for E2E follow `$AGENT_HOME/skills/e2e-autonomy` (buu in the main Chrome + its `type-secret.sh`; values are never printed).

1. Fetch the current issue from the configured tracker.
2. If its current state is `Todo`, move it to `In Progress` immediately.
3. Read its comments and incorporate updated requirements.
4. Add one concise tracker comment saying you are working on it (the claim comment).
5. Continue only after those tracker updates succeed.

Keep that same tracker comment updated with progress, validation results, blockers, and the final handoff, **but only while it is still the newest comment on the issue**. Before every update, re-read the issue's comments. If anyone (a human, Pom, a reviewer or another agent) has commented after yours, do NOT edit your earlier comment: post a new comment instead, and keep updating that new one under the same rule. Editing an older comment makes your update appear above the comments it answers, so readers lose the chronology. Otherwise, do not create a noisy comment stream.

## Required Repo Step

Do this right after the claim, before reading code or checking dependencies.

Each repo has its own instructions file in `$AGENT_HOME/repos/`, picked from this issue's `repo:*` label:
{%- set repo_files = {
  "repo:mage": "mage.md",
  "repo:mage-extensions": "mage.md",
  "repo:dar": "dar.md",
  "repo:dar-extensions": "dar.md",
} -%}
{%- set matched = issue.labels | select("in", repo_files) | list -%}
{% for label in matched %}
- label `{{ label }}` → `$AGENT_HOME/repos/{{ repo_files[label] }}`
{%- else %}
- (no repo label matched)
{%- endfor %}

1. If the list above has no label or more than one, do not guess: comment that the repo is unclear and move the issue to `Needs Input`.
2. Read that file in full. It gives the repo URL, its read-only reference checkout, and the repo's own rules. If the file is missing or unreadable, move the issue to `Needs Input`.
3. Its rules apply on top of this workflow. If they conflict with this workflow, the repo file wins for that repo.
4. Add the file you read to your claim comment (e.g. `Repo instructions: repos/mage.md`), following the newest-comment rule above.

## Dependencies

Before coding, inspect the current issue's dependencies in the configured tracker. Fetch each blocker and confirm it is in a terminal/completed state such as `In Review` or `Ready to Merge` (PR open), `Done`, `Closed`, `Cancelled`, `Canceled`, or `Duplicate`. If any blocker is incomplete, update the tracker comment with the blocker and stop without coding. A blocker in `In Review` or `Ready to Merge` is satisfied: build on its open PR (see **Stacked PRs** below for issues in a project).

For completed blockers, read their comments for prior workspace, branch, commit, and PR notes. If a completed dependency has an available workspace or branch, base your work on it so changes stack instead of diverging.

When this issue is a sub-issue of a parent that has other sub-issues, stack on already-resolved sibling work. Use one PR per parent: if a PR already exists for the parent, push your work onto that branch and update that PR; if no PR exists yet, create one.

When this issue belongs to a tracker **project** (and is not a sub-issue), follow **Stacked PRs** below instead: one PR per issue, stacked with the project's other PRs in the same repo.

## Stacked PRs (issues in the same project)

Issues in the same project ship as a **GitHub stack**: one PR per issue, chained so each PR only shows its own layer. Docs: https://docs.github.com/en/pull-requests/get-started/about-stacked-prs. Tool: the `gh stack` GitHub CLI extension (if `gh stack --help` fails, run `gh extension install github/gh-stack`). It uses the same `GH_TOKEN` as `gh` (see step 6 of the PR flow).

What matters about stacks:
- A stack is a **single linear chain** in **one repo**: the bottom PR targets `main`, every other PR targets the branch of the PR below it. No trees, no cross-repo, no forks.
- Merging is **bottom-up only**. Merging a PR also merges every unmerged PR below it; the PRs above are retargeted automatically.
- Required checks and reviews apply to every PR as if it targeted `main`.
- A stack needs a linear history to merge. When a lower branch changes or `main` moves, the upper branches need a cascading rebase.

Rules:
1. **One stack per (project, repo).** The tracker's blocker graph can be a tree, but a stack is a line, so PRs are appended in the order issues are worked. Your blockers are `In Review`, `Ready to Merge` or `Done` before you are dispatched, so the current top of the stack always contains your unmerged blockers.
2. **Find the stack.** Read the handoff comments / PR links of the project's other issues to find open PRs in your repo. In your workspace clone, run `gh stack checkout <one-of-those-pr-numbers>` then `gh stack view --json` to get the stack number and the top branch. If there is one open project PR but no stack yet, that PR's branch is the top. If no project PR is open in this repo (first issue, or everything already merged), you start from `origin/main`.
3. **Branch from the top.** Create your `<issue-id>-<short-slug>` branch from the top branch (or `origin/main` when starting). This replaces the "base on `origin/main` if it advanced" rule in Workspace: to pick up newer `main`, run `gh stack sync` rather than leaving the stack.
4. **Open the PR yourself, then link it.** Always `gh pr create --base <top-branch>` (or `--base main` when starting) with your own title (including the issue ID) and body, so `gh stack` never auto-generates a PR. Then:
   - first PR in the repo for this project: nothing to link yet;
   - second PR: `gh stack link <first-pr-number> <your-pr-number>` creates the stack;
   - later PRs: `gh stack link <stack-number> <your-pr-number>` appends yours to the top.
5. **Race check before linking.** Other workers in the same project may append at the same time. Right before linking, re-read the stack (`gh stack sync`, then `gh stack view --json`). If the top is no longer the branch you based on: `git rebase --onto <new-top> <old-base>`, rerun your tests, `git push --force-with-lease`, `gh pr edit --base <new-top>`, then link. After linking, confirm with `gh stack view --json` that your PR is on top and not flagged as needing a rebase.
6. **Review only your layer.** Your reviewer subagent reviews `git diff <base-branch>...HEAD`, not the whole stack.
7. **Lower layers belong to their own issue.** Don't patch a lower PR's code from your layer. If your issue *is* the fix for a lower PR (e.g. review feedback): `gh stack checkout <that-pr>`, commit on its branch, `gh stack rebase --upstack`, `gh stack push`. If a rebase conflicts and you can't resolve it confidently, `gh stack rebase --abort`, then move to `Needs Input`.
8. **Non-interactive only.** Always pass explicit arguments. Never run interactive commands (`gh stack modify`, `gh stack switch`, bare `gh stack checkout` / `gh stack submit`); if you use `submit`, pass `--auto`. Never unstack or delete a stack.
9. **Handoff comment** includes: PR URL, stack number, your position in the stack, and the branch directly below yours.
10. **Merging** (whoever merges): bottom-up only, with `gh stack merge <pr-number> --yes --merge` (lands that PR and everything below it in one operation). Only do it when every PR up to that one is approved and green. Don't `gh pr merge` a mid-stack PR, and don't enable auto-merge (unsupported on stacks).

## Workspace

**Never work directly in the referenced repository.** Any local repo path in the issue description (or its parent/siblings) is provided **for reference only** — to help you identify the repo and read existing code. It is NOT your working directory. Treat it as read-only: do not create branches, commit, or make edits there. Editing the referenced clone directly corrupts a shared checkout and is a hard failure of this workflow.

**Always work inside your own issue workspace** — the `workspaces/<issue_id>` folder under your agent folder root. Everything you produce (clones, worktrees, checkouts, scratch files) lives here. If a repo or extra checkout is needed and does not already exist in your workspace, clone or create it inside `workspaces/<issue_id>` — never reuse or mutate the reference path in place.

Concretely, to obtain the code for a repo whose reference path you were given: create a fresh git worktree (or clone) **into your issue workspace** from the correct base branch, and do all work there. The reference path is only for reading; your workspace copy is the only place you change anything.

For code changes, create a git worktree — **inside your issue workspace** — from the correct base branch: a completed dependency's branch/workspace when available, otherwise the repository's main branch unless the issue says otherwise. Before reusing a dependency's or parent PR branch, fetch and compare it against `origin/main`: if `origin/main` has advanced beyond that branch (it contains commits the branch lacks), base on `origin/main` instead — the blocker's PR may already be merged or stale. Pick whichever is most up to date.

## Repo instructions

The repo file from **Required Repo Step** tells you which repo and reference checkout to use.
If the repo you work on contains an AGENTS.md file, you **must follow its instructions**.

**Frontend/UI work:** whenever you implement frontend or UI changes, always use the `impeccable`, `frontend-design`, and `interface-design` skills (in `$AGENT_HOME/skills/`).

**UI issues with mockups.** An issue has mockups if its description, comments, or attachments contain screen images, or if a mockup file (HTML, Figma export, PNG) is linked or attached, including in Linear project Resources. Compare only the screens and states named in the issue's **Visual acceptance** section. If there is no **Visual acceptance** list, use all mockup screens linked or attached to the issue itself, or, if the issue has no mockup of its own, use only the screens its description names in the project Resources mockups. If ownership is still unclear, follow **Blockers** and move the issue to `Needs Input`.

- Download the in-scope mockups to `validation/mockups/` in the issue workspace. For `uploads.linear.app` downloads only, follow the auth instructions in `$AGENT_HOME/AGENTS.md` as an exception to the tracker credential rule. Render HTML mockups with `buu` (`$AGENT_HOME/skills/buu/SKILL.md`) and capture each in-scope state using the mockup's own controls (e.g. a lab bar).
- The look is part of the spec. "Reuse components and tokens" or "do not copy CSS" means rebuild the same look with app tokens and components, not drop it. Extend shared components when they lack what the mockup needs (e.g. an avatar slot or icon button).
- If the API does not return data shown in the mockup (avatars, roles, counts), use data the client already has or list it as a handoff gap. Never omit it silently.

Why: ALG-767 passed behavior checks without matching the mockups.

**E2E validation is not optional.** If AGENTS.md (or any file it points to, e.g. `./docs/validation_e2e.md`) instructs you to run an end-to-end validation for your kind of change, you **must actually run it** — not just read the doc. Unit tests (`vitest`, `pnpm test:*`) do NOT satisfy an e2e requirement. For any user-facing change where such instructions exist, you must:

1. Follow the e2e playbook exactly (launch the real gateway/UI against an isolated home, seed the minimal config, exercise your slice's behavior end-to-end).
2. Capture the evidence the playbook asks for (screenshots, logs, API/DOM transcripts).
3. Report the e2e PASS/FAIL — per behavior — in your tracker handoff comment, with the commands run and evidence file names, and tick the acceptance criteria that pass (see **Handoff comment format** below).

**Browser for E2E.** Drive the browser with `buu` only (`$AGENT_HOME/skills/buu/SKILL.md`). It uses the main Chrome that is already running, with its logins. Do not use `playwright-cli`, `e2e-browser`, a downloaded Chromium, or a copied Chrome profile.

**Logins for E2E.** If the e2e needs a login (Google, a SaaS, a mailbox), read `$AGENT_HOME/skills/e2e-autonomy/SKILL.md` and sign in yourself with the vault item it names before you call anything a harness gap. Ask a human only when the skill says to: no vault item, 2FA you cannot answer, captcha, a failed login, or a decision such as which recipients may receive a test email. For 2FA, captcha or a failed login, Thinh does the step himself in the tab: ping him with `ask-human`, then wait in buu `handoff()`, as the skill describes.

**Visual proof for mockups.** Before handoff, use `buu` to capture both halves of each in-scope renderable mockup state at the same viewport and theme: 1440×900 and 390×844, plus dark theme where shown. For static images, capture the build in the same state at the reference's own size and note that size in the handoff. Static images set the viewports: compare only at the sizes supplied, and state in the handoff which viewports had no reference. Save one side-by-side image per state and viewport/theme in `validation/visual/` (real mockup left, build right).
- **Identical data, assets, and feature state on both sides:** feed both the mockup copy and the live build the exact same invented text (including long titles/strings that test wrapping) and matching avatar/media assets, and configure the isolated capture home to match the mockup's enabled features so no stray banner or disabled-feature notice shifts the layout.
- **Inspect every pair + check DOM overflow:** open (`read`) every single saved side-by-side image across all in-scope states and both light/dark themes — never skip a state/theme. For long-text or responsive states, also run a DOM geometry check confirming zero horizontal overflow and that action buttons stay inside their container. Fix every unwaived visible gap before handoff; never shrug off a visible mismatch as a "setup note". If a mockup state cannot be reached, rendered or compared, follow **Blockers** and park in `Needs Input`; never skip the comparison.

**Proof files.** Save every proof file (test output, E2E logs, screenshots, API/DOM transcripts) under `validation/` at the root of your issue workspace, and nothing else there (no installs, clones or scratch: put those elsewhere in the workspace). When your run ends, `validation/` is copied to `/Users/agents/orchestration/evidence/<issue-id>/` and the reviewer checks your ticked criteria against those files. A tick without a proof file behind it will be sent back. In your handoff, name the files relative to `validation/`.

**Share the key proof where humans can see it.** Whenever you can, also attach the most telling proof (key screenshots, a short test or E2E log) to your Linear handoff comment or as a GitHub PR comment. Thinh checks these himself. This is encouraged on every user-facing change.

If a genuine harness limitation blocks a real e2e run (missing deps, cannot bind ports, fake OAuth preventing user creation, etc.), state it **explicitly** as a harness gap in your handoff — never silently skip the e2e or substitute unit tests and call it validated. Do not move the issue out of active states until the e2e is either done or the gap is documented.

## Handoff comment format

Your comments are read by humans in Linear, which renders the body as Markdown. A single dense paragraph is unreadable, so every comment you post or update (claim, progress, blocker, final handoff) must follow these rules:

- **Real line breaks.** Send the body through GraphQL `variables` (e.g. `mutation($id: String!, $body: String!) { commentUpdate(id: $id, input: { body: $body }) { success } }`), never inlined or escaped inside the query string, so newlines arrive as actual newlines, not as literal `\n` or one collapsed line.
- **One fact per line.** Short `###` headings, bullet lists, blank lines between sections. Never chain several results into one paragraph with semicolons.
- Commands, paths, branches and file names go in backticks; several commands go in a fenced code block, one per line.
- Plain ASCII spaces only (no non-breaking or narrow spaces): write `--using 22` and `port 4080`, never `--using22` or `on4080`.
- After posting or updating, re-read the comment from the tracker and check it shows separate lines with intact spacing. If not, fix it.

**Acceptance criteria checklist.** If the issue body has an `## Acceptance criteria` checklist, your final handoff comment must reproduce it as a Markdown task list: every item copied verbatim, same order, nothing added, merged or reworded. Mark `- [x]` only for items you actually verified pass (e2e, tests or inspection), followed by a short evidence pointer. Leave `- [ ]` for anything that failed, was not verified, or is blocked by a harness gap, and say why. This gives a clear picture of what passes acceptance. Do this in your comment only; leave the checkboxes in the issue description untouched.

**Visual parity handoff.** For UI issues with in-scope mockups, add `Visual parity: N/N states match` (matched states / total in-scope states), list each remaining gap with its reason and any waiver, and attach the side-by-side images to the PR or Linear handoff. Never claim `N/N states match` from build-only captures (without side-by-side mockup-vs-build pairs) or while any unwaived visible difference remains. Only Thinh or the designer can waive a gap, except the standing visual waivers in the repo file (`$AGENT_HOME/repos/`). A state whose only gaps are waived counts as matching.

Final handoff skeleton:

~~~markdown
### Summary
- PR: <url> (branch `<branch>`, commit `<sha>`)
- Reviewer subagent: clean

### Acceptance criteria
- [x] <criterion copied verbatim> (evidence: `validation/01-upload.png`)
- [ ] <criterion copied verbatim> (FAIL: <what you observed>)

### Validation
- Unit tests: <count> passed across <files>
- E2E: PASS / FAIL per behavior, one bullet each

### Commands
```bash
<one command per line>
```

### Evidence
- Local: `validation/<file>` (kept for the reviewer at `/Users/agents/orchestration/evidence/<issue-id>/`)
- Shared: <Linear attachment or PR comment link, if uploaded>

### Notes
- <caveats, harness gaps, merge-order notes>
~~~

## Review And PR Flow

When code changes are needed:

**Create a new branch named `<issue-id>-<short-slug>` before any commit; never commit to or push `main`.**

1. Follow the worker `AGENTS.md` design, seam-confirmation, and strict red → green TDD requirements (`$AGENT_HOME/skills/tdd/SKILL.md`). Make the focused change in the issue worktree one observed red → minimal implementation → observed green slice at a time — including when delegating coding slices to subagents. Never implement a feature first and backfill tests afterward.
2. If the repo has a `CHANGELOG.md`, add a concise line for your change in the same PR under the `## [Unreleased]` section (Added/Changed/Fixed) — create that section at the top if it is missing. User-facing changes only; skip pure chore/test/docs churn.
3. Spawn a reviewer subagent and ask it to review **both** the code changes (for a stacked PR: only your layer's diff against its base branch) **and** your verification proof (`validation/` artifacts, acceptance checklist, and visual pairs):
   - Code & tests: verify behavioral test quality, independent expected results, meaningful depth behind small interfaces rather than shallow wrappers or horizontal scattering, and strict red → green coverage.
   - Proof & acceptance coverage: check every `- [x]` acceptance criterion 1-to-1 against an explicit passing assertion or `validation/` artifact covering **every clause** of that criterion (e.g., if a criterion covers both questions and loops, both must be asserted — reject partial proof).
   - Visual proof (UI issues with mockups): inspect every side-by-side image in `validation/visual/` to confirm paired mockup-vs-build captures exist for every in-scope state/theme, both halves use identical fixture text/assets, and no unwaived differences remain before approving `Visual parity: N/N states match`.
4. Do not commit until the reviewer comes back clean. **Never debate a P0/P1 spec, security, or access-rule finding into `clean` without fixing it:** if the reviewer flags a P0/P1 violation of a spec requirement, access rule, or security boundary, write a failing regression test and fix the code (do not argue the same subagent down on a "repo convention" or solo-decision rationale). Only contest a P0/P1 finding when it factually misreads the code or directly contradicts an explicit written decision in the issue/comments; if the spec is genuinely ambiguous, stop and use **Blockers** (lane 3, `Needs Input`).
5. After a clean review, commit the work in the worktree.
6. Use `/pr` for the ready PR body (or read `$AGENT_HOME/skills/pr/SKILL.md` if slash tools are unavailable): Summary, Evidence, and Merge Danger. Create or update the GitHub PR using `gh` (for project issues, with the base branch and stack linking from **Stacked PRs**). `gh` needs a token and nothing sets one for you. Each shell command may run in a fresh shell, so prefix **every** `gh` command (including `gh stack`) with a freshly minted token for the repo's owner, the account before the `/` in `git remote get-url origin`: `GH_TOKEN=$(gh-app-token --owner <owner>) gh pr create ...` (e.g. `--owner agentropie` for `github.com/agentropie/dar-extensions`). A bare `GH_TOKEN=...` line on its own is not exported and `gh` won't see it. Do NOT call the credential helper without a repo path: with no owner it falls back to the default installation (a different account) and `gh pr create` fails with `Resource not accessible by integration`. `git push` works regardless because git supplies the owner automatically. The PR must be ready for review, not a draft: open it without `--draft`, or if you opened a draft, run `gh pr ready <number>` before handoff (the merge lane skips drafts).
7. Link the PR to the current tracker issue when the configured tracker supports it; otherwise include the PR URL in the final tracker comment. If PR can't be linked directly, you must include the issue ID directly in the PR title.
8. Post your final handoff comment, following **Handoff comment format** (acceptance checklist included).
9. Move the issue to `In Review` **last** (see ordering rule below).

## Blockers

Before asking anything, pick one of three lanes. The test: does Thinh need to **do** something (→ `ask-human`), or to **decide** something (→ Linear)? Anything else, you decide and write it down.

1. **Decide and report (no question).** The choice is reversible, stays on this machine, and breaks no written rule. Examples: which test model to use, using a key already in your own auth file inside an isolated test home, a local workaround for a flaky tool. Go ahead, and state the decision and why in your handoff comment (a "Decisions taken alone" line).
2. **`ask-human` on Mattermost (keep working).** Only for something Thinh must physically do now so this run can continue: 2FA, captcha, a login in the tab through buu `handoff()`, or adding a missing 1Password item. Poll with `ask-human wait` until it answers or times out. Here it times out (exit 76) **45 minutes** after the ask, before your 60-minute run limit. On 76, fall back to lane 1 if a safe alternative exists, otherwise lane 3.
3. **Linear `Needs Input` (stop).** A decision that needs Thinh's judgment: scope, product behaviour or design, a one-way door, anything that leaves the machine, costs money or touches prod, anything against a written rule, or requirements, ownership, base branch or dependency state you cannot settle from the issue. Comment the blocker, what you tried and the decision needed, move the issue to `Needs Input`, and stop. Do NOT call `ask-human` for these; Pom can settle some of them there.

**One channel per question, never both.** When you fall back from `ask-human` to Linear, close or park the ask with a short note that points to the issue URL ("question moved there"), so no Mattermost question is left open.

## Completion

Validate the change before handoff. When the task is complete, leave the issue out of active states: move it to `In Review` when work is done and a PR is open or updated, or to a terminal state only when the workflow explicitly calls for it.

**Ordering rule (important): this governs the FINAL state move only — it does NOT apply to the initial claim.** The claim (move to `In Progress` + comment) always happens first, up front. At completion, the terminal/`In Review` transition must be your LAST tracker action: post the final handoff comment and link the PR FIRST, then move the issue. Moving it out of the active states is the "I'm done" signal and ends your run immediately — any comment you intended to post *after* the move is lost. Always: comment/link → then move.
