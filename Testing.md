# Testing

![Wiki hero](assets/hero-16x9.jpg)

*Generated with Grok Build: Grok 4.5 · xAI Imagine (`/imagine`)*

```bash
cargo test --all-features
cargo test --manifest-path smoke/cortex-neuromod/Cargo.toml --locked
```

## Layers

| Suite | Path | Focus |
|-------|------|-------|
| Unit | `src/*.rs` | hybrid, projector, routing (incl. softmax non-finite policy, and since #70 a randomized differential test of `top_k_indices` against the old stable full sort with NaN, ±0, +Inf and heavy ties, plus an ignored stress test at `MAX_REASONABLE_EXPERTS` run with `cargo test --release -- --ignored top_k_stress`), plan, capabilities, validate, telemetry |
| Backends unit | `src/backends/*` | SimpleSnn / SimpleTransformer / routers; SimpleSnn report vs. step/reset, trait-default reset error |
| Neuromod unit | `src/neuromod_adapter.rs` | sizing, payload limits, seeding, reset, capability report vs. step/reset/learning |
| Integration | `tests/hybrid_network.rs` (41) | public API, `try_new`, forward contracts, modulators, JSON round trip and NaN fail-closed (PR #66), post-step fired-set validation: duplicate, boundary, empty, order, recovery (PR #68), duplicate-index rejection (PR #67) |
| Integration | `tests/reverse_path.rs` (9) | reverse host, weight-sum enforcement, reverse-path JSON policy (PR #66), duplicate-index and `iz_potentials` length rejection (PR #67) |
| Integration | `tests/sentry_contract_rejection.rs` (2, `sentry` feature) | a host rejection of the backend's fired set does not reach Sentry; a backend `Err` positive control does (PR #68) |
| Integration | `tests/execution_plan.rs` (4) | compatibility plans, serde round trip |
| Integration | `tests/topology_plan.rs` (9) | neutral topology planning: equality with `from_hybrid_config`, independent SNN axes, zero-field errors, serde rejection, mock `TopologySource`, reverse embed width |
| Integration | `tests/capability_negotiation.rs` (41) | negotiation outcomes and every error variant |
| Integration | `tests/neuromod_parity.rs` (4) | `NeuromodSnn` vs `SimpleSnn` contract parity + seeded replay; needs `neuromod` **and** `backends` |
| Property | `tests/tensor_properties.rs` | proptest zero-dim rejection, tanh bounds, resize length |
| Smoke | `smoke/cortex-neuromod` | real cortex-tensor embedding → `NeuromodSnn`, fixed seed `0x45_5EE5`; capability report matches the fixture |

(Counts are `#[test]` functions at `6a4920f`.)

## Guidance

- Prefer public API in integration tests.
- Keep SNN channel width intentionally decoupled from config defaults to catch projector wiring bugs.
- The smoke harness is not a library feature; library `cargo test` never builds it.

---

*Refreshed 2026-10-25 by Wiki Keeper (Grok Bot) from code at `main` @ [`ade36a5`](https://github.com/rmems/hybrid-fusion/commit/ade36a5) (package `0.3.0`, MSRV 1.99.0, through PR #66).*
