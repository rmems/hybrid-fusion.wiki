# Errors

![Wiki hero](assets/hero-16x9.jpg)

*Generated with Grok Build: Grok 4.5 · xAI Imagine (`/imagine`)*

`src/error.rs` — `thiserror`. `pub type Result<T> = std::result::Result<T, HybridError>;`
`HybridError` is **exhaustive** (no `#[non_exhaustive]`): new variants are breaking for downstream `match`.

| Variant | When |
|---------|------|
| `InvalidConfig(String)` | Bad setup, zero output population, router-contract violations, NaN softmax scores |
| `ConfigMismatch { field, configured, backend }` | `try_new` disagreement (field names in `HybridError::FIELD_*`) |
| `ModelLoad { path, reason }` | Load failures |
| `UnsupportedFormat(String)` | Unknown format |
| `MissingTensor { name, path }` | Checkpoint tensor missing |
| `GgufParse(String)` | GGUF parse (deprecated loader shim path) |
| `SafetensorsParse(String)` | Safetensors header / shard-index parse |
| `InputLengthMismatch { expected, got }` | Empty tokens, over `max_seq_len`, SNN stimulus width |
| `HiddenStateRank { got }` | Hidden rank not 1 or 2 |
| `HiddenStateSeqLen { expected, got }` | Rank-2 sequence ≠ token count |
| `HiddenStateDim { expected, got }` | Last axis ≠ `dim()` |
| `HiddenStateDataLen { expected, got }` | Backing length ≠ shape product |
| `NonFinite { stage, index }` | NaN/±Inf; `stage: ForwardValueStage` = `HiddenState` \| `Embedding` \| `Stimuli` \| `EncoderStimulus` \| `DecoderReadout` (last two added in PR #65 for [`SpikingExpertRouter`](Spiking-Router)) |
| `ZeroSnnChannels` | SNN reports zero input channels |
| `SnnStep(String)` | SNN internal failure; also the default `step_frozen` ("frozen evaluation is not supported by this backend") |
| `SnnSpikeOutOfRange { neuron, num_neurons }` | Fired ID outside `0..num_neurons` (PR #65; was free-text `SnnStep`) |
| `SnnDuplicateSpike { neuron }` | Backend reported the same neuron twice in one tick (PR #65) |
| `SnnInvalidReadout { index, value }` | `SpikeDecoder` readout negative or ±Inf (NaN is `NonFinite`) (PR #65) |
| `ExecutionPlan(PlanError)` | Plan build / negotiation failure (`#[from]`) |
| `Io` / `Json` | From std / serde_json. Since PR #66 (RM-1465) serializing a record with a non-finite `f32` field yields a `serde_json::Error` that surfaces here as `Json` |

Only errors returned by `snn.step` (or `step_frozen` in `SpikingExpertRouter`) are sent to Sentry;
validation and contract variants, including the fired-ID checks, are returned without capture.

PR #65 ([`3c9acf5`](https://github.com/rmems/hybrid-fusion/commit/3c9acf5)) added the three `Snn*` variants and the two `ForwardValueStage` values, a breaking change for downstream `match` arms, plus `HybridError::FIELD_SNN_NUM_NEURONS` (`"snn.num_neurons"`).

`PlanError` (in `src/plan.rs`) is documented on [Execution Plan](Execution-Plan),
[Topology](Topology) (`InvalidTopology`, PR #59) and [Capability Negotiation](Capability-Negotiation).

---

*Refreshed 2026-10-25 by Wiki Keeper (Grok Bot) from code at `main` @ [`ade36a5`](https://github.com/rmems/hybrid-fusion/commit/ade36a5) (package `0.3.0`, MSRV 1.99.0, through PR #66).*
