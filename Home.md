# hybrid-fusion

![Structured grid cells and spiking waveforms meeting in the center through a clean adapter seam](assets/wiki-cover.png)

*Wiki cover illustration by Codex (OpenAI).*

[![DeepWiki](https://deepwiki.com/badge.svg)](https://app.devin.ai/org/your-organization-d33af45a/wiki/rmems/hybrid-fusion?branch=main)

**Backend-agnostic pure-Rust orchestrator for hybrid transformer ↔ SNN stacks.**

**Version:** 0.3.0 (not published to crates.io; use the git dependency) | **Edition:** 2024 | **MSRV:** 1.99.0 | **License:** MIT OR Apache-2.0

`hybrid-fusion` wires **Transformer** hidden states into **SpikingNetwork**
dynamics through a projector (pool → resize → tanh), and hosts the reverse path
(SNN activity → embedding → MoE routing). Since the v0.3 track it also owns a
typed **stage graph / execution plan** and **backend capability negotiation**;
plans compile from a format-neutral **`HybridTopology`** (four dimensions, no
checkpoint file), and the GGUF / Safetensors loader traits are deprecated shims
(PR #59). Math engines, checkpoint parsers and neuron models live in other
crates; the one concrete backend in-tree is the optional, feature-gated
`NeuromodSnn` adapter.

Since [PR #65](https://github.com/rmems/hybrid-fusion/pull/65) ([`3c9acf5`](https://github.com/rmems/hybrid-fusion/commit/3c9acf5)) hybrid-fusion is the **single owner of the ANN↔SNN step contract**:
`SpikingNetwork::step_frozen`, the `SpikeEncoder` / `SpikeDecoder` boundary adapters, and the
`SpikingExpertRouter` spiking MoE host were folded in from cortex-tensor with its #91–#93 fixes
(see [Spiking Router](Spiking-Router)). It is breaking: new `HybridError` variants and `PortSpec` fields.

## Forward pipeline

```text
token_ids: &[u32]
     │  Transformer::hidden_states
     ▼
Tensor  [seq_len, dim]  (or pre-pooled [dim])  ── validated: rank, seq, dim, len, finite
     │  projector::embed_to_stimuli_with_width
     ▼
stimuli: Vec<f32>  in [-1, 1], len == snn.num_channels()
     │  SpikingNetwork::step(&stimuli, &modulators)
     ▼
fired_neurons: Vec<usize>  (each < snn.num_neurons())  +  HybridOutput
```

## Start Here

| Page | Description |
|------|-------------|
| [Overview](Overview) | Short hub map |
| [Getting Started](Getting-Started) | Install, features, examples |
| [Project Structure](Project-Structure) | Modules and Cargo features |
| [Architecture](Architecture) | Ownership and data flow (Mermaid) |
| [Traits](Traits) | Transformer, SpikingNetwork, ExpertRouter, TopologySource, deprecated loaders |
| [HybridNetwork](HybridNetwork) | Forward orchestrator API |
| [Reverse Path](Reverse-Path) | ReverseHybridPath: SNN activity → embedding → MoE; a timestep is a set and `SpikingTernary` aliases `RateSum` (PR #67) |
| [MoE Routing](MoE-Routing) | Pure routing math, softmax non-finite policy |
| [Spiking Router](Spiking-Router) | SpikeEncoder / SpikeDecoder, SpikingExpertRouter (PR #65) |
| [Execution Plan](Execution-Plan) | StageGraph → HybridExecutionPlan |
| [Topology](Topology) | AnnTopology / SnnTopology / HybridTopology / TopologySource |
| [Capability Negotiation](Capability-Negotiation) | BackendCapabilities, CapabilityNegotiation |
| [Neuromod Adapter](Neuromod-Adapter) | `NeuromodSnn` over neuromod 0.7 |
| [Projector](Projector) | Pool / resize / tanh |
| [Tensor](Tensor) | Lightweight owned tensor |
| [Configs and Output](Configs-and-Output) | HybridConfig, HybridOutput, fail-closed JSON policy for non-finite values (PR #66) |
| [Reference Backends](Reference-Backends) | SimpleTransformer, SimpleSnn (mock), routers |
| [Implementing Backends](Implementing-Backends) | Guide summary |
| [Errors](Errors) | HybridError, PlanError |
| [Testing](Testing) | Unit, property, integration, smoke |
| [CI and Quality](CI-and-Quality) | GitHub Actions, MSRV job |
| [ADR 0001: Step Contract](ADR-0001-Step-Contract) | Single ANN↔SNN step contract (ADR in PR #64; hybrid-fusion side implemented in PR #65) |
| [Cross-Crate Contract](Cross-Crate-Contract) | Shapes, dtypes, non-finite policy and planned result tracks across engram-parser, cortex-tensor and hybrid-fusion (docs/contracts.md, #63) |
| [Ecosystem](Ecosystem) | Sibling crates |
| [Glossary](Glossary) | Terms |

## Features

| Feature | Default | Effect |
|---------|---------|--------|
| *(none)* | yes | Core orchestration, routing, topology, plan, capabilities |
| `backends` | off | `SimpleTransformer`, `SimpleSnn` (mock), `SyntheticExpertRouter`, `StubExpertRouter` |
| `neuromod` | off | `NeuromodSnn` real SNN adapter (pulls `neuromod` 0.7 + `rand`) |

## Quick Commands

```bash
cargo test --all-features
cargo clippy --all-targets --all-features -- -D warnings
cargo fmt --check
cargo run --features backends --example simple_hybrid
cargo test --manifest-path smoke/cortex-neuromod/Cargo.toml --locked
```

## License

Dual-licensed under MIT or Apache-2.0 at your option.

---

## Refresh references

- Wiki updates by Codex (OpenAI).
- [Source revision checked](https://github.com/rmems/hybrid-fusion/tree/c07eec7de98f02fad2461978cfceb4043e1b591d).
- [Devin DeepWiki](https://app.devin.ai/org/your-organization-d33af45a/wiki/rmems/hybrid-fusion?branch=main).
- [Dry-run placement](Execution-Plan#dry-run-placement) and [backend trait migration](Traits#implementing-the-fallible-transformer-boundary).
