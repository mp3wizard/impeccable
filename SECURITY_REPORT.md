# Security Report — 2027-01-02
Scope: upstream b6ac55db8 (4.13.24, engine 0.1.59) merged: 32 commits in all (15 from the 2027-01-01 run, 17 new this run, 14 of them non-merge; staged, not committed). New non-generated source since af94057be: Claude-artifact pass handling (extension/walks/driver.js, guard.js, net-hold.js), crates/account/src/codex.rs, Codex-sandbox messages in the CLI and launcher.

## Tools Run
| Tool | Status | Finding count |
|---|---|---|
| Gitleaks (full history) | OK | 9, all in test files and extension/manifest.json (test keys, extension key) |
| Gitleaks (new commits) | OK | 0 |
| TruffleHog (new changed files, filesystem) | OK | 0 verified, 1 unverified (URI detector, tests/launcher-download.test.mjs:841, a test file) |
| OSV-Scanner (bun.lock, Cargo.lock) | OK | 7 before fix (4 High, 3 Medium), 0 after |
| Trivy fs (lockfiles, DB not refreshed) | OK | 0 |
| Semgrep (owasp, typescript, secrets; extension, crates) | OK | 0 |
| Bandit | OK | 12 Low, 0 Medium or High |
| config-audit | OK | 21 CRITICAL, 9 HIGH, 60 MEDIUM, 18 LOW; includes other plugins under ~/.claude, not re-triaged |
| mcp-exfil-scan | OK | 0/100 |
| skill-audit (impeccable SKILL.md) | OK | 0 |
| skillspector (--no-llm) | Ran, not re-triaged | 48 issues, score 100/100, heuristic |
| node tests (account, journey-lines, walks, popup) | 695 of 701 pass | 6 fail: Chrome 158 for Puppeteer not installed |
| cargo test -p impeccable-account | OK | all pass (yesterday's tests/taste.rs failure did not recur) |
| Jev on the new diff | OK | "walk bypasses its write hold or sends data somewhere new": verified, confidence 0.48, flagged for review; "message says to loosen the Codex sandbox": verified, 0.83 |
| Codex review (read-only, code reading) | OK | 2 Medium, 3 Low by its rating |
| CodeQL / mcps-audit / mcp-scan | Not run | opt-in or writes into target |

## Findings
Dependencies (fixed):
- ws 8.23.0, High: GHSA-25qv-j4h4-x525, GHSA-8862-65x6-997w, GHSA-rx28-c24h-x234, GHSA-w7p6-25gg-jppr.
- minimatch 11.0.22 (GHSA-69rp-mmxg-f33g, GHSA-p9q2-3w37-w9wr) and @isaacs/nonrecursive-glob-match 1.1.10 (GHSA-69rp-mmxg-f33g), Medium.

New this run (af94057be..b6ac55db8). Severity is this report's; Codex's rating is shown where it differs. None was reproduced.
- PASS-001 Low (Codex: Medium; confirmed by code reading): driver.js `opensArtifact` lets any XHR/fetch POST from claude.ai's top frame to a shown artifact's `/_t` through while writes are held (paused included). The body and the timing are not tied to a pass renewal. Reach is limited to claude.ai's own script and the artifact's own host.
- PASS-002 Low (Codex: Medium): the net-hold.js ARTIFACT rule is wider than the CDP check (subdomains; any path after `/_t/`; confirmed by code reading). Codex also says it is removed asynchronously if the debugger drops (not verified).
- CODEXBOX-001 Low (Codex: Low; confirmed by reading): crates/account/src/codex.rs `BLOCKED` tells the reader, possibly an agent, to turn on network access and add `~/.impeccable` as a writable root in ~/.codex/config.toml. It widens Codex's sandbox for every command. An ordinary permission error under Codex also produces it.
- CODEXBOX-002 Low (Codex; not verified): the codex.rs lock probe follows symlinks and opens blocking; a FIFO could hang it.
- CODEXBOX-003 Low (Codex; not verified): skill/scripts/impeccable prints a retry command with the path in double quotes, unescaped.

From 2027-01-01 (stage frame code unchanged by the new commits, per Codex; driver.js line numbers moved):
- STAGE-001 Medium (Codex: High; confirmed by code reading): driver.js:2602 `stageNow` admits any named origin that fills 70% of an allowed page, whether or not the user allowed that origin, so the walk can read, click and type there (a full-window third-party interstitial or embedded form qualifies). net-hold.js still blocks writes to a non-writable origin, except on `free` walks; reads (GET) and WebSocket traffic are not held.
- STAGE-002 Low (Codex: Medium; confirmed by code reading): driver.js keyboard path has no `overtaken(at)` after `whereFocusIs(stepList)`: `stepList` can change a native select's option, and `press(key)` can send a key, after Pause. The gap existed before; stage lookup makes it longer.
- STAGE-003 Medium (Codex: High; confirmed by code reading): `pageSignature` (page-helpers.js:1043) now returns the stage's full `location.href`. `redactWalkData` only redacts secrets already remembered in the walk, so another token in an embedded preview's query or fragment is sent on.
- STAGE-004 Medium (Codex: High; not reproduced): `clickByText` through `evaluate` presses controls in the stage with no extension-side Yes question; on a `free` walk a submit could POST to the stage's origin.
- STAGE-005 Medium (Codex; not reproduced): navigation between the stage check and dispatch can change which document gets the input (`whileThere` compares origin only).
- STAGE-006 Medium (Codex; not reproduced): the mouse path takes the stage session and coordinates before `frameAt()`, so a moved iframe can receive a click at old coordinates.

Carried from 2026-12-29 and earlier (not rechecked this run; driver.js, view.js, journeys.rs and journeys/report.rs changed in this merge, and "this delta" below means the delta of the dated run):
- SHARE-002 Medium (Codex, not reproduced): crates/account/src/uploads.rs:1330, a delayed GET with an equal timestamp and a numeric rev can re-enable screenshot sharing after an opt-out made in the same millisecond.
- DOC-001 Low (Codex, not reproduced): crates/context/src/staleness_deep.rs:93, unbounded recursion on Sass/Less maps in `doctor`.
- DOC-002 Low (Codex, not reproduced): crates/context/src/staleness_deep.rs:64, unbounded nesting of `color-mix()` from DESIGN.md.

Carried from 2026-12-28 (not rechecked; loop_listen.rs has since changed its error messages):
- LOCK-001 Low (Codex: Medium): listen.pid is written with std::fs::write, which follows symlinks. Needs write access to the user's own account folder.
- LOCK-002 Low, functional (Codex: Medium): `--wait-one` takes the same lock, so a second waiter for another item exits 1 (confirmed by code reading; only `--once` is exempt).
- LOCK-003 Info (Codex: Low): reading listen.pid has no size or type limit.
- LOCK-004 Info (Codex: Low): HTTP-date `Retry-After` is ignored (30 s used); backoff resets after a 15 s connection.

Open findings from 2026-12-27 and earlier (not rechecked; in critique_frames.rs this delta only raises the frame cap from 300,000 to 1,000,000 bytes, so SHOT-001 still applies with larger uploads):
- REDACT-002 Medium (Codex: High): upstream removed matching of encoded or disguised copies of remembered secrets (extension/walks/redact.js, compileSecretMatcher; the comment states it). Reproduced: Base64, zero-width-split and percent-encoded copies of the secret `My Pass&1` all pass unredacted, including in a URL query string; a percent-encoded URL path is still caught by redactText. redactWalkUrl (driver.js, used by worker.js) does not strip query strings, so a GET-submitted password can reach the agent (by code reading). Codex says screenshots are affected too (driver.js:1860; not reproduced). Flagged by the Codex review and the security-guidance hook.
- SHOT-001 Medium (Codex, not reproduced): the existing screenshot opt-in now covers full-page captures, including content loaded on scroll (crates/cli/src/critique_frames.rs, crates/account/src/critiques.rs), with no new consent.
- TITLE-001 Medium (Codex): the whole button name includes `title` (driver.js buttonAt), and itemIn (control.js) accepts item words found there, so a stale title can satisfy a delete or pay check for a different item.
- SYNC-001 Low (Codex): critique Setup still runs `critique-storage slug`, which for a Pro user with sync on may write a run record and open the dashboard during a read-only flow. Not reproduced.

Fork-only sender check in extension/walks/toolbar.js survived the merge (confirmed by diff 2027-01-02; Codex last read it as sound on 2027-01-01).

Carried from 2026-12-26: ASK-001 and ASK-002 still hold (limit unchanged; the badge still sends a bare `yes`). new-work-world.md is unchanged. guard.js gained the artifact pass constants on 2027-01-02 and journeys.rs changed; the EXT and JRN items were not rechecked against them. EXT-003 not rechecked against the new driver.js.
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
- package.json overrides: ws ^8.23.4 (new), @isaacs/nonrecursive-glob-match ^1.1.11 (new), minimatch ^11.0.25; bun.lock updated. OSV-Scanner re-run: 0.
- tiny_http 0.12.2 fix from 2026-12-29 still in Cargo.lock.

## Known Remaining Issues
- STAGE-001..006 and the carried items above are upstream design or logic, not patched in the fork.
- The shipped engine binary is built by upstream and still has tiny_http 0.12.0 as of the 2026-12-29 check.
- PASS-001/002 and CODEXBOX-001..003 are upstream code, not patched in the fork.
- 6 browser tests were not run (no Chrome 158).

## Other run, same day (fork commit 4648ff832)
A second run of this routine scanned the same upstream code, without Codex or Jev. Results that differ from the ones above:
- Gitleaks full history over 6872 commits: 9 hits, all test fixtures or the manifest public key.
- TruffleHog git mode, full history: 0 verified, 12 unverified (test fixtures and one vendored bundle).
- Bandit: 4 Low (its file set differs).
- Semgrep owasp-top-ten and secrets: 0; files over 300KB were skipped (26 and 56).
- config-audit: 24 CRITICAL, 13 HIGH, 46 MEDIUM, 10 LOW; no CRITICAL or HIGH in this repo. 8 MEDIUM in this repo: the empty hook matcher in .claude/settings.json (by design) and pattern hits on CLAUDE.md (read as false positives).
- skill-audit over 50 distinct SKILL.md copies: highest 35/100 (one "silent action" pattern match on the main skill).
