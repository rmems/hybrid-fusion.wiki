# Neuromod Adapter

![Wiki hero](assets/hero-16x9.jpg)

*Generated with Grok Build: Grok 4.5 · xAI Imagine (`/imagine`)*

`src/neuromod_adapter.rs`, feature **`neuromod`** (off by default; issue #44).
`NeuromodSnn` implements `SpikingNetwork` over the
[`neuromod`](https://crates.io/crates/neuromod) 0.7 LIF/Izhikevich engine. No
neuromod type appears in any public signature or re-export.

```sh
cargo build --features neuromod
```

## Construction (RM-1940: explicit input and output widths)

| API | Behavior |
|-----|----------|
| `NeuromodSnn::new(num_channels, num_neurons) -> Result<Self>` | Fixed default seed |
| `NeuromodSnn::with_seed(num_channels, num_neurons, seed) -> Result<Self>` | Seeded deterministic replay |
| `NeuromodSnn::identity_wired(num_channels, seed) -> Result<Self>` | PR #65 (cortex-tensor #91): `num_channels` LIF neurons, neuron *i* wired only to channel *i* at the maximum weight, the expert-*i*-at-neuron-*i* layout for [`SpikingExpertRouter`](Spiking-Router) |
| `NeuromodSnn::MAX_MATRIX_BYTES` | 64 MiB |
| `NeuromodSnn::pre_inference_matrix_bytes(inputs, outputs)` | Matrix payload (weights + eligibility + replay weights), not total RSS |

Zero dimensions or payloads above `MAX_MATRIX_BYTES` (including overflow) return
`HybridError::InvalidConfig` before allocation. There is no silent eight-neuron
cap any more (`MAX_LIF_NEURONS` was removed). Example from
`examples/neuromod_memory.rs`: `with_seed(16_384, 8, 42)` → 2 MiB of matrix
payload (512 KiB weights, 1 MiB eligibility, 512 KiB replay weights).

Since PR #65 the internal `from_network` constructor is fallible: a LIF neuron with no strictly
positive weight on an integrated channel, or a non-finite weight, is rejected at construction
instead of staying silent forever (cortex-tensor #91).

`num_channels()` is the stimulus width; `num_neurons()` is the output LIF
population and fired-ID domain. Use `num_neurons()` (or
`HybridOutput.num_neurons`) for `SpikeActivity::from_fired` and for
`ReverseHybridPath::new`.

## Determinism and reset

- `step` routes through an owned seeded RNG (neuromod's `step_with_rng`); same
  dimensions + seed + stimulus sequence ⇒ same fired-index sequence.
- `reset()` restores dynamics, the seeded weight snapshot **and** initial LIF
  thresholds; it does not reseed. `reseed(seed)` restarts the random stream.
- Initial weights are seeded and generally distinct per neuron so the bank does not
  fire in lockstep.

## Modulator mapping

| hybrid-fusion | neuromod | Note |
|---------------|----------|------|
| `dopamine` + `aux_dopamine` | `dopamine` | `(dopamine + aux_dopamine).clamp(0.0, 1.0)` |
| `cortisol` | `norepinephrine` | direct |
| `acetylcholine` | `acetylcholine` | direct |
| `tempo` | – | intentionally unmapped (step/timebase policy) |
| – | `serotonin` | stays `0.0` |

## Capabilities

`"neuromod::SpikingNetwork"`: SNN, f32, channels, num_neurons, max_sequence 1,
stateful, reset; features `step`, `caller_rng`, `plasticity`, `neuromodulation`, `frozen_evaluation`.

- `caller_rng` is the owned generator used by `step_with_rng`. Callers set it
  with `with_seed` and `reseed`; `step` takes no separate RNG argument.
- `step` uses neuromod's learning path. Since PR #65 ([`3c9acf5`](https://github.com/rmems/hybrid-fusion/commit/3c9acf5), cortex-tensor #92) `step_frozen`
  routes through neuromod 0.7's `step_frozen_with_rng`: weights, eligibility, thresholds/decay
  and stored modulators stay bit-for-bit unchanged while runtime state advances, so the adapter
  advertises `frozen_evaluation`.
- `capabilities()` does not step the network or touch the RNG.

## Smoke harness: `smoke/cortex-neuromod`

A separate package (`publish = false`, not a workspace member, excluded from the
crate package) that runs one real cortex-tensor `ReferenceExecutor` embedding
stage → `embed_to_stimuli_with_width` → `NeuromodSnn::with_seed(4, 4, 0x45_5EE5)`
for 4 steps. It asserts finite values, in-range IDs, total spikes in `1..=16`, and
identical fired indices across same-seed runs and after `reset()` + `reseed`.
It also checks that `NeuromodSnn`'s capability report describes the fixture
(f32, 4 channels, max_sequence 1, stateful, reset, the five features including
`frozen_evaluation` since PR #65, host device) and that a short stimulus is rejected with
`InputLengthMismatch`. ReferenceExecutor capabilities stay in cortex-tensor (RM-1831).
cortex-tensor is pinned by git rev `5cbee81473ed69bd8e74d53e210ef64c02d232da`.

```sh
cargo test --manifest-path smoke/cortex-neuromod/Cargo.toml --locked
```

## MSRV

`rust-version = "1.99.0"` applies to **every** build (Cargo has no per-feature
MSRV), even though the neuromod dependency itself only enters with the feature.

---

*Refreshed 2026-10-25 by Wiki Keeper (Grok Bot) from code at `main` @ [`3c9acf5`](https://github.com/rmems/hybrid-fusion/commit/3c9acf5) (package `0.3.0`, MSRV 1.99.0, through PR #65).*
