# Security Report — 2026-12-01

Scope: upstream merge to `pbakaus/impeccable` `d0a923540` (CLI/skill 4.12.1, engine 0.1.33, 113 commits); scanned at merge commit `f876d5aaf`, fixes applied in the working tree. The scan ran inline in one session: no review subagent was used. **The audit is incomplete: five scanners did not run (see below).**

## Tools Run
| Tool | Status | Finding count |
|---|---|---|
| Gitleaks 8.30.1 | OK | 7 history (0 in this merge's range) |
| Bandit 1.9.4 | OK | 12 Low (B404/B603, 6 copies of one file x2) |
| Semgrep OWASP / Python / TS / secrets | OK, files >0.3 MB skipped (26 OWASP, 55 secrets); one partial parse in `ui/component-review/review.ts:337` | 0 / 0 / 0 / 0 |
| Trivy 0.76.1 (dev dependencies included) | OK | 0 before and after the fix (did not report the `cross-spawn` advisory) |
| TruffleHog 3.99.7 | OK | 0 verified, 38 unverified (URI detector, 0 in range) |
| OSV-Scanner 2.7.0 (`Cargo.lock` 220, `bun.lock` 225 packages) | OK | 1 Critical before, 0 after |
| Dependabot alerts (fork, read through `gh api`, state before this push) | OK | 10 open, all in manifests under `tests/` |
| Hidden/bidi Unicode check (325 text files of 335 changed paths) | OK | 0 |
| Manual review (merge diff) | Partial: CI workflow changes, head of `crates/mcp/src/page_agent.rs` | 0 new |
| mcps-audit, config-audit.py, skill-security-auditor, mcp-exfil-scan, skillspector | **Not run**: the command running them was denied by the Claude Code auto mode classifier; not retried | unknown |
| mcp-scan, skillspector LLM, Jev triage | Skipped | opt-in, user absent |
| CodeQL, deep-audit | Not run | |

## Findings

### Fixed
- **SEC-019 — GHSA-ghv9-86vm-4v8m / CVE-2026-137199**, `cross-spawn` 7.0.6 (npm, transitive dev dependency), Critical (CVSS 9.2). Command injection on Windows when spawning batch files with untrusted arguments. Not a dependency of the published npm package. Now 7.1.2.
- **SEC-020 — fork overrides missing from `package.json`** (supply chain, Medium, own assessment). The upstream merge `1f908200b` (2026-11-14) dropped the fork's 10 `overrides` from `package.json`; only `bun.lock` still held them. In this run a plain `bun install` removed them and brought back older versions (Trivy then counted 7 vulnerabilities in `bun.lock`; seen in the session output, not saved to a file). Restored.

### Open, upstream fixes not in the pinned engine
- **SEC-021:** the pinned engine `engine-v0.1.33` (downloaded by skill/CLI 4.12.1) does not contain upstream commit `2816380ff`: `live-poll` / `live-server stop` accept any `server.json` port value (upstream describes sending the live token to another host) and `font-fetch` does not check the font weight used in file names. Source on this merge has both fixes; `docs/SECURITY-REVIEW.md` says they ship after 0.1.31, but the tags `engine-v0.1.32` and `engine-v0.1.33` do not include the commit.
- The same engine tag locks `url` 2.5.8 (SEC-014); this fork's source locks 2.5.9.

### Open, High to Low (test fixtures only, outside the root lockfiles and overrides)
| Alert | Severity | Package | Manifest | First patched |
|---|---|---|---|---|
| #22 GHSA-3r8g-jcqq-3p5j | High | `@sveltejs/kit` | `tests/framework-fixtures/vite8-sveltekit/files/package.json` | 3.1.1 |
| #16, #17, #19, #20 | Medium | `hono` 4.13.11 | `tests/oracle/workspaces/ctx-monorepo-tooling/apps/api/package.json` | 4.13.16 |
| #18 | Low | `hono` | same | 4.13.16 |
| #3, #4 | Low | `@sveltejs/kit` | `tests/framework-fixtures/vite8-sveltekit/files/package.json` | 3.0.0 |
| #13, #14 | Low | `@sveltejs/kit` | `tests/oracle/workspaces/live-sveltekit/package.json` | 3.0.0 |

### Open, Low (carried over; code not re-reviewed this run)
- SEC-003: `crates/live/src/random.rs` falls back to a time/PID token if the OS RNG fails (CWE-338).
- SEC-006: live server CORS accepts any loopback origin (or a query token) (CWE-346/942).
- SEC-004: credential-shaped test fixtures in history (`crates/cli/tests/foundations.rs`: private key x2, AWS key, generic key). Fixtures, not live.
- SEC-005: Bandit B404/B603 on the Hermes hook plugin (argument list, no shell).

### Info
- SEC-015 to SEC-018 (upload switches, agent connect, extension staging access): see the 2026-11-29 report in git history; not re-reviewed.
- Gitleaks `generic-api-key` in `extension/manifest.json:6` is the extension's public `key` field.
- TruffleHog URI hits are in test files, `crates/account/src/health.rs`, `crates/browser/src/lib.rs` and earlier versions of this report.
- Upstream added `docs/SECURITY-REVIEW.md`, which records the two issues in SEC-021 as fixed in source.
- `cross-spawn` 7.1.0 to 7.1.2 were published 2026-11-28/29, days before this run. The npm publisher of 7.1.2 matches the sole maintainer and the 7.0.6 publisher; the tarball contents were not reviewed.

## Fixes Applied
- `package.json`: restored `overrides` (`@hono/node-server`, `@modelcontextprotocol/sdk`, `body-parser`, `brace-expansion`, `fast-uri`, `hono`, `ip-address`, `minimatch`, `proxy-addr`, `qs`) and added `cross-spawn: ^7.1.0`.
- `bun.lock`: `cross-spawn` 7.0.6 to 7.1.2.
- Verified: OSV-Scanner reports no issues and Trivy reports 0 on both lockfiles; `bun install --frozen-lockfile` reports no changes; a `cross-spawn` spawn smoke test passes on macOS. The project test suite and the Windows behaviour were not tested.
- The `url` 2.5.9 pin in `Cargo.lock` (SEC-014) survived this merge.

## Known Remaining Issues
- Five scanners not run (above). Run them interactively before relying on this audit for the skill and MCP surface.
- Test-fixture Dependabot alerts left as upstream ships them, since editing fixtures diverges from upstream test data. The live E2E suite runs `npm install` for framework fixtures (`tests/live-e2e/session.mjs`), so running it would install those dependencies.
- SEC-021 and the `url` pin: published `@impeccable/cli-*` engine binaries are built by upstream, so fixes in this source tree apply only to builds from it until upstream releases a newer engine.
- SEC-003, SEC-006 (upstream code, left to avoid divergence), SEC-004, SEC-005.
- Semgrep skipped large files. Deep-audit (live server, OAuth, engine release chain) not run.
