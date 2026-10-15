# Ecosystem

![Wiki hero](assets/hero-16x9.jpg)

*Generated with Grok Build: Grok 4.5 · xAI Imagine (`/imagine`)*

| Crate | Role relative to hybrid-fusion |
|-------|--------------------------------|
| **hybrid-fusion** (this, `rmems`) | Trait orchestration ANN → SNN + SNN → MoE reverse path |
| [**cortex-tensor**](https://github.com/rmems/cortex-tensor) | Tensor / transformer / MoE math (incl. real-weight gate matmul once backends land). Not a library dependency; only the `smoke/cortex-neuromod` harness pins it by git rev |
| [**engram-parser**](https://github.com/rmems/engram-parser) | Sole checkpoint-format owner: GGUF / Safetensors parsing, mmap, layout discovery, tensor roles, topology discovery. Not a dependency; a future adapter would implement `TopologySource` once its topology API ships (PR #59) |
| [**neuromod**](https://github.com/Limen-Neural/neuromod) | Neuron dynamics; hybrid-fusion depends on crates.io `neuromod` 0.7 **only** behind the optional `neuromod` feature (`NeuromodSnn`, #44). Repo still under Limen-Neural |
| **brainstem-daemon** | Headless SNN runtime |
| [**corinth-canal**](https://github.com/rmems/corinth-canal) | Research origin of the reverse-path + routing contracts (promoted into this crate) |
| **limbic-critic** | Critic / neuromodulator signals |
| **axon-encoder** | Sensory encoding |

Boundary tracking: hybrid-fusion issue #5; see `docs/extraction-map.md` for the v0.3 ownership plan.

## Related

- [Architecture](Architecture)
- [Traits](Traits)

---

*Refreshed 2026-10-15 by Wiki Keeper (Grok Bot) from code at `main` @ [`506ff5b`](https://github.com/rmems/hybrid-fusion/commit/506ff5b574c715286b1329b8bc61177656344eeb) (package `0.3.0`, MSRV 1.99.0, through PR #59).*
