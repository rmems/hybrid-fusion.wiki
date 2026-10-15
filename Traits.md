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
fn capabilities(&self) -> BackendCapabilities { /* default */ }
```

Hidden-state contract, enforced by `HybridNetwork::forward` **before** pooling:

- **Rank 2** `[seq_len, dim]` (canonical): `seq_len == token_ids.len()`, `dim == dim()`.
- **Rank 1** `[dim]`: an explicit pre-pooled embedding.
- Any other rank is rejected; backing `data.len()` must equal the shape product;
  every value must be finite.

Default `capabilities()` derives domain, dtype, hidden width and sequence window
from `dim()` / `max_seq_len()` and advertises no batching, streaming, state,
reset or optional features. It must not run `hidden_states` or mutate `self`.

## `SpikingNetwork`

```rust
fn step(&mut self, stimuli: &[f32], modulators: &NeuroModulators) -> Result<Vec<usize>>;
fn num_channels(&self) -> usize;                 // stimulus input width
fn num_neurons(&self) -> usize { self.num_channels() }   // output population
fn reset(&mut self) -> Result<()> { /* default: unsupported-operation error */ }
fn capabilities(&self) -> BackendCapabilities { /* default */ }
```

- Input channels and output neurons are **separate axes** (RM-1940). `step`
  consumes exactly `num_channels()` stimuli in **[-1, 1]** and returns output
  neuron IDs in `0..num_neurons()`. Backends with unequal widths **must**
  override `num_neurons`.
- The host rejects zero channels or zero neurons before stepping and rejects any
  fired ID `>= num_neurons()`.
- `reset`: backends that advertise `BackendCapabilities::reset` must override it.
- Default `capabilities()`: SNN domain, `f32`, channels, output population, a
  one-step temporal window, feature `step`. It does not claim cross-call state,
  reset, caller RNG or neuromodulation.

## `ExpertRouter` (MoE routing)

```rust
fn num_experts(&self) -> usize;  // > 0
fn top_k(&self) -> usize;        // 1..=num_experts()
fn route(&mut self, embedding: &[f32]) -> Result<ExpertRouteOutput>;
```

Successful results must satisfy the `ExpertRouteOutput` invariants (finite,
non-negative weights summing to 1 within `WEIGHT_SUM_TOLERANCE`; distinct top-k
indices `< num_experts()`). Empty embeddings must error. See [MoE Routing](MoE-Routing).

## `SpikeActivity` (reverse-path input)

`spike_train: Vec<Vec<usize>>`, `potentials: Vec<f32>`, `iz_potentials: Vec<f32>`.
`SpikeActivity::from_fired(fired, n_neurons) -> Result<Self>` builds a one-step bag
with zeroed membranes; it errors on `n_neurons == 0` or any index `>= n_neurons`.
An empty `fired` is a valid silent step. Pass the **output population**
(`snn.num_neurons()` or `HybridOutput.num_neurons`), not the input width.

## `NeuroModulators`

| Field | Default |
|-------|---------|
| `dopamine` | 0.5 |
| `cortisol` | 0.0 |
| `acetylcholine` | 0.5 |
| `tempo` | 1.0 |
| `aux_dopamine` | 0.0 |

Serde-serializable; passed into every `step`. See [Neuromod Adapter](Neuromod-Adapter)
for how `NeuromodSnn` maps these onto neuromod's vocabulary.

## Checkpoint layout contracts

- `GgufLoader::load(path) -> Result<GgufLayout>` (`architecture`, `tensor_count`).
- `SafetensorsLoader::load(path) -> Result<SafetensorsLayout>` — header-only
  inventory (`architecture`, `tensor_count`, ordered `tensors: Vec<TensorManifestEntry>`
  with `Dtype` and `TensorRole`). `SafetensorsLayout::new` sets `tensor_count`
  from the manifest; deserialization recomputes it. `entries_with_role(role)` filters.

Neither is called by `HybridNetwork::forward`. Concrete parse / mmap lives in
**engram-parser**; this crate owns only the layout types.

## Related

- [Implementing Backends](Implementing-Backends) · [Reference Backends](Reference-Backends) · [Capability Negotiation](Capability-Negotiation)

---

*Refreshed 2026-10-14 by Wiki Keeper (Grok Bot) from code at `main` @ [`0cbf460`](https://github.com/rmems/hybrid-fusion/commit/0cbf4602226941c09abacc93e3921cb35fea56ba) (package `0.3.0`, MSRV 1.99.0, through PR #55).*
