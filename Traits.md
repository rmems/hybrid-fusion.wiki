# Traits

![Wiki hero](assets/hero-16x9.jpg)

`src/traits.rs`

## `Transformer`

```rust
fn hidden_states(&self, token_ids: &[u32]) -> Result<Tensor>;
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
fn step_frozen(&mut self, stimuli: &[f32], modulators: &NeuroModulators) -> Result<Vec<usize>> { /* default: SnnStep error */ }
fn num_channels(&self) -> usize;                 // stimulus input width
fn num_neurons(&self) -> usize { self.num_channels() }   // output population
fn reset(&mut self) -> Result<()> { /* default: unsupported-operation error */ }
fn capabilities(&self) -> BackendCapabilities { /* default */ }
```

- Input channels and output neurons are **separate axes** (RM-1940). `step`
  consumes exactly `num_channels()` stimuli in **[-1, 1]** and returns output
  neuron IDs in `0..num_neurons()`. Backends with unequal widths **must**
  override `num_neurons`.
- Since PR #65 ([`3c9acf5`](https://github.com/rmems/hybrid-fusion/commit/3c9acf5)) this is the **single ANN↔SNN step contract** for the stack: cortex-tensor's
  `SnnBackend` surface folded into it. The boundary adapters are `SpikeEncoder` / `SpikeDecoder`
  and the routing host is `SpikingExpertRouter` (see [Spiking Router](Spiking-Router)).
- The host rejects zero channels or zero neurons before stepping and rejects any
  fired ID `>= num_neurons()` (`SnnSpikeOutOfRange`) or reported twice (`SnnDuplicateSpike`).
- `step_frozen` is a held-out tick that must not change weights, eligibility traces or
  thresholds. The default **fails closed** like `reset`; an override must also advertise the
  `frozen_evaluation` feature in `capabilities()`.
- `reset`: backends that advertise `BackendCapabilities::reset` must override it.
- Default `capabilities()`: SNN domain, `f32`, channels, output population, a
  one-step temporal window, feature `step`. It does not claim cross-call state,
  reset, caller RNG or neuromodulation.

## `ExpertRouter` (MoE routing)

```rust
fn num_experts(&self) -> usize;  // > 0
fn top_k(&self) -> usize;        // 1..=num_experts()
fn route(&mut self, embedding: &[f32]) -> Result<ExpertRouteOutput>;
fn gate_logits(&mut self, embedding: &[f32]) -> Result<Vec<f32>> { /* default: InvalidConfig */ }
```

Successful results must satisfy the `ExpertRouteOutput` invariants (finite,
non-negative weights summing to 1 within `WEIGHT_SUM_TOLERANCE`; distinct top-k
indices `< num_experts()`). Empty embeddings must error. See [MoE Routing](MoE-Routing).

`gate_logits` (PR #65) returns the pre-softmax scores that `route` normalizes: exactly
`num_experts()` values, the same scores `route` uses, and no state change on a rejected call.
The default fails closed with `InvalidConfig`, so a router that only has normalized weights
cannot be composed into `SpikingExpertRouter`; `StubExpertRouter` and `SyntheticExpertRouter`
override it.

## `SpikeActivity` (reverse-path input)

`spike_train: Vec<Vec<usize>>`, `potentials: Vec<f32>`, `iz_potentials: Vec<f32>`.
`SpikeActivity::from_fired(fired, n_neurons) -> Result<Self>` builds a one-step bag
with zeroed membranes and empty `iz_potentials`; it errors on `n_neurons == 0`, any index `>= n_neurons`, or a repeated index ([PR #67](https://github.com/rmems/hybrid-fusion/pull/67) ([`1d6cbdd`](https://github.com/rmems/hybrid-fusion/commit/1d6cbdd), breaking): a timestep is a set).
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

## `TopologySource` (planning input)

`TopologySource::ann_topology(&self) -> Result<AnnTopology, PlanError>` supplies
the ANN half of a `HybridTopology` (`src/topology.rs`, [`506ff5b`](https://github.com/rmems/hybrid-fusion/commit/506ff5b574c715286b1329b8bc61177656344eeb), PR #59). It is the
adapter point for checkpoint-derived topology; the SNN half is always
caller-supplied. See [Topology](Topology).

## Deprecated checkpoint loader shims

`GgufLoader`, `GgufLayout`, `SafetensorsLoader` and `SafetensorsLayout` carry
`#[deprecated(since = "0.4.0", note = "parse checkpoints with engram-parser; plan
from AnnTopology or HybridTopology")]` as of [`506ff5b`](https://github.com/rmems/hybrid-fusion/commit/506ff5b574c715286b1329b8bc61177656344eeb) (PR #59). The package version
in `Cargo.toml` is still `0.3.0`. They remain re-exported at the crate root
(under `#[allow(deprecated)]`) so existing backends keep compiling, and their
behavior is unchanged:

- `GgufLoader::load(path) -> Result<GgufLayout>` (`architecture`, `tensor_count`).
- `SafetensorsLoader::load(path) -> Result<SafetensorsLayout>` — header-only
  inventory (`architecture`, `tensor_count`, ordered `tensors: Vec<TensorManifestEntry>`
  with `Dtype` and `TensorRole`). `SafetensorsLayout::new` sets `tensor_count`
  from the manifest; deserialization recomputes it. `entries_with_role(role)` filters.

Neither is called by `HybridNetwork::forward`, and neither is planning input:
plans compile from `HybridTopology`. GGUF / Safetensors parsing, mmap, layout
discovery, tensor-role classification and topology discovery belong to
**engram-parser**, the sole checkpoint-format owner. Do not add a new loader
abstraction here. Removal is planned for a later minor release, no earlier than
the release after engram-parser publishes its topology API (`CHANGELOG.md`
"Deprecated"). `TensorRole`, `TensorManifestEntry` and `Dtype` are **not**
deprecated; they stay as legacy inventory helpers.

## Related

- [Spiking Router](Spiking-Router) · [Implementing Backends](Implementing-Backends) · [Reference Backends](Reference-Backends) · [Capability Negotiation](Capability-Negotiation) · [Topology](Topology)

---

## Implementing the fallible transformer boundary

`Transformer::hidden_states` returns `Result<Tensor>`. Update backend implementations to return the crate result type and propagate failures from runtime operations. For shapes or buffers derived from external input, construct the tensor with `Tensor::try_from_vec` or `Tensor::try_zeros`.

[Transformer trait](https://github.com/rmems/hybrid-fusion/blob/c07eec7de98f02fad2461978cfceb4043e1b591d/src/traits.rs) | [Tensor constructors](https://github.com/rmems/hybrid-fusion/blob/c07eec7de98f02fad2461978cfceb4043e1b591d/src/tensor.rs)
