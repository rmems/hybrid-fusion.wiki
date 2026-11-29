# Tensor

![Wiki hero](assets/hero-16x9.jpg)

`src/tensor.rs` — lightweight owned tensor for trait boundaries.

```rust
pub struct Tensor {
    data: Vec<f32>,
    shape: Vec<usize>,
}
```

## Shape rules

- Every shape dimension must be **> 0**
- `data.len()` must equal product of shape

## API

Use `try_from_vec` and `try_zeros` for fallible construction. `from_vec` and `zeros` are panicking convenience wrappers. Accessors are `data`, `data_mut`, `shape`, `ndim`, and `numel`.

Serde serialize/deserialize. Since [PR #66](https://github.com/rmems/hybrid-fusion/pull/66) ([`ade36a5`](https://github.com/rmems/hybrid-fusion/commit/ade36a5)) serialization fails closed on any NaN/±Inf element with an error naming the index, instead of writing JSON `null`; deserialization is unchanged. See [Configs and Output](Configs-and-Output#json-serialization-policy-rm-1465).

This is **not** cortex-tensor’s full math tensor — only a DTO for hidden states crossing the orchestration boundary.

---
