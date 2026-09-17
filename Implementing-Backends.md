# Implementing Backends

![Wiki hero](assets/hero-16x9.jpg)

*Generated with Grok Build: Grok 4.5 · xAI Imagine (`/imagine`)*

Full guide lives in-repo: [`docs/implementing-backends.md`](https://github.com/Limen-Neural/hybrid-fusion/blob/main/docs/implementing-backends.md) (also excluded from the crate package via `exclude = ["docs/"]` — read on GitHub).

## Summary contract

1. Implement `Transformer` and/or `SpikingNetwork`.
2. Hidden states: 2-D `[seq, dim]` matching `dim()`.
3. SNN: accept `num_channels()` floats in [-1, 1]; use modulators sensibly with defaults.
4. Wire with `HybridNetwork::new` and matching config widths.
5. Prefer `Err(HybridError::…)` over panics in `step`.

## Common pitfalls

| Issue | Fix |
|-------|-----|
| Hidden dim ≠ `dim()` | Align second axis of tensor |
| Zero-dim tensor | Panic — never construct |
| Empty / overlong tokens | Validated before `hidden_states` |
| Assuming raw embedding scale | Projector tanh-squashes |
| Ignoring modulator defaults | Design for default NeuroModulators |

## Related

- [Traits](Traits)
- [Reference Backends](Reference-Backends)
- [HybridNetwork](HybridNetwork)

---

*Last updated: September 16, 2026*
*Refreshed by: KAI (Muse) — repo state verified against main @ 3938246*
*Package tip reference: `3938246` (main)*
