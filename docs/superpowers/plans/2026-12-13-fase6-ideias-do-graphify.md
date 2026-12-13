# Fase 6 — Ideias trazidas do graphify

Origem: comparação com o [graphify](https://github.com/safishamsi/graphify) (Python, ~40 linguagens,
grafo em `graph.json`) feita em 2026-12-13. Na revisão de código o graphify não ganha do codegraph,
mas tem três ideias que cabem no nosso modelo determinístico e sem LLM:

1. **Confiança nas arestas**: cada aresta diz se foi lida direto do código ou deduzida.
2. **Nós de justificativa e decisões**: comentários `# WHY:`/`# NOTE:` e citações `ADR-NNNN`/`RFC NNNN`
   viram nós ligados ao código.
3. **Conflitos entre PRs** (`graphify prs --conflicts`): PRs abertos que mexem na mesma parte do
   grafo indicam risco de ordem de merge.

Fica de fora tudo que depende de LLM no graphify (`--triage`, rótulo de comunidades por modelo,
extração semântica de docs/PDF/mídia).

**Quando:** depois do P0 (primeiro release). Nenhum item aqui bloqueia o release.

**Regras de toda a fase:**

- Sem LLM e sem rede no caminho das ferramentas MCP (o `gh` só pode ser usado na CLI e só se o
  usuário pedir).
- Saída determinística, com desempate por chave relativa ao repo, como nas análises da P1.
- `python3 scripts/parity/check_p1.py` continua verde (151 pisos) com os padrões de fábrica.
  Tudo que muda o grafo entra desligado por padrão até ser medido.
- Campos novos nas respostas das ferramentas são **aditivos**: nenhum campo existente muda de nome,
  tipo ou ordem.
- `schema_v15.sql` não é editado. Dado só do Rust vai para `cg_*` ou para `extra` (JSON).

Ordem: 6.1 (o dado já existe pela metade), 6.3 (reusa `detect_changes`), 6.2 (o maior, tem uma
decisão de schema).

---

## 6.1 Confiança nas arestas

### Estado atual (verificado em 2026-12-13)

- `edges` (schema v15) já tem `confidence REAL DEFAULT 1.0` e `confidence_tier TEXT DEFAULT 'EXTRACTED'`.
- `crates/codegraph-graph/src/sqlite_store/write.rs:344` lê `confidence` de `edge.metadata`, mas o
  `INSERT` (linha ~374) grava `confidence_tier` fixo como `'EXTRACTED'`, e o `UPDATE` (linha ~360)
  nem toca na coluna.
- `crates/codegraph-mcp/src/spring.rs:346` já põe `confidence = 0.95` e `confidence_tier = INFERRED`
  nas arestas de eventos Spring; o tier se perde na escrita.
- `crates/codegraph-graph/src/visualize/payload.rs` já lê e exporta `confidence_tier`.
- Nenhuma ferramenta de `codegraph-mcp-tools` expõe ou filtra por confiança.

### Tarefas

1. **Conferir os valores do CRG.** Listar os tiers que o code-review-graph v15 grava (esperado:
   `EXTRACTED`, `INFERRED`, `AMBIGUOUS`) e registrar em `docs/architecture/storage-sqlite.md`. Usar
   só esses valores.
2. **Gravar o tier.** Em `write.rs`, ler `confidence_tier` de `edge.metadata`, validar contra o
   conjunto do item 1 (valor desconhecido = erro em debug e `EXTRACTED` com aviso em release) e
   gravá-lo no `INSERT` e no `UPDATE`.
3. **Atribuir o tier pela forma de resolução.** Mapeamento proposto, a confirmar contra o CRG:

   | Como o alvo foi resolvido | `confidence_tier` | `confidence` |
   |---|---|---|
   | Alvo no mesmo arquivo ou por import explícito / receptor tipado | `EXTRACTED` | 1.0 |
   | Candidato léxico único (`resolution_exact_lexical`, nome casado em outro arquivo) | `INFERRED` | 0.8 |
   | Heurística de framework (Spring, eventos, DI) | `INFERRED` | o que o analisador já define |
   | Vários candidatos ou `target_resolution = 'unresolved'` | `AMBIGUOUS` | 0.5 |

   O ponto de entrada é a resolução de alvos no indexador (`crates/codegraph-mcp/src/indexer.rs`,
   estágio `resolution_exact_lexical`, e `refresh_target_resolution`). A regra fica num lugar só,
   com teste por linha da tabela.
