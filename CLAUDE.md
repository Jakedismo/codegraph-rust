# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository. It is the single instruction source for agents; `AGENTS.md` points here. Per-area rules live in `.claude/rules/` and load automatically when a matching file is read or edited: `schema.md` (SQLite store), `indexing.md` (indexer, parser, analyzers, daemon), `graph-tools.md` (tool schemas, executor, MCP server), `languages.md` (language support) and `tests.md`. Do not copy their content back here.

## What this is

CodeGraph indexes a codebase into a SQLite knowledge graph (the code-review-graph v15 schema) (AST nodes, edges) and serves it to AI clients over MCP as 32 deterministic graph tools plus `build_or_update_graph`: lookup/search (`find_nodes_by_name`, `search_nodes`, `query_graph`, `list_graph_stats`), traversal (dependencies/reverse dependencies, `traverse_graph`, call chains, cycles, coupling), review (`get_impact_radius`, `detect_changes`, `get_review_context`, `get_minimal_context`, with CRG `risk_score`/`risk_signals`/`review_priorities` and optional churn), flows (`list_flows`, `get_flow`, `get_affected_flows`), communities (`list_communities`, `get_community`, `get_architecture_overview`), multi-repo (`list_repos`, `cross_repo_search`), docs (`generate_wiki`, `get_wiki_page`, `get_docs_section`) and insights (`get_hub_nodes`, `get_bridge_nodes`, `get_knowledge_gaps`, `get_surprising_connections`, `get_suggested_questions`, complexity hotspots, large functions). `codegraph tool list` is the authoritative list. No LLM or embedding provider is involved. It is a Rust 2024 workspace (Rust 1.95 or newer) of 8 crates under `crates/`; the single shipped binary is `codegraph`, built from `crates/codegraph-mcp-server/src/bin/codegraph.rs`.

This fork is being turned into a Rust version of code-review-graph. Phase 0 removed the LLM agent (`codegraph-mcp-rig`), embeddings/reranking (`codegraph-vector`) and the unused `codegraph-zerocopy`/`codegraph-concurrent` crates.

## Non-negotiable rules

If a request conflicts with one of these, stop and point out the conflict before editing.

1. **No behavior change without a test** that fails before the change and passes after (see `.claude/rules/tests.md`).
2. **No upward imports** between crates (see "Crate layering"). If there is no obvious place for new code, ask.
3. **No opportunistic refactoring.** Outside the requested scope, propose it; do not do it.
4. **No new dependency** (crate, tree-sitter grammar, CI action) without a one-sentence justification and confirmation. `deny.toml` is enforced in CI.
5. **No edits without explicit confirmation to contract files:** `Cargo.toml` (workspace root), `deny.toml`, `clippy.toml`, `rustfmt.toml`, `release-plz.toml`, `action.yml`, `install.sh`, `.github/workflows/*` and `.claude/settings.json`. `schema_v15.sql` is never edited by hand.
6. **No secrets in the diff:** no `.env`, API keys, tokens or database files (including `.codegraph/graph.db`), not even in tests or fixtures.

`.claude/settings.json` backs these up: it denies force-push, reading `.env`/`.env.local`/`.env.*.local` and editing `schema_v15.sql`, and asks before pushing to `main` or editing the contract files. It is a safety net against mistakes, not a barrier: shell commands can still bypass it, and the rules above still apply.

## Definition of Done

Only say "done" when every applicable item is true. If one fails or was skipped, say which; do not round up to "done".

- [ ] `cargo fmt --all -- --check` is clean.
- [ ] `cargo test -p <crate>` passes for every crate touched (`cargo test --workspace` when more than two crates or a shared type changed). Report env-gated tests that skipped.
- [ ] `cargo clippy` on the touched crates with `--all-targets --all-features -- -D warnings`. Strict workspace Clippy currently fails on existing `codegraph-core` diagnostics: report that, do not call a partial run lint-clean.
- [ ] Code behind `#[cfg(feature = ...)]` was built with the features that enable it (`--all-features` and the default set).
- [ ] Touched `sqlite_store/`: `cargo test -p codegraph-graph`.
- [ ] Touched indexing: the checks in `.claude/rules/indexing.md`.
- [ ] Added or renamed a graph tool: the five steps in `.claude/rules/graph-tools.md`.
- [ ] Touched `.github/workflows/`: `scripts/ci/check-workflows.sh`. Touched `scripts/release/` or `install.sh`: the matching `scripts/**/test-*.sh`.
- [ ] The new test fails with the implementation reverted.
- [ ] No upward import, no new dependency or contract-file change without confirmation, no secret in the diff.
- [ ] Docs updated where behavior changed (`CONTRIBUTING.md` has the "what to change where" map).
- [ ] Report: what changed, why, and what was left out.

