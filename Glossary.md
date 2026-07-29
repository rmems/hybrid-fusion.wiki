# Glossary

![Wiki hero](assets/hero-16x9.jpg)

*Generated with Grok Build: Grok 4.5 · xAI Imagine (`/imagine`)*

| Term | Definition |
|------|------------|
| **HybridNetwork** | Generic orchestrator `T: Transformer, S: SpikingNetwork` |
| **Projector** | Pool → resize → tanh adapter to SNN width |
| **Stimuli** | Bounded SNN input vector in [-1, 1] |
| **NeuroModulators** | dopamine, cortisol, acetylcholine, tempo, aux_dopamine |
| **Reference backends** | SimpleTransformer / SimpleSnn under feature `backends` |
| **global_step** | Count of successful `forward` calls |
| **Trait-only** | No concrete math/SNN deps in core Cargo.toml |

## See Also

- [Home](Home)
- [HybridNetwork](HybridNetwork)
- [Traits](Traits)

---

*Last updated: July 29, 2026*
*Updated by: Grok Build: Grok 4.5*
*Package tip reference: `796ca41` (main)*
