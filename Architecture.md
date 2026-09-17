# Architecture

## Reverse path (v0.3)

`hybrid-fusion` is a dual host. Alongside the forward ANN → SNN orchestrator
(`HybridNetwork`), `ReverseHybridPath<R: ExpertRouter>` orchestrates the
reverse path: SNN activity → `ProjectionMode` → dense embedding → MoE route →
`HybridOutput { selected_experts, expert_weights, routing_entropy }`.
See [Reverse Path](Reverse-Path) and [MoE Routing](MoE-Routing).


![Wiki hero](assets/hero-16x9.jpg)

*Generated with Grok Build: Grok 4.5 · xAI Imagine (`/imagine`)*

## Owns

- Hybrid ANN → SNN **orchestration**
- Projector: hidden states → bounded SNN stimuli
- `HybridNetwork<T, S>` API and error boundaries
- Config / output types
- Optional Sentry capture policy (runtime vs validation)

## Does not own

| Concern | Crate |
|---------|-------|
| Tensor / transformer / MoE math | cortex-tensor |
| GGUF parse / expert extract | engram-parser |
| LIF / Izhikevich dynamics | neuromod |
| SNN runtime / daemon | brainstem-daemon |
| Critic / neuromod mapping | limbic-critic |
| Sensory encoding | axon-encoder |

**Default rule:** trait-only backends. Do not add concrete backend deps unless a tracked issue authorizes a temporary exception.

## Forward data flow

1. Validate `token_ids` (non-empty, ≤ `max_seq_len`)
2. `hidden = transformer.hidden_states(token_ids)`
3. Check 2-D hidden width vs `transformer.dim()`
4. `embedding = mean-pool(hidden)` (reported separately)
5. `stimuli = pool → resize → tanh` to `snn.num_channels()`
6. `fired = snn.step(&stimuli, modulators.unwrap_or_default())`
7. On SNN error: `telemetry::capture_error` then return
8. Increment `global_step`, return `HybridOutput`

Mean-pooling runs **twice** conceptually: once for `embedding`, once inside the projector for `stimuli`. Do not assume a single shared pooled vector.

## Related

- [HybridNetwork](HybridNetwork)
- [Ecosystem](Ecosystem)

---

*Last updated: September 16, 2026*
*Refreshed by: KAI (Muse) — repo state verified against main @ 3938246*
*Package tip reference: `3938246` (main)*
