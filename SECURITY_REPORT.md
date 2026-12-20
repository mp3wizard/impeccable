# Security Report - 2026-12-20
Merge: upstream/main (27 commits, 131 files: screenshot lazy-image settling, walkthrough film admit, DSH plugin bundle, docs-walk CI, harden casing guidance). Unattended run; mcp-scan, skillspector LLM mode, Jev and the security-analysis subagent were off (scheduled task forbids subagents); scanners run directly.

## Tools Run
| Tool | Status | Finding count |
|---|---|---|
| gitleaks (HEAD~1..HEAD) | ok | 0 |
| trufflehog (verified, since HEAD~1) | ok | 0 |
| osv-scanner (Cargo.lock, bun.lock) | ok | 0 |
| trivy fs (vuln, secret, misconfig) | ok | 0 |
| semgrep (owasp-top-ten, secrets, changed JS/TS/py) | ok | 0 |
| skill-audit.sh (skill/SKILL.md) | ok | 0 |
| mcp-exfil-scan.sh | ok | 0 (risk 0/100) |
| config-audit.py | ok | 1 flagged in repo (false positive, see below) |

## Findings
- No CVEs, no secrets.
- config-audit CRITICAL on `skill/scripts/impeccable`: "curl + .env" heuristic. Manual check: the launcher has no curl; matches are `$(...)` command substitutions and `process.env.IMPECCABLE_*`. File not changed by this merge. False positive.
- config-audit's other CRITICAL/HIGH entries are for global ~/.claude plugins, outside this repo.

## Fixes Applied
none needed

## Known Remaining Issues
Carried over from 2026-12-19 (not re-reviewed in this run, no new unattended diff review beyond scanners): wildcard postMessage in live-browser.js, hermes hook launcher path, size cap in comp standout code. New code (dsh-plugin, film_admit.rs, dsh.rs) got scanner pass only, no manual review.
