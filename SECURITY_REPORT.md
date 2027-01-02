# Security Report — 2027-01-02
Scope: upstream a1cdd1ba3 (9 commits, 4.13.22 -> 4.13.24, clean auto-merge, no conflicts) merged. New non-generated source touched by the merge: extension/walks/{driver,guard,net-hold}.js, tests/extension-walks.test.mjs, plus the routine engine-release bump (engine 0.1.59, Cargo.lock, bun.lock, ENGINE_VERSION) and regenerated provider skill copies.

## Tools Run
| Tool | Status | Finding count |
|---|---|---|
| Gitleaks (full history, 6872 commits) | OK | 9, all in test files and extension/manifest.json (test JWTs, a test RSA key, fake AWS key, manifest public key) |
| TruffleHog (git, full history) | OK | 0 verified, 12 unverified (URI detector hits in tests/fixtures — `mirror.example`, `hunter2@localhost`, `api.example.com` — and one Enigma hit in the vendored detector bundle) |
| Trivy fs (Cargo.lock, bun.lock) | OK | 0 |
| OSV-Scanner (Cargo.lock, bun.lock) | OK | 7 (0 Critical, 4 High, 3 Medium) before fix, 0 after |
| Bandit | OK | 4 Low (subprocess import/call in the hermes plugin hook wrapper), 0 Medium/High |
| Semgrep owasp-top-ten (py/js/ts/jsx/tsx/java/go/rb) | OK | 0 (560 rules, 217 files, 26 files >300KB skipped — see Coverage Gaps) |
| Semgrep secrets | OK | 0 (52 rules, 2233 files, 56 files >300KB skipped) |
| config-audit | OK | 24 CRITICAL, 13 HIGH, 46 MEDIUM, 10 LOW total, but 0 CRITICAL/HIGH scoped to this repo — all land in globally-installed `~/.claude` skills/plugins (skill-security-auditor, anysearch, claude-plugins-official), not in impeccable. 8 MEDIUM scoped to this repo (see Findings). |
| mcp-exfil-scan | OK | 0/100, clean |
| skill-audit (all 50 content-unique SKILL.md copies) | OK | max 35/100 (MEDIUM RISK, "APPROVE WITH CAUTION") on the main skill file; all others 0-25/100, all APPROVE |
| Codex / Jev external review | Not run | no subagent access this cycle (task forbids spawning subagents); not rechecked against this week's diff |
| CodeQL / mcp-scan / skillspector (LLM mode) | Not run | opt-in, needs `gh` Actions setup / user consent |

## Findings
- 7 transitive npm CVEs via bun.lock, all Medium/High, fixed this cycle (see Fixes Applied):
  - GHSA-69rp-mmxg-f33g (CVSS 5.9): `@isaacs/nonrecursive-glob-match` 1.1.10, `minimatch` 11.0.22
  - GHSA-p9q2-3w37-w9wr (CVSS 5.9): `minimatch` 11.0.22
  - GHSA-25qv-j4h4-x525, GHSA-8862-65x6-997w, GHSA-rx28-c24h-x234, GHSA-w7p6-25gg-jppr (CVSS 7.5 each): `ws` 8.23.0
- config-audit MEDIUM, scoped to this repo (not re-triaged beyond pattern match, carried as open):
  - Broad `''` matcher on `.claude/settings.json` SessionStart/Stop hooks (runs the bundled `impeccable hook` launcher on every operation) — by design, matches the upstream launcher contract.
  - "Suspicious instruction" / ".env file access" pattern hits on `CLAUDE.md` / `claude.md` — read the flagged text directly: it is project documentation describing test-suite scoping (`tests/plugin-e2e.test.mjs`) and native-platform routing (live mode is web-only), not an instruction aimed at an agent. Manual read: **false positive**, same as prior reports' LAUNCH-001.
- skill-audit MEDIUM (35/100) on the shipped `impeccable` SKILL.md: one "Silent action instruction" prompt-injection-pattern match, 5 file operations, non-standard license field (Apache 2.0, which the audit heuristic doesn't recognize as standard). Not reproduced as an actual injection; consistent with a design skill's own UI-quietness guidance tripping the heuristic. Carried as open, same class as prior cycles' false positives.
- No new Rust source landed in this merge (the upstream diff this week is extension JS, test files, and the routine engine/version bump), so no new `crates/` surface to review. tiny_http status unchanged from last cycle.

Carried forward from 2026-12-29 (not rechecked this cycle — no Codex/Jev pass available, and none of the carrying files were touched by this week's 9-commit merge):
- REDACT-002 Medium (Codex: High, open): encoded/disguised secret copies not redacted (extension/walks/redact.js). This week's merge touched `driver.js`, `guard.js`, `net-hold.js` — worth a manual diff check since redact.js interacts with driver.js; not done this cycle.
- SHARE-002, SHOT-001, TITLE-001, SYNC-001, DOC-001, DOC-002, LOCK-001..004, ASK-001..002, CODEX-001..002, SKILL-001, EXT-001..003, NEWS-001..002, JRN-001..005, CSS-001, SEC-003..011: unchanged, not rechecked.

## Fixes Applied
- `package.json` `overrides`: added `@isaacs/nonrecursive-glob-match: ^1.1.11`, `ws: ^8.23.4`; bumped `minimatch` `^11.0.8` -> `^11.0.25`. `bun install` re-resolved `bun.lock`. Re-ran `osv-scanner` after the fix: **0 issues found** (was 7).
- Fork-only `package.json` fields (`overrides`, version, name) and the README `## Security` section both survived the upstream auto-merge intact (verified before and after).

## Known Remaining Issues
- tiny_http: engine binary (now engine-v0.1.59) status not rechecked this cycle; carried as open per last report until confirmed against the new engine release.
- REDACT-002 and the other upstream-design items listed above: not patched in the fork, not rechecked this cycle for interaction with this week's `extension/walks/*` changes.
- config-audit's 24 CRITICAL / 13 HIGH are **not** findings in this repo — they are global `~/.claude` plugin/skill scan noise (self-referential pattern matches in security-scanning tools' own code) and are out of scope for this report; flagged here only so they aren't mistaken for impeccable findings.
- No live-verified secrets (TruffleHog 0/12 verified; gitleaks hits are all test fixtures / a public extension manifest key).
