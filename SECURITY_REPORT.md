# Security Report — 2026-12-02
## Tools Run
| Tool | Status | Finding count |
|---|---|---|
| gitleaks | run | 7 (all false positives) |
| osv-scanner | run | 3 (minimatch 11.0.5) |
| trivy (vuln+secret) | run | 0 |
| semgrep (owasp, typescript, secrets) | run | 3 (WARNING) |
| bandit | run | 4 (LOW) |
Not run (unattended, no subagents/opt-ins): mcp-scan, skillspector LLM mode, Jev, deep-audit, CodeQL, trufflehog, skill/config/mcp-exfil audits.
## Findings
- minimatch 11.0.5: GHSA-c859-jr93-m5j4 (escape mismatch), GHSA-cf2h-pxjq-68xw (quadratic compile), GHSA-hqmv-qgp3-jx75 (cache memory exhaustion). Transitive via override.
- gitleaks: `extension/manifest.json:6` is the public Chrome extension key; `crates/cli/tests/foundations.rs` hits are test fixture strings. No real secrets.
- semgrep wildcard-postmessage-configuration x3 in `workspace/custom-skills/impeccable/scripts/live-browser.js` (WARNING).
- bandit B404/B603 LOW x4 in `skill/hermes-plugin/__init__.py` and `.hermes/plugins/impeccable-design-hook/__init__.py` (subprocess use).
## Fixes Applied
- minimatch override bumped `^11.0.5` -> `^11.0.8` (resolved 11.0.10); osv-scanner re-run: no issues.
## Known Remaining Issues
- postMessage wildcard targets in live-browser.js and bandit LOW subprocess notes: unfixed (upstream code, low risk).
