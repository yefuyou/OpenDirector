# PR #512 body edits (apply to the existing body)

1. In "Related work", replace the #476 line with:

- #476: independent per-Turn timing work (merged). This PR touches finalization and error handling, not the admission/timing projection; integration was re-checked against current `main` (`322f98c3`), where the branch merges cleanly.

2. Append at the end:

### Sync and CI (latest head `2714cb06`)

- `main` (`322f98c3`, including #700) merged into the branch with a merge commit; no conflicts. `release-checks.yml` keeps #700's shard-reading change together with this PR's `assistant_finish_failure` browser step and screenshot upload.
- GitHub Release checks: 17/17 passed (Python core / agent-cli / media / native, frontend, browser assistant / isolated / voice, macOS, Windows, static, CodeQL).
- An earlier macOS desktop smoke failure ("Project search did not take focus") did not reproduce on this head; it is unrelated to this change.
