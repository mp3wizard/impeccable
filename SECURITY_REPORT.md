# Security Report — 2026-12-14

Scope: merge of upstream/main (76 commits) on top of f7a8ed245, local merge commit 8269e58fe (package version 4.13.8). Not pushed. This report and the README edit are not committed.

## Tools Run
| Tool | Status | Finding count |
|---|---|---|
| gitleaks (f7a8ed245..HEAD, 50 commits) | run | 0 |
| trufflehog (git; `--since-commit` did not narrow it) | run | 0 verified, 9 unverified `URI` hits (3 in tests, 6 in crates sources, see TH-001) |
| osv-scanner (Cargo.lock, bun.lock) | run | 0 |
| trivy fs 0.76.2 (target, node_modules skipped) | run | 0 |
| semgrep owasp, typescript, secrets (107 changed files, goldens excluded) | run | 7 wildcard `postMessage`, 0 secrets |
| bandit (plugin/) | run | 0 (no Python lines) |
| skill-security-auditor (installed SKILL.md) | run | 0, Low risk |
| mcp-exfil-scan (.claude/skills) | run | 0/100 |
| skillspector (no LLM) | run | 100/100 "DO NOT INSTALL", many analyzers degraded, not triaged |
| config-audit | run | 1 Critical pattern match on `skill:impeccable/scripts/impeccable` (curl + .env); Low for repo hooks |
| Codex review (merge delta, read-only) | run | 3 new Medium; RACE-001 and TOCTOU-001 still open |
| Jev (launcher diff, usage_question.rs, write_launcher) | run | all three "verified" at confidence 0.64, 0.44, 0.48, all flagged for review |
| Tests | run | `cargo test -p impeccable-account` 203 passed; rest of workspace not run |
| mcps-audit, mcp-scan, skillspector LLM, Jev triage, CodeQL, deep-audit | not run | npx download, opt-in (unattended) or not part of this flow |

The `full-audit` agent was not started because the task forbids subagents. Scanners were run directly.

Jev and Codex disagree on consent and launcher behaviour: Jev saw only the excerpts it was given; Codex read the callers. Codex's findings are used.

## Findings
| ID | Severity | Item |
|---|---|---|
| UPL-002 | Medium, new (code read) | `crates/account/src/uploads.rs:716`: with an expired access token the Settings sync returns early, the cached "on" still allows the upload, and `critiques.rs` then renews the token and posts without syncing again. Sharing turned off on the web can still be sent once more. |
| UPL-003 | Medium, new (code read) | `crates/account/src/lib.rs:106-178`: a replacement login (`login --force`) does not call `uploads::clear`, so the previous account's switches and `serverRev` carry over; a lower revision from the new account is ignored as stale. |
| PATH-001 | Medium, new (code read) | `crates/cli/src/engine_cleanup.rs:338`: the PATH probe rejects only world-writable binaries, so a group-writable one is executed by `loop status`. |
| HOVER-001 | Medium, open (file unchanged) | `crates/browser/src/hover_shift.rs:81`: `label()` falls back to `el.value`, so a password or OTP value can appear in a finding. |
| REDACT-001 | Medium, open (file unchanged) | `extension/walks/redact.js` `formatConsoleArgs`: a secret passed as a separate console argument is not redacted. |
| HOOK-002 | Medium, open (file unchanged) | `crates/cli/src/switch_sync.rs:139`: background refresh installs a `SessionStart` hook into sibling `~/.claude*` profiles. |
| RACE-001 | Medium, open | `crates/cli/src/loop_connect.rs:143`: `write_launcher` passes `monotonic=false`, takes no `.consolidate.lock`, and can downgrade the shared engine. |
| TOCTOU-001 | Low, open | `crates/cli/src/engine_cleanup.rs:786`: parent symlink swap between check and write. Needs same-user access. |
| PM-001 | Low, pre-existing | `crates/live/assets/detect-antipatterns-browser.js`: 7 `postMessage(..., '*')` calls to the page's own window. |
| TH-001 | Info | trufflehog unverified `URI` hits: `crates/account/src/health.rs:524,667` (github.com), `crates/browser/src/lib.rs:671,675,686` (example.com, host.com), `crates/mcp/src/round.rs:1746` (app.impeccable.style), `tests/detect-url-launch.test.mjs` (3). Line numbers are from git history (`health.rs` no longer exists). Sample URLs with embedded userinfo; none verified. |
| SS-001 | Critical (tool verdict, not triaged) | skillspector and config-audit pattern matches on the skill itself. The launcher already called `curl` before this merge; the merge adds only a recursion guard (no network or `.env` access). config-audit's other Critical/High lines are in unrelated global plugins, outside this scan's target. |
| DESIGN-001, DEP-001, STORE-001, SEC-001 to SEC-008, CFG-001, GL-001 | Info to High (DEP-001, test fixtures only) | Carried from earlier reports; not re-reviewed, Dependabot not re-queried. |

CVE IDs: none open in Cargo.lock or bun.lock.

## Fixes Applied
None. No shipped dependency needed a fix; `package.json` is unchanged by the merge, so overrides survived. The code findings are in upstream source and were not patched in the fork.

## Known Remaining Issues
UPL-002, UPL-003, PATH-001, HOVER-001, REDACT-001, HOOK-002, RACE-001 and TOCTOU-001 are upstream behaviour and are best reported upstream. Until then: after switching Impeccable accounts, run `impeccable logout` then `login` rather than `login --force`; do not run the browser detector on a page with real passwords filled in; do not rely on console redaction for tokens.
