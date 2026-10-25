# HybridNetwork

![Wiki hero](assets/hero-16x9.jpg)

*Generated with Grok Build: Grok 4.5 · xAI Imagine (`/imagine`)*

`src/hybrid.rs`

```rust
pub struct HybridNetwork<T: Transformer, S: SpikingNetwork> {
    pub transformer: T,
    pub snn: S,
    // config, global_step private
}
```

## API

| Method | Behavior |
|--------|----------|
| `try_new(transformer, snn, config) -> Result<Self>` | **Preferred.** Validates config against backend-reported sizes without running inference |
| `new(transformer, snn, config) -> Self` | Unvalidated pre-1.0 compatibility constructor; never panics |
| `forward(token_ids, modulators: Option<_>) -> Result<HybridOutput>` | Full pipeline |
| `execution_plan() -> Result<HybridExecutionPlan>` | Structural plan built from backend-reported sizes ([Execution Plan](Execution-Plan)) |
| `config()` | `&HybridConfig` |
| `global_step()` | Successful forward count (`u64`, saturating) |
| `reset()` | Zero the step counter (does **not** reset SNN state; call `snn.reset()` for that) |

## `try_new` checks

Each pair must be non-zero and equal, else `HybridError::ConfigMismatch { field, configured, backend }`:

| `field` constant | Config | Backend |
|------------------|--------|---------|
| `HybridError::FIELD_TRANSFORMER_DIM` = `"transformer.dim"` | `config.transformer.dim` | `Transformer::dim()` |
| `FIELD_TRANSFORMER_MAX_SEQ_LEN` = `"transformer.max_seq_len"` | `config.transformer.max_seq_len` | `Transformer::max_seq_len()` |
| `FIELD_SNN_INPUT_CHANNELS` = `"snn_input_channels"` | `config.snn_input_channels` | `SpikingNetwork::num_channels()` |

It also requires a non-zero `num_neurons()` (`InvalidConfig`). Output population
need not equal input width.

## `forward` validation (returned without Sentry, counter unchanged)

| Check | Error |
|-------|-------|
| Empty `token_ids` | `InputLengthMismatch { expected: 1, got: 0 }` |
| `len > max_seq_len()` | `InputLengthMismatch` |
| `num_channels() == 0` | `ZeroSnnChannels` |
| `num_neurons() == 0` | `InvalidConfig` |
| Hidden rank not 1 or 2 | `HiddenStateRank` |
| Rank-2 seq ≠ `token_ids.len()` | `HiddenStateSeqLen` |
| Last axis ≠ `dim()` | `HiddenStateDim` |
| `data.len()` ≠ shape product | `HiddenStateDataLen` |
| Non-finite hidden / embedding / stimuli | `NonFinite { stage, index }` |

## Runtime failures

- `snn.step` errors are captured via `telemetry::capture_error` (Sentry when the
  feature is on) and returned.
- A fired ID `>= num_neurons()` returns `SnnSpikeOutOfRange { neuron, num_neurons }` and a
  neuron reported twice in one tick returns `SnnDuplicateSpike { neuron }`, both without
  incrementing `global_step` (the backend may already have advanced; no rollback is implied).
  Before PR #65 ([`3c9acf5`](https://github.com/rmems/hybrid-fusion/commit/3c9acf5)) an out-of-range ID was a free-text `SnnStep` and duplicates were not checked.

## Channel width

Stimuli length comes from **`snn.num_channels()`**; `try_new` makes it equal to
`config.snn_input_channels`. With `new` they may differ (tests decouple them on purpose).

---

*Refreshed 2026-10-25 by Wiki Keeper (Grok Bot) from code at `main` @ [`3c9acf5`](https://github.com/rmems/hybrid-fusion/commit/3c9acf5) (package `0.3.0`, MSRV 1.99.0, through PR #65).*
