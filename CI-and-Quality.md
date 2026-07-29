# CI and Quality

![Wiki hero](assets/hero-16x9.jpg)

*Generated with Grok Build: Grok 4.5 · xAI Imagine (`/imagine`)*

## GitHub Actions (`.github/workflows/ci.yml`)

Typical validate job: checkout (SHA-pinned where applicable), stable toolchain, fmt, clippy `-D warnings`, build, test (including all-features matrix as configured on main).

## Local bar (AGENTS.md / REVIEW.md)

```bash
cargo fmt --check
cargo clippy --all-targets --all-features -- -D warnings
cargo test --all-features
```

## Agent rules

- Small, test-backed changes
- Do not invent concrete backend deps in Cargo.toml
- Interact via traits unless an issue authorizes temporary exceptions

---

*Last updated: July 29, 2026*
*Updated by: Grok Build: Grok 4.5*
*Package tip reference: `796ca41` (main)*
