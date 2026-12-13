# STATUS — port Rust do `code-review-graph`

`PLANO.md` conta a história; **este arquivo é a lista única e viva do que resta**. Critério:
todo item tem forma de verificação, evidência e decisão (corrigir, aceitar ou fazer depois).
Atualizado em 2026-12-02.

Legenda: ✅ feito e verificado · 🔄 em execução · ⏳ pendente de execução · 🤝 divergência
aceita/documentada · ❌ bloqueado.

Verificação rápida do estado:

```bash
git tag -l                         # P0: vazio = release não cortado
codegraph tool list                # contagem de ferramentas do executor
python3 scripts/parity/check_p1.py # 151 pisos de paridade congelados
cargo fmt --all -- --check
cargo test --workspace
```

## P0 — antes de poder dizer que o Rust substitui o CRG em produção

| Item | Critério de aceite | Evidência | Decisão |
|---|---|---|---|
| Primeiro release | tag `v*`, 4 alvos, `.sha256`/`SHA256SUMS`, binários publicados | `git tag -l` vazio; `.github/workflows/release.yml` existe | ⏳ fazer; é o próximo marco |
| Tap Homebrew + secret | fórmula publicada no tap e `HOMEBREW_TAP_TOKEN` configurado | não criado | ⏳ fazer junto com o release |
| Workflow em runner | `workflow_dispatch` dry-run verde; `ruby -c` e `brew` executados | nunca rodou num runner; verificação local estática (2026-12-01): `bash -n` OK nos 6 scripts, template da fórmula renderiza com os 4 alvos + SHA256SUMS sintético, `--version` = `codegraph 1.0.0` bate com a resolução do dry-run; sem `ruby`/`actionlint` nesta máquina | ⏳ validar antes de anunciar |
| Windows | workspace compila para Windows; binário publicado é decisão separada | ✅ `cargo check --workspace --all-targets --target x86_64-pc-windows-gnu` 0 erros (`d3d583b`): `mmap.rs` no API do windows-sys 0.61, `nix` sob `cfg(unix)` com fallbacks `tasklist`/`taskkill` em `process.rs` e `daemon stop`, `symbolic-demangle` só fora do Windows (sem demangle C++, divergência documentada) | ✅ compila; falta decidir se o release passa a ter 5º alvo (`windows-gnu`/`msvc`) no `release.yml` |
| `pr-report` v1 | seções de impacto e lacunas de teste no relatório | `detect_changes` real não devolve esses dados; `action.yml` existe | ⏳ ampliar dados ou declarar v1 sem essas seções |
| CI verde no runner | `ci.yml`, `security.yml` e `semantic-pr.yml` rodando verdes na `main` | ✅ clippy `-D warnings` limpo (ver linha acima) e job de MSRV 1.95 adicionado ao `ci.yml` (2026-12-02); comentário do matrix Windows atualizado (compila desde `d3d583b`, matrix de teste segue Linux/macOS até a decisão do 5º alvo). Fix de 2026-12-03: os 3 testes dourados de `refactor` quebravam no runner por caminhos absolutos assados nos fixtures (`rename/graph.db` com `/home/isaias/...`; corpus `graph.db` nem commitado era) — fixtures reescritos para root estável `/tmp/crg-refactor-rename`, `rename.json` com `REPO/` em `qualified_name`, corpus db commitado (`.gitignore`); verificação: clone fresco + `cargo test -p codegraph-graph --test refactor_golden` 4/4. Falta: validar tudo num runner; `security.yml` ainda não rodou — `semgrep` (`generateSarif` + `upload-sarif` com `if: always()`) e `cargo-supply-chain` são os suspeitos de vermelho, considerar simplificar | ⏳ validar junto com o release |
| Dono da versão/CHANGELOG | um único caminho de release e de changelog | `CONTRIBUTING.md` ("Cutting a release") já documenta a divisão: só a tag `v*` cria release; `release-please.yml` só abre PRs de version-bump (`skip-github-release: true`) e não pode discordar da versão | 🤝 documentado (2026-12-02); validação prática coberta pelo item "Workflow em runner" |
| Gate `check_p1.py` antes da tag | `python3 scripts/parity/check_p1.py` executado e registrado no roteiro do release | 151 pisos de paridade; não roda no CI (precisa do CRG Python + `uv`), hoje é só manual | ⏳ incluir no roteiro do primeiro release |

## Ferramentas e superfície

