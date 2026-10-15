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
| `NonFinite { stage, index }` | NaN/±Inf; `stage: ForwardValueStage` = `HiddenState` \| `Embedding` \| `Stimuli` |
| `ZeroSnnChannels` | SNN reports zero input channels |
| `SnnStep(String)` | SNN internal failure or fired ID outside output population |
| `ExecutionPlan(PlanError)` | Plan build / negotiation failure (`#[from]`) |
| `Io` / `Json` | From std / serde_json |

Only `SnnStep` failures raised by `snn.step` are sent to Sentry from `forward`;
validation and contract variants are returned without capture.

`PlanError` (in `src/plan.rs`) is documented on [Execution Plan](Execution-Plan),
[Topology](Topology) (`InvalidTopology`, PR #59) and [Capability Negotiation](Capability-Negotiation).

---

*Refreshed 2026-10-15 by Wiki Keeper (Grok Bot) from code at `main` @ [`506ff5b`](https://github.com/rmems/hybrid-fusion/commit/506ff5b574c715286b1329b8bc61177656344eeb) (package `0.3.0`, MSRV 1.99.0, through PR #59).*