4. **Expor nas ferramentas.**
   - `trace_call_chain`, `traverse_graph`, `get_impact_radius`, `query_graph`: cada aresta devolvida
     ganha `confidence_tier`; caminhos ganham `path_confidence` = tier do elo mais fraco (como o
     `graphify path`).
   - Parâmetro opcional `min_confidence` (`EXTRACTED` | `INFERRED` | `AMBIGUOUS`, padrão
     `AMBIGUOUS` = tudo, ou seja, sem mudança de comportamento).
   - `get_review_context` / `get_minimal_context`: contar dependentes por tier em `risk_signals`
     (só informativo; o `risk_score` não muda nesta fase para não quebrar a paridade).
5. **Medir.** Distribuição de tiers neste repo e no do CRG em `docs/parity/edge-confidence.md`.

### Aceite

- Teste: aresta Spring gravada com `INFERRED`; aresta léxica com `INFERRED`; alvo não resolvido com
  `AMBIGUOUS`; reindexar não volta tudo para `EXTRACTED` (cobre o `UPDATE`).
- Sem `min_confidence`, as saídas das ferramentas são as de antes mais os campos novos.
- `check_p1.py` verde; `cargo test --workspace`; clippy `-D warnings`.

---

## 6.2 Nós de justificativa (comentários) e decisões (ADR/RFC)

### O que copiar do graphify

- `graphify/extract.py` (`_RATIONALE_PREFIXES`): comentários que começam com `NOTE:`, `IMPORTANT:`,
  `HACK:`, `WHY:`, `RATIONALE:` viram nós `rationale` ligados ao símbolo.
- `graphify/extract.py` (`_JS_DOC_REF_RE`): `ADR[- ]?\d{1,5}` e `RFC[- ]?\d{1,5}` em comentários
  geram arestas código → documento de decisão.
- `_redact_rationale_labels`: rótulos passam por redação de credenciais antes de gravar.

### Decisão de schema (fechar antes de codar)

Opção A (recomendada): nós com `kind = 'Rationale'` e `kind = 'Decision'` na tabela `nodes`, arestas
`EXPLAINS` (Rationale → símbolo) e `CITES` (símbolo → Decision). Prós: as ferramentas de leitura já
enxergam; o `visualize` mostra de graça. Contras: o CRG não conhece esses kinds, e comunidades,
hubs, dead code, flows e risco precisam excluí-los explicitamente.

Opção B: tabela `cg_rationale` só do Rust. Prós: zero risco para análises e paridade. Contras:
ferramentas, wiki e visualize precisam de código novo para ler.

Registrar a escolha em `docs/architecture/storage-sqlite.md` e em "Decisões em aberto" do `PLANO.md`.

### Tarefas

1. **Extração de comentários** (`crates/codegraph-parser/src/visitor.rs` e extratores por
   linguagem): começar pelas 5 linguagens de paridade (Python, TypeScript, Go, Rust, Java). Prefixos
   do graphify, sem `TODO`/`FIXME`. O comentário se liga ao símbolo que o envolve ou, se estiver
   logo acima de uma declaração, a essa declaração. Rótulo cortado em 80 caracteres e com redação
   de segredos (padrões de token/chave, testados).
2. **Documentos de decisão**: arquivos `NNNN-*.md` em `docs/adr/`, `docs/decisions/`, `adr/` e
   `doc/adr/` viram nós `Decision` (id = número, título = primeiro `#`). Citações `ADR-NNNN` em
   comentários ou docstrings ligam ao nó; se o arquivo não existir, a aresta fica `AMBIGUOUS`
   (depende da 6.1). RFCs viram nós externos só com o número.
3. **Liga/desliga**: `[index] rationale = true` em `.codegraph.toml` / `CODEGRAPH_RATIONALE=1`,
   desligado por padrão até a medição.
4. **Excluir das análises**: communities, flows, hubs, pontes, lacunas, surpresas, `dead_code`,
   `suggest`, `find_large_functions`, complexidade e `risk_score` ignoram os kinds novos. Um teste
   por análise.
