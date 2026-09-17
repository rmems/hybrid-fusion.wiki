# Getting Started

![Wiki hero](assets/hero-16x9.jpg)

*Generated with Grok Build: Grok 4.5 · xAI Imagine (`/imagine`)*

## Install

```toml
[dependencies]
hybrid-fusion = { git = "https://github.com/Limen-Neural/hybrid-fusion", branch = "main" }

# Optional:
# hybrid-fusion = { git = "...", features = ["backends"] }
# hybrid-fusion = { git = "...", features = ["sentry", "backends"] }
```

## Trait-only wiring (production style)

```rust
use hybrid_fusion::{HybridConfig, HybridNetwork, NeuroModulators};

// Implement Transformer + SpikingNetwork for your backends, then:
// let mut net = HybridNetwork::new(my_transformer, my_snn, HybridConfig::tiny());
// let out = net.forward(&[1, 2, 3, 4], None)?;
```

## Reference backends example

```bash
cargo run --features backends --example simple_hybrid
```

Uses `SimpleTransformer` + `SimpleSnn` with `HybridConfig::tiny()`.

## Telemetry demo (no backends feature)

```bash
cargo run --example hybrid_telemetry
```

## Sentry demo

```bash
SENTRY_DSN=https://...@... \
  cargo run --features sentry --example sentry_init
```

Empty/missing DSN → client disabled (no network).

## Develop

```bash
cargo fmt --check
cargo clippy --all-targets --all-features -- -D warnings
cargo test --all-features
```

## Next

- [Traits](Traits)
- [HybridNetwork](HybridNetwork)
- [Implementing Backends](Implementing-Backends)

---

*Last updated: September 16, 2026*
*Refreshed by: KAI (Muse) — repo state verified against main @ 3938246*
*Package tip reference: `3938246` (main)*
