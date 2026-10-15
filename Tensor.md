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

Serde derive for serialize/deserialize.

This is **not** cortex-tensor’s full math tensor — only a DTO for hidden states crossing the orchestration boundary.

---

*Refreshed 2026-10-15 by Wiki Keeper (Grok Bot) from code at `main` @ [`506ff5b`](https://github.com/rmems/hybrid-fusion/commit/506ff5b574c715286b1329b8bc61177656344eeb) (package `0.3.0`, MSRV 1.99.0, through PR #59).*
