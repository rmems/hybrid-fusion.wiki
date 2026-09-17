# MoE Routing (pure math)

`src/routing.rs` hosts **always-on pure MoE routing math** for `ExpertRouter` backends — extracted from corinth-canal patterns. **No** checkpoint matmul, GGUF, or Safetensors I/O. This crate takes traits, pure types, and pure math; parsers, mmap I/O, neuron dynamics, and CUDA stay out.

## Helpers

| Function | Purpose |
|----------|---------|
| `synthetic_gate_scores(num_experts, embedding)` | Synthetic gate scores from an embedding. Partitions the embedding across experts so **every** element is used (base chunk `width / num_experts`, the first `width % num_experts` experts get one extra element; when `num_experts > width`, the first `width` experts each get one element and the rest score `0.0`). Empty embedding → zeros per expert; zero experts → empty vec. |
| `softmax(scores)` | Normalize gate scores into a distribution (the recommended way to build a normalized weight vector). |
| `top_k_indices(weights, top_k)` | Indices of the `top_k` largest weights. |
| `routing_entropy(weights)` | Shannon entropy of a gate distribution (routing telemetry). |
| `route_synthetic(embedding, num_experts, top_k)` | One-call synthetic route → `(weights, top_k_indices, entropy)`. Errors on empty embeddings, `num_experts == 0`, `top_k == 0`, or `num_experts > MAX_REASONABLE_EXPERTS` (1,000,000). |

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
