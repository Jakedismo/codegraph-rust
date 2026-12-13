---
paths:
  - "crates/codegraph-parser/src/languages/**"
  - "crates/codegraph-parser/src/language.rs"
---

# Language support

Adding or changing a language touches three layers in the same change:

1. The enum in `crates/codegraph-core/src/types.rs`.
2. Grammar registration in `crates/codegraph-parser/src/language.rs`.
3. An extractor in `crates/codegraph-parser/src/languages/`.

Then update `docs/SUPPORTED_LANGUAGES.md`. A new tree-sitter grammar is a new dependency: justify
it and ask before adding it to `Cargo.toml` (CLAUDE.md, "Non-negotiable rules").

Checks: `cargo test -p codegraph-parser` and `cargo test -p codegraph-core`.