## Commands

**Workspace gotcha:** `default-members = ["crates/codegraph-core"]`, so a bare `cargo build` / `cargo test` / `cargo clippy` only touches `codegraph-core`. Always pass `--workspace` or `-p <crate>`.

```bash
# Fast hygiene pass
cargo check --workspace

# Build the binary (default features = ["daemon"]; `full` adds `server-http`)
cargo build --release -p codegraph-mcp-server --bin codegraph --features full
# What the install scripts do (install-codegraph*.sh):
cargo install --path crates/codegraph-mcp-server --bin codegraph --all-features --force

# Tests
cargo test --workspace                      # or: make test
cargo test -p codegraph-mcp                 # one crate
cargo test -p codegraph-mcp <test_name>     # one test by name filter
cargo test -p codegraph-graph --test sqlite_schema_test     # one integration-test file

# Format / lint
cargo fmt --all                             # rustfmt.toml: max_width = 100
cargo clippy --workspace --all-targets --all-features -- -D warnings   # what CI runs
```

- Built binaries land under `$CARGO_TARGET_DIR` when it is set, not `./target/`.
- `make lint` is effectively a no-op (clippy on `codegraph-core` only, with `-A clippy::all -A warnings`). Use the CI form above.
- On macOS, `make build-llvm` / `make test-llvm` link with `lld` for faster builds (requires `ld64.lld` on PATH, e.g. `brew install llvm`).
- Release profile is `lto = "fat"`, `codegen-units = 1`: release builds are slow. Use dev builds (or `--profile fast-dev`) while iterating.

### Stale references to ignore

- Makefile targets referring to `codegraph-api`, `high_perf_test/`, or `scripts/` point at things that no longer exist.
- `docs/TESTING.md` uses feature names (`onnx`, `ollama`, `cloud-jina`, ...) and a `test_mcp_tools.py` that don't match the current tree.
- The feature flags are on `codegraph-mcp-server`: `daemon` (default), `server-http`, `full`.
- The indexer still carries the always-off inference stages (`policy.rs`, `embeddings`/`inference_*` stats fields, `CODEGRAPH_EMBEDDING_POLICY`). Old `[embedding]`/`[rerank]` TOML sections are ignored; from `[llm]` only `context_window` is read.
- The guides listed under "Legacy" in `docs/README.md` (clean install, agentic CLI, AI providers, prompt tiers, testing) still describe the removed agentic tools and embedding providers. The installation and usage guides were deleted; the root `README.md`, `docs/GITHUB_ACTION.md` and `install-codegraph.sh` are current.

### Tests that need external services

There are no `#[ignore]` tests; DB-dependent tests are gated by env vars and silently skip (pass) otherwise:

- None currently; storage tests use temporary SQLite files.

### Running locally

```bash
codegraph db-check                      # opens the store (creating the v15 schema if new) and prints counts
codegraph init /path/to/project         # choose project hooks, merge agent instructions, then index recursively
codegraph init . --hooks none --no-index # instruction setup only; no providers or database
codegraph init . --hooks both --mcp      # also register the MCP server (.mcp.json, .codex/config.toml)
codegraph doctor .                       # read-only health check (exit 1 on any fail)
codegraph register . --alias x          # add a repo to the multi-repo registry; also `unregister <path|alias>` and `repos`
codegraph uninstall .                    # remove hooks, instruction blocks, skills, MCP entries (--purge-index also deletes the graph)
codegraph index /path/to/project -r -l rust,typescript --index-tier fast|balanced|full
codegraph build . [--skip-flows|--skip-postprocess]   # full rebuild (update: changed files only)
codegraph start stdio --watch           # MCP server over stdio, with re-index-on-change daemon
codegraph visualize . [--serve] [--seed-symbol X] [-o page.html]   # graph.html in .codegraph/ unless -o (--format json|graphml|cypher|obsidian)
```

Storage is one SQLite file per repository at `<project>/.codegraph/graph.db` (`SqliteGraphStore` in `crates/codegraph-graph/src/sqlite_store/`; the directory name is `sqlite_store::DATA_DIR`, also home to `write.lock`, `refactors.db`, `wiki/`, `graph.html` and `index-cache/`). It uses code-review-graph's v15 schema but not its `.code-review-graph/` directory; old indexes there are not read (`doctor` points them out). WAL mode: many readers, one writer. Writers take an exclusive `flock` on `.codegraph/write.lock`, so `codegraph start` can keep serving while `codegraph index` runs. The multi-repo registry is `$CODEGRAPH_HOME/registry.json`, else `~/.codegraph/registry.json`; `list_repos`/`cross_repo_search` read it on every call (uncached). Rust-only state lives in `cg_*` tables; kind mappings and losses are in `docs/architecture/storage-sqlite.md`.

