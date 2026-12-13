---
paths:
  - "crates/codegraph-mcp/src/**"
  - "crates/codegraph-parser/src/**"
  - "crates/codegraph-mcp-daemon/src/**"
---

# Indexing invariants

Pipeline overview: CLAUDE.md "Flow 1". Performance/correctness controls:
`docs/indexing-performance-work.md`; reproducible scenarios: `docs/indexing-benchmarks.md`.

## Reconciliation and identity

- Full, single-file, delete and watch paths share complete-project reconciliation. Capture
  immutable source snapshots once, reuse versioned AST/analyzer artifacts and resolve against the
  full catalog, including unchanged callers.
- `--force` reconciles without trusting the previous catalog; it does not wipe the project before
  preparation.
- Keep SHA node identities compatible, distinguish real same-line collisions and retain stable
  occurrence-aware edge IDs. Preserve source spans and canonical cache fingerprints.
- Resolve definitions/exact/contextual and lexical targets in that order; leave ambiguity
  unresolved and retain resolution provenance.
- Cache keys include source, extraction policy, model/task/revision/tokenizer/runtime identity and
  relevant build/doc inputs. Never mix query/document tasks in caches.

## Bounds and failure

- Bound parser workers, retained source bytes and queued writer payloads independently.
- Database errors and flush acknowledgements must propagate. Reconcile stale project-scoped records
  and validate final inputs before persisting readiness (the ready marker goes last).
- Never mark a failed stage complete.

## Analyzers (`crates/codegraph-mcp/src/analyzers/`)

- Output is deterministic, scoped by `project_id`, and carries provenance (analyzer name,
  confidence). Preserve direct target IDs and ambiguity.
- Rust LSP preflight verifies `rust-analyzer --version` in the target project, including rustup
  shims; presence on PATH is not enough.
- Language servers start in the project directory, keep a bounded stderr tail for failure reports
  and replace stopped pooled sessions.
- Symbol/definition reads retry only `ContentModified` (`-32801`): fresh IDs, unchanged document
  versions, at most five retries within one 30-second deadline. Cancellation, other errors, changed
  versions and exhausted retries fail with method/file diagnostics. Never turn them into empty LSP
  results.
- Test startup/crash/retry with isolated mock servers and `index_cli_integration`; do not install
  toolchains or index the working repository from tests.

## Opt-in only

Reduced precision, candidate caps, alternate splitters and compiler (SCIP) imports stay opt-in until
quality measurements support adoption. Debug synthetic measurements do not prove production
speedups.

## Checks

`cargo test -p codegraph-mcp --lib`, `cargo test -p codegraph-mcp --test reconciliation_test --test
daemon_watch`, parser unit tests (`cargo test -p codegraph-parser`) and
`python3 -m unittest discover -s scripts/benchmarks -p 'test_*.py'`.
