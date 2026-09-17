# Projector

![Wiki hero](assets/hero-16x9.jpg)

*Generated with Grok Build: Grok 4.5 · xAI Imagine (`/imagine`)*

`src/projector.rs`

## Functions

| Function | Pipeline |
|----------|----------|
| `embed_to_stimuli(embedding)` | mean-pool → tanh (width = pooled len) |
| `embed_to_stimuli_with_width(embedding, snn_width)` | mean-pool → resize → tanh |

## Mean pool

| Rank | Behavior |
|------|----------|
| 0 / 1 | Use data as-is |
| 2 | Average across rows (`seq`) → length `cols` |
| higher | Flatten to data (no silent reshape semantics) |

## Resize

- `target == 0` → empty vec  
- longer → block-average downsample  
- shorter → zero-pad  

## Tanh

Applied **last** so SNN inputs stay in **[-1, 1]**.

## Property tests

`tests/tensor_properties.rs` asserts bounds and exact widths under proptest.

---

*Last updated: September 16, 2026*
*Refreshed by: KAI (Muse) — repo state verified against main @ 3938246*
*Package tip reference: `3938246` (main)*
