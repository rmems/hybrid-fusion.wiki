# MoE Routing (pure math)

![Wiki hero](assets/hero-16x9.jpg)

*Generated with Grok Build: Grok 4.5 · xAI Imagine (`/imagine`)*

`src/routing.rs` hosts **always-on pure MoE routing math** for `ExpertRouter` backends — extracted from corinth-canal patterns. **No** checkpoint matmul, GGUF, or Safetensors I/O. This crate takes traits, pure types, and pure math; parsers, mmap I/O, neuron dynamics, and CUDA stay out.

## Helpers

| Function | Purpose |
|----------|---------|
| `synthetic_gate_scores(num_experts, embedding)` | Synthetic gate scores from an embedding. Partitions the embedding across experts so **every** element is used (base chunk `width / num_experts`, the first `width % num_experts` experts get one extra element; when `num_experts > width`, the first `width` experts each get one element and the rest score `0.0`). Empty embedding → zeros per expert; zero experts → empty vec. |
| `softmax(scores) -> Result<Vec<f32>>` | Normalize gate scores into a distribution (the recommended way to build a normalized weight vector). Denominator accumulated in `f64`. See the non-finite policy below. |
| `top_k_indices(weights, top_k)` | Indices of the `top_k` largest weights, descending, NaN last, ties (including NaN with NaN) broken by lower index. Returns at most `weights.len()` indices; `top_k == 0` yields empty. Since [PR #70](https://github.com/rmems/hybrid-fusion/pull/70) ([`ea230f7`](https://github.com/rmems/hybrid-fusion/commit/ea230f7), RM-1470) it partitions with `select_nth_unstable_by` and sorts only the `k` winners, `O(n + k log k)` instead of a full sort, with the same order as before; extra memory is `n` `(usize, f32)` pairs. |
| `routing_entropy(weights)` | Shannon entropy normalized by `ln(n)` into `[0, 1]` (routing telemetry). Since [PR #69](https://github.com/rmems/hybrid-fusion/pull/69) ([`6a4920f`](https://github.com/rmems/hybrid-fusion/commit/6a4920f)) finite positive weights are renormalized to sum to one in `f64` first, so the result is scale invariant (`[1.0, 3.0]` equals `[0.25, 0.75]`); zero, negative and non-finite weights are ignored while `n` stays the input length. No positive finite mass, empty, or single-weight input returns `0.0`. |
| `route_synthetic(embedding, num_experts, top_k)` | One-call synthetic route → `Result<(weights, top_k_indices, entropy)>`. Errors on empty embeddings, `num_experts == 0`, `top_k == 0`, `num_experts > MAX_REASONABLE_EXPERTS` (1,000,000), or any NaN gate score (NaN in the embedding, or `+Inf` and `-Inf` in one expert's chunk). |

### `MAX_REASONABLE_EXPERTS` cost

`MAX_REASONABLE_EXPERTS` (1,000,000) is a sanity bound, not a latency budget. Its doc comment ([PR #70](https://github.com/rmems/hybrid-fusion/pull/70) ([`ea230f7`](https://github.com/rmems/hybrid-fusion/commit/ea230f7), RM-1470)) gives two reasons: the `f64` softmax normalizer keeps the weight sum within `f32` round-off up to this bound and nothing past it has been validated, and every route materializes all `n` weights (`softmax` holds the scores, an `exp` buffer and the output, about `8n` bytes of extra peak memory or about 8 MB at the bound, and `top_k_indices` builds `n` 16-byte pairs). The comment puts softmax at about 5 ms at the bound on a desktop CPU, as an order of magnitude from a single run.

### `softmax` non-finite policy (RM-1442, PR #54 — breaking)

`softmax` now returns `Result` instead of a bare `Vec`:

| Input | Output |
|-------|--------|
| Any `NaN` | `Err(InvalidConfig)` naming the first NaN index, even if other scores are `±Inf` |
| One or more `+Inf` | Each `+Inf` index gets `1/k` (k = number of `+Inf`), every other index exactly `0.0`; a single `+Inf` is one-hot |
| All `-Inf` | Uniform `1/n` |
| Some `-Inf` with a finite max | `-Inf` indices get exactly `0.0` |
| Empty | `Ok(vec![])` |

Large finite scores (e.g. `1e30`) take the normal max-subtracted path. An expert whose synthetic chunk sums to `+Inf` takes all the weight (shared with other `+Inf` experts).

## The `ExpertRouter` Contract (`src/traits.rs`)

```rust
pub trait ExpertRouter {
    fn num_experts(&self) -> usize;  // > 0
    fn top_k(&self) -> usize;        // 1..=num_experts()
    fn route(&mut self, embedding: &[f32]) -> Result<ExpertRouteOutput>;
}
```

Concrete checkpoint-backed routers live outside this crate. Successful `route` results must satisfy the `ExpertRouteOutput` invariants: `expert_weights.len() == num_experts()`, every weight finite and `>= 0`, weights summing to `1.0` within tolerance, `selected_experts.len() == top_k()` with distinct indices each `< num_experts()`. Embedding length is **not** fixed to a research constant (corinth uses 2048); backends validate the dimensions they care about, and empty embeddings must error.

### Weight normalization is an enforced contract, not advice

`ReverseHybridPath::forward_activity` re-accumulates `expert_weights` in `f64` and requires the sum to be within `WEIGHT_SUM_TOLERANCE` (`8 * f32::EPSILON`, ≈ `9.54e-7`) of `1.0` — a bound derived from `f32` unit round-off, **independent of `num_experts()`**. A sum inside the tolerance is renormalized in `f64`; a sum outside it is **rejected** with `HybridError::InvalidConfig`, never silently rescaled. Return a normalized distribution (e.g. via `softmax`), not raw gate scores — and accumulate your normalizer in `f64`: an `f32` denominator drifts by `O(num_experts * 2^-24)` (up to ~`4.8e-2` at `MAX_REASONABLE_EXPERTS`) and will be rejected at large expert counts.

## Reference Routers

Under the `backends` cargo feature: `SyntheticExpertRouter` (deterministic, file-free, built from the helpers above) and `StubExpertRouter` (uniform stub). `HybridOutput` carries the routed results on the reverse path: `expert_weights` (dense, renormalized, `Some` only when reverse-path routing ran), `selected_experts` (sparse top-k indices, **not** element-aligned with `expert_weights`), and `routing_entropy` (passed through exactly as the router reported it, not recomputed after renormalization).

## Related

- [Reverse Path](Reverse-Path)
- [Traits](Traits)
- [Reference Backends](Reference-Backends)

---

*Refreshed 2026-10-15 by Wiki Keeper (Grok Bot) from code at `main` @ [`506ff5b`](https://github.com/rmems/hybrid-fusion/commit/506ff5b574c715286b1329b8bc61177656344eeb) (package `0.3.0`, MSRV 1.99.0, through PR #59).*
