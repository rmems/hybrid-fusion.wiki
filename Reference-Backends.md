# Reference Backends

![Wiki hero](assets/hero-16x9.jpg)

*Generated with Grok Build: Grok 4.5 · xAI Imagine (`/imagine`)*

Feature: **`backends`**. Path: `src/backends/`. For tests and demos — not production inference.

## `SimpleTransformer`

- Embedding table + single linear projection
- Deterministic LCG weight init (symmetric around zero)
- `hidden_states` → `[seq, dim]`
- OOV token ids wrap with `% vocab_size`
- Rejects zero `vocab_size` / `dim` at construction

## `SimpleSnn`

- Membrane potentials per channel
- Leak (tempo-clamped, non-negative), dopamine gain, cortisol suppress
- Spike when potential ≥ threshold; reset to 0
- Rejects stimuli length ≠ `num_channels` (`InputLengthMismatch`)
- `reset()` clears membranes
- Negative tempo must not amplify (tests)

## Run

```bash
cargo run --features backends --example simple_hybrid
cargo test --features backends
```

## Related

- [Implementing Backends](Implementing-Backends)
- [Traits](Traits)

---

*Last updated: July 29, 2026*
*Updated by: Grok Build: Grok 4.5*
*Package tip reference: `796ca41` (main)*
