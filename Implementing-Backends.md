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

## Frozen evaluation, boundary adapters, spiking router (from the guide, PR #65)

`docs/implementing-backends.md` gained three sections in PR #65 ([`3c9acf5`](https://github.com/rmems/hybrid-fusion/commit/3c9acf5)):

- **`step_frozen`**: override it only if the backend has a held-out path that leaves weights, eligibility traces and thresholds unchanged, and then add `frozen_evaluation` to `capabilities()`. Otherwise keep the fail-closed default.
- **`SpikeEncoder` / `SpikeDecoder`**: return exactly `channels` stimuli or `num_neurons` readouts, declare the scheme with `encoding()` / `decoding()`, and treat an out-of-range fired ID as an error.
- **`SpikingExpertRouter`**: the composed router must override `ExpertRouter::gate_logits`, and the backend's output population must cover the expert set; use `NeuromodSnn::identity_wired` when each expert needs its own neuron.

See [Spiking Router](Spiking-Router).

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

## Persisting to JSON (RM-1465)

The guide gained this section in [PR #66](https://github.com/rmems/hybrid-fusion/pull/66) ([`ade36a5`](https://github.com/rmems/hybrid-fusion/commit/ade36a5)): `NeuroModulators`, `HybridOutput`, `ExpertRouteOutput`, `SpikingRouteOutput`, `SpikeActivity` and `Tensor` return a serde error naming the field, index and value when any field is NaN or ±Inf, instead of writing `null`. Clamp or reject non-finite telemetry before building the struct, and wrap serialization with `?` so the error surfaces as `HybridError::Json`. `REVIEW.md` has a matching checklist item.

## Related

- [Traits](Traits) · [Topology](Topology) · [Reference Backends](Reference-Backends) · [Neuromod Adapter](Neuromod-Adapter) · [Capability Negotiation](Capability-Negotiation)

---

*Refreshed 2026-10-25 by Wiki Keeper (Grok Bot) from code at `main` @ [`ade36a5`](https://github.com/rmems/hybrid-fusion/commit/ade36a5) (package `0.3.0`, MSRV 1.99.0, through PR #66).*
