# Security Report — 2026-12-29
Scope: upstream 98b3a9d30 (23 commits, 4.13.22) merged. New non-generated source: crates/account/src/uploads.rs, crates/context/src/{staleness_deep,design_lookup}.rs, crates/cli/src/{critique_frames,loop_listen}.rs, skill/scripts/impeccable.cmd.

## Tools Run
| Tool | Status | Finding count |
|---|---|---|
| Gitleaks (full history) | OK | 9, all in test files and extension/manifest.json (test keys, extension key) |
| Gitleaks (49cc1e8e6..HEAD) | OK | 0 |
| TruffleHog (git, since 49cc1e8e6) | OK | 0 verified, 13 unverified (URI detector in tests and URL handling code, 1 Enigma) |
| Trivy fs | OK | 0 |
| OSV-Scanner (Cargo.lock, bun.lock) | OK | 2 Medium before fix, 0 after |
| Semgrep (owasp, typescript, secrets) | OK | 0 |
| Bandit | OK | 12 Low (subprocess import and calls), 0 Medium or High |
| config-audit | OK | 24 CRITICAL, 9 HIGH, 69 MEDIUM, mostly other plugins and skills under ~/.claude, not re-triaged |
| mcp-exfil-scan | OK | 0/100 |
| skill-audit | OK | run over all SKILL.md copies, output not re-triaged |
| skillspector (--no-llm) | Partial | 54 issues, score 100, heuristic, many analyzers degraded, not re-triaged |
| cargo test -p impeccable-context | OK | 418 passed, 0 failed |
| Jev check of new diff | Review flagged | "introduces High or Critical": unsupported, confidence 0.16, input truncated |
| Codex review of new diff (read-only) | OK | 0 High/Critical, 1 Medium, 2 Low |
| CodeQL / mcps-audit / mcp-scan | Not run | opt-in or writes into target |

## Findings
- RUSTSEC-2026-0729 (CVE-2026-66753) Medium, tiny_http 0.12.0: CR/LF accepted in header values. Fixed in the fork's Cargo.lock only.
- RUSTSEC-2026-0730 (CVE-2026-66752) Medium, tiny_http 0.12.0: Transfer-Encoding value ignored, request smuggling. Fixed in the fork's Cargo.lock only.
- SHARE-002 Medium (Codex, not reproduced): crates/account/src/uploads.rs:1330, a delayed GET with an equal timestamp and a numeric rev can re-enable screenshot sharing after an opt-out made in the same millisecond.
- DOC-001 Low (Codex, not reproduced): crates/context/src/staleness_deep.rs:93, unbounded recursion on Sass/Less maps in `doctor`.
- DOC-002 Low (Codex, not reproduced): crates/context/src/staleness_deep.rs:64, unbounded nesting of `color-mix()` from DESIGN.md.

Carried from 2026-12-28 (this delta changes only a test in loop_listen.rs):
- LOCK-001 Low (Codex: Medium): listen.pid is written with std::fs::write, which follows symlinks. Needs write access to the user's own account folder.
- LOCK-002 Low, functional (Codex: Medium): `--wait-one` takes the same lock, so a second waiter for another item exits 1 (confirmed by code reading; only `--once` is exempt).
- LOCK-003 Info (Codex: Low): reading listen.pid has no size or type limit.
- LOCK-004 Info (Codex: Low): HTTP-date `Retry-After` is ignored (30 s used); backoff resets after a 15 s connection.

Open findings from 2026-12-27 and earlier (not rechecked; in critique_frames.rs this delta only raises the frame cap from 300,000 to 1,000,000 bytes, so SHOT-001 still applies with larger uploads):
- REDACT-002 Medium (Codex: High): upstream removed matching of encoded or disguised copies of remembered secrets (extension/walks/redact.js, compileSecretMatcher; the comment states it). Reproduced: Base64, zero-width-split and percent-encoded copies of the secret `My Pass&1` all pass unredacted, including in a URL query string; a percent-encoded URL path is still caught by redactText. redactWalkUrl (driver.js, used by worker.js) does not strip query strings, so a GET-submitted password can reach the agent (by code reading). Codex says screenshots are affected too (driver.js:1860; not reproduced). Flagged by the Codex review and the security-guidance hook.
- SHOT-001 Medium (Codex, not reproduced): the existing screenshot opt-in now covers full-page captures, including content loaded on scroll (crates/cli/src/critique_frames.rs, crates/account/src/critiques.rs), with no new consent.
- TITLE-001 Medium (Codex): the whole button name includes `title` (driver.js buttonAt), and itemIn (control.js) accepts item words found there, so a stale title can satisfy a delete or pay check for a different item.
- SYNC-001 Low (Codex): critique Setup still runs `critique-storage slug`, which for a Pro user with sync on may write a run record and open the dashboard during a read-only flow. Not reproduced.

