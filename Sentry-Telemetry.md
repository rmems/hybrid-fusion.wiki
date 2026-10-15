# Sentry Telemetry

![Wiki hero](assets/hero-16x9.jpg)

*Generated with Grok Build: Grok 4.5 · xAI Imagine (`/imagine`)*

Optional feature **`sentry`** (sentry-rust 0.34, reduced default features + rustls).

## What is captured

| Path | Sentry? |
|------|---------|
| Validation / contract errors (`InputLengthMismatch`, `ConfigMismatch`, `HiddenState*`, `NonFinite`, `ZeroSnnChannels`, out-of-range fired ID) | **No** |
| `snn.step` / backend runtime failures | **Yes** (`telemetry::capture_error`) |
| App panics | Via client panic feature when initialized |

## Init pattern

Always use the **re-export** so library and app share one hub:

```rust
let _guard = hybrid_fusion::sentry::init((
    std::env::var("SENTRY_DSN").unwrap_or_default(),
    hybrid_fusion::sentry::ClientOptions {
        release: hybrid_fusion::sentry::release_name!(),
        ..Default::default()
    },
));
```

Hold `_guard` for process lifetime. Missing DSN → disabled transport.

## Helpers

`telemetry::capture_error(&err)` — no-op without feature.  
`telemetry::report(err)` — capture and return `Err(err)`.

Example: `cargo run --features sentry --example sentry_init`.

**Note:** Sentry pulls a large transitive tree — prefer service binaries, not lean library defaults.

---

*Refreshed 2026-10-14 by Wiki Keeper (Grok Bot) from code at `main` @ [`0cbf460`](https://github.com/rmems/hybrid-fusion/commit/0cbf4602226941c09abacc93e3921cb35fea56ba) (package `0.3.0`, MSRV 1.99.0, through PR #55).*
