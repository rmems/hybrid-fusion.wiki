# Tensor

![Wiki hero](assets/hero-16x9.jpg)

*Generated with Grok Build: Grok 4.5 · xAI Imagine (`/imagine`)*

`src/tensor.rs` — lightweight owned tensor for trait boundaries.

```rust
pub struct Tensor {
    data: Vec<f32>,
    shape: Vec<usize>,
}
```

## Rules (hard panics)

- Every shape dimension must be **> 0**
- `data.len()` must equal product of shape

## API

`from_vec`, `zeros`, `data` / `data_mut`, `shape`, `ndim`, `numel`.

Serde serialize/deserialize. Since [PR #66](https://github.com/rmems/hybrid-fusion/pull/66) ([`ade36a5`](https://github.com/rmems/hybrid-fusion/commit/ade36a5)) serialization fails closed on any NaN/±Inf element with an error naming the index, instead of writing JSON `null`; deserialization is unchanged. See [Configs and Output](Configs-and-Output#json-serialization-policy-rm-1465).

This is **not** cortex-tensor’s full math tensor — only a DTO for hidden states crossing the orchestration boundary.

---

*Refreshed 2026-10-25 by Wiki Keeper (Grok Bot) from code at `main` @ [`ade36a5`](https://github.com/rmems/hybrid-fusion/commit/ade36a5) (package `0.3.0`, MSRV 1.99.0, through PR #66).*