| Item | Critério de aceite | Evidência | Decisão |
|---|---|---|---|
| `refactor` (`dead_code`, `suggest`) | goldens do CRG sobre o mesmo `graph.db`: mesma lista, ordem e campos | plano 1 concluído: commits `aa87a0a`/`3c9c830`/`5956e43`, `ac02a41`; 33 testes em `refactor_dead_code_test.rs`, 3 em `refactor_suggest_test.rs` | ✅ feito (2026-12-01) |
| `refactor` (`rename`) + `apply_refactor` | mesmo formato do CRG; preview em `refactors.db` com TTL 600 s; recusa symlink fora da raiz | plano 2 concluído: `902c20f`/`93e2949`/`e1fd623`; goldens byte a byte em `docs/parity/refactor.md`; 19 testes de apply + 23 de rename + 4 golden + 9 de tool + 9 de CLI | ✅ feito (2026-12-01) |
| Inventário MCP | 28 de 30 ferramentas com equivalente; 2 ausentes removidas por desenho | `docs/parity/mcp-inventory.md`: 28/30, `refactor`/`apply_refactor` com equivalente (`e1fd623`) | ✅ atualizado (2026-12-01) |
| Multi-repo por chamada | `serve --multi-repo` e `repo_root` por chamada abrindo o store pedido | `docs/parity/mcp-inventory.md` | ⏳ fazer depois do release |
| `set_data_dir`/`--data-dir` no `register` | registro aponta para diretório de dados escolhido | plano Fase 5 multi-repo | ⏳ |
| Wiki multi-repo + tempo em release | wiki por `serve --multi-repo`; medir em `--release` | `docs/parity/wiki.md` (203 páginas idênticas, só debug: 5,7 s vs 0,93 s) | ⏳ |
| Visualização | `--format svg`; leitura dirigida da vizinhança | `docs/parity/visualize.md`: payload ~110 MiB vs 46 MiB do CRG | ⏳ |
| Demais plataformas de instalação | cursor, windsurf, zed, continue, opencode (vai na Fase 6.4), gemini-cli, qwen, kiro, copilot; skills para Codex; instalação global | Fase 5 só cobre Claude Code/Codex por projeto | ⏳ sob demanda |

## Paridade e qualidade

| Item | Critério / número congelado | Evidência | Decisão |
|---|---|---|---|
| Risco por função, cenário 1 | 34/35 | 32/35 em `docs/parity/p1-baseline.md` (`check_p1.py`) | ⏳ pendente; não bloqueia o release |
| Entry points Python no repo do CRG | Δ ≤ 5% (≤ 175 contra 167) | 199 em `docs/parity/p1-baseline.md`; faltam anotação de retorno/atributo `self.x` e `def` aninhado | ⏳ pendente; número congelado |
| `update` de 2 arquivos | ≤ 1,2× o CRG em release | release ok; debug 66 s vs 15 s, custo em `resolution_exact_lexical` | 🤝 alvo de debug descartado (R11) |
| `REFERENCES` no tier `fast` | decidir se entra no padrão | desligado; ligar cresce o grafo 7,9% (`docs/parity/p1-baseline.md`) | 🤝 manter desligado no `fast`; `full` já cobre |
| Inserção de `flow_memberships` | escalar sem 219 s a 50k nós | `docs/parity/scale.md` | ⏳ pendente |
| Ordem de pontes com empate; `python_module_files` sem normalizar `.` | igualdade com o CRG | ledger P1 | ⏳ pendente, baixo impacto |
| Lacunas de paridade por linguagem | ver `PLANO.md` Fase 2 e `docs/parity/baseline.md` | TS `function*`/`#x`; Go `is_test` e nome ambíguo; Java `record`/`receiver_form=expression`; Rust `super::` acima da raiz, `mod` inline, `.rs` solto, alocação por aresta; Python `CONTAINS` de classe aninhada e lista de stdlib 3.15 vs 3.13; Kotlin INHERITS 0.167; Dart CONTAINS 0.833 | ⏳ pendentes, por linguagem, sob demanda |
| Nós `Directory` e CONTAINS raiz→subdir | não existem no CRG | sonda python 0.958 → 0.902; python-imports 1.000 → 0.909 | 🤝 aceito e medido |
| Código morto da era de IA | módulos só reexportados, zero usos: removidos, suíte verde | ✅ Feito (2026-12-02): removidos `optimization_coordinator`, `performance_config`, `performance_monitor`, `optimized_types`, `buffer_pool`, `compression`, `versioning`, `memory/`, `integration/`, `propagation/` (core), `semantic.rs`, `diff.rs`, `integration_tests.rs` e a feature `experimental` (parser — o `detect_changes` real usa `git diff` + `nodes_at_lines`), `utils/` (mcp), `docs/crates/` (13 READMEs da arquitetura antiga) e seções SurrealDB/rig do `CONTRIBUTING.md`; deps `rkyv`, `bytecheck`, `rend`, `hashbrown`, `bumpalo` saíram; `deserialize_content_string` restaurado como pass-through em `node.rs` (SQLite nunca comprimiu, o único consumidor era o SurrealDB removido). Clippy: 223 → 191 warnings (core 27 → 19). Corrigido junto: `e2e_mcp_tools::test_tool_discovery` esperava as 28 ferramentas da Fase 4 e falhava desde a Fase 5 — lista atualizada para as 35. Verificação: `cargo test --workspace --all-features --no-fail-fast` verde |
| Hotspots de complexidade ignoram nós `Test` | decidir: incluir `Test`/`is_test` no `get_complexity_hotspots` ou aceitar a divergência | `get_complexity_hotspots` filtra `kind == "Function"` (`crates/codegraph-graph/src/graph_query/mod.rs`); dívida registrada só no `PLANO.md` Fase 2, sem linha aqui | ⏳ decidir, baixo impacto |
| Herança no `AnalysisGraph` | igualdade com o CRG | medida e recusada em `docs/parity/analysis-heritage.md`; `GraphQuery` segue herança, `AnalysisGraph` não | 🤝 divergência intencional |
| Leiden ≠ igraph | ARI registrado, determinístico | `docs/parity/baseline.md`; P1 removeu dependência do cwd | 🤝 aceito (Decisão 3) |
| Tier LSP `balanced` | substituir heurísticas | `docs/parity/lsp-tier.md`: CALLS cai para 0,429 | 🤝 recusado; `fast` segue padrão |
| Clippy estrito `-D warnings` | CI sem diagnostics | ✅ resolvido localmente (2026-12-02): 191 warnings → 0 (`--fix` + 17 correções manuais; rmcp `MaybeSendFuture` exige o formato manual em `list_prompts`, com `#[allow]` documentado). Verificação: `cargo clippy --workspace --all-targets --all-features -- -D warnings` limpo; suíte completa verde | ✅ feito; execução no runner coberta pelo item "CI verde no runner" |

