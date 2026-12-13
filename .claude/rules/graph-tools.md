---
paths:
  - "crates/codegraph-mcp-tools/**"
  - "crates/codegraph-mcp-server/src/official_server.rs"
  - "crates/codegraph-mcp-server/src/tool_cli.rs"
  - "crates/codegraph-graph/src/graph_query/**"
  - "crates/codegraph-mcp-server/src/prompts/**"
---

# Graph tools

A new (or renamed) graph tool needs all of these in the same change:

1. A query in `crates/codegraph-graph/src/graph_query/`.
2. The schema in `codegraph-mcp-tools` `graph_tool_schemas.rs`.
3. A dispatch arm and `execute_*` method in `graph_tool_executor.rs`.
4. A `#[tool]` method with a typed parameter struct in `official_server.rs`. The
   `every_graph_tool_is_exposed_over_mcp` test fails if this step is missing.
5. The agent guidance in `crates/codegraph-mcp-server/src/prompts/cli_instructions.md` and the tool
   list in `CLAUDE.md` ("What this is").

Results are deterministic graph data. Do not add an LLM, embedding or network call to a tool.
`GraphToolExecutor::execute` caches results (LRU) and shortens long `content` fields; a new tool
goes through it, never around it.

Checks: `cargo test -p codegraph-mcp-tools`, `cargo test -p codegraph-mcp-server --lib` and
`cargo test -p codegraph-mcp-server --test tool_cli_integration`.
