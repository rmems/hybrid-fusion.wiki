# Errors

![Wiki hero](assets/hero-16x9.jpg)

*Generated with Grok Build: Grok 4.5 · xAI Imagine (`/imagine`)*

`src/error.rs` — `thiserror`.

| Variant | When |
|---------|------|
| `InvalidConfig(String)` | Hidden dim mismatch, bad setup |
| `ModelLoad { path, reason }` | Load failures |
| `UnsupportedFormat` | Unknown format |
| `MissingTensor { name, path }` | Checkpoint tensor missing |
| `GgufParse(String)` | GGUF parse (loader path) |
| `InputLengthMismatch { expected, got }` | Empty tokens, over max_seq, SNN width |
| `SnnStep(String)` | SNN internal failure |
| `Io` / `Json` | From std / serde_json |

`pub type Result<T> = std::result::Result<T, HybridError>;`

---

*Last updated: September 16, 2026*
*Refreshed by: KAI (Muse) — repo state verified against main @ 3938246*
*Package tip reference: `3938246` (main)*
