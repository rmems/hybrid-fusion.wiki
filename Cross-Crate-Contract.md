# Cross-Crate Contract

[`docs/contracts.md`](https://github.com/rmems/hybrid-fusion/blob/main/docs/contracts.md) ([#63](https://github.com/rmems/hybrid-fusion/pull/63), RM-2211) records how **engram-parser**, **cortex-tensor** and **hybrid-fusion** treat shapes, dtypes and non-finite values today. It is docs only and pins its citations to engram-parser `f02c935` (crates.io 0.3.0), cortex-tensor `1ca9230` and hybrid-fusion `506ff5b`. This page summarizes it; the file is the source of truth.

## Shape order

All three crates use **outermost-first, row-major** shapes. The only innermost-first surfaces are raw GGUF `Tensor::dims` and the arguments of engram's `dequantize_*` functions.

```mermaid
flowchart LR
    G["GGUF ne[] / Tensor::dims<br/>innermost-first"] -- "reversed on load" --> E["engram TensorInfo.shape<br/>outermost-first"]
    E -- "native_dims() back to GGUF order" --> D["engram dequantize_*"]
    E -- "dims taken verbatim" --> C["cortex binding / Tensor<br/>row-major"]
    C -. "no shared type" .-> H["hybrid-fusion Tensor<br/>row-major Vec&lt;f32&gt; + shape"]
```

`PortSpec.dims` in hybrid-fusion compares axes by position, and nothing states the axis order (known gap 10).

## Dtypes

engram `TensorDType`, cortex's private `TensorKind` and hybrid-fusion's `types::Dtype` are three separate enums with **no conversion code** between them; hybrid-fusion has no engram dependency. cortex binds only an F32 gate and F16 / Q8_0 / Q5_K / Q6_K token rows and rejects everything else (IQ3_S is an explicit error). hybrid-fusion's `Dtype` has no variant for packed GGUF types or `I4`/`U4`, and includes Safetensors-only types engram never produces.

## Non-finite values

| Where | Policy |
|---|---|
| engram decode, cortex checkpoint bind | NaN/Inf from file bytes pass through unchecked |
| cortex math (`src/tensor/finite.rs`) | NaN propagates; softmax, norms, activations and reductions define specific ±Inf outputs |
| cortex `Tensor` serde | fails closed: serialize errors, deserialize rejects |
| hybrid-fusion forward path | rejects any non-finite input with `HybridError::NonFinite { stage, index }` before `SpikingNetwork::step` |
| hybrid-fusion record serde | since [PR #66](https://github.com/rmems/hybrid-fusion/pull/66) ([`ade36a5`](https://github.com/rmems/hybrid-fusion/commit/ade36a5)) serialization fails closed on NaN/±Inf for `Tensor`, `HybridOutput`, `ExpertRouteOutput`, `SpikingRouteOutput`, `SpikeActivity` and `NeuroModulators` (`src/serde_finite.rs`); deserialization is plain serde, since strict JSON has no non-finite spelling |

So a checkpoint with a NaN weight loads fine and only fails once hybrid-fusion's forward path sees it (gaps 5–6, 8). `docs/contracts.md` was written against `506ff5b` and still lists the JSON gaps 7 and 9 (lossy `null` on write, opposite policies); on `main` both crates now refuse to serialize non-finite values, and #66 did not update that file.

## Result tracks (planned)

`ann`, `snn-native` and `hybrid` result tracks are **planned in [#62](https://github.com/rmems/hybrid-fusion/issues/62) and not implemented**: no `ResultTrack` type exists in any of the three crates, so nothing stops comparing results across tracks yet.

## Ownership

engram-parser parses and decodes checkpoints; cortex-tensor owns tensor math and its finite policy; hybrid-fusion owns orchestration, port contracts, capability negotiation, ANN/SNN boundary validation and (planned) result tracks. The file lists 12 known gaps, including version skew: the smoke harness pins cortex-tensor by git rev rather than `main`.
