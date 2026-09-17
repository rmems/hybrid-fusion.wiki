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

## `SyntheticExpertRouter` (file-free `ExpertRouter`)

- Deterministic MoE router built from the [`routing`](MoE-Routing) helpers — no checkpoint, no GGUF/Safetensors I/O.
- Constructed with `num_experts >= 1` (capped at `MAX_REASONABLE_EXPERTS`) and `top_k >= 1`.
- `route` partitions the embedding into synthetic gate scores, normalizes via `softmax`, selects top-k, and reports `routing_entropy`.

## `StubExpertRouter` (uniform stub)

- Minimal uniform-weight `ExpertRouter` for tests and demos where real gate scores don't matter.

## Run

```bash
cargo run --features backends --example simple_hybrid
cargo test --features backends
```

## Related

- [Implementing Backends](Implementing-Backends)
- [Traits](Traits)

---

*Last updated: September 16, 2026*
*Refreshed by: KAI (Muse) — repo state verified against main @ 3938246*
*Package tip reference: `3938246` (main)*
