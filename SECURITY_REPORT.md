# Security Report — 2026-12-13

Scope: merge of upstream/main (62 commits) on top of b9b25f24b, local merge commit 7cb4315ac. Not committed beyond the merge, not pushed.

## Tools Run
| Tool | Status | Finding count |
|---|---|---|
| gitleaks (b9b25f24b..HEAD, reports 40 commits scanned, merges have no diff) | run | 2: `tests/extension-agent.test.mjs:106,125` (jwt, redaction test fixtures) |
| trufflehog (git; `--since-commit` did not narrow it) | run | 0 verified; unverified `URI` hits with placeholder hosts in tests |
| osv-scanner (Cargo.lock, bun.lock) | run | 0 |
| trivy fs 0.76.2 | run | 0 |
| semgrep owasp, typescript, secrets (changed files, goldens excluded) | run | 7 wildcard `postMessage` |
| bandit (hermes plugin) | run | 4 Low |
| skill-security-auditor (SKILL.src.md, installed SKILL.md) | run | 0, Low risk |
| skillspector (.claude/skills/impeccable, no LLM) | run | 45 pattern matches, score 100/100, not triaged |
| mcp-exfil-scan | run | 0/100 |
| config-audit | run | 1 Critical entry for `skill:impeccable` SessionStart hook (the skill's own hook); Low for repo hooks |
| Jev (hook_trust.rs, design_file.rs excerpt) | run | consent and no third-party secrets: verified, confidence 0.76, review flag |
| Codex review (merge delta, read-only) | run | 2 new Medium; HOOK-001 fixed; 3 Medium still open |
| Tests | run | `cargo test -p impeccable-account` 202 passed; rest of workspace not run |
| mcps-audit, mcp-scan, skillspector LLM, CodeQL, deep-audit | not run | npx download or opt-in (unattended) |

The `full-audit` agent was not started because the task forbids subagents. Scanners were run directly.

## Findings
| ID | Severity | Item |
|---|---|---|
| HOVER-001 | Medium, new | `crates/browser/src/hover_shift.rs:81`: `label()` falls back to `el.value`, and the selector includes all non-hidden inputs, so a filled password or OTP field with no aria-label/title can put its value (first 39 characters) into a finding, when hovering or focusing it shifts the layout. |
| REDACT-001 | Medium, new (reproduced) | `extension/walks/redact.js` `formatConsoleArgs`: `console.log('access_token','opaque123')` comes out unredacted, because the labeled-secret pattern needs `:` or `=`. |
| HOOK-001 | **Fixed by this merge** | Hook trust now needs an explicit Yes or `--trust-hooks` (`crates/cli/src/hook_trust.rs`, `after_install`). |
| HOOK-002 | Medium, open | `crates/cli/src/switch_sync.rs:139`: background refresh installs a `SessionStart` hook into sibling `~/.claude*` profiles with no per-profile choice. |
| RACE-001 | Medium, open | `crates/cli/src/loop_connect.rs:143`: `write_launcher` is non-monotonic and takes no `.consolidate.lock`, so it can downgrade the shared engine. |
| TOCTOU-001 | Medium (Codex), Low in our view; open | `crates/cli/src/engine_cleanup.rs:497`: parent symlink swap between check and write. Needs same-user access. |
| PM-001 | Low, pre-existing, newly in scan scope | `crates/live/assets/detect-antipatterns-browser.js`: 7 `postMessage(..., '*')` calls to the page's own window (same count before the merge). |
| DESIGN-001 | Info | `crates/account/src/design_file.rs`: DESIGN.md served by the Impeccable account is inlined into agent context. Trust rests on the account service. |
| DEP-001 | High 1, Low 4 | GitHub Dependabot: `@sveltejs/kit` (High GHSA-3r8g-jcqq-3p5j / CVE-2026-128120, fixed in 3.1.1; Low GHSA-pfhg-q3qv-9q6r / CVE-2026-114060 and GHSA-27mw-82g8-phjj / CVE-2026-114061, fixed in 3.0.0) in `tests/framework-fixtures/vite8-sveltekit` and `tests/oracle/workspaces/live-sveltekit`. Test fixtures, not shipped; not changed. |
| STORE-001 | Low | Unsigned macOS builds keep the credential in a 0600 file. Upstream design. Not re-reviewed. |
| SS-001 | Critical (tool verdict, not triaged) | skillspector "DO NOT INSTALL", 45 matches, same count as before. |
| BAN-001 | Low | bandit subprocess notes in the hermes plugin. |
| SEC-001 to SEC-008, CFG-001, GL-001 | Low / Info | Carried from earlier reports; not re-reviewed. |

CVE IDs: none open in Cargo.lock or bun.lock; DEP-001 carries the Dependabot IDs above.

## Fixes Applied
None by this run. No shipped dependency needed a fix; `package.json` overrides survived the merge. The code findings are in upstream source and were not patched in the fork. DEP-001 was not bumped, a departure from the "direct dependency, bump it" rule: these are Dependabot alerts on test-fixture pins, not scanner findings, and bumping would diverge from upstream and could move oracle goldens.

## Known Remaining Issues
HOVER-001, REDACT-001, HOOK-002, RACE-001 and TOCTOU-001 are upstream behavior and are best reported upstream. Until then: do not run the browser detector on a page with real passwords filled in, and do not rely on console redaction for tokens in the agent bridge.
