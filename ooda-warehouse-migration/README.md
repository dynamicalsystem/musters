---
loop: ooda-warehouse-migration
product: musters
owner: dynamicalsystem
status: Observe
parent: null
blocked-by: []
worktrees: []
prs: []
triggers: []
---

# OODA warehouse migration

## Status

Observe

**Owner:** dynamicalsystem

## Context

This repo currently stores its OODA control plane in-tree under `./ooda/` on `main`
(fallback mode). The OODA specification prefers a disjoint `ooda` orphan branch in a
separate warehouse worktree, with `main` as the data plane. This loop tracks the
careful migration of the existing active loop and backlog from fallback mode to
warehouse mode without losing state.

## Observations

- `git worktree list` shows only `/work [main]`; no `ooda` worktree exists.
- `ooda/` exists in the project root with one active loop (`01-music-graph`) and
  `backlog.md`.
- No warehouse registry (`$XDG_DATA_HOME/dynamicalsystem/augment/ooda-roots`) was found.
- Loop `01-music-graph` is mid-flight in **Orient**; migration must preserve its state.
- No predecessor loops are merged but unarchived.

## Orientation

- Warehouse mode keeps the control plane out of the product clone and avoids coupling
  it to a vendor-specific directory.
- Migration is optional per spec (single-tree fallback is acceptable), but it is the
  preferred default for new products.
- The main risk is state loss for the active `01-music-graph` loop and backlog.
- A safe migration path: create the warehouse, add the `ooda` orphan-branch worktree,
  copy existing loop files, verify, then remove or deprecate the in-tree `ooda/`.

## Decision

Migrate the musters OODA control plane from in-tree fallback mode to warehouse mode.

## Action

(TBD — migration steps will be recorded here as the loop moves through Orient/Decide/Act.)

## Outcomes

### Outcome 1: Warehouse exists with the correct worktrees

Tests:
- [ ] `git worktree list` shows a worktree on the `ooda` branch.
- [ ] The warehouse root follows the XDG layout or an acceptable legacy path.

### Outcome 2: Existing loop and backlog migrate without data loss

Tests:
- [ ] `01-music-graph/README.md` is present in the warehouse `ooda/` worktree.
- [ ] `01-music-graph/` subdirectories and files are present and unchanged.
- [ ] `backlog.md` is present in the warehouse `ooda/` worktree.
- [ ] No `archived.md` or `parked.md` markers were dropped.

### Outcome 3: In-tree fallback is cleanly retired

Tests:
- [ ] The in-tree `ooda/` directory is removed from `main` or reduced to a pointer doc.
- [ ] `README.md` no longer describes `./ooda/` as the active control plane.
