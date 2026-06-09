---
phase: "01"
plan: "01-01"
subsystem: cli-hooks
tags: [bash, hooks, regression-test]
requires: []
provides:
  - omarchy-hook parent dispatch no longer double-runs child directories
  - regression coverage for parent-owned and child-only hook directory dispatch
affects: [theme-hooks, cli-tests]
tech-stack:
  added: []
  patterns: [bash fixture regression in existing CLI test entry point]
key-files:
  created: []
  modified:
    - bin/omarchy-hook
    - test/omarchy-cli-test.sh
key-decisions:
  - "Kept the fix to the minimal omarchy-hook control-flow change."
  - "Used the existing CLI test entry point for issue 6053 regression coverage."
patterns-established:
  - "Hook parent fixtures can export values and call their own .d child to prove environment ownership."
requirements-completed:
  - "REPRO-01"
  - "REPRO-02"
  - "REG-01"
  - "REG-02"
  - "REG-03"
  - "FIX-01"
  - "FIX-02"
  - "VER-01"
  - "VER-02"
  - "VER-03"
duration: 12 min
completed: 2026-06-09
---

# Phase 1 Plan 01: Hook Double-Run Fix Summary

**Parent hook dispatch now owns child hook execution, with regression coverage for exported-variable preservation and child-only fallback dispatch**

## Performance

- **Duration:** 12 min
- **Started:** 2026-06-09T09:29:26Z
- **Completed:** 2026-06-09T09:41:11Z
- **Tasks:** 3
- **Files modified:** 2

## Accomplishments

- Added a controlled issue 6053 fixture to `test/omarchy-cli-test.sh` that fails when a parent hook's child is re-run without the parent's exported variables.
- Added child-only `.d` coverage proving fallback child dispatch still works when no parent hook file exists.
- Changed `bin/omarchy-hook` so parent hook execution and fallback child-directory execution are mutually exclusive.

## Task Commits

1. **Task 1: Add issue 6053 regression coverage** - `329e622a` (test)
2. **Task 2: Make parent and fallback child dispatch mutually exclusive** - `f4d18c60` (fix)
3. **Task 3: Run exact verification commands** - no code commit; verification evidence recorded below

## Verification Evidence

- `test/omarchy-cli-test.sh` - PASS, exit 0. Output included `ok - omarchy-hook parent hook owns .d child dispatch` and `ok - omarchy-hook child-only .d dispatch still runs`.
- `bin/omarchy commands --check` - PASS, exit 0. Output: `Command metadata check passed (305 commands)`.
- `grep -n 'elif \[\[ -d \$HOOK_DIR \]\]' bin/omarchy-hook` - PASS, output: `20:elif [[ -d $HOOK_DIR ]]; then`.
- `git diff -- bin/omarchy-hook test/omarchy-cli-test.sh` - PASS, no output after task commits.

## Files Created/Modified

- `test/omarchy-cli-test.sh` - Adds the issue 6053 parent-plus-child regression and child-only fallback fixture.
- `bin/omarchy-hook` - Uses `elif [[ -d $HOOK_DIR ]]; then` so `.d` dispatch runs only when no parent hook exists.

## Decisions Made

- Kept the source fix limited to hook dispatch control flow.
- Preserved existing parent and child hook failure messages unchanged.
- Made `test/omarchy-cli-test.sh` executable so the planned direct test command can run.

## Deviations from Plan

None - plan executed exactly as written.

## Issues Encountered

- The first direct test run failed with `Permission denied` because `test/omarchy-cli-test.sh` was tracked non-executable. The test task changed the file mode to executable so the exact planned command could run.
- The first fixture draft used `(( count++ ))` under `set -euo pipefail`, which returned non-zero on the initial zero value. This was corrected to `(( count += 1 ))` before the RED verification was accepted.
- The first hook fix attempt changed `if` to `elif` without removing the preceding `fi`, causing `bash` syntax failure. This was diagnosed during T3, fixed, and amended into the Task 2 commit before final verification.

## User Setup Required

None - no external service configuration required.

## Self-Check: PASSED

- Key modified files exist on disk.
- Production commits exist for test and fix tasks.
- All task acceptance criteria and plan-level verification commands passed after the final fix.

## Next Phase Readiness

Phase complete. No further phases are planned for this milestone.

---
*Phase: 01-Fix Hook Double-Run*
*Completed: 2026-06-09*
