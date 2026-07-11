# musters

A coordination primitive: herd a roster to a locus at a moment, with an optional transaction chain.

Migrated from [gazette](https://github.com/DynamicalSystem/gazette) loop 08 (music-graph).

## OODA

Loops live on the [`ooda`](https://github.com/dynamicalsystem/musters/tree/ooda) orphan branch.

- `01-music-graph` -- the observe-orient-act loop that spawned this repo ([README](https://github.com/dynamicalsystem/musters/blob/ooda/01-music-graph/README.md))
- `ooda-warehouse-migration` -- housekeeping loop for the fallback -> warehouse migration ([README](https://github.com/dynamicalsystem/musters/blob/ooda/ooda-warehouse-migration/README.md))

## Spikes

- [`spikes/muster_receive_spike.py`](spikes/muster_receive_spike.py) -- Signal muster send/receive proof-of-concept

## Status

[~] `01-music-graph` is parked on the `ooda` branch while the control plane migrates from in-tree fallback to the `ooda` orphan branch.
