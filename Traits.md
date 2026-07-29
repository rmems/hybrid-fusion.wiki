# Traits

![Wiki hero](assets/hero-16x9.jpg)

*Generated with Grok Build: Grok 4.5 · xAI Imagine (`/imagine`)*

`src/traits.rs`

## `Transformer`

```rust
fn hidden_states(&self, token_ids: &[u32]) -> Tensor;
fn dim(&self) -> usize;
fn max_seq_len(&self) -> usize;
fn param_count(&self) -> usize;
```

- Prefer 2-D hidden `[seq_len, dim]` with second dim == `dim()`.
- 1-D also accepted by the projector.
- Production impls expected in cortex-tensor-class backends.

## `SpikingNetwork`

```rust
fn step(&mut self, stimuli: &[f32], modulators: &NeuroModulators) -> Result<Vec<usize>>;
fn num_channels(&self) -> usize;
```

- Stimuli length is always `num_channels()` after projection; values in **[-1, 1]**.
- Return fired neuron indices (or `Err`).
- Production dynamics live in neuromod / brainstem-daemon.

## `NeuroModulators`

| Field | Default |
|-------|---------|
| `dopamine` | 0.5 |
| `cortisol` | 0.0 |
| `acetylcholine` | 0.5 |
| `tempo` | 1.0 |
| `aux_dopamine` | 0.0 |

Serde-serializable; passed into every `step`.

## `GgufLoader` / `GgufLayout`

Stub-level traits for loaders (`architecture`, `tensor_count`). Concrete GGUF work is **engram-parser**, not this crate’s core path.

## Related

- [Implementing Backends](Implementing-Backends)
- [Reference Backends](Reference-Backends)

---

*Last updated: July 29, 2026*
*Updated by: Grok Build: Grok 4.5*
*Package tip reference: `796ca41` (main)*
