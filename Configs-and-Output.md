# Configs and Output

![Wiki hero](assets/hero-16x9.jpg)

*Generated with Grok Build: Grok 4.5 · xAI Imagine (`/imagine`)*

`src/types.rs`

## `TransformerConfig`

| Field | `tiny()` | `olmo_1b()` |
|-------|----------|-------------|
| vocab_size | 256 | 50304 |
| dim | 128 | 2048 |
| num_heads | 4 | 16 |
| num_layers | 2 | 22 |
| ff_dim | 256 | 5504 |
| max_seq_len | 64 | 2048 |

## `HybridConfig`

| Field | `tiny()` | `olmo_1b()` |
|-------|----------|-------------|
| transformer | tiny | olmo_1b |
| snn_lif_neurons | 32 | 128 |
| snn_izh_neurons | 8 | 32 |
| snn_input_channels | 64 | 256 |

`Default` = `tiny()`.

Note: `snn_lif_neurons` / `snn_izh_neurons` are construction hints. `HybridNetwork::try_new` requires `snn_input_channels == snn.num_channels()`; config-only plans (`HybridExecutionPlan::from_hybrid_config`) reject zero, then map `snn_lif_neurons` to `SnnTopology.output_population` and compile through `from_topology`, while `HybridNetwork::execution_plan` reads the backend's `num_neurons()`.

## `HybridOutput`

| Field | Meaning |
|-------|---------|
| `embedding` | Mean-pooled hidden, length ≈ transformer dim |
| `stimuli` | Tanh-bounded SNN input, length = snn channels |
| `fired_neurons` | Output neuron IDs from the step, each `< num_neurons` (not input-channel IDs) |
| `num_neurons` | Output population; **required** field, including in serialized records (RM-1940). Reverse path sets it to `n_neurons` |
| `global_step` | Successful forwards (1-based after first) |
| `expert_weights` | `Option<Vec<f32>>` — dense MoE gate weights, one per expert (sum ≈ 1), renormalized by `ReverseHybridPath`; `None` on ANN→SNN only |
| `selected_experts` | `Option<Vec<usize>>` — sparse top-k indices (len == top_k, not element-aligned with `expert_weights`); `None` otherwise |
| `routing_entropy` | `Option<f32>` — router-reported routing entropy, passed through exactly as reported (not recomputed after renormalization) |

All serde-serializable. The three MoE fields are `Some` only when reverse-path routing ran. Deserializing an older record without `num_neurons` fails (no serde default); recover the true population from run metadata rather than from `stimuli.len()` or `max(fired)+1`.

## JSON serialization policy (RM-1465)

Since [PR #66](https://github.com/rmems/hybrid-fusion/pull/66) ([`ade36a5`](https://github.com/rmems/hybrid-fusion/commit/ade36a5), breaking) the `Serialize` impls of every `f32`-bearing record type fail closed on non-finite values through the private `src/serde_finite.rs` module: `HybridOutput` (`embedding`, `stimuli`, `expert_weights`, `routing_entropy`), `ExpertRouteOutput`, `SpikingRouteOutput` (`hidden_gain` plus the nested route), `SpikeActivity` (`potentials`, `iz_potentials`), `NeuroModulators` and `Tensor`. A NaN or ±Inf returns a serde error naming the field, index and value (for example `HybridOutput.embedding[1] is NaN: …`) instead of letting `serde_json` write `null`; through `serde_json` that is a `serde_json::Error`, which `HybridError::Json` wraps with `?`.

Only serialization is guarded. Strict JSON cannot carry a non-finite number, so deserialization is unchanged and `null` is still the wire spelling of `None` for optional fields. Records written by pre-#66 code may hold a `"routing_entropy": null` that was really NaN, so re-derive that value rather than trusting it. Callers that must persist non-finite values should store raw buffers in a binary format, not these record types.

## Other types in `src/types.rs`

- `ProjectionMode` — `RateSum`, `TemporalHistogram`, `MembraneSnapshot`, `SpikingTernary` (an alias of `RateSum`; see [Reverse Path](Reverse-Path)).
- `Dtype` — full Safetensors header vocabulary (incl. `U16`/`U32`/`U64`, `F4`, `F6_*`, `F8_*`, `C64`).
- `TensorRole` (`from_name` name-only heuristic; shape is not consulted) and `TensorManifestEntry` for the deprecated `SafetensorsLayout`. Both are legacy inventory helpers and are **not** deprecated; they are not planning input (`HybridTopology` is). Topology and role discovery move to engram-parser [#88](https://github.com/rmems/engram-parser/issues/88) (PR #59).

---

*Refreshed 2026-10-25 by Wiki Keeper (Grok Bot) from code at `main` @ [`ade36a5`](https://github.com/rmems/hybrid-fusion/commit/ade36a5) (package `0.3.0`, MSRV 1.99.0, through PR #66).*
