---
paths:
  - "crates/*/tests/**"
  - "**/*_test.rs"
  - "**/tests.rs"
  - "scripts/**/test-*.sh"
  - "scripts/**/test_*.py"
---

# Tests

- Use `#[test]` / `#[tokio::test]` with descriptive snake_case names. Unit tests sit next to the
  module; integration tests live in each crate's `tests/`.
- Tests that depend on configuration or external tools can return successfully without running.
  When one of them skips, say so in the report; a skipped test is not a passing test.
- Storage tests use temporary SQLite files. Never point a test at the working repository's
  `.codegraph/` or index this repository from a test.
- A new test must fail with the implementation reverted. Prove it in a throwaway copy (a
  `git worktree add` under the scratchpad or `mktemp -d`), never with `git stash` or `git reset`
  in the working tree.
- Golden files (`refactor_golden.rs`, `wiki_golden.rs`): regenerate only when the output change is
  intended, and explain the diff.
- CI collects coverage with `cargo llvm-cov`; there is no numeric minimum.
