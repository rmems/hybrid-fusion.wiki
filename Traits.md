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


## `ExpertRouter` (MoE routing)

```rust
fn num_experts(&self) -> usize;  // > 0
fn top_k(&self) -> usize;        // 1..=num_experts()
fn route(&mut self, embedding: &[f32]) -> Result<ExpertRouteOutput>;
```

Embedding → expert weights + top-k selection. Concrete checkpoint-backed routers live outside this crate; `SyntheticExpertRouter` / `StubExpertRouter` ship under the `backends` feature. Successful `route` results must satisfy the `ExpertRouteOutput` invariants (finite non-negative weights summing to 1 within `WEIGHT_SUM_TOLERANCE`, distinct top-k indices `< num_experts()`). Empty embeddings must error.

## `SpikeActivity` (reverse-path input)

Pure spike/membrane bag for reverse-path projection: `spike_train: Vec<Vec<usize>>` (per-timestep fired indices), `potentials: Vec<f32>`, optional `iz_potentials: Vec<f32>`. `SpikeActivity::from_fired(fired, n_neurons)` builds a one-step bag; an empty `fired` with `n_neurons > 0` is a valid silent step.

See [MoE Routing](MoE-Routing) and [Reverse Path](Reverse-Path) for the full contracts.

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

*Last updated: September 16, 2026*
*Refreshed by: KAI (Muse) — repo state verified against main @ 3938246*
*Package tip reference: `3938246` (main)*