## Fase 6 — ideias do graphify (depois do P0)

Plano: `docs/superpowers/plans/2026-12-13-fase6-ideias-do-graphify.md`.

| Item | Critério de aceite | Evidência | Decisão |
|---|---|---|---|
| 6.1 Confiança nas arestas | tier gravado pela forma de resolução (`EXTRACTED`/`INFERRED`/`AMBIGUOUS`) no `INSERT` e no `UPDATE`; `confidence_tier` e `path_confidence` nas ferramentas de travessia; `min_confidence` opcional; `check_p1.py` verde | `write.rs` grava `'EXTRACTED'` fixo; `spring.rs` já marca `INFERRED` e ele se perde | ⏳ primeiro da fase |
| 6.3 `pr-conflicts` | pares de refs por nível (`node`, `impact`, `flow`, `community`), determinístico, offline; `--gh` opcional só na CLI; ferramenta `get_pr_conflicts` | não existe; `detect_changes` já mapeia linhas → nós | ⏳ segundo |
| 6.2 Justificativas e ADRs | comentários `WHY:`/`NOTE:`... e ADRs como nós, com redação de segredos; `get_rationale`; desligado por padrão; análises excluem os kinds novos; `check_p1.py` verde ligado e desligado | não existe | ⏳ terceiro; decidir o schema antes (`PLANO.md`, Decisões em aberto, item 5) |
| 6.4 README + instalação fácil | README reescrito (o que é, por que, instalar em 2 passos, primeiro uso, como funciona); `init --agent claude\|codex\|opencode\|all`; OpenCode com MCP em `opencode.json`, bloco no `AGENTS.md`, `doctor`/`uninstall`; todo comando do README conferido | README atual começa no "Install" e gira em torno do CRG; `project_init.rs` só tem `Claude`/`Codex` | ⏳ quarto, fecha a fase |

## Higiene documental e harness

| Item | Critério de aceite | Evidência | Decisão |
|---|---|---|---|
| `STATUS.md` único | todo resto com critério/evidência/decisão | este arquivo | ✅ criado |
| Contradições em `PLANO.md` | texto velho removido onde a P1/Distribution já fechou | `qualified_name`, `import_context`, resolução Rust, Fase 5/Distribuição ✅; ponteiro ao topo para `STATUS.md` | ✅ corrigido (2026-12-01) |
| Guias legados em `docs/` | sem instrução de produto antigo; ponteiros para README/CLI/Action | `CLEAN_INSTALL`, `AGENTIC_CLI`, `AI_PROVIDERS`, `AGENT_PROMPT_TIERS`, `TESTING` ganharam banner "Legacy" e **seguem descrevendo o produto antigo** (SurrealDB, embeddings, LLMs); `docs/README.md` separa "Current" de "Legacy (pending rewrite)" | 🤝 banner suficiente por ora; reescrita ou remoção sob demanda (correção de linha: o ✅ de 2026-12-01 dizia "reescritos" e não era verdade) |
| Polimento do harness | sem traceback e com diagnóstico útil | `_check_crg_schema` sem `metadata`/sem arquivo, `uv`/`git` ausentes, stdout+stderr em falha, `_emit` reusado no `compare`, seção explícita de divergência de linguagem; URIs `file:` já usam `Path.as_uri()` | ✅ corrigido; `python3 -m unittest discover -s scripts/parity -v` → 31/31 |
| IDs canônicos em `qualified_name` | mesmo grafo por `.`, absoluto e `./../fx/.` | Fase 2.5 item 1 e P1 dizem concluído (`docs/parity/p1-baseline.md`); o texto velho do `PLANO.md` já foi corrigido | ✅ feito na P1 |

## Como atualizar

Ao fechar um item, troque o símbolo, acrescente o comando exato que verificou e o hash do commit.
Não apague itens aceitos como 🤝: eles precisam continuar visíveis para quem comparar com o CRG.
