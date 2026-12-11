# Security Report — 2026-12-11

Scope: merge of upstream/main (100 commits) into 2de03b39c, giving 2bc425545.

## Tools Run
| Tool | Status | Finding count |
|---|---|---|
| gitleaks (range 2de03b39c..HEAD) | run | 0 |
| gitleaks (working tree) | run | 1 (false positive) |
| trufflehog (git, since 2de03b39c) | run | 0 verified, 1 unverified |
| osv-scanner (Cargo.lock, bun.lock) | run | 0 |
| trivy fs (vuln, misconfig, secret) | run | 0 |
| semgrep owasp, typescript, secrets (61 changed source files) | run | 3 matches, one rule |
| bandit (skill, crates, scripts) | run | 2 Low |
| skill-security-auditor (.claude SKILL.md) | run | 0 dangerous or injection patterns |
| mcp-exfil-scan (.claude) | run | 0/100, clean |
| skillspector (.claude/skills/impeccable, no LLM) | run | 45 pattern matches, score 100/100, not triaged |
| config-audit | run | machine-wide 23 Critical, 12 High, 74 Medium, 22 Low; in this repo 12 Medium, 1 Low |
| Jev | run | lockfile claim verified (0.96); "no secrets, exfiltration or unverified execution" on the delta: verified at low confidence (0.60, review flag, input truncated) |
| Codex review (merge delta, read-only) | run | 1 High (open from before), 2 Medium (new) |
| mcps-audit, mcp-scan, skillspector LLM, CodeQL, deep-audit | not run | npx download or opt-in (unattended) |

The `full-audit` command's subagent was not started because the task forbids subagents. The scanner tools were run directly.

## Findings
| ID | Severity | Item |
|---|---|---|
| UPL-001 | High, open | `crates/account/src/uploads.rs:131` (also `:156`, `:264`): a one-time migration turns `screenshots` uploads on for signed-in accounts that have `critiques` on and no explicit screenshot opt-out. Saved web critiques then upload desktop and phone screenshots, localhost included, without a new prompt. Not changed by this merge. |
| HOOK-001 | Medium, new | `crates/cli/src/router.rs:293` with `crates/skills/src/commands.rs:1187`: answering `n` to `impeccable update` prints `Aborted.` but exits 0, so `codex_trust::trust_user_skill_hooks` still runs and marks the user-level Impeccable Codex hooks as trusted. Confirmed by reading the code. |
| HOOK-002 | Medium, new | `crates/cli/src/switch_sync.rs:137` with `crates/cli/src/claude_session.rs:143`: for a signed-in user, the background refresh installs a `SessionStart` hook into `~/.claude` and every `~/.claude*` folder holding `settings.json` or an Impeccable block, without per-profile consent. Confirmed by reading the code. |
| SEC-007 | Info | semgrep wildcard `postMessage('*')`, `skill/scripts/live-browser.js:12507,12534,12687`. |
| BAN-001 | Low | bandit B404 `skill/hermes-plugin/__init__.py:20`, B603 `:72`. |
| SS-001 | Critical (tool verdict, not triaged) | skillspector "DO NOT INSTALL", 45 pattern matches (52 in the previous run). |
| TH-001 | Info | trufflehog unverified `URI` hit at `crates/account/src/http.rs:494` (commit e9f35bed9): a placeholder `user:pass@127.0.0.1` URL. |
| GL-001 | False positive | gitleaks `generic-api-key` at `extension/manifest.json:6`: the extension's public `key` field. |
| CFG-001 | Medium (12), Low (1) | config-audit pattern matches in `.claude/settings.json`, `CLAUDE.md`, `claude.md`, `AGENTS.md`; not reviewed one by one. |
| SEC-001 to SEC-006, SEC-008 | Low / Info | Carried from earlier reports; not re-reviewed. |

CVE IDs: none open.

## Fixes Applied
None. No dependency advisory needed a fix; serde_json stays at 1.0.157.

## Verification
- `cargo metadata --locked` passed.
- `cargo test --workspace --locked --no-fail-fast`: 218 suites ok, 1 suite failed (`impeccable-browser` `card_heuristics`, 2 tests, browser WebSocket connection reset). Rerun of that suite alone: 9 passed.

## Known Remaining Issues
UPL-001, HOOK-001 and HOOK-002 are not patched: they are upstream code behaviour and need a decision. Workaround for UPL-001: run `impeccable uploads off screenshots` after upgrading. For HOOK-001: review Codex hooks with `/hooks` after an aborted update. For HOOK-002: stay signed out, or check each `~/.claude*/settings.json` after use. Items outside this repo from config-audit are not triaged.
