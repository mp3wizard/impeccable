# Security Report - 2026-12-22
Merge: upstream/main into main (merge 1e3ab9524; 225 commits, 86 files: crates 42, tests 16, extension 16, scripts 6, .github 2). Scan via security-analysis agent (git-tracked files only, 5347). mcp-scan, skillspector LLM mode, Jev and deep-audit were not run (opt-ins off in an unattended run).

## Tools Run
| Tool | Status | Finding count |
|---|---|---|
| gitleaks (5b6d74178..HEAD, 82 commits) | ok | 0 |
| trivy fs (vuln, misconfig, secret; v0.76.2) | ok | 0 (Cargo.lock 0, bun.lock 0) |
| osv-scanner (223 Cargo, 225 Bun pkgs) | ok | 0 |
| bandit | ok | 4 Low (B404/B603, SEC-002) |
| semgrep (owasp-top-ten, secrets, typescript; 234 JS/TS/PY files, no Rust ruleset) | ok | 0 |
| trufflehog filesystem | ok | 0 verified, 8 unverified (`user:pass@host` test fixtures) |
| config-audit.py | ok | repo: hooks in `.claude/settings.json`, CLAUDE.md, AGENTS.md (unchanged by merge); rest is global ~/.claude, out of scope |
| skill-audit.sh (21 SKILL.md) | ok | scores 0-10/100 |
| mcp-exfil-scan.sh | ok | 21 CRITICAL, all false positives (word "extract" in command table) |
| skillspector --no-llm | partial | full repo killed after ~15 min; `skill/` only: 83 pattern hits (bundle, hermes hook, SKILL.md prose), judged false positives |
| manual review of merged Rust/JS/CI | ok | clean |

## Findings
- No CVEs, no live secrets.
- **CONSENT-001 / SEC-001 (Medium, carried)**: `login --agent-files yes --setup-report yes` records consent with no terminal check (`crates/cli/src/login_questions.rs`, `record`). Upstream design; not re-verified this run.
- **SEC-002 (Low)**: `skill/hermes-plugin/__init__.py:72` (and `.hermes/plugins/impeccable-design-hook/__init__.py:72`) `subprocess.run([launcher, "hook"])`, list form, no shell. Launcher path from environment.
- **SEC-003 (Info)**: `crates/cli/src/loop_connect.rs` launcher now keeps caller-set `IMPECCABLE_HOME`. No boundary crossed.
- **SEC-004 (Info)**: `scripts/check-pro-rules.mjs` `IMPECCABLE_PRO_RULES_URL` override limited to loopback http. Needs CI compromise to abuse.
- Merge reviewed clean: `journeys share/--revoke` id allow-list, response size caps, MCP no longer opens a browser unless `impeccable_sign_in`, extension inputs allow-listed, CI actions SHA-pinned, no `pull_request_target`.
- Agent mis-wrote `changed.txt` and `th.out` into the target and moved them out; `git status` clean.

## Fixes Applied
none. SEC-001 needs an upstream design decision; a local patch would diverge the fork. SEC-002 optional.

## Known Remaining Issues
CONSENT-001, SEC-002. Carried, not re-reviewed: SHARE-001, WS-001, UPL-002, UPL-003, PATH-001, HOVER-001, REDACT-001, HOOK-002, RACE-001, TOCTOU-001, wildcard postMessage in live-browser.js, size cap in comp standout code. Semgrep has no Rust ruleset, so crates got manual + SCA review only.