Config resolution (`crates/codegraph-core/src/config_manager.rs`): `./.codegraph.toml`, then `~/.codegraph/config.toml`, overridden by `.env` (cwd, then `~/.codegraph.env`) and `CODEGRAPH_*` env vars. See `.env.example` and `config/example.toml`. The loader ignores unknown TOML keys silently; `[performance]` and `[logging]` are parsed but have little effect. `ConfigManager::agent_context_window()` (`CODEGRAPH_CONTEXT_WINDOW`, then `[llm] context_window`) sizes graph tool results.

Project init runs before application configuration or the async runtime. `project_init.rs` offers Claude/Codex/both/none, reuses existing CodeGraph hooks, validates both guide files and selected settings, then merges owned instruction blocks. `agent_hooks.rs` preserves unrelated project settings and reuses Codex inline TOML hooks without rewriting TOML. `--no-index` stops after setup; otherwise init loads the selected project's `.env` and configuration and uses the normal index command. Explicit `--config` paths stay relative to the invoking directory. This is separate from global `codegraph config init`; no user-level hooks are created. Test with `cargo test -p codegraph-mcp-server --lib` and `cargo test -p codegraph-mcp-server --test project_init_integration --test tool_cli_integration`.

### Distribution

Releases are built by `.github/workflows/release.yml` (tag `v*`, or `workflow_dispatch` as a dry run) for four targets (Linux/macOS, x86_64/aarch64; Windows is not supported until `mmap.rs` is ported to `windows_sys` and `nix` is gated to unix) and published with `.sha256` files and `SHA256SUMS`; the tag must equal `codegraph --version`. `scripts/release/` packages assets and renders the Homebrew formula (pushed to the tap by the `homebrew` job). `install.sh` is the checksum-verified prebuilt installer (Linux/macOS), distinct from the source-install `install-codegraph.sh`. `action.yml` is a composite Action that runs `codegraph pr-report` (exit 0 ok, 1 analysis failed, 3 risk gate hit); see `docs/GITHUB_ACTION.md`. Shell tests: `scripts/**/test-*.sh`; workflow lint: `scripts/ci/check-workflows.sh`. Release steps: `CONTRIBUTING.md`.

## Architecture

### Crate layering

Dependencies point downward; do not add upward imports (they create cycles):

- `codegraph-core`: types, config, `CodeNode`. Everything depends on it.
- `codegraph-parser` (tree-sitter) and `codegraph-graph` (SQLite storage + petgraph queries) depend only on core.
- `codegraph-mcp-core`: shared MCP types, on core only. `codegraph-mcp-tools` (graph tool schemas + `GraphToolExecutor`) adds graph.
- `codegraph-mcp` (indexer + analyzers) sits on parser/graph/mcp-core.
- `codegraph-mcp-daemon` (file watching) depends on `codegraph-mcp`.
- `codegraph-mcp-server` (CLI, stdio/HTTP transports, MCP tool entrypoints) is the only crate that depends on everything.

Provider and backend code is heavily `#[cfg(feature = ...)]`-gated, so a change can compile under default features and break under `--all-features` (or vice versa). Check with the features that actually enable the code you touched.

### Flow 1: indexing (`codegraph index`)

Inference (embeddings and semantic resolution) has been removed; `InferencePolicies` in `crates/codegraph-mcp/src/policy.rs` are always `off`, and setting `CODEGRAPH_EMBEDDING_POLICY` or `CODEGRAPH_SEMANTIC_RESOLUTION` to anything else is an error.

`bin/codegraph.rs` `handle_index` → `ProjectIndexer::index_project` in `crates/codegraph-mcp/src/indexer.rs`:

