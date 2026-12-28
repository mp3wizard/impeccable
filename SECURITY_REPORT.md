# Security Report — 2026-12-28
Scope: impeccable with upstream/main (4216d6b1d) merged and staged, not committed (144 commits not in HEAD). Only 6e7765487..4216d6b1d is new since the 2026-12-27 report: `loop listen` now takes one lock per sign-in and backs off on 429 (crates/cli/src/loop_listen.rs, docs/CLI-CONTRACT.md).

## Tools Run
| Tool | Status | Finding count |
|---|---|---|
| Gitleaks (67a0945a9..upstream/main) | OK | 0 |
| TruffleHog (git, since 67a0945a9) | OK | 2 unverified, 0 verified: dummy `user:password@localhost` URLs in crates/cli/tests/journeys.rs |
| TruffleHog (filesystem, range diff) | OK | 0 |
| Trivy fs (vuln, secret, misconfig) | OK | 0 |
| OSV-Scanner (Cargo.lock 223, bun.lock 240 packages) | OK | 0 |
| Semgrep (owasp, typescript, secrets; the 2 new files) | OK | 0; these rulesets give little Rust coverage |
| Bandit (all 2 tracked .py files) | OK | 4 Low, 0 Medium or High |
| config-audit | OK | 27 CRITICAL, 9 HIGH, 72 MEDIUM, 20 LOW (same totals as 2026-12-27), mostly other plugins and skills under ~/.claude, not re-triaged; this project's hit is the launcher (LAUNCH-001) |
| mcp-exfil-scan | OK | 0/100 clean |
| skill-audit (built SKILL.md) | OK | 0/100 |
| skillspector (--no-llm) | Partial | score 100 CRITICAL, heuristic, several analyzers degraded, not re-triaged |
| cargo test loop_listen | OK | 30 passed, 0 failed |
| Jev check of new diff | Review flagged | "introduces High or Critical": unsupported, confidence 0.62 |
| Codex review of new diff (read-only) | OK | 0 High/Critical; 2 Medium, 3 Low as rated by Codex |
| Method | note | `full-audit` replaced by inline tool runs because the task bans subagents |
| CodeQL / mcps-audit / mcp-scan / extension tests | Not run | opt-in, not installed, writes into target, or extension code unchanged |

## Findings
No CVEs, no live secrets. New since 2026-12-27 (upstream design, not patched):
- LOCK-001 Low (Codex: Medium): listen.pid is written with std::fs::write, which follows symlinks. Needs write access to the user's own account folder.
- LOCK-002 Low, functional (Codex: Medium): `--wait-one` takes the same lock, so a second waiter for another item exits 1 (confirmed by code reading; only `--once` is exempt).
- LOCK-003 Info (Codex: Low): reading listen.pid has no size or type limit.
- LOCK-004 Info (Codex: Low): HTTP-date `Retry-After` is ignored (30 s used); backoff resets after a 15 s connection.

Open findings from 2026-12-27 and earlier (this delta does not touch those files):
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
- None needed this run. Fork overrides, the extension/walks/toolbar.js sender check and the unstaged test-mock fix are unchanged; `bun install --frozen-lockfile` passes.

## Known Remaining Issues
- REDACT-002, SHOT-001, TITLE-001, SYNC-001, LOCK-001..004, ASK-001..002, CODEX-001..002, SKILL-001, EXT-001..003, NEWS-001..002, JRN-001..005, CSS-001: upstream design, not patched in the fork.
- SEC-003..011: informational.
