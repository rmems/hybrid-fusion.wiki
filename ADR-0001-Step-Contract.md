# ADR 0001: one ANN↔SNN step contract

**Status: Proposed (2026-10-19).** Merged as a document only in
[PR #64](https://github.com/rmems/hybrid-fusion/pull/64)
([`5bd1eff`](https://github.com/rmems/hybrid-fusion/commit/5bd1eff49f983d3298034abf7a49c24ab2d6ca4d)),
file [`docs/adr/0001-snn-step-contract.md`](https://github.com/rmems/hybrid-fusion/blob/main/docs/adr/0001-snn-step-contract.md).
The ADR file itself still reads "Proposed". Migration step 1 (the hybrid-fusion side) landed in
[PR #65](https://github.com/rmems/hybrid-fusion/pull/65) ([`3c9acf5`](https://github.com/rmems/hybrid-fusion/commit/3c9acf5), 2026-10-25): `step_frozen`, `SpikeEncoder` / `SpikeDecoder`, `SpikingExpertRouter`,
`ExpertRouter::gate_logits` (option (a)), the new error variants, `PortSpec` encoding fields, and the
ported tests. The shipped API is documented on [Spiking Router](Spiking-Router), [Traits](Traits),
[Neuromod Adapter](Neuromod-Adapter) and [Errors](Errors); the sections below are the ADR's plan as written. Tracking: issue [#61](https://github.com/rmems/hybrid-fusion/issues/61)
(Linear RM-2205; the ADR is RM-2210), twin removal issue
[cortex-tensor#137](https://github.com/rmems/cortex-tensor/issues/137).

## Problem

Two crates each define a contract for stepping a spiking network from ANN-side
signals: cortex-tensor's `src/snn/` (`SnnBackend`, `SnnEncoder`/`SnnDecoder`,
`SpikingMoeRouter`, its own `NeuromodNetwork` adapter and `SnnCapabilities`) and
hybrid-fusion's `SpikingNetwork` / `BackendCapabilities` / `NeuromodSnn`. Two
contracts mean the cortex-tensor fixes for #91–#93 would have to be ported twice.

## Decision (proposed)

- **hybrid-fusion owns the single step contract.** It is the existing
  `SpikingNetwork` trait, extended with a `step_frozen` method whose default
  **fails closed** (a backend that does not override it cannot be evaluated
  frozen; an override must advertise `frozen_evaluation`).
- New `SpikeEncoder` / `SpikeDecoder` traits (planned `src/encoding.rs`), plus
  `RateEncoder` and `SpikeCountDecoder` ported from cortex-tensor. Deliberate
  change: `decode` is sized by `num_neurons`, not `channels`.
- New host `SpikingExpertRouter<R, S, E, D>` (composes an `ExpertRouter`, a
  `SpikingNetwork`, an encoder and a decoder), a host like `ReverseHybridPath`
  rather than a `HybridNetwork` generic. Readout `i` maps to expert `i` for
  `i < num_experts`; extra neurons are still validated but do not affect routing.
- **One neuromod adapter:** `hybrid_fusion::NeuromodSnn` stays (under the #44
  dependency exception); cortex-tensor's `NeuromodNetwork` is deleted.
- **cortex-tensor keeps no spiking types**, only hidden-state ingress/egress
  (`HiddenStateBuffer`, `export_hidden`/`import_hidden`) and its pure-ANN `MoeRouter`.
- New `HybridError` variants planned: `SnnSpikeOutOfRange`, `SnnDuplicateSpike`,
  `SnnInvalidReadout`, plus `ForwardValueStage::EncoderStimulus` / `DecoderReadout`.
  Everything checkable before `step` is checked before `step`, so a rejected
  forward never consumes a tick.
- Hooks: `ResultTrack { Ann, SnnNative, Hybrid }` (issue #62) carried on outputs
  and set by the host; optional `encoding` / `decoding` fields on `PortSpec`.

## Planned migration order

1. hybrid-fusion, inside the unreleased 0.3.0 track (breaking): new traits,
   `step_frozen`, error variants, `SpikingExpertRouter`, ported tests. Gate:
   `SpikingExpertRouter` waits on open question 1.
2. cortex-tensor 0.1.x: deprecate every public `snn` item.
3. cortex-tensor 0.2.0 (issue #137): delete `src/snn/` and its features.
4. Re-point `smoke/cortex-neuromod` at `SpikingExpertRouter`.
5. Close cortex-tensor PRs #130, #131 and #133 without merging once their
   behaviour is ported.

## Open questions (undecided in the ADR)

1. Spike boost on gate logits vs normalized weights.
2. Who implements `ExpertRouter` for cortex's `MoeRouter` (neither crate may depend on the other).
3. What trait-level `reset` guarantees (restore weights, reseed, or both).
4. Where `AxonEncoder` lives after removal from cortex-tensor.
5. Whether the modulator mapping belongs to limbic-critic.
6. Who emits `SnnNative` results.
7. Multi-timestep encodings (who loops).
8. The cortex-tensor version number for the removal.

---

*Added 2026-10-22 by Wiki Keeper (Grok Bot) from `docs/adr/0001-snn-step-contract.md` at `main` @ [`5bd1eff`](https://github.com/rmems/hybrid-fusion/commit/5bd1eff49f983d3298034abf7a49c24ab2d6ca4d) (PR #64).*
