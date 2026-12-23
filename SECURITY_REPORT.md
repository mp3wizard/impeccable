# Security Report — 2026-12-23
## Tools Run
| Tool | Status | Finding count |
|---|---|---|
| Gitleaks (full history) | OK | 9 raw (fixtures / public extension key) |
| TruffleHog | OK | 47 unverified, 0 verified (placeholders) |
| Bandit | OK | 12 Low (Hermes plugin subprocess, 6 identical copies) |
| Semgrep (owasp, secrets, typescript) | OK | 0 |
| Trivy fs | OK | 0 |
| OSV-Scanner | OK | 1 Low (fixed) |
| skill-audit | OK | 0/100 |
| mcp-exfil-scan | OK | 0/100 clean |
| skillspector (--no-llm) | OK | 53 raw, triaged FP/noise |
| config-audit | OK | in-scope false positives only |
| CodeQL / mcps-audit / mcp-scan | Skipped | not run (no opt-in / would write into target) |
## Findings
- SEC-001 Low: hono 4.13.17, GHSA-fchq-xxfc-3c5m (Lambda adapter Host header). Not reachable.
- SEC-002 Info: engine checksums 0.1.51→0.1.55. Verified with scripts/check-engine-release.mjs: match.
- SEC-003 Info: secret-scanner hits are fixtures/placeholders/public extension key.
- SEC-004..010 Info: Codex agent roles install, committed hooks, Hermes subprocess, publish-platform-packages without --provenance, release-pro title match, npm shim chmod, extension tab ownership.
## Fixes Applied
- hono override bumped to ^4.13.26 (resolves 4.13.28); OSV-Scanner re-run: no issues.
- Engine digests verified against published release.
## Known Remaining Issues
- Informational only (SEC-003..010): no change required; optional hardening noted (--provenance, gitleaks allowlist, env allowlist in Hermes plugin).
