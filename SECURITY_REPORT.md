# Security Report — 2026-11-15
## Tools Run
| Tool | Status | Finding count |
|---|---|---|
| gitleaks (no-git) | ran | 3 |
| osv-scanner (Cargo.lock, bun.lock; 444 pkgs) | ran | 0 |
| semgrep (owasp-top-ten, typescript, secrets) | ran | 12 |
| security-analysis agent / full-audit | denied by auto-mode classifier; not run | n/a |
| trivy, bandit, trufflehog, mcp-scan, skillspector | not run this week | n/a |
## Findings
- gitleaks x3, crates/cli/tests/foundations.rs lines 169, 246, 248: test fixtures (Stripe docs example key, PEM header string, placeholder AKIA key). Low, false positive.
- semgrep x12 wildcard-postmessage-configuration (Low/WARNING): live-browser.js lines 12478, 12505, 12658, copied into .cursor/.dsh/.omp/.trae skill dirs. Live-mode bridge uses targetOrigin '*'.
- No CVEs.
## Fixes Applied
None.
## Known Remaining Issues
- postMessage '*' in live-browser bundle (Low); restrict targetOrigin if the live bridge ever carries sensitive data.
- Agent review, trivy, bandit, trufflehog, mcp-scan, skillspector not run.
