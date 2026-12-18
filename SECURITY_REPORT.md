# Security Report — 2026-12-18
## Tools Run
| Tool | Status | Finding count |
|---|---|---|
| gitleaks | run | 2 (false positives) |
| trivy (vuln, secret) | run | 0 |
| osv-scanner (Cargo.lock, bun.lock) | run | 0 |
| semgrep (OWASP + secrets) | run | 69 (3 unique) |
Not run (unattended, opt-ins off): mcp-scan, skillspector LLM, Jev, deep-audit, bandit, trufflehog, skill-audit/config-audit/mcp-exfil scripts.
## Findings
- gitleaks generic-api-key `extension/manifest.json:6`: Chrome extension public `key` (public by design). False positive.
- gitleaks jwt `tests/extension-agent.test.mjs:125`: test fixture string. False positive.
- semgrep wildcard-postmessage-configuration (WARNING) x3 in `skill/scripts/live-browser.js` (lines 12539, 12566, 12719), repeated in ~23 generated provider copies (`.claude/`, `.cursor/`, `plugin/`, ...). Wildcard targetOrigin in the live-mode page bridge.
## Fixes Applied
None. The postMessage hits are upstream design in generated bundles; patching copies would be overwritten on rebuild.
## Known Remaining Issues
- postMessage wildcard origin in live-browser.js (Low/Medium, upstream). Earlier open items (UPL-*, PATH-001, SHARE-001, WS-001, HOVER-001, REDACT-001) were not re-verified this run.
