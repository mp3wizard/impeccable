# Security Report — 2026-12-05

Scope: merge of upstream/main (70 commits) into 633622c38, giving 16d891cff (4.13.1).

## Tools Run
| Tool | Status | Finding count |
|---|---|---|
| gitleaks (new commit range, 52 commits reported of 53 non-merge; working directory) | run | 0 in new range; 4 in working directory |
| trufflehog (git; `--since-commit` did not limit it, 1.17 GB history scanned) | run | 0 verified, 8 unverified |
| osv-scanner (Cargo.lock, bun.lock) | run | 0 |
| trivy (vuln, misconfig, secret) | run | 0 vulnerabilities in the two lockfiles |
| semgrep (owasp, typescript, secrets) on 27 changed js/mjs/sh files | run | 0 (no changed code file over 300 KB) |
| bandit (2 tracked .py files) | run | 4 LOW |
| skill-audit (3 SKILL files) | run | 5 to 10/100, low risk |
| mcp-exfil-scan (.claude/skills/impeccable) | run | 0, clean |
| config-audit | run | repo: MEDIUM broad hook matchers and text-pattern hits; other hits are in global plugins outside this repo |
| skillspector --no-llm | run | 52 (14 HIGH, 38 MEDIUM); several analyzers reported "degraded" |
| GitHub Dependabot alerts (read, state of pushed fork) | run | 5 open (1 high, 4 low) |
| mcps-audit | NOT RUN | denied by the auto mode classifier on earlier runs; not retried |
| mcp-scan, skillspector LLM mode, Jev triage, CodeQL, deep-audit | NOT RUN | opt-in or out of scope for an unattended run |

## Findings
**Dependabot (test fixtures only)**
- HIGH `@sveltejs/kit` GHSA-3r8g-jcqq-3p5j — tests/framework-fixtures/vite8-sveltekit/files/package.json (fixed in 3.1.1)
- LOW `@sveltejs/kit` GHSA-pfhg-q3qv-9q6r, GHSA-27mw-82g8-phjj — that file and tests/oracle/workspaces/live-sveltekit/package.json (fixed in 3.0.0)

**gitleaks:** crates/cli/tests/foundations.rs (3: aws-access-token, generic-api-key, private-key; test file for secret detection), extension/manifest.json (1, public Chrome extension key).

**trufflehog:** 8 unverified; the sampled hits are example URLs in tests/detect-url-launch.test.mjs, from commit c9c6928be, which is not in the merged range. Not all individually checked.

**bandit:** LOW subprocess findings in skill/hermes-plugin and .hermes/plugins.

**skillspector** (static pattern matches, same totals as 2026-12-04, not individually verified)
- HIGH: AE1 (SKILL.md:58, :69); AR2 (reference/animate.md:92, critique.md:271, degraded/finish-reviewer.md:10, :22, new-work.md:107); MP3 (colorize.md:23, mode-operate.md:15); AS1 (foundations.md:19, hooks.md:17, :115); PE3 (foundations.md:40); TM1 (scripts/live-browser.js:8406)

**semgrep (carried forward, files unchanged, not re-run):** wildcard postMessage warnings in detect-antipatterns-browser.js and live-browser.js.

## Validation
- Jev: "designer command only contacts loopback, refuses unproven origins, passes no untrusted input to a shell" (designer.rs diff): verified, confidence 0.74, flagged for review, source truncated.
- Codex (read-only, static, no build or tests): no concrete security defect introduced in 633622c38..16d891cff within the reviewed paths.

## Coverage notes
- Reduced pipeline: unattended run with no subagents, so the security-analysis agent, opt-in questions, APTS audit log and jev-annotate location check did not run, and deep-audit was not offered.
- skill/reference/critique.md, foundations.md and init.md changed in this range but the generated .claude/skills and plugin copies did not; skill-audit and skillspector scanned the older generated copy.

## Fixes Applied
- None needed. `overrides` in the root package.json survived the merge.

## Known Remaining Issues
- 5 `@sveltejs/kit` alerts in test fixtures: fix is a major bump (2 to 3) that can break the fixtures.
- From the 2026-12-04 Codex review, files unchanged in this range, still unpatched upstream code: HIGH scripts/release-promote.mjs:67; MEDIUM scripts/release-finish.mjs:126; MEDIUM extension/account/live/render.js:122.
- postMessage wildcard targets, bandit LOW, skillspector matches (upstream code).
- mcps-audit not run.
