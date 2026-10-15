# Execution Plan

![Wiki hero](assets/hero-16x9.jpg)

*Generated with Grok Build: Grok 4.5 · xAI Imagine (`/imagine`)*

`src/plan.rs` (Linear RM-1804, issue #40). A typed `StageGraph` is compiled into
a validated, immutable `HybridExecutionPlan`. Plans are **descriptions**: the
existing hosts keep their numerical semantics and are not executed through the plan.

## Building blocks

| Type | Meaning |
|------|---------|
| `StageId` | Deterministic ID assigned at insertion (`index()`, displays as an ID) |
| `StageKind` | `Embedding`, `Attention`, `DenseMlp`, `Transformer`, `MoeRouter`, `MoeExperts`, `Adaptation`, `SpikingBlock`, `Readout` |
| `ExecutionDomain` | `Auto` (default), `Ann`, `Snn`, `Moe`, `Adapter` |
| `PortSpec` | `dtype: Option<Dtype>` + `dims: Vec<DimSpec>`; `dims: []` means rank-unconstrained. Helpers `any()`, `f32(dims)`, `f32_exact(&[..])` |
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

## `HybridExecutionPlan`

Accessors: `stages()`, `edges()`, `execution_order()`, `allows_feedback()`,
`stage(id)`, `stage_by_name()`, `resolved_domain(id)`, `forward_inputs(id)`,
`feedback_inputs(id)`, `describe()` (deterministic multi-line text for review diffs).

Serde: `to_json()` is deterministic pretty JSON; `from_json()` rebuilds the graph,
re-runs the full validation suite, and requires the stored order to equal the
recomputed topological order.

## Compatibility plans

| Constructor | Stages | Errors |
|-------------|--------|--------|
| `from_hybrid_config(&HybridConfig)` | `ann.transformer` (Transformer) → `adapt.project_stimuli` (Adaptation) → `snn.step` (SpikingBlock) | `InvalidParameters` if `transformer.dim`, `max_seq_len`, `snn_input_channels` or `snn_lif_neurons` is 0 |
| `from_reverse_path(mode, n_neurons, embed_dim)` | `snn.activity` (SpikingBlock) → `adapt.project_activity` (Adaptation) → `moe.router` (MoeRouter) | `InvalidParameters` if `n_neurons` or `embed_dim` is 0 |

`HybridNetwork::execution_plan()` overrides the config with backend-reported
`dim`, `max_seq_len`, `num_channels` and `num_neurons` before building, so the
plan matches the runnable pipeline. `ReverseHybridPath::execution_plan()` does the
same for the reverse host. Plan failures surface as `HybridError::ExecutionPlan`.

## `PlanError` (structural variants)

`Empty`, `DuplicateStageName`, `UnknownStage`, `Disconnected`, `Cyclic`,
`FeedbackNotPermitted`, `IncompatibleContract`, `InvalidDomain`,
`InvalidContract`, `Inconsistent`, `InvalidParameters`, `NonSequentialStageId`.
Negotiation adds four more — see [Capability Negotiation](Capability-Negotiation).
The enum is exhaustive.

Tests: `tests/execution_plan.rs` plus unit tests in `src/plan.rs`.

---

*Refreshed 2026-10-14 by Wiki Keeper (Grok Bot) from code at `main` @ [`0cbf460`](https://github.com/rmems/hybrid-fusion/commit/0cbf4602226941c09abacc93e3921cb35fea56ba) (package `0.3.0`, MSRV 1.99.0, through PR #55).*
