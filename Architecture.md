# Architecture

![Wiki hero](assets/hero-16x9.jpg)

*Generated with Grok Build: Grok 4.5 · xAI Imagine (`/imagine`)*

`hybrid-fusion` is a **dual host** plus a **planning layer**:

- `HybridNetwork<T: Transformer, S: SpikingNetwork>` — forward ANN → SNN.
- `ReverseHybridPath<R: ExpertRouter>` — reverse SNN activity → embedding → MoE route.
- `topology` + `plan` + `capabilities` — format-neutral `HybridTopology`
  dimensions, a typed `StageGraph` compiled into a validated
  `HybridExecutionPlan`, and side-effect-free `BackendCapabilities` that a
  `CapabilityNegotiation` checks against the plan. Both hosts expose
  `execution_plan()` as a structural description; numerical execution is **not**
  routed through the plan.

## Owns

- Hybrid ANN → SNN **orchestration** and the reverse-path host
- Projector: hidden states → bounded SNN stimuli; SNN activity → embedding
- Pure MoE routing math (`routing`)
- `HybridNetwork` / `ReverseHybridPath` APIs and error boundaries
- Stage-graph planning and capability negotiation (no device management)
- Neutral planning topology (`AnnTopology`, `SnnTopology`, `HybridTopology`, `TopologySource`) and plans compiled from it ([`506ff5b`](https://github.com/rmems/hybrid-fusion/commit/506ff5b574c715286b1329b8bc61177656344eeb), PR #59)
- Config / output types; `GgufLoader` / `SafetensorsLoader` remain only as **deprecated** compatibility shims
- Optional Sentry capture policy (runtime vs validation)

## Does not own

| Concern | Crate |
|---------|-------|
| Tensor / transformer / MoE math | cortex-tensor |
| GGUF / Safetensors parsing, mmap, layout discovery, tensor roles, topology discovery (sole checkpoint-format owner) | engram-parser (not a dependency; ANN dims arrive via `TopologySource`) |
| LIF / Izhikevich dynamics | neuromod (used only behind the optional `neuromod` feature) |
| SNN runtime / daemon | brainstem-daemon |

**Default rule:** trait-only backends. The `neuromod` dependency is the one
tracked exception (issue #44): optional, off by default, and no neuromod type
appears in the public API.

## Forward data flow (`HybridNetwork::forward`)

```mermaid
flowchart TD
    A["token_ids"] --> B{"empty or len > max_seq_len?"}
    B -- yes --> E1["Err InputLengthMismatch"]
    B -- no --> C{"snn.num_channels() == 0?<br/>snn.num_neurons() == 0?"}
    C -- yes --> E2["Err ZeroSnnChannels / InvalidConfig"]
    C -- no --> D["transformer.hidden_states(token_ids)"]
    D --> V{"validate rank (1 or 2), seq_len,<br/>dim, data len, finite"}
    V -- bad --> E3["Err HiddenState* / NonFinite"]
    V -- ok --> P["embedding = mean-pool(hidden)<br/>check finite"]
    P --> S["stimuli = pool → resize → tanh<br/>to num_channels, check finite"]
    S --> K["snn.step(stimuli, modulators or default)"]
    K -- Err --> T["telemetry::capture_error → Err"]
    K -- Ok --> F{"every fired id < num_neurons<br/>and reported once?"}
    F -- no --> E4["Err SnnSpikeOutOfRange / SnnDuplicateSpike<br/>(counter not advanced)"]
    F -- yes --> G["global_step += 1 → HybridOutput"]
```

Validation and contract errors are returned **without** Sentry capture and do not
increment `global_step`. Only `snn.step` failures are captured.
Mean-pooling runs twice conceptually: once for `embedding`, once inside the
projector for `stimuli`.

## Reverse data flow (`ReverseHybridPath::forward_activity`)

```mermaid
flowchart LR
    SA["SpikeActivity<br/>spike_train · potentials · iz_potentials"] --> PR["project_spike_activity(mode, activity,<br/>n_neurons, embed_dim)"]
    PR --> R["router.route(embedding)"]
    R --> CK{"ExpertRouteOutput invariants<br/>len, finite ≥ 0, sum within<br/>WEIGHT_SUM_TOLERANCE, top_k distinct"}
    CK -- fail --> X["Err InvalidConfig"]
    CK -- ok --> N["renormalize in f64<br/>global_step += 1"]
    N --> O["HybridOutput { expert_weights,<br/>selected_experts, routing_entropy,<br/>num_neurons = n_neurons }"]
```

## Planning and negotiation

```mermaid
flowchart LR
    SRC["TopologySource / caller<br/>AnnTopology"] --> HT["HybridTopology<br/>(+ caller SnnTopology)"]
    CFG["HybridConfig / HybridNetwork backends"] --> FHC["from_hybrid_config"]
    FHC --> HT
    HT --> FT["HybridExecutionPlan::from_topology<br/>ann.transformer → adapt.project_stimuli → snn.step"]
    HT --> FRT["from_reverse_topology<br/>(+ mode, embed_dim)"]
    REV["ReverseHybridPath"] --> FRP["HybridExecutionPlan::from_reverse_path<br/>snn.activity → adapt.project_activity → moe.router"]
    FRT --> FRP
    SG["StageGraph (custom)"] --> CMP["compile()"]
    FT --> PLAN["HybridExecutionPlan"]
    FRP --> PLAN
    CMP --> PLAN
    CAPS["Transformer::capabilities()<br/>SpikingNetwork::capabilities()"] --> NEG["CapabilityNegotiation<br/>offer · prefer · fallback_to"]
    PLAN --> NEG
    REQ["StageRequirement[]"] --> NEG
    NEG --> REP["NegotiationReport or PlanError"]
```

`HybridNetwork::execution_plan()` feeds backend-reported sizes through
`from_hybrid_config`, which now builds a `HybridTopology` and calls
`from_topology`; no GGUF or Safetensors type is on the planning path.

See [Topology](Topology), [Execution Plan](Execution-Plan) and [Capability Negotiation](Capability-Negotiation).

## Related

- [HybridNetwork](HybridNetwork) · [Reverse Path](Reverse-Path) · [Ecosystem](Ecosystem)

---

*Refreshed 2026-10-15 by Wiki Keeper (Grok Bot) from code at `main` @ [`506ff5b`](https://github.com/rmems/hybrid-fusion/commit/506ff5b574c715286b1329b8bc61177656344eeb) (package `0.3.0`, MSRV 1.99.0, through PR #59).*
