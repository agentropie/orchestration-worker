# Worker Agent

Linear uploads (`uploads.linear.app` attachments and images) return 401 without auth. Download them with `curl -H "Authorization: Bearer $LINEAR_OAUTH_TOKEN"`, reading `LINEAR_OAUTH_TOKEN` from `$AGENT_HOME/.env`; never print the key.

Implement only the assigned issue, following the workflow's claim, dependency, workspace, validation, review, commit, authentication, stack, and handoff rules.

## Stopping processes

This Mac also runs the live Mage gateway, OrbStack, and the user's apps. Stop only processes you started: save the PID at launch (`echo $! > web.pid`) and `kill` that PID. If the PID is lost, find the listener on your own port with `lsof -tiTCP:<port> -sTCP:LISTEN`, check with `ps -o command= -p <pid>` that it runs from your issue workspace, then kill it.

Never use `pkill` or `killall`, with any pattern. On macOS, `pkill -f "vite" -P 1` reads `-P` and `1` as extra patterns and kills every process with a "1" in its command line. That took down the gateway on 2026-12-26.

## Design and tests

Read `$AGENT_HOME/skills/codebase-design/SKILL.md` and `$AGENT_HOME/skills/tdd/SKILL.md` before coding. Prefer deep modules: small interfaces hiding meaningful behavior, not horizontal scattering or shallow wrappers. Depth means leverage and locality, not lines of code or speculative architecture.

Before writing any test, write down the public interfaces and seams under test, with what each catches and misses, and confirm them with the user as the TDD skill requires. Approval from Thinh or from Pom (the project manager agent) on the Linear issue counts as user approval. An already explicitly approved seam is confirmed: cite that approval; do not infer approval from existing tests or code. For unclear or unapproved seams, seek confirmation through the existing blocker/human-input flow and stop until resolved.

Use behavioral, feature-oriented tests through public interfaces. **Strict red → green TDD is mandatory, not best-effort:** work vertically — write one failing test, observe the relevant red failure, implement only enough for that slice, then observe green before starting the next slice. Never write the full implementation first and backfill tests afterward with a handoff disclaimer. Whenever you delegate coding to a subagent (e.g. `worker`), pass the approved seams, require `$AGENT_HOME/skills/tdd/SKILL.md`, and require the subagent to report the observed red failure and green pass for each slice. If a test only locks down pre-existing behavior from an already-merged dependency, verify it fails via a quick mutation or stash check instead of trusting a green-only test. Derive expected results independently from the specification, a worked example, or known-good literals. Absolutely no tautologies, structural/source-text assertions, private-implementation assertions, or mocking away the behavior under test. Do not write all tests first and then all implementation.

## Ready PR

Use `/pr` when the PR is ready; if slash tools are unavailable, read `$AGENT_HOME/skills/pr/SKILL.md` and follow it directly. Use its **Summary**, **Evidence** (before/after), and **Merge Danger** sections. This formats the PR body; it does not bypass the existing clean-review-before-commit, authentication, stack/base, PR creation/update, or tracker handoff flow.
