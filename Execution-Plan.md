# Execution Plan

![Wiki hero](assets/hero-16x9.jpg)

`src/plan.rs` (Linear RM-1804, issue #40). A typed `StageGraph` is compiled into
a validated, immutable `HybridExecutionPlan`. Plans are **descriptions**: the
existing hosts keep their numerical semantics and are not executed through the plan.
Since [`506ff5b`](https://github.com/rmems/hybrid-fusion/commit/506ff5b574c715286b1329b8bc61177656344eeb)
(PR #59) format-neutral dimensions enter through `HybridTopology` (see [Topology](Topology));
no GGUF or Safetensors type is needed to compile a plan.

## Building blocks

| Type | Meaning |
|------|---------|
| `StageId` | Deterministic ID assigned at insertion (`index()`, displays as an ID) |
| `StageKind` | `Embedding`, `Attention`, `DenseMlp`, `Transformer`, `MoeRouter`, `MoeExperts`, `Adaptation`, `SpikingBlock`, `Readout` |
| `ExecutionDomain` | `Auto` (default), `Ann`, `Snn`, `Moe`, `Adapter` |
| `PortSpec` | `dtype: Option<Dtype>` + `dims: Vec<DimSpec>`; `dims: []` means rank-unconstrained; optional `encoding` / `decoding` (PR #65). Helpers `any()`, `f32(dims)`, `f32_exact(&[..])`, `with_encoding`, `with_decoding` |
| `DimSpec` | `Any`, `Fixed(n)` (n > 0), `Symbolic("seq")` (unifies across the plan) |
| `Edge` / `EdgeKind` | `Forward` (must form a DAG, defines order) or `Feedback` (explicit recurrent edge; excluded from ordering, still contract-checked, needs `allow_feedback(true)`) |
| `Stage` | `id`, unique `name`, `kind`, `domain`, `input`/`output` `PortSpec`, sorted `attrs` map |

### Domain rules (`StageKind::default_domain` / `allowed_domains`)

| Kind | Default | Allowed |
|------|---------|---------|
| Embedding, Attention, DenseMlp, Transformer | Ann | Ann |
| Readout | Ann | Ann, Adapter |
| MoeRouter, MoeExperts | Moe | Moe, Ann |
| Adaptation | Adapter | Adapter, Ann |
| SpikingBlock | Snn | Snn |

`Auto` always resolves to the default; pinning outside the allowed set fails with
`PlanError::InvalidDomain`.

## `StageGraph` builder

`new()`, `allow_feedback(bool)`, `add_stage(name, kind, input, output) -> StageId`,
`set_domain(id, domain)`, `set_attr(id, key, value)`, `connect(from, to)`,
`connect_feedback(from, to)`, `stages()`, `edges()`, `stage_by_name()`, `compile()`.

`compile()` checks, in order: non-empty graph, sequential IDs, unique names,
known endpoints, feedback opt-in, domain legality, per-stage contract sanity,
forward acyclicity (Kahn's algorithm in `StageId` order, deterministic), full
forward reachability, and per-edge port-contract unification.

### Spike encoding and decoding on ports

PR #65 ([`3c9acf5`](https://github.com/rmems/hybrid-fusion/commit/3c9acf5)) added `encoding: Option<SpikeEncoding>` and `decoding: Option<SpikeDecoding>` to `PortSpec` (`#[serde(default)]`, so older plan JSON still loads; struct literals must add the fields). They mirror `SpikeEncoder::encoding` / `SpikeDecoder::decoding` (see [Spiking Router](Spiking-Router)). On an edge into a consumer that declares one, the producer must declare the same scheme and the same timestep count (encoding) or window (decoding); otherwise `compile()` fails with `PlanError::IncompatibleContract`. A difference in `range` alone is not an error, since the projector already bounds stimuli.

## `HybridExecutionPlan`

Accessors: `stages()`, `edges()`, `execution_order()`, `allows_feedback()`,
`stage(id)`, `stage_by_name()`, `resolved_domain(id)`, `forward_inputs(id)`,
`feedback_inputs(id)`, `describe()` (deterministic multi-line text for review diffs).

Serde: `to_json()` is deterministic pretty JSON; `from_json()` rebuilds the graph,
re-runs the full validation suite, and requires the stored order to equal the
recomputed topological order.

## Canonical and compatibility plans

| Constructor | Stages | Errors |
|-------------|--------|--------|
| `from_topology(&HybridTopology)` | `ann.transformer` (Transformer) → `adapt.project_stimuli` (Adaptation) → `snn.step` (SpikingBlock) | `InvalidTopology { field }` if any of the four dimensions is 0, including a value mutated after `HybridTopology::new` |
| `from_hybrid_config(&HybridConfig)` | same as `from_topology` | `InvalidParameters` if `transformer.dim`, `max_seq_len`, `snn_input_channels` or `snn_lif_neurons` is 0; otherwise builds a `HybridTopology` (`snn_lif_neurons` → `output_population`, label `None`) and calls `from_topology` |
| `from_reverse_topology(&HybridTopology, mode, embed_dim)` | same as `from_reverse_path` | `InvalidTopology` for a zero topology dimension; `InvalidParameters` if `embed_dim` is 0. Uses `snn.output_population` as `n_neurons`; `embed_dim` is independent of `ann.hidden_dim` |
| `from_reverse_path(mode, n_neurons, embed_dim)` | `snn.activity` (SpikingBlock) → `adapt.project_activity` (Adaptation) → `moe.router` (MoeRouter) | `InvalidParameters` if `n_neurons` or `embed_dim` is 0 |

Forward-plan attributes: `ann.transformer` carries `last_axis` = hidden width and
`max_sequence`; `adapt.project_stimuli` outputs `f32_exact([input_channels])` and
records `hidden_dim`; `snn.step` records `num_neurons` = output population. The
`architecture` label is never copied into the plan.

`HybridNetwork::execution_plan()` overrides the config with backend-reported
`dim`, `max_seq_len`, `num_channels` and `num_neurons` before building, so the
plan matches the runnable pipeline. `ReverseHybridPath::execution_plan()` does the
same for the reverse host. Plan failures surface as `HybridError::ExecutionPlan`.

## `PlanError` (structural variants)

`Empty`, `DuplicateStageName`, `UnknownStage`, `Disconnected`, `Cyclic`,
`FeedbackNotPermitted`, `IncompatibleContract`, `InvalidDomain`,
`InvalidContract`, `Inconsistent`, `InvalidParameters`, `InvalidTopology { field, reason }`,
`NonSequentialStageId`. `InvalidTopology` (PR #59) is **breaking** for exhaustive
downstream `match`; its `field` is one of `hidden_dim`, `max_seq_len`,
`input_channels`, `output_population`.
Negotiation adds four more — see [Capability Negotiation](Capability-Negotiation).
The enum is exhaustive.

Tests: `tests/execution_plan.rs`, `tests/topology_plan.rs`, plus unit tests in `src/plan.rs`.

---

## Dry-run placement

`PlacementPolicy` assigns each discovered stage to `Ann`, `Snn`, `Hybrid` (the adapter boundary), or `Preserve`. `PlacementPlanner::dry_run` validates the complete assignment and compiles an inspectable `PlacementReport` containing a `HybridExecutionPlan`. `dry_run_plan` applies the policy to an existing plan.

When backend capability reports are supplied, the planner checks that every resolved domain is covered. Backend selection remains a separate execution concern. Neither dry-run entry point runs inference.

[Placement implementation](https://github.com/rmems/hybrid-fusion/blob/c07eec7de98f02fad2461978cfceb4043e1b591d/src/placement.rs) | [Placement tests](https://github.com/rmems/hybrid-fusion/blob/c07eec7de98f02fad2461978cfceb4043e1b591d/tests/placement_policy.rs)
