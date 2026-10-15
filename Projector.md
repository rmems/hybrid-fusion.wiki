# Projector

![Wiki hero](assets/hero-16x9.jpg)

*Generated with Grok Build: Grok 4.5 · xAI Imagine (`/imagine`)*

`src/projector.rs`

## Functions

| Function | Pipeline |
|----------|----------|
| `embed_to_stimuli(embedding)` | mean-pool → tanh (width = pooled len) |
| `embed_to_stimuli_with_width(embedding, snn_width)` | mean-pool → resize → tanh |
| `spike_activity_features(mode, activity, n_neurons)` | Reverse path: pure per-mode features from `SpikeActivity` |
| `project_spike_activity(mode, activity, n_neurons, embed_dim)` | Reverse path: features resized to `embed_dim` (see [Reverse Path](Reverse-Path)) |

For the reverse functions, `n_neurons` is the backend's **output population**, not its input width: feature position `i` refers to output neuron `i`, and resizing to `embed_dim` does not create neurons or redistribute fired IDs into input channels.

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

*Refreshed 2026-10-15 by Wiki Keeper (Grok Bot) from code at `main` @ [`506ff5b`](https://github.com/rmems/hybrid-fusion/commit/506ff5b574c715286b1329b8bc61177656344eeb) (package `0.3.0`, MSRV 1.99.0, through PR #59).*
