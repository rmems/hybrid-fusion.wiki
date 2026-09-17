# Project Structure

![Wiki hero](assets/hero-16x9.jpg)

*Generated with Grok Build: Grok 4.5 · xAI Imagine (`/imagine`)*

```text
hybrid-fusion/
├── src/
│   ├── lib.rs
│   ├── hybrid.rs          # HybridNetwork
│   ├── projector.rs       # embed_to_stimuli*
│   ├── tensor.rs
│   ├── traits.rs
│   ├── types.rs
│   ├── error.rs
│   ├── telemetry.rs       # Sentry helpers
│   └── backends/          # feature = "backends"
│       ├── mod.rs
│       ├── simple_transformer.rs
│       └── simple_snn.rs
├── tests/
│   ├── hybrid_network.rs
│   └── tensor_properties.rs   # proptest
├── examples/
│   ├── simple_hybrid.rs       # needs backends
│   ├── hybrid_telemetry.rs
│   └── sentry_init.rs         # needs sentry
├── docs/
│   └── implementing-backends.md
├── .github/workflows/ci.yml
├── AGENTS.md / REVIEW.md
└── Cargo.toml
```

## Dependencies

| Dep | Role |
|-----|------|
| `serde` / `serde_json` | Config/output serialization |
| `thiserror` | HybridError |
| `sentry` (optional) | Error reporting |
| `proptest` (dev) | Property tests |

**No** concrete math/SNN/GGUF crates in `Cargo.toml` by design.

## Features

| Feature | Modules |
|---------|---------|
| default `[]` | Core only |
| `backends` | `src/backends/*` |
| `sentry` | Re-export + capture |

---

*Last updated: September 16, 2026*
*Refreshed by: KAI (Muse) — repo state verified against main @ 3938246*
*Package tip reference: `3938246` (main)*
