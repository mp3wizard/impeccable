# Security Report - 2026-12-19
Merge: upstream/main (7 commits, extension Heat map/Slop check/persona, new crates/comp/src/standout.rs). Unattended run; mcp-scan, skillspector LLM mode and Jev were off.

## Tools Run
| Tool | Status | Finding count |
|---|---|---|
| gitleaks (full history) | run | 9 (all false positives) |
| bandit | run | 12 Low (3 unique locations) |
| semgrep OWASP + secrets | run | 0 |
| trivy fs | run | 0 |
| osv-scanner (Cargo.lock, bun.lock) | run | 0 |
| trufflehog fs | run | 0 verified |
| skillspector --no-llm | run | heuristic noise (SC9) |
| security-analysis agent (manual review of merge diff) | run | 6 (4 Low, 2 Info) |
| mcp-scan, skillspector LLM, Jev, CodeQL | skipped | n/a |

## Findings
| ID | Severity | Location | Summary |
|---|---|---|---|
| SEC-001 | Low | extension/walks/toolbar.js onConnect | `panel-tab` port trusted a caller-supplied tabId (no sender check) |
| SEC-002 | Info | crates/live/assets/detect-antipatterns-browser.js | 3.6 MB generated bundle, provenance not rebuilt here; old/new diff shows no new URLs or network APIs |
| SEC-003 | Low | skill/scripts/live-browser.js:12566,12719 | `postMessage(..., '*')` for a non-sensitive `remove` command (upstream, generated copies) |
| SEC-004 | Info | manifest.json key, test fixtures | gitleaks/trufflehog false positives |
| SEC-005 | Low | skill/hermes-plugin/__init__.py:20,72 | `subprocess.run` with env-derived launcher (list argv, no shell) |
| SEC-006 | Info | crates/comp/src/standout.rs | no w*h cap on per-pixel allocations (local CLI input) |

No dependency CVEs, no verified secrets.

## Fixes Applied
- SEC-001: `onConnect` now ignores ports whose `sender.id` is not this extension or that come from a tab.
  Not run: `tests/extension-walks.test.mjs` needs Chrome, which this host lacks.

## Known Remaining Issues
SEC-002, SEC-003 (fix in source and regenerate; touches generated copies, left for a release), SEC-005, SEC-006, SEC-004 (optional allowlist).
Earlier items (UPL-002/003, PATH-001, SHARE-001, WS-001, HOVER-001, REDACT-001) live in crates/account and the live server; not touched by this merge, not re-verified.
Deep-audit recommended (not run): extension message handlers, live-browser bridge, crates/account upload/share paths.
