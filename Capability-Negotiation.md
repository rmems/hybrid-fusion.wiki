# Capability Negotiation

![Wiki hero](assets/hero-16x9.jpg)

*Generated with Grok Build: Grok 4.5 · xAI Imagine (`/imagine`)*

`src/capabilities.rs` (+ `src/capabilities/contract.rs`), issue #41. Backends
publish a side-effect-free `BackendCapabilities` report; a
`CapabilityNegotiation` checks a compiled [execution plan](Execution-Plan)
against offered backends **before** anything runs. There is no device management.

## `BackendCapabilities`

| Field | Meaning |
|-------|---------|
| `backend_name` | Static identity, e.g. `"neuromod::SpikingNetwork"` |
| `domains` | Sorted, deduplicated `ExecutionDomain`s |
| `dtypes` | Activation dtypes (`BTreeSet<Dtype>`) |
| `hidden_dim`, `channels`, `num_neurons`, `max_sequence`, `max_batch` | `Option<usize>`; unset = not advertised |
| `streaming`, `stateful`, `reset` | `bool` |
| `device` | `DeviceHint::Host` or `Accelerated` — a hint, never a compatibility requirement |
| `features` | Sorted `RequiredFeature` names |

Constructors `ann(name)`, `snn(name)`, `adapter(name)`, `moe(name)` plus
`with_*` builders; `supports_domain(d)`. Absent fields fail requirements that
need them instead of assuming a matching default.

### What in-tree backends report

| Backend | Report |
|---------|--------|
| `Transformer` default | ANN, derived from `dim()` / `max_seq_len()` |
| `SpikingNetwork` default | SNN, f32, channels, num_neurons, max_sequence 1, feature `step` |
| `SimpleSnn` | default + `stateful`, `reset`; features `step` only. Its modulator gain heuristic is intentionally **not** advertised as `neuromodulation`, so negotiation never treats it as a substitute for `NeuromodSnn` |
| `NeuromodSnn` | `"neuromod::SpikingNetwork"`, f32, channels, num_neurons, max_sequence 1, stateful, reset; features `step`, `caller_rng`, `plasticity`, `neuromodulation`; `frozen_evaluation` absent |

Unit tests in `src/backends/simple_snn.rs` and `src/neuromod_adapter.rs` lock each
report to real behavior: advertised width is exact, fired IDs stay inside the
advertised population, advertised reset restores pre-step dynamics, and (for
`NeuromodSnn`) the seeded RNG drives input encoding while plasticity and
neuromodulation actually change weights. A backend that does not advertise
`reset` gets the trait default, which returns an unsupported-operation error.

## Alignment with cortex-tensor

The report is checked against the capability reports rmems/cortex-tensor
publishes (`SnnCapabilities` in `src/snn/mod.rs`, `AnnCapabilities` in
`src/stage.rs`), per the module docs in `src/capabilities.rs`:

- `backend_name`: cortex's neuromod adapter (`NeuromodNetwork`) and this
  crate's `NeuromodSnn` both report `"neuromod::SpikingNetwork"`. Cortex's
  reference executor reports `"reference"`.
- `dtypes` corresponds to `AnnCapabilities::supported_dtypes`. The reference
  executor here advertises F32 only; cortex's set is F32, F16, and BF16.
- `AnnCapabilities::supported_tags` (stage kinds) is **not** mirrored. The
  compiled plan records each stage's kind, but negotiation does not ask a
  backend whether it can execute that kind. Translating a live cortex
  `AnnExecutor` into this report is RM-1831.
- `stateful` means the same as `AnnCapabilities::stateful`.
- `caller_rng`, `plasticity`, `neuromodulation`, `frozen_evaluation` are the
  `SnnCapabilities` flags. `reset` is not one of them: cortex requires
  `SnnBackend::reset` on every backend, while this crate keeps reset optional.
- Neither cortex report has a device field, so `device` stays a hint.

## `StageRequirement`

`StageRequirement::new(stage, domain)` then optional `with_dtype`,
`with_hidden_dim`, `with_channels`, `with_num_neurons`, `with_max_sequence`,
`with_batch`, `requires_streaming`, `requires_stateful`, `requires_reset`,
`with_feature`. Unset fields are not checked. The named `"reset"` feature is
normalized to the typed reset capability.

## `CapabilityNegotiation`

```rust
let report = CapabilityNegotiation::new(FallbackPolicy::Forbid)
    .offer(BackendId::new("snn-a"), snn_a.capabilities())
    .prefer(stage_id, BackendId::new("snn-a"))
    .negotiate(&plan, &[StageRequirement::new(stage_id, ExecutionDomain::Snn)
                           .with_channels(64).requires_reset()])?;
```

- `FallbackPolicy::Forbid` (default) never substitutes.
  `AllowNamed` substitutes only the backend given via `fallback_to(stage, id)`,
  including when the preferred backend was not offered.
- Each requirement's domain must equal the stage's resolved domain; a stage may
  appear once; empty backend IDs are rejected; a fallback without a preference is rejected.
- Result: `NegotiationReport` with `selection(stage)`, `fallbacks()`,
  `outcomes()`; each `NegotiationOutcome` is `Selected(id)` or
  `Fallback { rejected, selected }`.

## Negotiation errors (`PlanError`)

| Variant | When |
|---------|------|
| `UnknownStage` | Requirement names a missing stage |
| `InvalidParameters` | Domain disagrees with the compiled stage, duplicate stage, empty ID, fallback without preference |
| `UnsupportedBackend { stage, domain, reason }` | No usable offer for the domain |
| `IncompatibleCapability { stage, field, required, backend }` | `field` is a stable name: `dtype`, `channels`, `num_neurons`, `hidden_dim`, `max_sequence`, `max_batch`, `streaming`, `stateful`, `reset` |
| `UnsupportedFeature { stage, feature }` | Required feature absent |
| `SemanticMismatch { stage, rejected, candidate, reason }` | Named fallback fits shape but not features |

These four variants were added in #41 (**breaking** for exhaustive matches).
Tests: `tests/capability_negotiation.rs` (41 tests). PR #56 added rejection
guarantees: an empty backend identity is rejected before selection, identical
duplicate stage requirements are rejected, a malformed fallback preference is
rejected before any requirement is evaluated, an unknown feature name never
matches a report that omits it, `Forbid` never substitutes a named fallback, and
`AllowNamed` does not fall through to another offer when the named fallback is absent.

---

*Refreshed 2026-10-15 by Wiki Keeper (Grok Bot) from code at `main` @ [`1dc6dc9`](https://github.com/rmems/hybrid-fusion/commit/1dc6dc9ee5ee5a9484159a491e6269a415024fa6) (package `0.3.0`, MSRV 1.99.0, through PR #58).*