5. **Ferramentas**:
   - Nova `get_rationale` (`node` ou `file`): justificativas e decisões ligadas, ordenadas por linha.
     Precisa de schema em `graph_tool_schemas.rs`, braço em `graph_tool_executor.rs` e `#[tool]` em
     `official_server.rs` (o teste `every_graph_tool_is_exposed_over_mcp` cobra).
   - `get_review_context` e `get_minimal_context`: seção `rationale` com as notas dos nós
     alterados, limitada pelo orçamento de tokens existente.
   - Wiki: seção "Decisões" na página da comunidade quando houver.
6. **Documentação**: README (tabela de ferramentas), `docs/SUPPORTED_LANGUAGES.md` (quais linguagens
   extraem justificativas), `cli_instructions.md`.

### Aceite

- Fixture com `WHY:`/`NOTE:` em 5 linguagens + `docs/adr/0001-*.md` citado no código: nós e arestas
  esperados, ids estáveis entre builds.
- Teste de redação: comentário com algo parecido com token não grava o segredo.
- Com o padrão de fábrica (desligado), `check_p1.py` verde e grafo idêntico ao de antes.
- Ligado, `check_p1.py` continua verde (as análises excluem os kinds novos); crescimento do grafo
  medido e registrado.

---

## 6.3 Conflitos entre PRs (`pr-conflicts`)

### O que o graphify faz

`graphify prs --conflicts` (`graphify/prs.py`, `render_conflicts`): baixa `gh pr diff` de cada PR
aberto, mapeia para comunidades do grafo e lista comunidades tocadas por mais de um PR.

### Versão do codegraph (mais fina e sem rede por padrão)

Comando `codegraph pr-conflicts`:

- **Entrada offline (padrão)**: `--base main --refs feat/a feat/b ...`. Para cada ref,
  `git diff -U0 <base>...<ref>` dá as linhas alteradas no lado da base, e o mapeamento linha → nó é
  o mesmo do `detect_changes` (`nodes_at_lines`).
- **Entrada via GitHub (opcional)**: `--gh` lista PRs abertos com `gh pr list --json
  number,headRefName,baseRefName` e usa `gh pr diff`. Sem `gh` ou sem login: erro claro, código de
  saída próprio.
- **Níveis de sobreposição** entre cada par de PRs, do mais forte ao mais fraco:
  1. mesmo nó alterado (`node`);
  2. um altera o que está no raio de impacto do outro (`impact`, profundidade 1 do
     `get_impact_radius`);
  3. mesmo flow afetado (`flow`, via `get_affected_flows`);
  4. mesma comunidade (`community`, o que o graphify faz).
- **Saída**: texto (pares agrupados por nível, com os nós em comum) e `--json`. Ordem: nível, depois
  número de nós em comum, depois nome do ref.
- **Ferramenta MCP** `get_pr_conflicts(base, refs)`: só modo offline, sem `gh`.
- **Depois (fora desta fase)**: entrada no `action.yml`/`pr-report` para comentar no PR quando
  houver conflito de nível `node` ou `impact` com outro PR aberto.

### Tarefas

1. Extrair de `pr_report.rs`/`detect_changes` a função "diff de um ref → nós alterados" para
   reusar sem duplicar.
2. Implementar o cálculo de pares em `codegraph-graph` (puro, testável sem git).
3. CLI em `bin/codegraph.rs` + `tool_cli.rs`; ferramenta MCP nos três lugares de sempre.
4. Modo `--gh` isolado num módulo da CLI, com teste que simula a ausência do `gh`.
5. README, `docs/GITHUB_ACTION.md` (nota de futuro) e `cli_instructions.md`.

### Aceite

- Fixture git com base + 3 branches: A e B alteram a mesma função (`node`), B chama algo que C
  altera (`impact`), A e C só dividem comunidade (`community`). Saída idêntica em duas execuções.
- Ref inexistente: erro que nomeia o ref. Sem `gh`: modo offline continua funcionando.
- Sem rede nos testes.

---

## Fechamento da fase

- Cada item fecha com o hash do commit e o comando de verificação no `STATUS.md`.
- `PLANO.md` ganha o resumo do que entrou e do que ficou para depois, como nas fases anteriores.
