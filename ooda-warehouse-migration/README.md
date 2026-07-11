---
loop: ooda-warehouse-migration
product: musters
owner: dynamicalsystem
status: Act
parent: null
blocked-by: []
worktrees: []
prs: []
triggers:
  - when: ooda-warehouse-migration reaches Closed
    then: "set up warehouse worktrees for musters"
---

# [ARCHIVED] OODA warehouse migration

## Status

Act

**Owner:** dynamicalsystem

## Context

This repo stored its OODA control plane in-tree under `./ooda/` on `main` (fallback
mode). The OODA specification prefers a disjoint `ooda` orphan branch for the control
plane, with `main` as the data plane. This loop tracks the branch-level migration.
Worktree setup is intentionally out of scope here and will follow as a separate loop.

## Observations

- `git worktree list` showed only `/work [main]`; no `ooda` worktree existed.
- `ooda/` existed in the project root with one active loop (`01-music-graph`) and
  `backlog.md`.
- No warehouse registry (`$XDG_DATA_HOME/dynamicalsystem/augment/ooda-roots`) was found.
- Loop `01-music-graph` was mid-flight in **Orient**; migration needed to preserve state.
- No predecessor loops were merged but unarchived.

## Orientation

- Warehouse mode keeps the control plane out of the product clone and avoids coupling
  it to a vendor-specific directory.
- Migration is optional per spec (single-tree fallback is acceptable), but it is the
  preferred default for new products.
- The main risk was state loss for the active `01-music-graph` loop and backlog.
- Because the active loop was editing `main`-side files, the safest path was to park it
  before moving the control plane.
- Branches come before worktrees: establish a clean `ooda` orphan branch first, then add
  warehouse worktrees in a follow-up loop.

## Decision

Migrate the musters OODA control plane from in-tree fallback mode to a proper `ooda`
orphan branch. Park `01-music-graph` during the move. Defer warehouse worktree setup.

## Action

- Parked `01-music-graph` on `main` by adding `[PARKED]` to its heading and creating
  `parked.md`.
- Created an orphan `ooda` branch and copied the full control plane to it:
  - `01-music-graph/` (including its `parked.md` marker)
  - `backlog.md`
  - `ooda-warehouse-migration/`
- Pushed `ooda` to `origin`.
- Removed `ooda/` from `main` and updated `README.md` to point to the `ooda` branch.
- Pushed `main` to `origin`.

## Outcomes

### Outcome 1: `ooda` orphan branch exists and is pushed

Tests:
- [x] `git ls-tree -r --name-only ooda` shows loops and backlog at the branch root.
- [x] `origin/ooda` exists and matches local `ooda`.

### Outcome 2: Existing loop and backlog migrated without data loss

Tests:
- [x] `01-music-graph/README.md` is present on the `ooda` branch.
- [x] `01-music-graph/` subdirectories and files are present and unchanged.
- [x] `backlog.md` is present on the `ooda` branch.
- [x] `01-music-graph/parked.md` marker was preserved.

### Outcome 3: In-tree fallback is cleanly retired

Tests:
- [x] The in-tree `ooda/` directory is removed from `main`.
- [x] `README.md` no longer describes `./ooda/` as the active control plane.
- [x] `origin/main` matches local `main`.
