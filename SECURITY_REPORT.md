# Security Report — 2026-12-06

Scope: merge of upstream/main (48 commits) into d1d83dc5c, giving 9df2b2d55 (delta 92 files). Version stays 4.13.1.

## Tools Run
| Tool | Status | Finding count |
|---|---|---|
| gitleaks (range d1d83dc5c..HEAD, 35 commits; full history aborted, too slow) | run | 0 |
| trufflehog (`--since-commit`, no live verification) | run | 0 |
| osv-scanner (Cargo.lock, bun.lock) | run | 0 |
| trivy fs | run | 0 |
| semgrep (owasp, typescript, secrets) | run | 0 (31 files over 300 KB skipped) |
| bandit | run | 12 Low (6 copies of one hermes plugin file) |
| skill-security-auditor | run | 5/100, low risk |
| skillspector (no LLM) | run | 52 pattern matches, triaged as noise |
| config-audit, mcp-exfil-scan, mcps-audit | skipped | out of scope or would write into target |
| mcp-scan, skillspector LLM, Jev, CodeQL, deep-audit | not run | opt-ins off (unattended) |

## Findings
No CVEs. Critical 0, High 0, Medium 0, Low 2, Informational 3.
- SEC-001 Low: predictable temp file in `crates/cli/src/codex_session.rs` (86-89), CWE-377.
- SEC-005 Low: docs use unpinned `npx impeccable` (`skill/reference/doctor.md:9`, `hooks.md:55`, `init.md:27`), CWE-829.
- SEC-002 Info: auto-trusted Codex SessionStart hook (`codex_session.rs`).
- SEC-003 Info: bandit B404/B603 on `skill/hermes-plugin/__init__.py`, false positive (list argv, trust gate).
- SEC-004 Info: localhost token in query string (`live-browser.js`, `serve_question.rs`), CWE-598.

## Fixes Applied
None. All findings sit in upstream source or docs, not in dependencies or hook config; patching would diverge the fork. No lockfile change needed.

## Known Remaining Issues
SEC-001 to SEC-005 above. Full-history secret scan not completed. Deep-audit recommended (profile=standard, scope=crates/context,extension/account/live,crates/account,crates/cli/src) but not run unattended.
