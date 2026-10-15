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

## RM-1940 migration (from the guide)

- `NeuromodSnn::new(inputs)` → `new(inputs, outputs)?`; `with_seed(inputs, seed)` →
  `with_seed(inputs, outputs, seed)?`.
- `HybridOutput.num_neurons` is required on struct literals and in serialized records.
- `SpikeActivity::from_fired(fired, snn.num_neurons())` and configure the reverse host
  with the same output count.

## Related

- [Traits](Traits) · [Reference Backends](Reference-Backends) · [Neuromod Adapter](Neuromod-Adapter) · [Capability Negotiation](Capability-Negotiation)

---

*Refreshed 2026-10-14 by Wiki Keeper (Grok Bot) from code at `main` @ [`0cbf460`](https://github.com/rmems/hybrid-fusion/commit/0cbf4602226941c09abacc93e3921cb35fea56ba) (package `0.3.0`, MSRV 1.99.0, through PR #55).*
