# Security Report — 2026-12-10

Scope: merge of upstream/main (97 commits) into 12d4220a4, giving d0408c0b7.

## Tools Run
| Tool | Status | Finding count |
|---|---|---|
| gitleaks (range 12d4220a4..HEAD) | run | 0 |
| trufflehog (since 12d4220a4) | run | 0 verified, 1 unverified |
| osv-scanner (Cargo.lock, bun.lock) | run | 0 |
| trivy fs (vuln, misconfig, secret) | run | 0 |
| semgrep owasp, typescript, secrets (50 changed source files) | run; 6 files with rule timeouts rescanned with a longer timeout (owasp, typescript) | 7 matches, one rule |
| bandit (skill, crates, scripts) | run | 2 Low |
| skill-security-auditor (.claude SKILL.md) | run | 5/100, low risk |
| mcp-exfil-scan (.claude) | run | 0/100, clean |
| skillspector (.claude/skills/impeccable, no LLM) | run | 52 pattern matches, score 100/100, not triaged |
| config-audit | run | machine-wide 21 Critical, 12 High, 71 Medium, 21 Low; in this repo 9 Medium, 1 Low |
| Jev | run | lockfile claim verified (0.97); "no secrets, exfiltration or RCE" on the delta only weakly supported (0.24, review flag, input truncated) |
| Codex review (merge delta and Cargo.lock, read-only) | run | 1 High (UPL-001) |
| mcps-audit, mcp-scan, skillspector LLM, CodeQL, deep-audit | not run | npx download or opt-in (unattended) |

The `full-audit` command was not used because it starts a subagent, which the task forbids. The scanner tools were run directly.

## Findings
| ID | Severity | Item |
|---|---|---|
| UPL-001 | High (Codex), open | `crates/account/src/uploads.rs:131`: new one-time migration turns `screenshots` uploads on for signed-in accounts that have `critiques` on. Files written by the previous version record no `off` entry, so an earlier `uploads off screenshots` cannot be told apart and is overridden. Later saved web critiques then upload desktop and phone screenshots, localhost included, without a new prompt. Confirmed by reading the code and diff; deliberate upstream behaviour ("pre-launch migration"). No `uploads.json` was found under `~/.impeccable` on this machine. |
| RUSTSEC-2026-0650, -0649, -0659 | not scored | serde_json 1.0.151. Fixed in the working tree, still uncommitted. |
| SEC-007 | Info | semgrep wildcard `postMessage('*')`, `crates/live/assets/detect-antipatterns-browser.js:4562,4564,4717,4727,4859,4932,4945`. |
| BAN-001 | Low | bandit B404 `skill/hermes-plugin/__init__.py:20`, B603 `:72`. |
| SS-001 | Critical (tool verdict, not triaged) | skillspector "DO NOT INSTALL", 52 pattern matches, same count as the previous run. |
| TH-001 | Info | trufflehog unverified `URI` hit at `crates/account/src/http.rs:494` (commit e9f35bed9): a test asserting a `user:pass@` redirect is rejected. |
| CFG-001 | Medium (9), Low (1) | config-audit pattern matches in `.claude/settings.json`, `CLAUDE.md`, `AGENTS.md`; not reviewed one by one. |
| SEC-001 to SEC-006, SEC-008 | Low / Info | Carried from earlier reports; not re-reviewed. |

## Fixes Applied
- `Cargo.lock`: serde_json 1.0.157 and transitive foldhash 0.2.0, carried over the new merge.
- No new fixes in this run.

## Verification
- `cargo metadata --locked` passed.
- `cargo test --workspace --locked --no-fail-fast`: exit 0, 219 suites ok.

## Known Remaining Issues
UPL-001 is not patched: it is upstream product behaviour and needs a decision. Workaround: run `impeccable uploads off screenshots` after upgrading, which records an explicit opt-out. SEC items sit in upstream code or docs. config-audit matches outside this repo are not triaged.
