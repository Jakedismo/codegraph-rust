---
paths:
  - "crates/codegraph-graph/src/sqlite_store/**"
---

# SQLite store and schema

- `schema_v15.sql` is copied verbatim from a database created by code-review-graph v15. Never edit
  it by hand (`.claude/settings.json` denies `Edit` on it). It must stay identical to CRG's.
- Rust-only state goes in `schema_cg.sql` (`cg_*` tables). Kind mappings and losses are documented
  in `docs/architecture/storage-sqlite.md`; update it when a mapping changes.
- Opening a database with another `schema_version` is an error: no migrations are ported. Do not
  add one silently.
- Writers hold an exclusive `flock` on `.codegraph/write.lock`; readers use WAL. Do not add a write
  path that skips the lock.
- After touching anything here, run `cargo test -p codegraph-graph` (at least
  `--test sqlite_schema_test --test sqlite_write_test --test sqlite_reconcile_test`).
