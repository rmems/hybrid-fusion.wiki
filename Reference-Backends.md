# Reference Backends

![Wiki hero](assets/hero-16x9.jpg)

*Generated with Grok Build: Grok 4.5 · xAI Imagine (`/imagine`)*

Feature: **`backends`**. Path: `src/backends/`. Deterministic reference/mock
implementations for tests and demos — not production inference. For real neuron
dynamics use [`NeuromodSnn`](Neuromod-Adapter) (feature `neuromod`).

## `SimpleTransformer`

- Embedding table + single linear projection
- Deterministic LCG weight init (symmetric around zero)
- `hidden_states` → `[seq, dim]`
- OOV token ids wrap with `% vocab_size`
- Rejects zero `vocab_size` / `dim` at construction

## `SimpleSnn` (reference / mock only)

- Membrane potentials per channel; one output neuron per channel (`num_neurons()` = `num_channels()`)
- Leak (tempo-clamped, non-negative), dopamine gain, cortisol suppress
- Spike when potential ≥ threshold; reset to 0
- Rejects stimuli length ≠ `num_channels` (`InputLengthMismatch`)
- Inherent `reset()` clears membranes; the trait `SpikingNetwork::reset` delegates to it
- `capabilities()`: SNN, f32, channels, num_neurons, max_sequence 1, `stateful`, `reset`, feature `step`

Its behavior is unchanged since v0.2; only its documented role was demoted to "mock" (#44).

## `SyntheticExpertRouter` (file-free `ExpertRouter`)

- Deterministic MoE router built from the [`routing`](MoE-Routing) helpers — no checkpoint I/O.
- Constructed with `num_experts >= 1` (capped at `MAX_REASONABLE_EXPERTS`) and `top_k >= 1`.
- `route` partitions the embedding into synthetic gate scores, normalizes via `softmax`
  (which now returns `Result` and rejects NaN), selects top-k, and reports `routing_entropy`.

## `StubExpertRouter` (uniform stub)

- Minimal uniform-weight `ExpertRouter` for tests and demos.

## Run

```bash
cargo run --features backends --example simple_hybrid
cargo test --features backends
cargo test --features "neuromod backends"   # includes tests/neuromod_parity.rs
```

## Related

- [Implementing Backends](Implementing-Backends) · [Traits](Traits) · [Neuromod Adapter](Neuromod-Adapter)

---

*Refreshed 2026-10-15 by Wiki Keeper (Grok Bot) from code at `main` @ [`1dc6dc9`](https://github.com/rmems/hybrid-fusion/commit/1dc6dc9ee5ee5a9484159a491e6269a415024fa6) (package `0.3.0`, MSRV 1.99.0, through PR #58).*
