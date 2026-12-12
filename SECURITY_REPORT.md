# Security Report — 2026-12-12

Scope: merge of upstream/main (14 commits) on top of cff1d0c8d. Not committed or pushed.

## Tools Run
| Tool | Status | Finding count |
|---|---|---|
| gitleaks (new commits cff1d0c8d..HEAD) | run | 0 |
| gitleaks (full history, 6195 commits) | run | 8: `crates/cli/tests/foundations.rs:104,106,126,169` (private-key, aws-access-token, private-key, generic-api-key), `tests/extension-agent.test.mjs:106` (jwt), `extension/manifest.json:6` (generic-api-key, 3 history hits; the extension's public key) |
| trufflehog (git, whole history; `--since-commit` did not narrow it) | run | 0 verified, 9 unverified `URI` hits: `tests/extension-agent.test.mjs:101`, `crates/account/src/health.rs:524,667`, `crates/browser/src/lib.rs:671,675,686`, `tests/detect-url-launch.test.mjs:85,89,97` (test or placeholder URLs; none in the 14 new commits' scope was checked by commit) |
| osv-scanner (Cargo.lock, bun.lock) | run | 0 |
| trivy fs | run | 0 |
| semgrep owasp, javascript, secrets (cli, crates/account, crates/cli/src) | run | 0 (no Rust rules in these packs) |
| bandit (skill, crates, scripts, .hermes) | run | 4 Low |
| skill-security-auditor | run | 0 |
| mcp-exfil-scan (.claude) | run | 0/100 |
| skillspector (.claude/skills/impeccable, no LLM) | run | 45 pattern matches, score 100/100, not triaged |
| config-audit | run | machine-wide 26 Critical, 12 High; the listed ones are outside this repo |
| Jev (cli/bin, router.rs, engine_cleanup.rs diff) | run | no secrets, exfiltration or unverified execution: verified, confidence 0.70, review flag, input truncated |
| Tests | run | account `uploads` 8 passed, CLI `--test uploads` 3 passed, `engine_cleanup` 5 passed, cli-shim 20 passed; full workspace suite not run |
| Codex review (merge delta, read-only) | run | 4 Medium (2 new, 2 open from before); confirms UPL-001 fixed |
| mcps-audit, mcp-scan, skillspector LLM, CodeQL, deep-audit | not run | npx download or opt-in (unattended) |

The `full-audit` command's subagent was not started because the task forbids subagents. The scanner tools were run directly.

## Findings
| ID | Severity | Item |
|---|---|---|
| UPL-001 | High, **fixed by this merge** | The migration that turned `screenshots` uploads on is gone (`crates/account/src/uploads.rs`). Reading switches no longer writes, and files the old migration marked now read as screenshots off. |
| HOOK-001 | Medium, open | `crates/cli/src/router.rs:285` with `crates/skills/src/commands.rs:1190-1191`: answering `n` to `impeccable update` exits 0, so `codex_trust::trust_user_skill_hooks` still runs. This merge also runs engine consolidation on that path. |
| HOOK-002 | Medium, open | `crates/cli/src/switch_sync.rs:137` with `crates/cli/src/claude_session.rs:143`: background refresh installs a `SessionStart` hook into sibling `~/.claude*` folders that hold a `settings.json` or an Impeccable block, with no per-profile choice. Neither file changed. |
| RACE-001 | Medium, new (Codex; code path confirmed) | `crates/cli/src/loop_connect.rs:176`: `write_launcher` (`monotonic=false`) does not take `.consolidate.lock`, so a concurrent newer writer between the version probe and the write can be overwritten with an older engine. Narrow window. |
| TOCTOU-001 | Medium (Codex), Low in our view; new | `crates/cli/src/engine_cleanup.rs:497`: symlink ancestry is checked before writing, so swapping a parent directory for a symlink in between redirects the write. Needs same-user write access to `~/.impeccable`. |
| STORE-001 | Low, new | Unsigned macOS release builds now keep the credential in a 0600 `credentials.json` instead of the Keychain (`crates/account/src/store.rs`). Upstream design choice; `IMPECCABLE_CREDENTIAL_STORE=keychain` overrides it. |
| SS-001 | Critical (tool verdict, not triaged) | skillspector "DO NOT INSTALL", 45 pattern matches (same count as the previous run). |
| BAN-001 | Low | bandit subprocess notes in the hermes plugin. |
| SEC-001 to SEC-008, CFG-001, GL-001 | Low / Info | Carried from earlier reports; not re-reviewed. |

CVE IDs: none open.

## Fixes Applied
None by this run. No dependency advisory needed a fix; package.json `overrides` survived the merge.

## Known Remaining Issues
HOOK-001, HOOK-002, RACE-001 and TOCTOU-001 are upstream behaviour and need a decision. For HOOK-001: check Codex hooks with `/hooks` after an aborted update. For HOOK-002: stay signed out, or check each `~/.claude*/settings.json` after use. The fork's GitHub Dependabot alerts have not been reviewed.
