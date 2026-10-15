# Topology

![Wiki hero](assets/hero-16x9.jpg)

*Generated with Grok Build: Grok 4.5 · xAI Imagine (`/imagine`)*

`src/topology.rs` (added in [`506ff5b`](https://github.com/rmems/hybrid-fusion/commit/506ff5b574c715286b1329b8bc61177656344eeb),
PR [#59](https://github.com/rmems/hybrid-fusion/pull/59), issue [#42](https://github.com/rmems/hybrid-fusion/issues/42))
is the **format-neutral planning input** for [`HybridExecutionPlan`](Execution-Plan).
Planning reads exactly four positive dimensions: ANN hidden width, ANN maximum
sequence length, SNN input channels and SNN output population. This module opens
no checkpoint file and needs no GGUF or Safetensors type. Missing ANN values are
errors; the module does not invent defaults.

All four items are re-exported at the crate root (`src/lib.rs`).

## Types

| Item | Fields / method | Notes |
|------|-----------------|-------|
| `AnnTopology` | `hidden_dim`, `max_seq_len`, `architecture: Option<String>` | `new(hidden_dim, max_seq_len, architecture)` rejects `0`. `architecture` is a descriptive label only: two values that differ only in it compile to the same plan. `None` means the caller supplied no label, not a guessed family. |
| `SnnTopology` | `input_channels`, `output_population` | `new(input_channels, output_population)` rejects `0`. The two axes are independent; neither is derived from the other, and neither is read from checkpoint inventory. |
| `HybridTopology` | `ann: AnnTopology`, `snn: SnnTopology` | `new(ann, snn)` re-checks all four dimensions, so a value mutated after construction is still rejected. |
| `TopologySource` (trait) | `fn ann_topology(&self) -> Result<AnnTopology, PlanError>` | Supplies the **ANN half only**. The SNN half always comes from the caller or SNN configuration. |

All three structs derive `Serialize` / `Deserialize`. Deserialization goes through
`#[serde(try_from = ...)]` wire structs that call the same `new` constructors, so
a zero dimension in JSON is rejected. `architecture` defaults to `None` when absent.

### Stable error fields

Every rejection is `PlanError::InvalidTopology { field, reason }`. `field` is a
stable discriminator; match it, not the Display text (same convention as
`IncompatibleCapability.field`):

| Constant | Value |
|----------|-------|
| `AnnTopology::FIELD_HIDDEN_DIM` | `"hidden_dim"` |
| `AnnTopology::FIELD_MAX_SEQ_LEN` | `"max_seq_len"` |
| `SnnTopology::FIELD_INPUT_CHANNELS` | `"input_channels"` |
| `SnnTopology::FIELD_OUTPUT_POPULATION` | `"output_population"` |

`PlanError` converts into `HybridError::ExecutionPlan`, so the variant also
surfaces through the crate-level error.

## `TopologySource` contract

`TopologySource` is the integration point for checkpoint-derived ANN topology.
Downstream code implements it. hybrid-fusion does **not** depend on
engram-parser and does not open checkpoint files; a feature-gated adapter waits
until a released engram-parser topology API exists and a dependency exception is
authorized.

Implementations must return `PlanError::InvalidTopology` when hidden width or
maximum sequence length is missing, ambiguous or zero. They must not substitute
a default and must not derive SNN dimensions from checkpoint metadata.

## Planning from topology

| Constructor | Reads | Notes |
|-------------|-------|-------|
| `HybridExecutionPlan::from_topology(&HybridTopology)` | all four dimensions | Forward plan `ann.transformer → adapt.project_stimuli → snn.step`. `architecture` is not copied into the plan. |
| `HybridExecutionPlan::from_reverse_topology(&HybridTopology, ProjectionMode, embed_dim)` | `snn.output_population` + explicit `embed_dim` | Delegates to `from_reverse_path(mode, output_population, embed_dim)`. `embed_dim` is the router embedding width and is **independent of** `ann.hidden_dim`. SNN input channels, ANN hidden width and the label are not copied into projection ports. |
| `HybridExecutionPlan::from_hybrid_config(&HybridConfig)` | `transformer.dim`, `transformer.max_seq_len`, `snn_input_channels`, `snn_lif_neurons` | Rejects zeros with `InvalidParameters`, then builds a `HybridTopology` (label `None`) and calls `from_topology`. |

```mermaid
flowchart LR
    SRC["TopologySource::ann_topology()"] --> ANN["AnnTopology<br/>hidden_dim · max_seq_len · architecture"]
    CALLER["caller-built AnnTopology::new"] --> ANN
    SNNCFG["caller / SNN config"] --> SNN["SnnTopology<br/>input_channels · output_population"]
    CFG["HybridConfig"] --> FHC["from_hybrid_config<br/>zero check → InvalidParameters"]
    FHC --> HT
    ANN --> HT["HybridTopology::new<br/>re-checks all four dims"]
    SNN --> HT
    HT --> FT["from_topology"]
    HT --> FRT["from_reverse_topology<br/>+ ProjectionMode + embed_dim"]
    FRT --> FRP["from_reverse_path(mode, output_population, embed_dim)"]
    FT --> PLAN["HybridExecutionPlan"]
    FRP --> PLAN
    HT -. "any dim == 0" .-> ERR["PlanError::InvalidTopology { field }"]
```

Example (mirrors `tests/topology_plan.rs`):

```rust
use hybrid_fusion::{AnnTopology, HybridExecutionPlan, HybridTopology, PlanError, SnnTopology, TopologySource};

struct FixedSource;

impl TopologySource for FixedSource {
    fn ann_topology(&self) -> Result<AnnTopology, PlanError> {
        AnnTopology::new(128, 64, Some("mock-arch".into()))
    }
}

let ann = FixedSource.ann_topology()?;
let topology = HybridTopology::new(ann, SnnTopology::new(64, 32)?)?;
let plan = HybridExecutionPlan::from_topology(&topology)?;
// Equal to HybridExecutionPlan::from_hybrid_config(&HybridConfig::tiny())
```

A compiled plan is a **description**; it is not connected to host execution
(`src/plan.rs` module docs).

## Relation to the deprecated loaders

`GgufLoader`, `GgufLayout`, `SafetensorsLoader` and `SafetensorsLayout` are
deprecated compatibility shims and are **not** planning input. See
[Traits → Deprecated checkpoint loader shims](Traits#deprecated-checkpoint-loader-shims)
and the in-repo [migration guide](https://github.com/rmems/hybrid-fusion/blob/main/docs/implementing-backends.md#migrating-off-format-specific-loaders).

## Tests

`tests/topology_plan.rs` (9 tests): programmatic topology equals the
`HybridConfig::tiny()` plan, SNN axes stay independent and the label is
descriptive, each zero dimension names its `field` (including a value mutated
after construction), deserialization rejects zeros, a mock `TopologySource`
compiles without a checkpoint, a missing ANN value does not infer a plan (and
carries through `HybridError::ExecutionPlan`), reverse topology equals
`from_reverse_path`, reverse embedding width is independent of ANN hidden width,
and plan JSON round-trips.

## Related

- [Execution Plan](Execution-Plan) · [Traits](Traits) · [Architecture](Architecture) · [Errors](Errors)

---

*Refreshed 2026-10-15 by Wiki Keeper (Grok Bot) from code at `main` @ [`506ff5b`](https://github.com/rmems/hybrid-fusion/commit/506ff5b574c715286b1329b8bc61177656344eeb) (package `0.3.0`, MSRV 1.99.0, through PR #59).*
