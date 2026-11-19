# Security Report — 2026-11-19

## Tools Run
| Tool | Status | Finding count |
|---|---|---|
| Gitleaks 8.30.1 | OK | 6 (history; fixtures + extension public key) |
| Bandit 1.9.4 | OK | 12 Low (B404/B603, 6 identical copies x2) |
| Semgrep OWASP / TS / secrets | OK | 0 / 0 / 0 |
| Trivy 0.76.1 | OK | 0 |
| TruffleHog 3.99.7 | OK | 0 verified, 38 unverified (placeholder URIs) |
| OSV-Scanner 2.7.0 | OK | 0 |
| mcps-audit 1.0.0 | OK | 836 heuristic (noise) |
| skill-security-auditor | OK | 116 skills, all LOW RISK |
| config-audit.py | OK | 15 MEDIUM + 2 LOW in-scope (dev guidance text) |
| mcp-exfil-scan | OK | 0 (CLEAN) |
| skillspector (--no-llm) | OK, partial discovery | 2,558 heuristic (noise) |
| security-analysis agent | OK | 0 Crit/High/Med, 5 Low, 8 Info |
| CodeQL, mcp-scan, Jev | Skipped | opt-in / not run |

## Findings
- No CVEs (Cargo.lock 220 pkgs, bun.lock 225 pkgs).
- SEC-003 Low: `crates/live/src/random.rs` falls back to time/PID token if OS RNG fails (CWE-338).
- SEC-006 Low: live server CORS reflects any loopback origin, no Host check, token in query (CWE-346/942).
- SEC-004 Low: credential-shaped test fixtures in history (`crates/cli/tests/foundations.rs`), none real.
- SEC-005 Low: Bandit B404/B603 on Hermes hook plugin (arg list, no shell).
- SEC-001/002/007-013 Info: hook launcher trust model (checksum-gated), skillspector/mcps-audit false positives, CI workflows clean (SHA-pinned).

## Fixes Applied
None. No dependency or config finding required a change; code findings are in upstream Rust and left to avoid merge divergence.

## Known Remaining Issues
SEC-003, SEC-006 (upstream code), SEC-004 (could add .gitleaks.toml allowlist). Semgrep skipped 263 files >300 KB. Deep-audit (live server, account/OAuth, engine release chain) not run.
