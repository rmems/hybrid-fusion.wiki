# CI and Quality

![Wiki hero](assets/hero-16x9.jpg)

*Generated with Grok Build: Grok 4.5 · xAI Imagine (`/imagine`)*

## GitHub Actions (`.github/workflows/ci.yml`)

| Job | Toolchain | Steps |
|-----|-----------|-------|
| **Build & Test** (`validate`) | floating `stable` via `RUSTUP_TOOLCHAIN: stable` (overrides the `rust-toolchain.toml` pin) | `cargo fmt --check` → `cargo clippy --all-targets --all-features -- -D warnings` → `cargo build --all-features` → `cargo test --all-features` → smoke `cargo test --locked` in `smoke/cortex-neuromod` |
| **MSRV (1.99.0)** (`msrv`) | `1.99.0` | build + test for default, `neuromod`, `backends`, `neuromod backends`; then the cortex-neuromod smoke test |

Actions are SHA-pinned (`dtolnay/rust-toolchain@67ef31d…`).

## Toolchain pin

`rust-toolchain.toml` (`channel = "1.99.0"`, rustfmt + clippy), `Cargo.toml`
`rust-version`, `smoke/cortex-neuromod` `rust-version`, the CI MSRV job and
`.agents/setup` must all name the same release (Linear RM-2050).

## Local bar (AGENTS.md / REVIEW.md)

```bash
cargo fmt --check
cargo clippy --all-targets --all-features -- -D warnings
cargo test --all-features
```

## Review / agent config

- `.coderabbit.yaml` — CodeRabbit review config (#47).
- `.agents/setup` — agent environment setup script (#48, #51).
- Rules: small, test-backed changes; no new concrete backend deps without a tracked
  issue (the optional `neuromod` dep is the documented exception, #44).

---

*Refreshed 2026-10-15 by Wiki Keeper (Grok Bot) from code at `main` @ [`1dc6dc9`](https://github.com/rmems/hybrid-fusion/commit/1dc6dc9ee5ee5a9484159a491e6269a415024fa6) (package `0.3.0`, MSRV 1.99.0, through PR #58).*