1. Collect/prune files and capture immutable, hashed source snapshots with bounded retained bytes and temporary spill files. Fingerprint sources, build/doc inputs and output policy. All entry points (full, single-file, delete and watch) use complete-project reconciliation. `--force` ignores the prior catalog; preparation does not wipe live records.
2. Reuse versioned compressed AST artifacts; pooled tree-sitter parsers honor worker limits, cancellation and early tier gating. FastML state is file-local. Cargo metadata preparation overlaps parsing.
3. Run cached analyzer stages in `crates/codegraph-mcp/src/analyzers/`: Cargo build context, shared/versioned LSP sessions, rustdoc/API enrichment, module linking, scope-aware AST dataflow, docs/contracts and architecture. Optional validated SCIP imports substitute compiler definitions/references for LSP. Preserve direct target IDs and ambiguity.
4. Upsert only changed nodes/file metadata and new stable edges through bounded durable writers. Resolve exact/contextual/normalized targets, then indexed lexical candidates. Persist method provenance.
5. Flush acknowledged writes, remove stale project-scoped records and revalidate final inputs. Persist the project ready marker last.
6. `finalize` refreshes FTS and then runs the post-process (`crates/codegraph-graph/src/analysis/`): traces `flows`/`flow_memberships` and detects Leiden `communities` (`nodes.community_id`, `metadata.community_detector`), rebuilt from scratch each time. `--skip-flows` (level `minimal`) or `--skip-postprocess` (`none`) on `index`/`build`/`update`, or `CODEGRAPH_POSTPROCESS=full|minimal|none` (validated when the indexer starts), skip it and keep the old rows. A failing post-process only warns (`metadata.postprocess_level = failed`). `metadata.postprocess_level` records the last level; an unchanged-source `full` run still finalizes when it is not `full`. The opt-in git post-commit hook runs `update --skip-flows`, as CRG's does.

The index tier controls analyzers and early extraction: `fast` (default; core AST edges), `balanced` (adds build context, LSP symbols, enrichment, module linking, docs), `full` (all analyzers/definitions/references). Enabled-feature inference defaults to synchronous independently of tier. `CODEGRAPH_ANALYZERS=0` disables analyzers; enabled LSP tiers require installed tools unless tool checks are explicitly relaxed or SCIP substitutes LSP. Rust preflight probes `rust-analyzer --version` from the target project; install it with `rustup component add rust-analyzer` there. LSP sessions pipeline/deduplicate requests with a 30-second request timeout and a `CODEGRAPH_LSP_REQUESTS` outstanding-request limit (default 32). Details: `docs/architecture/indexing-analyzers.md`, `docs/specifications/indexing_tiers.spec.md`.

Invariants (reconciliation, node identity, caches, bounds, LSP retry and failure handling) and the targeted offline checks are in `.claude/rules/indexing.md`.

### Flow 2: graph tools (MCP and CLI)

`crates/codegraph-mcp-server/src/official_server.rs` exposes one rmcp `#[tool]` per graph tool, each with a typed parameter struct. The project store is opened lazily on the first call (`open_executor`) and shared through a `OnceCell`; every call goes through `GraphToolExecutor::execute` in `codegraph-mcp-tools`, which validates the tool name, caches results (LRU) and shortens long `content` fields. The executor queries `GraphQuery` (`crates/codegraph-graph/src/graph_query/`), an in-memory `petgraph` snapshot of the SQLite store that reloads when `PRAGMA data_version` changes.

`codegraph tool run <name> --params '<json>'` (`tool_cli.rs`) runs the same path without an MCP transport; `codegraph tool list` prints the schemas and `codegraph tool instructions` the agent guidance from `src/prompts/cli_instructions.md`. Adding a tool: `.claude/rules/graph-tools.md`.

### Schema

`crates/codegraph-graph/src/sqlite_store/schema_v15.sql` is copied verbatim from a database created by code-review-graph v15; do not edit it by hand. `schema_cg.sql` holds the Rust-only `cg_*` tables. Opening a database with another `schema_version` is an error (no migrations are ported). Rules for this directory: `.claude/rules/schema.md`.

## Conventions

- About half the source files start with two `// ABOUTME:` comment lines summarising the file's purpose (`# ABOUTME:` in shell scripts). Follow this on new files.
- Style: `rustfmt.toml` (four spaces, 100 columns, Unix newlines). `snake_case` for modules/functions, `PascalCase` for types, `SCREAMING_SNAKE_CASE` for constants.
- Analyzer output must be deterministic, scoped by `project_id`, and carry provenance metadata (analyzer name, confidence).
- Adding a language: `.claude/rules/languages.md`.
- Commits follow Conventional Commits (`fix(lsp): prevent premature process kill`); PR titles are semantic (checked by `semantic-pr.yml`) and use `.github/PULL_REQUEST_TEMPLATE.md`: motivation, linked issues, validation, performance impact, docs updated.
- Configuration references are `.env.example` and `config/example.toml`; credentials stay in ignored local files.
- `AGENTS.md` holds only a pointer to this file plus the `codegraph:begin`/`codegraph:end` block that `codegraph init` manages. Process changes go here, not there.
- User-facing changes to configuration, providers, or tiers should update `docs/AI_PROVIDERS.md` / `docs/AGENT_PROMPT_TIERS.md`. `CONTRIBUTING.md` has the full "what to change where" map.
- `rules-for-claude-code/codegraph_rule.md` is guidance for *consumers* of the CodeGraph MCP server, not for developing this repo.
