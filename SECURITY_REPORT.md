# Security Report — 2026-12-04

Scope: merge of upstream/main (102 commits) into a27364e8c, giving 4f1776744 (4.13.1, engine 0.1.35).
The previous report (2026-12-03) was never committed; this one replaces it.

## Tools Run
| Tool | Status | Finding count |
|---|---|---|
| gitleaks (full history; new range separately) | run | 7 in full history (same 2 files as before), 0 in the 77 non-merge commits of the new range |
| trufflehog (full history; new range separately) | run | 0 verified, 38 unverified in full history; 0 in the new range |
| osv-scanner (Cargo.lock, bun.lock) | run | 0 |
| trivy (vuln, secret; then vuln, misconfig with dev deps) | run | 0 |
| semgrep (owasp, typescript, secrets, python) | run | 0 under the 300 KB cap |
| semgrep (owasp, secrets) on the one changed large JS file | run | 7 on detect-antipatterns-browser.js |
| bandit (tracked .py files) | run | 4 LOW (B404 + B603 on 2 copies of one plugin file) |
| skill-audit (.claude/skills/impeccable/SKILL.md) | run | score 5/100, low risk |
| mcp-exfil-scan (.claude/skills) | run | 0 |
| config-audit | run | repo: MEDIUM and LOW; CRITICAL/HIGH hits are in global plugins and settings outside this repo |
| skillspector --no-llm (.claude/skills/impeccable) | run | 52 (14 HIGH, 38 MEDIUM) |
| GitHub Dependabot alerts (read, state of the pushed fork) | run | 10 open (1 high, 5 medium, 4 low) |
| mcps-audit | NOT RUN | denied by the auto mode classifier on earlier runs; not retried |
| mcp-scan, skillspector LLM mode, Jev triage, CodeQL, deep-audit | NOT RUN | opt-in or out of scope for an unattended run |

Semgrep skipped 56 files over 300 KB. Only the changed large JS file was re-scanned; live-browser.js did not change.

## Findings
**Dependabot (test fixtures only, no lockfile, not shipped)**
- HIGH `@sveltejs/kit` GHSA-3r8g-jcqq-3p5j — tests/framework-fixtures/vite8-sveltekit/files/package.json (fixed in 3.1.1)
- LOW `@sveltejs/kit` GHSA-pfhg-q3qv-9q6r, GHSA-27mw-82g8-phjj — that file and tests/oracle/workspaces/live-sveltekit/package.json (fixed in 3.0.0)
- `hono` GHSA-46wx-v44x-9hh2, GHSA-4m76-xfj5-7975, GHSA-h7mg-cq63-vhpq, GHSA-4h7h-rv7c-7m2v (medium), GHSA-3gg2-335m-rxc6 (low) — tests/oracle/workspaces/ctx-monorepo-tooling/apps/api/package.json (fixed in 4.13.16)

**gitleaks:** extension/manifest.json (3, public Chrome extension key); crates/cli/tests/foundations.rs (4, test fixture strings).

**trufflehog (unverified, URI detector in the sampled hits):** SECURITY_REPORT.md history (22), crates/browser/src/lib.rs (6), tests/detect-url-launch.test.mjs (6), crates/account/src/health.rs (3), crates/cli/tests/foundations.rs (1). Not individually verified.

**semgrep:** wildcard-postmessage-configuration (WARNING) at crates/live/assets/detect-antipatterns-browser.js:4522, 4524, 4676, 4686, 4818, 4891, 4904. The count of literal `'*'` postMessage lines in that file is the same before and after the merge. The 9 hits on live-browser.js copies reported on 2026-12-03 still stand (file unchanged, not re-run).

**bandit:** LOW subprocess import/use in skill/hermes-plugin and .hermes/plugins.

**skillspector** (static pattern matches, same totals as 2026-12-03, not all individually verified)
- HIGH: AE1 (SKILL.md:58, :69); AR2 (reference/animate.md:92, critique.md:271, degraded/finish-reviewer.md:10, :22, new-work.md:107); MP3 (colorize.md:23, mode-operate.md:15); AS1 (foundations.md:19, hooks.md:17, :115); PE3 (foundations.md:40); TM1 (scripts/live-browser.js:8406)
- MEDIUM: SSRF2 x14, EA2 x16, RP1 x3, E1 x2, LP3, AS3, MP1

**config-audit (this repo):** MEDIUM broad hook matcher on SessionStart and Stop in .claude/settings.json and the plugin hooks.json; MEDIUM text-pattern hits in CLAUDE.md/claude.md and AGENTS.md.

**Codex review of the merged range** (release scripts, workflows, launchers, extension/account/live). Code lines read back and match the description; none was exploited here except as noted.
- HIGH scripts/release-promote.mjs:67 — any content under the generated directories is accepted as post-tag bookkeeping, so someone who can write the release branch could add a launcher that is not in the signed bundle. Promotion approval and PR rules still apply.
- MEDIUM scripts/release-finish.mjs:126 — movePointer() checks the PR file list before re-reading the PR head, so a commit pushed in between could be merged unchecked if checks pass. Codex reports reproducing it with a mocked API.
- MEDIUM extension/account/live/render.js:122 — insert mode skips duplicate-ID isolation, so a variant label could point at a real submit button earlier in the page.

The two release workflows refuse non-dry runs outside pbakaus/impeccable, so this fork cannot execute those paths.

## Validation
- Jev: "launcher diff does not weaken download or checksum verification and adds no new network destination" — verified, but confidence 0.49 and flagged for review.
- Codex (read-only): the three findings above; nothing reported in the launchers.

## Fixes Applied
- tests/oracle/workspaces/ctx-monorepo-tooling/apps/api/package.json: `hono` 4.13.11 to 4.13.16 (the first patched version in the 5 alerts). No lockfile there and no golden asserts the version string; the oracle suite was not run. Dependabot will confirm only after a push.
- `overrides` in the root package.json survived the merge.

## Known Remaining Issues
- 5 `@sveltejs/kit` alerts in test fixtures: the fix is a major version bump (2 to 3) that can break the fixtures.
- 3 Codex findings in upstream code, not patched in the fork; worth reporting upstream.
- postMessage wildcard targets, bandit LOW and skillspector matches (upstream code).
- mcps-audit not run.
