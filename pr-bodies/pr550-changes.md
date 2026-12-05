# PR #550 body edits (apply to the existing body)

Replace everything from the heading "### Validation reported by the implementation worktree" to the end (including "### Review notes before Ready") with:

### Validation

- Unit tests: `tests/traceTimingOverview.test.ts` 13/13 plus the existing Slice A and Trace tests. Full `npm test` locally: 1131 tests, 1129 passed; the 2 failures (`tests/browserHost.test.ts`, Python discovery and installed-server env) also fail on clean `main` in the local sandbox, and the GitHub frontend job passed.
- Browser: `trace_timing_overview.mjs` (selection, lazy detail, keyboard, en-US/zh-CN, narrow screen, missing/partial data, a running row showing "Running" once) is in the browser manifest and passed in the GitHub browser lanes. It could not run locally because the sandbox lacks the bundled Agent.
- `tsc`, build, i18n, browser-locale and manifest checks passed.
- Recorded 10/50/100-turn fixture checks (earlier local run): overview displayed in ~258–400 ms; click to expanded detail ~9–40 ms; `/traces` and `/jobs` request counts stayed at 6 → 12 for all three sizes.
- Docs: the English and Chinese `turn-timing` introductions now describe Slice B as implemented. A running row shows "Running" only once, in the status badge (checked in unit and browser tests for both locales).
- GitHub Release checks on head `0e98ed7a` (includes `main` `322f98c3`): 17/17 passed.
- Independent review: approved. Non-blocking: an unknown status value shows "Unavailable" in both badge and value cell, which is not covered by a test.

Refs #468. Depends on merged #476; unrelated to #449.
