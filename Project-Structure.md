# Project Structure

![Wiki hero](assets/hero-16x9.jpg)

*Generated with Grok Build: Grok 4.5 · xAI Imagine (`/imagine`)*

```text
hybrid-fusion/
├── src/
│   ├── lib.rs                 # re-exports
│   ├── hybrid.rs              # HybridNetwork (try_new, forward, execution_plan)
│   ├── reverse.rs             # ReverseHybridPath, WEIGHT_SUM_TOLERANCE
│   ├── routing.rs             # pure MoE math (softmax, top-k, entropy, synthetic gates)
│   ├── projector.rs           # embed_to_stimuli*, project_spike_activity
│   ├── plan.rs                # StageGraph, HybridExecutionPlan, PlanError
│   ├── topology.rs            # AnnTopology, SnnTopology, HybridTopology, TopologySource
│   ├── capabilities.rs        # BackendCapabilities, CapabilityNegotiation
│   ├── capabilities/contract.rs
│   ├── validate.rs            # private forward-path validators
│   ├── tensor.rs
│   ├── serde_finite.rs        # fail-closed f32 serialize policy for record types (PR #66, RM-1465)
│   ├── traits.rs              # Transformer, SpikingNetwork (step, step_frozen), ExpertRouter (route, gate_logits), deprecated loader shims
│   ├── encoding.rs            # SpikeEncoder, SpikeDecoder, RateEncoder, SpikeCountDecoder (PR #65)
│   ├── spiking_router.rs      # SpikingExpertRouter, SpikingRouteOutput (PR #65)
│   ├── types.rs               # configs, HybridOutput, Dtype, ProjectionMode, TensorRole
│   ├── error.rs               # HybridError, ForwardValueStage
│   ├── telemetry.rs           # Sentry helpers
│   ├── neuromod_adapter.rs    # feature = "neuromod": NeuromodSnn
│   └── backends/              # feature = "backends"
│       ├── simple_transformer.rs
│       ├── simple_snn.rs
│       ├── stub_router.rs
│       └── synthetic_router.rs
├── tests/
│   ├── hybrid_network.rs  reverse_path.rs  execution_plan.rs
│   ├── capability_negotiation.rs  neuromod_parity.rs  topology_plan.rs
│   └── tensor_properties.rs   # proptest
├── examples/
│   ├── simple_hybrid.rs       # needs backends
│   ├── hybrid_telemetry.rs
│   ├── neuromod_memory.rs     # needs neuromod
│   └── sentry_init.rs         # needs sentry
├── smoke/cortex-neuromod/     # separate package, publish = false
├── docs/
│   ├── implementing-backends.md
│   ├── extraction-map.md
│   └── adr/0001-snn-step-contract.md   # proposed step contract (PR #64)
├── .github/workflows/ci.yml   # validate (stable) + msrv (1.99.0)
├── rust-toolchain.toml        # channel 1.99.0
├── .agents/setup  .coderabbit.yaml  AGENTS.md  CLAUDE.md  REVIEW.md  CHANGELOG.md
└── Cargo.toml
```

## Dependencies

| Dep | Role |
|-----|------|
| `serde` / `serde_json` | Config/output/plan serialization |
| `thiserror` | Error enums |
| `sentry` 0.34 (optional) | Error reporting |
| `neuromod` 0.7 (optional) | Real SNN engine behind `NeuromodSnn` (tracked exception, #44) |
| `proptest` (dev) | Property tests |

## Features

| Feature | Modules |
|---------|---------|
| default `[]` | Core only |
| `backends` | `src/backends/*` |
| `neuromod` | `src/neuromod_adapter.rs` |
| `sentry` | Re-export + capture |

## Packaging

`Cargo.toml` `exclude` drops `.agents/`, `.coderabbit.yaml`, `.github/`,
`.gitignore`, `AGENTS.md`, `CLAUDE.md` (added with PR #60), `REVIEW.md`, `docs/superpowers/`,
`rust-toolchain.toml`, and `smoke/`. `docs/implementing-backends.md` and
`docs/extraction-map.md` and `docs/adr/` **are** packaged. Release profile: `opt-level 3`, LTO,
`codegen-units = 1`. The crate is standalone (`[workspace]` table detaches it).

---

*Refreshed 2026-10-25 by Wiki Keeper (Grok Bot) from code at `main` @ [`ade36a5`](https://github.com/rmems/hybrid-fusion/commit/ade36a5) (package `0.3.0`, MSRV 1.99.0, through PR #66).*
