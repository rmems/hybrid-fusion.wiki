# Ecosystem

![Wiki hero](assets/hero-16x9.jpg)

*Generated with Grok Build: Grok 4.5 · xAI Imagine (`/imagine`)*

| Crate | Role relative to hybrid-fusion |
|-------|--------------------------------|
| **hybrid-fusion** (this, `rmems`) | Trait orchestration ANN → SNN + SNN → MoE reverse path |
| [**cortex-tensor**](https://github.com/rmems/cortex-tensor) | Tensor / transformer / MoE math (incl. real-weight gate matmul once backends land) |
| [**engram-parser**](https://github.com/rmems/engram-parser) | GGUF / Safetensors parse, mmap, layout discovery |
| [**neuromod**](https://github.com/Limen-Neural/neuromod) | Neuron dynamics for real SNN backends (still under Limen-Neural until that crate returns to `rmems`) |
| **brainstem-daemon** | Headless SNN runtime |
| [**corinth-canal**](https://github.com/rmems/corinth-canal) | Research origin of the reverse-path + routing contracts (promoted into this crate) |
| **limbic-critic** | Critic / neuromodulator signals |
| **axon-encoder** | Sensory encoding |

Boundary tracking: hybrid-fusion issue #5; see `docs/extraction-map.md` for the v0.3 ownership plan.

## Related

- [Architecture](Architecture)
- [Traits](Traits)

---

*Last updated: September 16, 2026*
*Refreshed by: KAI (Muse) — repo state verified against main @ 3938246*
*Package tip reference: `3938246` (main)*
