# Security Report — 2026-11-16
## Tools Run
| Tool | Status | Finding count |
|---|---|---|
| gitleaks (full history) | run | 5 (all test fixtures / public extension key) |
| osv-scanner | run | 0 (Cargo.lock 218 pkgs, bun.lock 226 pkgs) |
| semgrep (owasp-top-ten, typescript, secrets) | run | 69 (mostly wildcard-postMessage in generated copies of live-browser.js) |
| security-analysis agent, trivy, bandit, trufflehog, mcp-scan, skillspector | not run (agent launch denied by auto-mode classifier in unattended run) | n/a |
## Findings
- gitleaks: generic-api-key extension/manifest.json:6 (Chrome extension public key); crates/cli/tests/foundations.rs lines 104/106/126/169 (private-key, aws-access-token, generic-api-key test fixtures, old commits).
- semgrep wildcard-postmessage-configuration (Low) in live-browser.js, replicated across provider skill dirs (upstream design).
- No CVEs.
## Fixes Applied
None (no fixable findings; upstream code and generated copies).
## Known Remaining Issues
Postmessage '*' in live-browser.js (upstream); agent review and remaining tools not run this week.
