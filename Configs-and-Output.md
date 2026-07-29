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

Note: neuron counts in config are **metadata** for planning; the live channel count is `SpikingNetwork::num_channels()`.

## `HybridOutput`

| Field | Meaning |
|-------|---------|
| `embedding` | Mean-pooled hidden, length ≈ transformer dim |
| `stimuli` | Tanh-bounded SNN input, length = snn channels |
| `fired_neurons` | Indices from last step |
| `global_step` | Successful forwards (1-based after first) |

All serde-serializable.

---

*Last updated: July 29, 2026*
*Updated by: Grok Build: Grok 4.5*
*Package tip reference: `796ca41` (main)*
