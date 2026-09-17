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
| `new(transformer, snn, config)` | Construct; step starts at 0 |
| `forward(token_ids, modulators: Option<_>)` | Full pipeline → `HybridOutput` |
| `config()` | `&HybridConfig` |
| `global_step()` | Successful forward count |
| `reset()` | Zero step counter (does not reset SNN state) |

Public fields `transformer` and `snn` are part of the public surface for inspection/mutation of backends.

## Validation (no Sentry)

- Empty `token_ids` → `InputLengthMismatch { expected: 1, got: 0 }`
- `len > max_seq_len` → `InputLengthMismatch`
- Hidden 2-D width ≠ `dim()` → `InvalidConfig`

## Runtime failures (Sentry when enabled)

`snn.step` errors are captured via `telemetry::capture_error` then returned.

## Channel width

Stimuli length comes from **`snn.num_channels()`**, not necessarily `config.snn_input_channels`. Keep them aligned in real apps; tests deliberately decouple them.

---

*Last updated: September 16, 2026*
*Refreshed by: KAI (Muse) — repo state verified against main @ 3938246*
*Package tip reference: `3938246` (main)*