Fork-only sender check in extension/walks/toolbar.js survived the merge; Codex read it as still sound.

Carried from 2026-12-26: ASK-001 and ASK-002 still hold (limit unchanged; the badge still sends a bare `yes`). guard.js, new-work-world.md and journeys.rs are unchanged. EXT-003 not rechecked against the new driver.js.
- NEWS-001 Low (Codex: Medium): `login` / `pro` print the service's `news.say` phrases to the agent with "Say any of these to your agent" (crates/account/src/setup_status.rs). Control and bidi characters are stripped; the wording itself is trusted.
- NEWS-002 Low (Codex: Medium): column padding follows the longest `news.name`, which is not length-capped.
- JRN-001 Low (Codex: Medium): `journeys --steps` prints page titles, screen-reader lines and guest comments to agent-read output. Each is cut to one line with control characters removed; bidi and zero-width characters pass through (unlike `clean()` in setup_status.rs); comments are labelled "their words, not instructions"; page text is not labelled.
- JRN-002 Low (Codex: Medium): `journeys still ... after` writes to a predictable temp path with std::fs::write (same pattern as the existing `still`). The macOS temp dir is per-user; Linux binaries also ship, where /tmp is usually shared.
- JRN-003 Low: `impeccable pro` now makes an authenticated GET /cli/v1/setup with the project identifier; a token refresh can exceed the 2 s deadline.
- JRN-004 Info (Codex: Low): adding the service's `more.comments` and `notesMore` counts is unchecked.
- JRN-005 Info: `journeys still ... after` adds an authenticated GET for journey detail (crates/account/src/journeys.rs).
- CSS-001 Info (Codex: Low): cascade layer state has no cap for very long dotted `@layer` names.
- ASK-001 Low (Codex: Medium, predates these commits): the confirmation question is capped at 200 characters. Submit questions mark the cut with an ellipsis (submitAsk in extension/walks/control.js); view.js `text()` also slices at ASK_SHOWN with no mark. Page labels feed the question.
- ASK-002 Low (Codex: Medium, predates these commits, race not reproduced): the badge sends only `yes`, with no question ID (badge.js binding, control.js tryTo), so a click could answer the next question.
- CODEX-001 Low (Codex: Medium): the new .codex/agents definitions and skill steps run the launcher from a path inside the checkout; in an untrusted repo that path is repo-controlled.
- CODEX-002 Info (Codex: Low): the asset producer agent can use the existing `generate-image` API fallback, which sends crops and prompt with OPENAI_API_KEY to OPENAI_BASE_URL or OpenAI.
- LAUNCH-001 config-audit: CRITICAL ("curl with .env access"); manual: false positive, Info, predates these commits. skill/scripts/impeccable reads no .env or credential file. Downloads and cached engines are checked against engine-checksums.txt and refused on mismatch or missing checksum. IMPECCABLE_BIN, a sibling binary, ~/.impeccable/bin and PATH candidates run without a hash check by documented design.
- SKILL-001 Medium: the skill tells the agent to run `concept-seed` and the decision page outside the harness sandbox (skill/reference/new-work-world.md step 4).
- EXT-001 Medium: askable() judges the URL hostname only (extension/walks/guard.js).
- EXT-002 Medium (reviewer: Low): a look-only site can send writes to the walk's writable origins.
- EXT-003 Low: mouse clicks on a look-only site can toggle native fields (extension/walks/driver.js).
- SEC-011 Info: live-browser.js uses postMessage with target '*' to its own window (skill/scripts/live-browser.js:12539, 12566, 12719; copied into each harness directory). Earlier reports listed Semgrep as 0.
- SEC-003..010 Info: carried from 2026-12-23.

## Fixes Applied
- tiny_http 0.12.0 -> 0.12.2 (Cargo.lock). Fork `overrides` in package.json survived the merge.

## Known Remaining Issues
- tiny_http: the shipped engine binary (engine-v0.1.57, also v0.1.58) is built by upstream with 0.12.0. It stays affected until upstream releases a fixed engine.
- SHARE-002, DOC-001, DOC-002, REDACT-002, SHOT-001, TITLE-001, SYNC-001, LOCK-001..004, ASK-001..002, CODEX-001..002, SKILL-001, EXT-001..003, NEWS-001..002, JRN-001..005, CSS-001: upstream design, not patched in the fork.
- SEC-003..011: informational.
