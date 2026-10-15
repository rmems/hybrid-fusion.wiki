# Implementing Backends

![Wiki hero](assets/hero-16x9.jpg)

*Generated with Grok Build: Grok 4.5 · xAI Imagine (`/imagine`)*

Full guide lives in-repo: [`docs/implementing-backends.md`](https://github.com/rmems/hybrid-fusion/blob/main/docs/implementing-backends.md).
It is now **included** in the published crate package (only agent/CI/dev paths are excluded).

## Summary contract

1. Implement `Transformer` and/or `SpikingNetwork` (and `ExpertRouter` for the reverse path).
2. Hidden states: rank-2 `[seq, dim]` with `seq == token_ids.len()` and `dim == dim()`
   (or a rank-1 pre-pooled `[dim]`); backing length must match; all values finite.
3. SNN: accept `num_channels()` floats in [-1, 1]; return IDs in `0..num_neurons()`.
   **Override `num_neurons()`** if outputs ≠ inputs.
4. If you advertise reset or state, override `reset()` and `capabilities()` accordingly;
   `capabilities()` must be side-effect free.
5. Wire with `HybridNetwork::try_new`, so config widths are checked against your backend.
6. Prefer `Err(HybridError::…)` over panics in `step`.

## Common pitfalls

| Issue | Result / fix |
|-------|--------------|
| Config disagrees with backend | `try_new` → `ConfigMismatch`; align config |
| Hidden dim ≠ `dim()` | `HiddenStateDim` |
| Rank-2 seq ≠ token count | `HiddenStateSeqLen` |
| NaN / Inf in hidden states | `NonFinite { stage: HiddenState, .. }` |
| Zero-dim tensor | Panics in `Tensor` — never construct |
| Empty / overlong tokens | `InputLengthMismatch`, checked before `hidden_states` |
| Fired ID ≥ `num_neurons()` | `SnnStep`, counter not advanced |
| Using input width for `SpikeActivity::from_fired` | Use `num_neurons()` (RM-1940) |
| Ignoring modulator defaults | Design for default `NeuroModulators` |

## Migrating off format-specific loaders (from the guide, PR #59)

`GgufLoader`, `GgufLayout`, `SafetensorsLoader` and `SafetensorsLayout` are
deprecated shims (behavior unchanged). Do not implement a new GGUF or
Safetensors parser against them.

| Today | Replacement |
|-------|-------------|
| Opening a checkpoint (mmap, header inventory) | engram-parser; hybrid-fusion opens no checkpoint files |
| A layout type as the description of the file | Inventory stays in engram-parser; do not feed a layout to `HybridExecutionPlan` |
| Widths for a forward / reverse plan | `AnnTopology` (caller-built or from a `TopologySource`) + caller `SnnTopology` → `HybridTopology` → `from_topology`; `from_reverse_topology` takes the router `embed_dim` separately |
| SNN input channels / output population | Explicit `SnnTopology`; never from checkpoint metadata |

See [Topology](Topology).

## RM-1940 migration (from the guide)

- `NeuromodSnn::new(inputs)` → `new(inputs, outputs)?`; `with_seed(inputs, seed)` →
  `with_seed(inputs, outputs, seed)?`.
- `HybridOutput.num_neurons` is required on struct literals and in serialized records.
- `SpikeActivity::from_fired(fired, snn.num_neurons())` and configure the reverse host
  with the same output count.

## Related

- [Traits](Traits) · [Topology](Topology) · [Reference Backends](Reference-Backends) · [Neuromod Adapter](Neuromod-Adapter) · [Capability Negotiation](Capability-Negotiation)

---

*Refreshed 2026-10-15 by Wiki Keeper (Grok Bot) from code at `main` @ [`506ff5b`](https://github.com/rmems/hybrid-fusion/commit/506ff5b574c715286b1329b8bc61177656344eeb) (package `0.3.0`, MSRV 1.99.0, through PR #59).*
