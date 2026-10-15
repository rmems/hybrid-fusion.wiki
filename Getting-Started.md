# Getting Started

![Wiki hero](assets/hero-16x9.jpg)

*Generated with Grok Build: Grok 4.5 · xAI Imagine (`/imagine`)*

## Requirements

Rust **1.99.0** or newer (`rust-version` applies to every build, with or without
features). The repo's `rust-toolchain.toml` pins 1.99.0 for local work.

## Install

hybrid-fusion 0.3.0 is not published on crates.io; depend on the git repo:

```toml
[dependencies]
hybrid-fusion = { git = "https://github.com/rmems/hybrid-fusion", branch = "main" }

# Optional features:
# hybrid-fusion = { git = "...", features = ["backends"] }
# hybrid-fusion = { git = "...", features = ["neuromod"] }
# hybrid-fusion = { git = "...", features = ["sentry", "backends"] }
```

## Trait-only wiring (production style)

```rust
use hybrid_fusion::{HybridConfig, HybridNetwork};

// Implement Transformer + SpikingNetwork for your backends, then:
// let mut net = HybridNetwork::try_new(my_transformer, my_snn, HybridConfig::tiny())?;
// let out = net.forward(&[1, 2, 3, 4], None)?;
```

`try_new` rejects disagreeing transformer dim, max sequence length or SNN channel
count up front (`HybridError::ConfigMismatch`). `new` still exists as an
unvalidated compatibility constructor.

## Examples

```bash
cargo run --features backends --example simple_hybrid    # SimpleTransformer + SimpleSnn mock
cargo run --example hybrid_telemetry                      # no features
cargo run --features neuromod --example neuromod_memory   # 16,384-in / 8-out NeuromodSnn, prints matrix payload
SENTRY_DSN=https://...@... cargo run --features sentry --example sentry_init
```

Empty/missing `SENTRY_DSN` → client disabled (no network).

## Develop

```bash
cargo fmt --check
cargo clippy --all-targets --all-features -- -D warnings
cargo test --all-features
cargo test --manifest-path smoke/cortex-neuromod/Cargo.toml --locked
```

## Next

- [Traits](Traits) · [HybridNetwork](HybridNetwork) · [Implementing Backends](Implementing-Backends)

---

*Refreshed 2026-10-15 by Wiki Keeper (Grok Bot) from code at `main` @ [`506ff5b`](https://github.com/rmems/hybrid-fusion/commit/506ff5b574c715286b1329b8bc61177656344eeb) (package `0.3.0`, MSRV 1.99.0, through PR #59).*
