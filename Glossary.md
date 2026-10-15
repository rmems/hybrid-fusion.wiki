# Glossary

![Wiki hero](assets/hero-16x9.jpg)

*Generated with Grok Build: Grok 4.5 · xAI Imagine (`/imagine`)*

| Term | Definition |
|------|------------|
| **HybridNetwork** | Forward orchestrator `T: Transformer, S: SpikingNetwork` |
| **ReverseHybridPath** | Reverse host: `SpikeActivity` → projection → `ExpertRouter` |
| **Projector** | Pool → resize → tanh adapter to SNN width (forward); activity features (reverse) |
| **Stimuli** | Bounded SNN input vector in [-1, 1], length `num_channels()` |
| **num_channels / num_neurons** | SNN input width vs output population (separate axes since RM-1940) |
| **NeuroModulators** | dopamine, cortisol, acetylcholine, tempo, aux_dopamine |
| **StageGraph / HybridExecutionPlan** | Typed stage DAG and its validated, deterministic compiled form |
| **HybridTopology** | Format-neutral planning input: `AnnTopology` (hidden width, max sequence) + `SnnTopology` (input channels, output population) |
| **TopologySource** | Trait that supplies the ANN half of a topology; adapter point for checkpoint-derived dims |
| **ExecutionDomain** | `Auto`, `Ann`, `Snn`, `Moe`, `Adapter` |
| **BackendCapabilities** | Side-effect-free report of what a backend can run |
| **CapabilityNegotiation** | Matches stage requirements to offered backends under a `FallbackPolicy` |
| **NeuromodSnn** | Real SNN adapter over neuromod 0.7 (feature `neuromod`) |
| **Reference backends** | `SimpleTransformer` / `SimpleSnn` (mock) / routers under feature `backends` |
| **WEIGHT_SUM_TOLERANCE** | `8 * f32::EPSILON` bound on router weight sums |
| **global_step** | Count of successful `forward` / `forward_activity` calls |
| **Trait-only** | No concrete math/SNN deps in core; `neuromod` is the tracked optional exception |

## See Also

- [Home](Home) · [HybridNetwork](HybridNetwork) · [Traits](Traits)

---

*Refreshed 2026-10-15 by Wiki Keeper (Grok Bot) from code at `main` @ [`506ff5b`](https://github.com/rmems/hybrid-fusion/commit/506ff5b574c715286b1329b8bc61177656344eeb) (package `0.3.0`, MSRV 1.99.0, through PR #59).*
