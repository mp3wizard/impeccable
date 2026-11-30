# Security Report — 2026-11-29

Scope: upstream merge to `pbakaus/impeccable` `89dd7ea16` (CLI/skill 4.12.0, engine 0.1.32, 13 commits); scanned at merge commit `edb31acc0` with the 2026-11-26 `Cargo.lock` fix applied in the working tree. The scan ran inline in one session: no review subagent was used, and a short manual review of selected changed code replaces it.

## Tools Run
| Tool | Status | Finding count |
|---|---|---|
| Gitleaks 8.30.1 | OK | 7 history (0 in this merge's range) |
| Bandit | OK | 12 Low (B404/B603, 6 copies of one file x2) |
| Semgrep OWASP / Python / TS / secrets | OK, files >0.3 MB skipped (26 OWASP, 55 secrets) | 0 / 0 / 0 / 0 |
| Trivy 0.76.1 | OK, dev dependencies suppressed | 0 |
| TruffleHog 3.99.7 | OK | 0 verified, 38 unverified (URI detector, 0 in range) |
| OSV-Scanner (`Cargo.lock` 220, `bun.lock` 225 packages) | OK | 0 |
| mcps-audit 1.0.0 | OK | 856 heuristic (170 Critical, 122 High, 425 Medium, 139 Low) |
| skill-security-auditor | OK | 117 files, scores 0-15/100 (all LOW RISK) |
| config-audit.py | OK | In repo: 12 Medium, 1 Low. Whole run incl. user-global config: 15 Critical, 8 High, 66 Medium, 18 Low |
| mcp-exfil-scan | OK | 0, risk 0/100 |
| skillspector (--no-llm) | OK, partial discovery | 2,624 heuristic (2,251 error, 373 warning) |
| Hidden/bidi Unicode check (112 changed files) | OK | 0 |
| Manual review (merge diff) | Partial: upload gate, agent connect, launch test script | 2 Info |
| mcp-scan, skillspector LLM, Jev triage | Skipped | opt-in, user absent |
| CodeQL, deep-audit | Not run | |

## Findings

### Fixed
- **SEC-014 — RUSTSEC-2026-0592 / GHSA-hrj5-67jp-wqp9**, `url` 2.5.8 (crates.io, direct dependency). Stack overflow (denial of service) in `Url::origin()` on nested `blob:` URLs. First fixed on 2026-11-26; upstream `89dd7ea16` still locks 2.5.8, so the fork keeps 2.5.9.

### Open, Low
- SEC-003: `crates/live/src/random.rs` falls back to a time/PID token if the OS RNG fails (CWE-338).
- SEC-006: live server CORS accepts any loopback origin (or a query token) (CWE-346/942).
- SEC-004: credential-shaped test fixtures in history (`crates/cli/tests/foundations.rs`: private key x2, AWS key, generic key). Fixtures, not live.
- SEC-005: Bandit B404/B603 on the Hermes hook plugin (argument list, no shell).

### Info
- SEC-015 (changed): uploads to the account service are now off until the person turns each of seven kinds on (`crates/account/src/uploads.rs`), including critique screenshots. Turning one on requires a terminal prompt. The design, health, prototypes, critiques, screenshot and setup paths call the gate. Requests in `taste.rs`, `pro/mod.rs` and `switches.rs` are outside those switches; this merge did not change those files and they were not reviewed.
- SEC-017 (new): the upload gate relies on terminal detection and a user-owned `uploads.json`. A process running as the same user can write that file, as `scripts/launch-smoke.sh` does inside its temporary HOME.
- SEC-018 (new): `loop connect` now registers a local MCP command (a launcher under the Impeccable home) in agent configs. Codex and Cursor entries get tool auto-approval (`approve_tools`; the flag predates this merge). The launcher checks a cached engine against its `.verified` marker by size and modification time, not by hash; changing it needs write access to the user's home.
- SEC-016: the browser extension lets the user's own agent use the vendor's staging app, with sign-in, billing and account paths refused (unchanged in this merge).
- Gitleaks `generic-api-key` in `extension/manifest.json:6` is the extension's public `key` field.
- TruffleHog URI hits are in test files, `crates/account/src/health.rs`, `crates/browser/src/lib.rs` and earlier versions of this report.
- skillspector: SC9 (2,184) is mostly in `.git` (689), `crates/` (572), `build/` (352) and `dist/` (317). Of the hits in files changed by this merge, 26 are SC9 and 8 are RP1 (unpinned `npx impeccable` in skill text). Other rules were counted only, not reviewed one by one.
- mcps-audit: pattern matches on engine and browser JavaScript; only the top entries were reviewed.
- config-audit in-repo entries are the project's own hooks and wording in `CLAUDE.md` / `AGENTS.md`. Critical/High entries are in user-global plugins and settings outside this repo; not triaged here.

## Fixes Applied
- `url` 2.5.8 to 2.5.9 in `Cargo.lock` (also `form_urlencoded` 1.2.2 to 1.2.3), carried over the merge. Lockfile only.
- Verified on the merged tree: OSV-Scanner and Trivy report 0 on `Cargo.lock`; `cargo check --locked --workspace --all-targets` succeeds; tests pass for `impeccable-account` (142), `impeccable-agents` (63) and the `loop_connect` (54) and `uploads` (3) tests.

## Known Remaining Issues
- The published `@impeccable/cli-*` 0.1.32 engine binaries are built by upstream from a lockfile with `url` 2.5.8. The fork's fix applies only to builds from this fork.
- SEC-003, SEC-006 (upstream code, left to avoid divergence), SEC-004, SEC-005.
- Semgrep skipped large files. Deep-audit (live server, OAuth, engine release chain) not run.
