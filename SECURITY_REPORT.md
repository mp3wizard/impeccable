# Security Report - 2026-12-21
Merge: upstream/main (merge 44a25c5ac; 21 commits, 26 files, Rust: consent for agent session lines, login questions, logout cleanup, switch sync). Unattended run; scanners run directly (scheduled task forbids subagents); mcp-scan not installed, skillspector not run.

## Tools Run
| Tool | Status | Finding count |
|---|---|---|
| gitleaks (ORIG_HEAD..HEAD) | ok | 0 |
| trufflehog filesystem (changed files, verified only) | ok (git mode hung on clone, stopped) | 0 |
| osv-scanner (Cargo.lock 223, bun.lock 225) | ok | 0 |
| trivy fs (vuln, secret, misconfig) | ok | 0 |
| semgrep (owasp-top-ten, rust, secrets; changed files) | ok | 83 INFO, 0 higher |
| mcp-exfil-scan.sh (changed files) | ok | 0 (risk 0/100) |
| config-audit.py | ok | in repo: 1 CRITICAL (false positive), 9 MEDIUM, 1 LOW |
| skill-audit.sh (.claude/skills/impeccable/SKILL.md) | ok | 0 (low risk) |
| Jev (consent-gating claim) | ok | verified 0.73, flagged for review |
| Codex review (read-only) | ok | 1 Medium |

## Findings
- No CVEs, no secrets.
- **CONSENT-001 (Medium, Codex, new)**: `login --agent-files yes --setup-report yes` records consent with no terminal check (`crates/cli/src/login_questions.rs`, `record`). A prompt-injected agent on a signed-in machine could run it, overwrite an earlier "no", add session hooks to user settings and enable the daily setup report. "Never answer for them" is prompt text only. Source checked: confirmed. This is upstream's design.
- config-audit CRITICAL on `skill/scripts/impeccable`: "curl + .env" heuristic, known false positive; file unchanged by this merge.
- semgrep INFO (changed files): temp-dir x74 in 14 files; unsafe-usage x4 (`crates/account/src/pro/mod.rs:227`, `crates/cli/src/loop_connect.rs:3065,3846,3922`); current-exe x5 (`pro/mod.rs:1213`, `loop_connect.rs:130,142,3953,5004`). Not reviewed line by line.
- config-audit MEDIUM in repo: `.claude/settings.json` SessionStart[0] and Stop[0]; `AGENTS.md` x4; `CLAUDE.md` x3 (listed again as `claude.md` x3, same file on a case-insensitive disk). LOW: hooks present in `.claude/settings.json`. None of these files changed in this merge.
- config-audit's other CRITICAL/HIGH entries are for global ~/.claude skills and plugins, outside this repo.

## Fixes Applied
none. CONSENT-001 needs an upstream design decision; a local patch would diverge the fork.

## Known Remaining Issues
CONSENT-001 above. Carried from earlier runs, not re-reviewed: SHARE-001, WS-001, UPL-002, UPL-003, PATH-001, HOVER-001, REDACT-001, HOOK-002, RACE-001, TOCTOU-001, wildcard postMessage in live-browser.js, hermes hook launcher path, size cap in comp standout code.
