# Reverse Path (SNN → embedding → MoE)

![Wiki hero](assets/hero-16x9.jpg)

*Generated with Grok Build: Grok 4.5 · xAI Imagine (`/imagine`)*

`ReverseHybridPath<R: ExpertRouter>` is the **dual host** alongside `HybridNetwork` (ANN → SNN): it orchestrates the reverse path — SNN activity → dense embedding → MoE route. Extracted from corinth-canal `Model` (the `projector` + `router` half of `forward_activity`). It does not own neuron dynamics or checkpoint I/O.

```text
SpikeActivity → ProjectionMode → ExpertRouter (MoE)
             → HybridOutput { selected_experts, expert_weights, routing_entropy, … }
```

## `SpikeActivity` — the pure activity bag

```rust
pub struct SpikeActivity {
    pub spike_train: Vec<Vec<usize>>,  // per-timestep fired neuron indices
    pub potentials: Vec<f32>,          // membrane potentials (length = neuron count)
    pub iz_potentials: Vec<f32>,       // carried, never read; empty or exactly n_neurons finite values
}
```

Field names mirror corinth-canal `FunnelActivity` / `Projector::project` inputs (`spike_train`, `potentials`, `iz_potentials`) without ternary events or GIF state. `SpikeActivity::from_fired(fired, n_neurons) -> Result<SpikeActivity>` builds a one-step activity bag from fired indices with zeroed membranes; it errors on `n_neurons == 0`, any index `>= n_neurons`, or an index repeated in `fired` (`InvalidConfig` naming the neuron and step 0), and leaves `iz_potentials` empty. An empty `fired` with `n_neurons > 0` is a valid silent step. `n_neurons` is the SNN's **output population** (`snn.num_neurons()` / `HybridOutput.num_neurons`), never its input width (RM-1940).

### Timestep semantics and `iz_potentials` ([PR #67](https://github.com/rmems/hybrid-fusion/pull/67) ([`1d6cbdd`](https://github.com/rmems/hybrid-fusion/commit/1d6cbdd), breaking))

- **A timestep is a set.** Each `spike_train` entry holds each fired neuron at most once, matching the forward host's `SnnDuplicateSpike` check. `spike_activity_features` rejects a repeated index in any step with `InvalidConfig` (naming the neuron and step) before any mode runs, so `project_spike_activity` and `forward_activity` inherit the check. Multisets are not supported; deduplicate first. Before #67, three copies of neuron 0 in one step gave a `RateSum` rate of 3.0 that silently saturated through `tanh`.
- **`iz_potentials` is carried, never read.** No `ProjectionMode` consumes it (the adaptive/GIF bank lives in neuromod). Projection accepts it only when empty or exactly `n_neurons` long with finite values; any other length is `InputLengthMismatch` and a non-finite value is `InvalidConfig`.

## `ProjectionMode` — pure SNN → embedding contract

Variants: `RateSum` (per-neuron mean spike count over steps, `len == n_neurons`, in `[0, 1]` because a step is a set), `TemporalHistogram` (`len == n_neurons * 4`), `MembraneSnapshot` (clamped membranes, `len == n_neurons`) and `SpikingTernary`, which is an **alias of `RateSum`** (`#[doc(alias = "RateSum")]`, [issue #25](https://github.com/rmems/hybrid-fusion/issues/25)): it emits identical features and encodes no ternary events until a neuromod GIF mode lands. `project_spike_activity(mode, activity, n_neurons, embed_dim)` projects the activity bag into a dense embedding that feeds the router. (See [Projector](Projector) for the forward-direction pool → resize → tanh path.)

## `ReverseHybridPath`

```rust
let mut path = ReverseHybridPath::new(
    ProjectionMode::SpikingTernary, n_neurons, embed_dim, my_router)?;
let out: HybridOutput = path.forward_activity(&activity)?;
```

- `new` rejects `n_neurons == 0` or `embed_dim == 0`.
- `forward_activity` projects the activity, then routes through the `ExpertRouter` and fills `HybridOutput.expert_weights` / `selected_experts` / `routing_entropy`.
- Weight-sum enforcement per the router contract: sums outside `WEIGHT_SUM_TOLERANCE` fail with `HybridError::InvalidConfig`; router errors propagate (no Sentry in this validation-heavy path).
- The host increments `global_step` only after projection and routing succeed, and preserves it in `HybridOutput`.
- Output: empty `stimuli`, `fired_neurons` = last non-empty spike step, `num_neurons = n_neurons`.
- `execution_plan()` returns the `snn.activity → adapt.project_activity → moe.router` plan ([Execution Plan](Execution-Plan)).
- Other accessors: `mode()`, `n_neurons()`, `embed_dim()`, `router()`, `router_mut()`, `global_step()`, `reset()`.

## Related

- [MoE Routing](MoE-Routing)
- [HybridNetwork](HybridNetwork)
- [Traits](Traits)

---

*Refreshed 2026-10-25 by Wiki Keeper (Grok Bot) from code at `main` @ [`6a4920f`](https://github.com/rmems/hybrid-fusion/commit/6a4920f) (package `0.3.0`, MSRV 1.99.0, through PR #69).*
