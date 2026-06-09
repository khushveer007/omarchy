# Roadmap: Omarchy Issue 6053 Bugfix

## Overview

This roadmap contains one focused phase to reproduce issue 6053, lock the failure in a regression test, apply the minimal `omarchy-hook` control-flow fix, and verify that both parent-hook and child-only hook behavior remain correct. It deliberately excludes refactors, dependency changes, and styling work.

## Phases

**Phase Numbering:**
- Integer phases (1, 2, 3): Planned milestone work
- Decimal phases (2.1, 2.2): Urgent insertions (marked with INSERTED)

Decimal phases appear between their surrounding integers in numeric order.

- [x] **Phase 1: Fix Hook Double-Run** - Reproduce issue 6053, add regression coverage, apply minimal hook dispatch fix, and verify behavior.

## Phase Details

### Phase 1: Fix Hook Double-Run
**Goal**: `omarchy-hook` must not re-run `<name>.d` scripts when a parent hook exists, while preserving child-only hook execution.
**Depends on**: Nothing (first phase)
**Requirements**: [REPRO-01, REPRO-02, REG-01, REG-02, REG-03, FIX-01, FIX-02, VER-01, VER-02, VER-03]
**Success Criteria** (what must be TRUE):
  1. A controlled test fixture reproduces the double-run overwrite described in issue 6053 before the fix.
  2. A regression test proves parent hooks are responsible for their own `.d` children and `omarchy-hook` does not run them again.
  3. A regression test proves `.d` child hooks still execute when no parent hook file exists.
  4. `bin/omarchy-hook` changes only the minimal dispatch logic needed for the bug.
  5. The new regression test and relevant existing command checks pass after the fix.
**Plans**: 1 plan

Plans:
- [x] 01-01: Reproduce issue 6053, add regression test coverage, apply minimal `omarchy-hook` fix, and verify.

## Progress

**Execution Order:**
Phases execute in numeric order: 1

| Phase | Plans Complete | Status | Completed |
|-------|----------------|--------|-----------|
| 1. Fix Hook Double-Run | 1/1 | Complete | 2026-06-09 |
