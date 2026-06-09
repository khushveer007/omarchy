# Requirements: Omarchy Issue 6053 Bugfix

**Defined:** 2026-06-09
**Core Value:** Theme hooks run exactly once in the intended environment, so theme-generated application CSS keeps valid color values.

## v1 Requirements

### Reproduction

- [x] **REPRO-01**: Maintainer can reproduce the issue 6053 failure mode with a parent hook that runs a child hook using exported variables.
- [x] **REPRO-02**: The reproduction proves the current double-run behavior can overwrite correct child-hook output with output produced without the parent exports.

### Regression

- [x] **REG-01**: A regression test fails against the current buggy `omarchy-hook` behavior.
- [x] **REG-02**: The regression test verifies `.d` hooks are not run by `omarchy-hook` when a parent hook exists.
- [x] **REG-03**: The regression test verifies `.d` hooks still run when no parent hook exists.

### Fix

- [x] **FIX-01**: `bin/omarchy-hook` uses minimal control flow so parent-hook execution and fallback `.d` execution are mutually exclusive.
- [x] **FIX-02**: Existing hook failure reporting behavior is preserved for both parent hooks and child hooks.

### Verification

- [x] **VER-01**: The new regression test passes after the fix.
- [x] **VER-02**: Existing safe command checks relevant to the Bash command surface pass.
- [x] **VER-03**: Verification output documents the exact reproduction/test command used.

## v2 Requirements

None. This is a single bugfix project.

## Out of Scope

| Feature | Reason |
|---------|--------|
| Hook framework refactor | The issue has a narrow root cause in dispatch control flow. |
| Theme or Steam CSS redesign | Broken CSS is a symptom of hook re-execution without exports. |
| Dependency upgrades | No dependency change is required for this Bash fix. |
| Broad installer or theme-set changes | The bug is localized to `bin/omarchy-hook`. |

## Traceability

| Requirement | Phase | Status |
|-------------|-------|--------|
| REPRO-01 | Phase 1 | Complete |
| REPRO-02 | Phase 1 | Complete |
| REG-01 | Phase 1 | Complete |
| REG-02 | Phase 1 | Complete |
| REG-03 | Phase 1 | Complete |
| FIX-01 | Phase 1 | Complete |
| FIX-02 | Phase 1 | Complete |
| VER-01 | Phase 1 | Complete |
| VER-02 | Phase 1 | Complete |
| VER-03 | Phase 1 | Complete |

**Coverage:**
- v1 requirements: 10 total
- Mapped to phases: 10
- Unmapped: 0

---
*Requirements defined: 2026-06-09*
*Last updated: 2026-06-09 after Phase 1 completion*
