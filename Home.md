# hybrid-fusion

[![DeepWiki](https://deepwiki.com/badge.svg)](https://app.devin.ai/org/your-organization-d33af45a/wiki/rmems/hybrid-fusion?branch=main)

![Wiki hero](assets/hero-16x9.jpg)

*Generated with Grok Build: Grok 4.5 · xAI Imagine (`/imagine`)*

**Backend-agnostic pure-Rust orchestrator for hybrid transformer ↔ SNN stacks.**

**Version:** 0.3.0 | **Edition:** 2024 | **License:** MIT OR Apache-2.0

`hybrid-fusion` wires **Transformer** hidden states into **SpikingNetwork** dynamics through a projector (pool → resize → tanh). Math engines, GGUF parsers, and neuron models live in other crates; this one owns the orchestration contract.

## Pipeline

```text
token_ids: &[u32]
     │  Transformer::hidden_states
     ▼
Tensor  [seq_len, dim]
     │  projector::embed_to_stimuli_with_width
     ▼
stimuli: Vec<f32>  in [-1, 1], len == snn.num_channels()
     │  SpikingNetwork::step(&stimuli, &modulators)
     ▼
fired_neurons: Vec<usize>  +  HybridOutput
```

## Start Here

| Page | Description |
|------|-------------|
| [Overview](Overview) | Short hub map |
| [Getting Started](Getting-Started) | Install, features, examples |
| [Project Structure](Project-Structure) | Modules and Cargo features |
| [Architecture](Architecture) | Ownership and data flow |
| [Traits](Traits) | Transformer, SpikingNetwork, GgufLoader |
| [MoE Routing](MoE-Routing) | Pure routing math, ExpertRouter contract |
| [Reverse Path](Reverse-Path) | ReverseHybridPath: SNN activity → embedding → MoE |
| [HybridNetwork](HybridNetwork) | Orchestrator API |
| [Projector](Projector) | Pool / resize / tanh |
| [Tensor](Tensor) | Lightweight owned tensor |
| [Configs and Output](Configs-and-Output) | HybridConfig, HybridOutput |
| [Reference Backends](Reference-Backends) | SimpleTransformer, SimpleSnn |
| [Implementing Backends](Implementing-Backends) | Guide summary |
| [Sentry Telemetry](Sentry-Telemetry) | Optional error capture |
| [Errors](Errors) | HybridError |
| [Testing](Testing) | Unit, property, integration |
| [CI and Quality](CI-and-Quality) | GitHub Actions |
| [Ecosystem](Ecosystem) | Sibling crates |
| [Glossary](Glossary) | Terms |

## Features

| Feature | Default | Effect |
|---------|---------|--------|
| *(none)* | yes | Core orchestration only |
| `backends` | off | `SimpleTransformer` + `SimpleSnn` reference impls |
| `sentry` | off | Re-export + capture on SNN/runtime errors |

## Quick Commands

```bash
cargo test --all-features
cargo clippy --all-targets --all-features -- -D warnings
cargo fmt --check
cargo run --features backends --example simple_hybrid
```

## License

Dual-licensed under MIT or Apache-2.0 at your option.

---

*Last updated: September 16, 2026*
*Refreshed by: KAI (Muse) — repo state verified against main @ 3938246*
*Package tip reference: `3938246` (main, through PR #36)*
