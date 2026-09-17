# Testing

![Wiki hero](assets/hero-16x9.jpg)

*Generated with Grok Build: Grok 4.5 · xAI Imagine (`/imagine`)*

```bash
cargo test --all-features
```

## Layers

| Suite | Path | Focus |
|-------|------|-------|
| Hybrid unit | `src/hybrid.rs` | shapes, empty/overlong, step counter, channel independence |
| Projector unit | `src/projector.rs` | pool, width, bounds |
| SimpleSnn / SimpleTransformer | `backends/*` | fire, leak, modulators, determinism |
| Telemetry | `src/telemetry.rs` | report preserves variant; no hub panic |
| Integration | `tests/hybrid_network.rs` | public API mocks, modulator propagation, mismatch config |
| Property | `tests/tensor_properties.rs` | proptest zero-dim rejection, tanh bounds, resize length |

## Guidance

- Prefer public API in integration tests.
- Keep SNN channel width intentionally decoupled from config defaults to catch projector wiring bugs.

---

*Last updated: September 16, 2026*
*Refreshed by: KAI (Muse) — repo state verified against main @ 3938246*
*Package tip reference: `3938246` (main)*
