# Spiking Router and Encoding

![Wiki hero](assets/hero-16x9.jpg)

*Generated with Grok Build: Grok 4.5 · xAI Imagine (`/imagine`)*

Added by [PR #65](https://github.com/rmems/hybrid-fusion/pull/65) ([`3c9acf5`](https://github.com/rmems/hybrid-fusion/commit/3c9acf5), issue [#61](https://github.com/rmems/hybrid-fusion/issues/61), Linear RM-2205), which makes hybrid-fusion the single owner of the ANN↔SNN step boundary described in [ADR 0001](ADR-0001-Step-Contract). The cortex-tensor `src/snn` surface (`SnnBackend`, `SnnEncoder`, `SnnDecoder`, `SpikingMoeRouter`, `SnnCapabilities`, `SnnStepOutput`) folds into this crate together with the cortex-tensor fixes for [#91](https://github.com/rmems/cortex-tensor/issues/91), [#92](https://github.com/rmems/cortex-tensor/issues/92) and [#93](https://github.com/rmems/cortex-tensor/issues/93). Removing cortex-tensor's own copies is the separate twin issue [cortex-tensor#137](https://github.com/rmems/cortex-tensor/issues/137) (RM-2206).

## Boundary adapters (`src/encoding.rs`)

| Item | Contract |
|------|----------|
| `SpikeEncoder` | `encode(&mut self, ann_signal, channels) -> Result<Vec<f32>>` returns exactly `channels` stimuli; `reset()` (no-op default) restores streaming state; `encoding()` declares a `SpikeEncoding` (default rate, 1 timestep, unbounded). Encoder state advances on each `encode` and is not rolled back by later errors. |
| `SpikeDecoder` | `decode(&self, fired, num_neurons) -> Result<Vec<f32>>` returns exactly `num_neurons` readouts, sized by the **output population**, not the input width; `decoding()` declares a `SpikeDecoding` (default count, 1-tick window). |
| `SpikeEncoding` | `kind: SpikeEncodingKind` (`Rate`, `Latency`, `Delta`, `Population`, `Predictive`, `Other(String)`), `timesteps`, optional `range`. Equality compares the range bitwise. Every shipped encoder reports `timesteps = 1`; who loops for multi-tick encodings is still open (#61 §8). |
| `SpikeDecoding` | `kind: SpikeDecodingKind` (`Count`, `Rate`, `FirstSpikeLatency`, `Membrane`, `Other(String)`), `window`. |
| `RateEncoder { gain }` | Ported from cortex-tensor: scales each input by `gain` (default 1.0) and tiles it across the channels (expert *i* on channel `i % len`); an empty signal gives all zeros; never fails. |
| `SpikeCountDecoder` | Per-neuron spike count. Unlike the cortex-tensor decoder, an out-of-range fired ID is `HybridError::SnnSpikeOutOfRange` instead of being dropped. |

`PortSpec` mirrors these declarations as optional `encoding` / `decoding` fields (see [Execution Plan](Execution-Plan#spike-encoding-and-decoding-on-ports)).

## `SpikingExpertRouter<R, S, E, D>` (`src/spiking_router.rs`)

A host, like [`ReverseHybridPath`](Reverse-Path), composing an `ExpertRouter`, a `SpikingNetwork`, a `SpikeEncoder`, and a `SpikeDecoder`. It owns no neuron dynamics and is deliberately not a `HybridNetwork` generic. Ported from cortex-tensor's `SpikingMoeRouter`.

- `new(router, snn, encoder, decoder)` needs at least one expert (`InvalidConfig`) and `snn.num_neurons() >= router.num_experts()`, else `ConfigMismatch` on `HybridError::FIELD_SNN_NUM_NEURONS` (`"snn.num_neurons"`).
- `with_spike_boost(f32)` sets the additive boost (default `DEFAULT_SPIKE_BOOST = 1.0`); it must be finite and ≥ 0. `0.0` makes routing purely ANN-driven while the backend still steps.
- `forward(embedding, modulators)` uses the learning `step`; `forward_frozen` uses `step_frozen` and fails **before the encoder advances** unless the backend advertises `frozen_evaluation`. It never falls back to the learning path.
- `reset()` resets the backend, then the encoder only if the backend reset succeeded; the router's ANN state is untouched.
- Accessors: `router`, `router_mut`, `snn`, `snn_mut`, `encoder`, `encoder_mut`, `decoder`, `spike_boost`.

`SpikingRouteOutput` carries `route` (an `ExpertRouteOutput`), `fired_neurons`, `num_neurons`, and `hidden_gain`.

### Routing contract (#93 fixes)

- **Score** = `gate_logit + spike_boost × activity`, where `activity` is the decoder readout for the expert's neuron. The boost is additive on pre-softmax logits from `ExpertRouter::gate_logits`, so a spike can only promote its expert. Finite scores saturate at `f32::MAX`; `±Inf` gates keep their value.
- **Selection** ranks the boosted scores directly (lower expert ID on ties); `expert_weights` is their softmax.
- **`hidden_gain`** is the selected softmax mass weighted by activity normalised to the tick's peak, so it stays in `[0, 1]`. If no selected expert fired, it falls back to the dense selected mass. The caller scales its embedding with it.
- Readout index `i` is expert `i` for `i < num_experts`; extra neurons are ignored for routing but still validated. Expert isolation depends on the backend's wiring (`NeuromodSnn::identity_wired` provides it).

### Validation order

```mermaid
flowchart TD
    A["embedding + modulators"] --> M{"modulators finite?"}
    M -- no --> E0["Err (no tick consumed)"]
    M -- yes --> F{"frozen call?"}
    F -- yes --> FC{"frozen_evaluation advertised?"}
    FC -- no --> E0
    FC -- yes --> G
    F -- no --> G["router.gate_logits(embedding)<br/>count == num_experts, no NaN"]
    G -- bad --> E0
    G --> EN["encoder.encode(gates, num_channels)<br/>no NaN (EncoderStimulus)"]
    EN -- bad --> E0
    EN --> S["snn.step or snn.step_frozen"]
    S -- Err --> T["telemetry::capture_error → Err"]
    S --> V{"fired IDs in range, no duplicates?"}
    V -- no --> E1["Err SnnSpikeOutOfRange / SnnDuplicateSpike<br/>(tick consumed)"]
    V -- yes --> D["decoder.decode(fired, num_neurons)<br/>len == num_neurons, finite, >= 0"]
    D -- bad --> E2["Err NonFinite (DecoderReadout) / SnnInvalidReadout"]
    D --> B["boost logits → top-k → softmax → hidden_gain"]
    B --> O["SpikingRouteOutput"]
```

Everything checkable before the tick is checked before it, so a rejected call never consumes a tick and a stateful encoder never advances for a tick the backend rejects. Errors after the tick have consumed it; `reset` is the recovery path.

## Related

[Traits](Traits) · [MoE Routing](MoE-Routing) · [Neuromod Adapter](Neuromod-Adapter) · [Errors](Errors) · [ADR 0001](ADR-0001-Step-Contract)

---

*Added 2026-10-25 by Wiki Keeper (Grok Bot) from code at `main` @ [`3c9acf5`](https://github.com/rmems/hybrid-fusion/commit/3c9acf5) (package `0.3.0`, MSRV 1.99.0, through PR #65).*
