# Reverse Path (SNN → embedding → MoE)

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
    pub iz_potentials: Vec<f32>,       // optional adaptive-bank potentials; empty when unused
}
```

Field names mirror corinth-canal `FunnelActivity` / `Projector::project` inputs (`spike_train`, `potentials`, `iz_potentials`) without ternary events or GIF state. `SpikeActivity::from_fired(fired, n_neurons)` builds a one-step activity bag from fired indices with zeroed membranes — an empty `fired` with `n_neurons > 0` is a valid silent step.

## `ProjectionMode` — pure SNN → embedding contract

Each variant emits a **distinct** pure representation: `RateSum`, `TemporalHistogram`, `MembraneSnapshot`, `SpikingTernary`. `project_spike_activity(mode, activity, n_neurons, embed_dim)` projects the activity bag into a dense embedding that feeds the router. (See [Projector](Projector) for the forward-direction pool → resize → tanh path.)

## `ReverseHybridPath`

```rust
let mut path = ReverseHybridPath::new(
    ProjectionMode::SpikingTernary, n_neurons, embed_dim, my_router)?;
let out: HybridOutput = path.forward_activity(&activity)?;
```

- `new` rejects `n_neurons == 0` or `embed_dim == 0`.
- `forward_activity` projects the activity, then routes through the `ExpertRouter` and fills `HybridOutput.expert_weights` / `selected_experts` / `routing_entropy`.
- Weight-sum enforcement per the router contract: sums outside `WEIGHT_SUM_TOLERANCE` fail with `HybridError::InvalidConfig`; router errors propagate (no Sentry in this validation-heavy path).
- The host increments `global_step` and preserves it in `HybridOutput`.

## Related

- [MoE Routing](MoE-Routing)
- [HybridNetwork](HybridNetwork)
- [Traits](Traits)
