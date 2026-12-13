# Plano: code-review-graph em Rust

Objetivo: transformar este fork do `codegraph-rust` numa versão em Rust do
[code-review-graph](../code-review-graph) (CRG): um binário único, sem Python e sem LLM, que
indexa o repositório num grafo local e entrega a agentes de IA (via MCP e CLI) contexto de
revisão determinístico e barato em tokens.

Referência de comportamento: `../code-review-graph` (Python, v2.4.0, ~91k linhas, 30
ferramentas MCP, schema SQLite versão 15).

> **Estado vivo:** `STATUS.md` é a lista única do que resta (com critério de aceite,
> evidência e decisão por item). Este arquivo conta a história e as fases fechadas.

---

## Fase 0 — Limpeza da camada de IA ✅ (commit `533a821` na `main`)

Feito:

- Removidos os crates `codegraph-mcp-rig` (agente LLM), `codegraph-vector` (embeddings,
  reranking), `codegraph-zerocopy` e `codegraph-concurrent`. Workspace: 12 → 8 crates.
- Removidas as features `ai-enhanced`, `embeddings-*`, `cloud`, `rig-*` e todo o código
  `#[cfg]` correspondente (indexer, resolução semântica, servidor, testes).
- Servidor MCP reescrito (`official_server.rs`): as 4 ferramentas "agentic" deram lugar a 8
  ferramentas de grafo diretas, com parâmetros tipados. Nova ferramenta `find_nodes_by_name`
  para obter `node_id` sem busca semântica.
- `codegraph agent …` → `codegraph tool run|list|instructions` (`tool_cli.rs`).
- Hooks do Claude/Codex, guias de instrução (`src/prompts/*.md`), `CLAUDE.md`, `AGENTS.md`,
  Makefile e workflow de release atualizados. Scripts Python de avaliação agentic removidos.
- −5,1k linhas nos arquivos alterados, além dos crates removidos.

Pendente para fechar a fase:

- [x] `cargo test -p codegraph-mcp --test e2e_mcp_tools` verde (5/5). Suíte completa
      `cargo test --workspace --all-features --no-fail-fast` verde, pulando os 5 testes de
      watcher do WSL (ver notas de ambiente); `cargo check --workspace --all-targets
      --all-features` limpo.
- [x] Commit e push direto na `main` do fork (`isaiaspereira307/codegraph-rust`).
      Fluxo do projeto: sem PR e sem interação com o upstream.

Sobras conhecidas (config/embedding e `graph_vector.rs` removidos na Fase 1, Task 7):

- Resolvido depois: `README.md` e `install-codegraph.sh` foram reescritos (Fase 5) e os guias de instalação/uso foram removidos (Distribuição). Ainda descrevem o produto antigo só os guias legados listados em `docs/README.md`.

### Notas de ambiente (máquina local, WSL)

- **OpenSSL**: resolvido na Fase 1 (Task 7). O workspace não depende mais de `openssl-sys`
  nem `native-tls`; o binário release não linka `libssl`, então `LD_LIBRARY_PATH` não é mais
  necessário.
- ✅ **Watchers** (2026-11-30): não era limitação do WSL. Os 2 testes de `codegraph-core::watch`
  e os 3 de `codegraph-parser` (feature `watcher-experimental`, usada pelo daemon de
  `start --watch`) travavam num deadlock do `DashMap`: um `Ref` de `get` ainda vivo (no
  `match` ou numa variável) enquanto o mesmo shard recebia `insert`. Os dois pontos clonam o
  valor e soltam o guard antes de mutar; a suíte não precisa mais de `--skip`.
- **Clippy estrito** (`-D warnings`) falha em diagnósticos que já existiam em `codegraph-core`.

---

## Fase 1 — Storage: SurrealDB → SQLite + petgraph ✅

Plano detalhado: `docs/superpowers/plans/2026-11-19-fase1-storage-sqlite.md`.

Progresso:

- [x] Task 1 — schema CRG v15 e abertura do banco (`21b3f30`).
- [x] Task 2 — escrita de nós, arestas e metadados (`21aa11f`).
- [x] Task 3 — reconciliação, FTS e lock de escrita (`ea9de2f`).
- [x] Task 4 — camada de consulta petgraph para as 8 ferramentas (`b9e56b9`).
- [x] Task 5 — executor, servidor MCP, `tool run` e `db-check` lendo do SQLite.
- [x] Task 6 — writer e indexer gravando no SQLite (`codegraph index` cria
      `.code-review-graph/graph.db`; lock de escrita e `finalize` por execução).
- [x] Task 7 — remover SurrealDB, `schema/*.surql`, `graph_vector.rs`, `reqwest` e
      `native-tls`; binário sem `libssl` (`ldd` sem ssl). O cliente WebSocket legado de
      `codegraph-mcp` aceita só `ws://`.
- [x] Sobras de embedding/LLM/rerank: `EmbeddingConfig`/`LLMConfig`/`RerankConfig`,
      `advanced_config`/`cli_config`/`embedding_config`, `context_aware_limits`, flags de
      embedding do `index`, ETA do `estimate` (fica contagem + tempo de parse), templates
      `.env`/TOML. `--batch-size` agora é o lote de escrita no SQLite. Seções antigas no TOML
      são ignoradas; de `[llm]` só `context_window` é lido. Ficam no indexer os estágios de
      inferência sempre desligados (`policy.rs`, campos `embeddings`/`inference_*` das stats).

Por quê: compatibilidade com o banco do CRG, concorrência (SurrealKV trava o diretório para
um único processo, e o CRG roda watch + hooks + MCP ao mesmo tempo), licença (SurrealDB é
BSL), build menor (sem C++/OpenSSL) e testes de paridade diretos entre os dois bancos.

Tarefas:

1. Criar o crate `codegraph-store` (ou reescrever `codegraph-graph`) com `rusqlite`
   (`bundled`), WAL, e o schema do CRG versão 15 (`graph.py:_SCHEMA_SQL` +
   `migrations.py`): `nodes`, `edges`, `metadata`, `flows`, `flow_memberships`,
   `flow_snapshots`, `communities`, `community_summaries`, `risk_index`, FTS de nós
   (`nodes_fts`). Banco em `.code-review-graph/graph.db`, para ler índices existentes.
2. Mapear tipos: `codegraph_core::CodeNode`/`EdgeType` ↔ `nodes.kind` (File, Class, Function,
   Test, …) e `edges.kind` do CRG (CALLS, IMPORTS_FROM, INHERITS, CONTAINS, TESTED_BY, …).
   Documentar as perdas em cada direção.
3. Trocar o `writer.rs` e o `indexer.rs` do `codegraph-mcp` para gravar no SQLite;
   manter a reconciliação incremental (hash por arquivo, remoção de registros obsoletos).
4. Camada de consulta em memória com `petgraph`, carregada sob demanda e invalidada por
   `metadata.last_updated`: dependências transitivas e reversas, ciclos (Tarjan), hubs,
   coupling, call chain. Reimplementar as 8 ferramentas atuais sobre ela, no lugar das
   funções `fn::*` em SurrealQL.
5. Remover `surrealdb`, `schema/*.surql`, `SurrealDbStorage`, `CODEGRAPH_SURREALDB_*`
   e as sobras de embedding listadas na Fase 0 (`db-check` ficou, agora sobre o SQLite).
6. Migrar o lock de processo único para o modelo do CRG (vários leitores, um escritor; WAL).

Critério de aceite: `codegraph index` + `codegraph tool run …` + `codegraph start stdio`
funcionando sem SurrealDB; o binário não depende de `libssl`; as 8 ferramentas com testes
sobre um repositório fixture.

---

## Fase 2 — Paridade do parser ✅ (linguagens restantes adiadas, ver item 6)

Risco principal do projeto: o `parser.py` do CRG tem ~25k linhas de regras por linguagem,
mais resolvers específicos (C#, AOP, eventos, HCL, aliases npm, workspaces, jedi), contra
~12k linhas no `codegraph-parser`.

Plano detalhado (harness + camada comum): `docs/superpowers/plans/2026-11-20-fase2-paridade-parser.md`.

Estado antes do plano 1 (histórico; piloto de 2026-11-20, 7 fixtures de
`../code-review-graph/tests/fixtures`): CRG 90 nós / 203 arestas, Rust 96 / 29. A maior
diferença não era por linguagem, era de forma do grafo: o Rust não gerava nó `File`,
`CONTAINS`, `Test`/`TESTED_BY`; gravava métodos sem a classe no nome (`__init__@L10`), imports
como nós `Import` com `IMPORTS_FROM` em laço e descartava chamadas não resolvidas (o CRG guarda
o texto do alvo). Tudo isso foi corrigido pela camada comum (`crg_shape`); ver "Progresso da
Fase 2" abaixo. Histórico (estado desse diagnóstico): `INHERITS` (e `IMPLEMENTS`/`REFERENCES`)
não eram gerados. Hoje `INHERITS` sai como texto em Python, TS/JS, Java e Go, e `IMPLEMENTS`
em Rust; desde 2026-11-25 o `GraphQuery` liga esse texto ao nó por nome (Próximos passos, item
2). `REFERENCES` continua fora do tier padrão (ver Fase 2).

O `code-review-graph` instalado no PATH é 2.3.7 e cria schema **9**; o harness usa o CRG da
fonte (`uv run --frozen --project ../code-review-graph`, v2.4.0, schema 15). Convivência:
Fase 2.5, item 3.

1. Harness de paridade (`scripts/parity/`): indexar o mesmo repositório com o CRG (Python) e
   com o binário Rust; comparar os dois `graph.db` por `(kind, qualified_name, file, linhas)`
   para nós e `(kind, source, target)` para arestas. Relatório por linguagem: só-no-CRG,
   só-no-Rust, divergentes.
2. Corpus de teste: repositórios pequenos e fixos por linguagem (começar por Python, TS/JS,
   Go, Rust, Java; depois C#, C/C++, Ruby, PHP, Kotlin, Swift, Dart), mais os fixtures de
   `../code-review-graph/tests`.
3. Fechar as diferenças linguagem a linguagem, priorizando arestas CALLS/IMPORTS e a
   detecção de testes (`is_test`, TESTED_BY), que alimentam o raio de impacto.
4. Avaliar o tier `balanced` (LSP) como substituto dos resolvers heurísticos; registrar em
   que casos o LSP supera o CRG e em quais fica atrás.

Critério de aceite: ≥95% de concordância de nós e ≥90% de arestas CALLS/IMPORTS nas
linguagens prioritárias, com as divergências restantes documentadas.

### Progresso da Fase 2

Plano 1 (harness + camada comum) concluído, commits `d5f4e09..HEAD`: `scripts/parity/`
(corpus de 5 linguagens, `parity.py run|corpus`), nós `File`/`CONTAINS`, nomes qualificados
por classe/dono (`crg_shape`), imports como `IMPORTS_FROM File → módulo` resolvidos por
linguagem como o CRG (senão ficam como texto; nós `Import` removidos), nós `Test`
(`is_test`), alvos não resolvidos guardados como texto, `TESTED_BY` derivado no finalize e
nomes soltos ligados só no mesmo arquivo ou via arquivo importado. Linha de base:
`docs/parity/baseline.md` (antes e depois).

Jaccard depois do plano 1 (antes → depois, nós / CALLS / IMPORTS_FROM):

| linguagem | nós | CALLS | IMPORTS_FROM |
|---|---|---|---|
| python | 0.51 → 1.00 | 0.12 → 0.55 → 0.92 → **1.00** (P1) | 0 → 1.00 |
| typescript | 0.20 → 0.44 → **1.00** | 0 → 0.13 → **1.00** | 0 → 1.00 |
| go | 0.30 → 1.00 | 0.16 → 0.13 → **1.00** | 0 → 1.00 |
| rust | 0.38 → 0.74 → **1.00** | 0.17 → 0.50 → **1.00** | 0 → 0.50 → **1.00** |
| java | 0.17 → 0.95 → **1.00** | 0 → 0.35 → **1.00** | 0 → 1.00 |

### Próximos planos por linguagem

Ordem pela pior concordância de CALLS/IMPORTS_FROM (TESTED_BY junto). TS e Go empatam em
CALLS (0.133 vs 0.129); TS vai primeiro por também ter os piores nós, CONTAINS e TESTED_BY:

1. ✅ **TypeScript/JS** (plano `docs/superpowers/plans/2026-11-20-fase2-typescript.md`,
   commits `c0ee8f0..HEAD`): métodos, interface/type/enum como `Class`, arrows nomeadas,
   nome final da chamada, chamadas no módulo saem do `File`, nós `Test` de
   `describe`/`it`/`test`, `INHERITS` como texto. Corpus: 1.00 em nós, CALLS, CONTAINS,
   IMPORTS_FROM, INHERITS e TESTED_BY. Fica para depois: `REFERENCES` (comum com Python),
   TSX/JSX e wrappers de componente (`memo`/`forwardRef`), aliases npm e workspaces, guardas
   mortas (`if (false)`), CommonJS (`require(...)`, `import(...)` como IMPORTS_FROM) e funções
   atribuídas a membro (`exports.f = function…`, `Foo.prototype.bar = …`, CRG
   `_extract_js_member_functions`), valores `function*` e campos privados `#x`.
   `INHERITS` fica como texto (como no CRG); desde o plano
   `docs/superpowers/plans/2026-11-25-inherits-graphquery.md` o `GraphQuery` liga esse texto ao
   nó por nome na leitura, então `get_impact_radius`, `traverse_graph` e `query_graph`
   `inheritors_of` seguem herança (ver Próximos passos, item 2).
2. ✅ **Go** (plano `docs/superpowers/plans/2026-11-20-fase2-go.md`): todo `type_spec` vira
   `Class` (alias `type A = B` não vira nó), nome final da chamada, chamador = função nomeada
   (func literals não contam; fora de função sai do `File`), guarda morta `if false`, `recv.M()`
   no receptor não sombreado resolvido para `Tipo.M` (port do `_go_receiver_binding_index`),
   embedding como `INHERITS` texto. Corpus: 1.00 em nós, CALLS, CONTAINS e IMPORTS_FROM.
   Medido no CRG: não há ligação no mesmo pacote entre arquivos (um `helper()` em `a.go` não
   liga ao de `b.go`). Fica para depois: `IMPORTS_FROM` para o diretório do pacote via
   `go.mod`/`replace`/`vendor` (alvo do CRG é um diretório, não um `File`), `is_test=1` em todo
   nó de `_test.go`, e o ramo do CRG que liga nome solto ambíguo ao primeiro símbolo do arquivo.
   A guarda morta só existe nos extratores Go e Rust; TS ainda não a aplica.
3. ✅ **Java** (plano `docs/superpowers/plans/2026-11-20-fase2-java.md`): sem nó `package`
   (vira `java_package`), enum como `Class`, `java_kind`, chamador por pilha (inicializador de
   campo sai do `File`), `new X()`/`X::m` como chamadas, receptor tipado por campo/parâmetro/
   local (`<arquivo>::Tipo.m` quando o tipo é do arquivo), chamada sem receptor ligada ao
   primeiro homônimo do arquivo (`super.save`), `INHERITS` e `INJECTS` (Spring/Lombok) como
   texto com `java_type`, pré-passe Spring no indexer (`spring.rs`, porta `spring_resolver.py`),
   `@Test` por anotação (atributo `decorators` lido pelo `crg_shape`). Corpus: 1.00 em nós,
   CALLS, CONTAINS, IMPORTS_FROM, INHERITS e INJECTS. Fica para depois: receptor tipado com tipo
   de outro arquivo (import resolvido, `_java_same_package_file`, tipo `com.x.Cart`), WebFlux/
   rotas/Kafka/Temporal/eventos/`@Value`, `receiver_form=expression` em testes, `record`.
4. ✅ **Rust** (plano `docs/superpowers/plans/2026-11-20-fase2-rust.md`): `impl`, `mod` e macros
   não viram nó (o `impl` só põe os métodos no tipo, em qualquer profundidade), assinaturas e
   métodos de trait em `Trait.m`, `#[test]`/`#[tokio::test]` como `decorators` → `Test`,
   `IMPLEMENTS` (traço do arquivo resolvido, senão texto), chamador por pilha (const de `impl` sai
   do `File`), nomes de chamada pelo caminho (`HashMap::new`, `Vec::<u8>::new` → `Vec::new`),
   `receiver`, `self.m()`/`Self::m` → `Tipo.m`, `X::m`/`mod::f` resolvidos no arquivo, macros como
   chamadas, guarda morta `if false` (para no `impl`), `use` achatado pela árvore (glob no topo
   não gera import). Caminhos não resolvidos ficam como texto com `crg_verbatim_target`: o indexer
   só os liga por alias exato (sem normalizar nem busca léxica). `enum` vira `Class`. Como o
   `_settle_unbound_endpoints` do CRG (vale para toda linguagem), CALLS/REFERENCES para
   `<arquivo>::Dono.m` sem nó viram `m` (`self.clone()` derivado), sem busca léxica; chamada com
   receptor sem tipo (`x.m()`, não `self`) só liga a função livre, nunca a método. Corpus: 1.00 em nós, CALLS,
   CONTAINS, IMPLEMENTS, IMPORTS_FROM e TESTED_BY, e determinístico.
   ✅ Resolução de módulos entre arquivos (plano `docs/superpowers/plans/2026-11-24-fase2-rust-modulos.md`,
   2026-11-24): `RustCrates` lê os `Cargo.toml` (layout `[lib] path`/`src/lib.rs`/`src/main.rs`,
   dependências por `path` e `workspace = true`), o `ModuleIndex` resolve `crate::`/`self::`/
   `super::`/nome de dependência/módulo da raiz, o import grava o alias local, e `X::m`/`a::b::T::m`
   e `impl Tr for T` ligam a itens de outro arquivo; chamada cujo módulo existe mas o item não vira
   o nome solto, como no CRG. Sonda `rust-imports`: CALLS, IMPORTS_FROM e IMPLEMENTS 1.000. Este
   repo: IMPORTS_FROM 0.729 → 0.991 (resolvido 1.000; o resto é SQL), CALLS 0.931 → 0.964.
   Fica para depois: re-exports (`pub use`, o CRG grava o alvo qualificado mesmo sem nó em
   `IMPLEMENTS`, o Rust deixa texto), imports glob, declarações `mod` (e `#[path]`), receptor
   tipado (`let r = Repo::new(); r.save()`), editar só o `Cargo.toml` não re-resolve fontes sem
   mudança, `super::` acima da raiz do crate dá `None` (o CRG não para ali), os ramos de nome
   definido de um segmento e de `mod` inline do `_resolve_rust_scoped_call` não foram portados
   (`Scheduler` em `mod` inline: o CRG deixa texto, o Rust liga no mesmo arquivo), arquivos `.rs`
   soltos sem `Cargo.toml` não ligam mais (antes uma busca por `lib.rs`/`main.rs` acima ligava),
   `rust_path_target` roda antes do `target_node_id` do LSP, uma alocação de `Vec` por aresta
   `Calls`; `IMPLEMENTS` e CONTAINS de `impl` cujo tipo não está no arquivo (o CRG grava origem
   `F::Tipo` sem nó).
5. ✅ **Python** (plano `docs/superpowers/plans/2026-11-20-fase2-python.md`, commits
   `d637b61..11cbcb5`): extrator reescrito no molde Go/Java/Rust (pré-passe de nomes de topo,
   imports `from`/`import` e `TYPE_CHECKING`; chamador por pilha, corpo de classe e decorators
   saem do `File`), nome de chamada e receptor do CRG (`self`/`cls`/classe local → `Classe.m`;
   nome importado leva `crg_py_import` "módulo|símbolo", resolvido pelo `ModuleIndex`; resto
   `crg_unbound`), guarda morta estática (`if False`, `TYPE_CHECKING`), `INHERITS` texto,
   `REFERENCES` de valores, `is_test` em todo nó de arquivo de teste (todas as linguagens),
   classe aninhada com escopo-folha (cadeia completa quando a folha é ambígua), candidatos de
   submódulo em `from M import x`, `_python_folder_hides_module`, `import a.b` liga `a` e nome
   de módulo solto (`from pkg import b; b()`) liga ao `File`. Corpus: 1.00 em nós (sem
   divergentes), CONTAINS, IMPORTS_FROM, INHERITS e TESTED_BY; CALLS 0.92 (falta só
   `process_request(service: AuthService)` → `AuthService.authenticate`, receptor por
   anotação). Sonda `scripts/parity/probes/python`: 1.00 em nós, CALLS, IMPORTS_FROM, INHERITS e
   TESTED_BY; CONTAINS 0.96. Fica para depois: `REFERENCES` no tier padrão (o `fast` descarta
   `References`; com `--index-tier full` o corpus e a sonda dão 1.00 — decidir se as referências
   de valor no formato do CRG passam a valer no `fast`); CONTAINS de membro de classe aninhada
   (o CRG grava a origem como texto `F::Inner`, sem nó; o writer só grava origem por nó);
   evidência de receptor do CRG (`_apply_python_receiver_evidence`): receptor tipado por
   anotação/atribuição, caminho de módulo pontuado (`import q; q.lib.f()`) e construtor de
   classe de módulo (`mod.Thing().go()`); reexportação de pacote (`_python_reexport_origin`) e
   shims `sys.modules`; reescrita pós-build por sufixo (`python_resolver.py`); `line` das
   arestas; escopo-folha de classe aninhada em C++. A lista da stdlib é a do CPython 3.15; o CRG
   usa `sys.stdlib_module_names` do interpretador que o roda (3.13 no harness: difere em
   `annotationlib`, `compression`, `profiling`, `sre_*` e módulos `_privados`). Dois custos da paridade: (a) o CALLS resolvido do corpus caiu de
   1.000 para 0.833, porque `crg_unbound` impede que receptor tipado por anotação
   (`service.authenticate()`) seja ligado lexicalmente; "quem chama `authenticate`" perde essas
   arestas até o receptor tipado ser portado; (b) os `References` antigos de dica de tipo do
   tier `full` (`parameter_type`/`return_type`) foram removidos.
6. ✅ Demais linguagens (C#, C/C++, Ruby, PHP, Kotlin, Swift, Dart): resolução de imports na
   P1 Task 10 (`4eee114..5ba9370`; Kotlin com `tree-sitter-kotlin-ng` 1.1.0, Dart com
   `tree-sitter-dart` 0.2.0). Uma sonda `<linguagem>-imports` por linguagem: 1.000 em nós, CALLS e
   IMPORTS_FROM; INHERITS Kotlin 0.167 (o CRG grava aresta para o próprio nome) e CONTAINS Dart
   0.833 (nós YAML do CRG). Medição em `docs/parity/p1-task10-grammars.md`.

Os "fica para depois" das linguagens 1–5 acima que a P1 portou (receptor tipado e reexportação
Python, re-exports/`#[path]`/`super::` Rust, JSX/CommonJS/workspaces TS, pacote Go via `go.mod`,
receptor Java entre arquivos e frameworks) estão na seção "P1" abaixo; o resto segue pendente.

Dívida menor registrada: hotspots de complexidade ignoram nós `Test`; atributos
`crg_shaped`/`pre_shape_qualified_name` em todo nó (tamanho).

- `line` das arestas é 0 em CALLS/IMPORTS_FROM, e o `TESTED_BY` herda o 0 (o CRG grava a
  linha da chamada; `source_span` pode preenchê-la).
- Alvos de texto não resolvidos aumentam o banco e a carga do snapshot (igual ao CRG).
- `resolution::reachable` aloca um vetor por alias; medir em repositórios grandes.
- TS: chamada com receptor grava só o nome final (`this.users.get` → `get`) e pode ligar a um
  `get` único no mesmo arquivo/importado; o CRG usa o tipo do receptor para evitar isso.
  `this.x()` com dois métodos `x` no arquivo fica sem resolver (o CRG qualifica pela classe e
  sobe a herança).
- ✅ IDs de nó dependem de indexar por `.` ou pelo caminho absoluto (anterior ao plano;
  sufixos `@L` mudam em execuções mistas) — resolvido pela Fase 2.5 item 1
  (`canonical_file_key`) e pelo `qualified_name` canônico da P1
  (`docs/parity/p1-baseline.md`); o sufixo `@L` dos nós `File` saiu no plano
  `2026-11-24-higiene-licenca-e-sufixo-l1.md`.

Polimento do harness (parqueado): `_check_crg_schema` sem tabela `metadata` gera traceback;
`FileNotFoundError` quando faltam `uv`/`git`; incluir stdout quando a ferramenta falha;
`_emit` duplicado em `compare`; URI `file:` sem escape; divergência de linguagem não
reportada.

---

## Fase 2.5 — Pré-requisitos do MVP

Itens pequenos que bloqueiam a Fase 3. As demais linguagens da Fase 2 (item 6) ficam sob
demanda, depois do MVP.

1. ✅ **IDs estáveis por caminho**: canonicalizar o caminho de cada arquivo relativo à raiz do
   repositório antes de gerar o ID do nó, para que indexar por `.`, por caminho relativo ou
   por caminho absoluto produza os mesmos IDs (hoje os sufixos `@L` mudam em execuções
   mistas). Sem isso, o `detect_changes` (git hook com caminho relativo, servidor MCP com
   absoluto) não cruza os arquivos do diff com os nós do banco. Teste: indexar o mesmo
   fixture pelos três caminhos e comparar os conjuntos de IDs.
   Feito: `canonical_file_key` (core) gera a chave relativa à raiz para o hash do ID; nós
   `File` usam a chave como nome; o caminho de diretórios (`Directory`) resolve pela mesma
   chave. Fixture de 2 arquivos em `.`, caminho absoluto e `./../fx/.`: mesmos UUIDs.
   `GRAPH_SHAPE_VERSION` virou `crg-shape-8` (hoje `crg-shape-12`, em
   `crates/codegraph-mcp/src/indexer.rs`; `-11` com a resolução de módulos Rust e `-12` com o
   alias só de `use` de topo; força rebuild de grafos antigos). `qualified_name` canônico
   concluído na P1: idêntico indexando por `.`, caminho absoluto ou `./../fx/.`
   (`docs/parity/p1-baseline.md`).
2. ✅ **`line` das arestas**: preencher a linha da chamada/import em CALLS e IMPORTS_FROM (hoje
   0, e o `TESTED_BY` herda o 0), a partir do `source_span`, como o CRG grava. O
   `get_review_context` e os snippets dependem disso. Incluir `line` na comparação do
   harness de paridade.
   Feito: `parse_source_at` calcula `line` (1-based) de cada aresta com `span` a partir do
   texto usado na extração; `TESTED_BY` herda. O harness (`parity.py`) ganhou a coluna
   "line agreement" (só arestas presentes nos dois grafos). Corpus: CALLS e IMPORTS_FROM em
   1.000 nas 5 linguagens; nós e CALLS sem mudança de Jaccard (python CALLS 0.923).
3. ✅ **Conflito com o CRG instalado**: o `code-review-graph` 2.3.7 no PATH grava schema v9
   pelos hooks globais (`status` no SessionStart, `update` depois de Edit/Write), e o Rust
   recusa abrir. Feito: o erro de versão cita o caminho do banco, diz se foi um CRG mais
   antigo ou mais novo e dá a correção; convivência documentada em
   `docs/architecture/storage-sqlite.md`. Os hooks em `~/.claude/settings.json` pulam
   repositórios com `.code-review-graph/crg-hooks-off` (o CRG não tem chave por
   repositório). Este repo tem o marcador e foi reindexado pelo Rust (v15).

Critério de aceite: os mesmos IDs de nó para os três modos de caminho; `line` ≠ 0 em
CALLS/IMPORTS_FROM com concordância ≥ 95% com o CRG no corpus; `codegraph` abre (ou explica
como resolver) um repositório que já tem banco do CRG.

---

## Fase 3 — Núcleo de revisão (MVP usável) ✅

Plano de implementação (11 tarefas, ordem e decisões): `docs/superpowers/plans/2026-11-23-fase3-nucleo-revisao.md`.
Tasks 1 (`search_nodes`, FTS5), 2 (`list_graph_stats`), 3 (`find_large_functions`), 4 (`query_graph`), 5 (`traverse_graph`), 6 (`get_impact_radius`), 7 (`detect_changes`), 8 (`get_review_context`) e 9 (`get_minimal_context`) concluídas. Task 10 quase completa: subcomandos CLI `build`, `update`, `detect-changes`, `impact`, `query`, `search` prontos; tool MCP `build_or_update_graph` pronta (roda `codegraph update` em processo filho, saída capturada, para não corromper o stdio do MCP; fora do executor, por isso o teste de exposição inclui essa tool à parte). `codegraph graph-status` (contagens do grafo, via `list_graph_stats`; o `status` continua sendo o do servidor MCP). Task 10 concluída. Task 11 feita com defaults conservadores: `codegraph hooks git install|uninstall` (opt-in, bloco marcado no `.git/hooks/post-commit`, `update` em background; desde a revisão da Fase 4, `update --skip-flows`, como o hook do CRG, respeita `crg-hooks-off`); `SessionStart` NÃO roda `update` (custo por sessão; continua só com a orientação). Skills `review-changes`, `review-pr` e `review-delta` em `rules-for-claude-code/skills/`. Não instaladas automaticamente em lugar nenhum.

Medição (2026-11-23, este repo, `HEAD~3`, `base_ref`): arquivos tocados inteiros 376 KB; `git diff`
41 KB; `get_review_context` 47 KB (~8x menos que ler os arquivos); `get_minimal_context` 4 KB
(~94x menos). Fase 2.5 itens 1-2 commitados (`c231942`).

Paridade do critério de aceite (2026-11-24, `docs/parity/changes.md`, scripts em
`scripts/parity/changes/`):
- Arquivos e funções alterados: 1.000 nos 3 cenários (este repo `HEAD~3`; edição sintética no
  CRG; `HEAD~1` real do CRG).
- Nós impactados (`impacted`): Python 0.995 (d=1) e 0.960 (d=2); Rust 0.897. Arquivos
  impactados: 1.000 e 0.857. Flows afetados: 1.000 e 0.803.
- Risco por função igual com churn (31/35 no Rust).
- Contexto: `get_review_context` 2.7–6.6x menor que ler os arquivos, `get_minimal_context`
  24–74x.
- Remedido em 2026-11-25, depois de "INHERITS no `GraphQuery`" (binário `18bcec9`): todos os
  números iguais (Rust 0.948 / 0.976 / 0.880; Python 0.995 e 0.960). Esses cenários não
  editam nenhuma base com subclasse no repo. Editando `errors.py` do CRG, o Rust alcança
  `CorruptGraphDatabaseError`, subclasse de `GraphStoreError`, que o CRG não alcança. É o
  único nó só no Rust, e todos os nós só no CRG vêm de lacunas anteriores (`REFERENCES` em
  Python).

Critério atendido em Python. Em Rust fica limitado pelas lacunas da Fase 2 (IMPORTS_FROM entre
arquivos, entry points).

Corrigidos depois da medição: `detect_changes` passou a somar churn por padrão, como o MCP
do CRG, e `*.min.js`/`.min.css`/`.min.json` saem da coleta (flows do Rust no CRG: 542 → 303).

Divergências (decididas na P1 Task 11, `docs/parity/changes.md`):
- ✅ A lista `tests` de `get_impact_radius` fica dentro de `depth`, contando o salto `TESTED_BY`.
- ✅ `affected_files` exclui os próprios arquivos alterados.
- Entry points Python a mais: 268 → 199 contra 167 no CRG (alvo ≤ 5% não atingido).
- `update` de 2 arquivos: release ≤ 1,2× o CRG; debug ~66 s contra ~15 s (alvo de debug descartado).

Ferramentas MCP e comandos CLI equivalentes aos do CRG:

| CRG | Rust | Base existente |
|---|---|---|
| `build_or_update_graph_tool` | `build_or_update_graph` | indexer incremental |
| `detect_changes_tool` | `detect_changes` | `codegraph-parser/src/diff.rs` + `git diff` |
| `get_impact_radius_tool` | `get_impact_radius` | reverse deps (Fase 1) |
| `get_review_context_tool` | `get_review_context` | novo: nós alterados + vizinhos + testes + snippets |
| `get_minimal_context_tool` | `get_minimal_context` | novo: versão enxuta para economia de tokens |
| `query_graph_tool` | `query_graph` | callers/callees/imports/tests_for |
| `traverse_graph_tool` | `traverse_graph` | BFS no petgraph |
| `list_graph_stats_tool` | `list_graph_stats` | contagens no SQLite |
| `semantic_search_nodes_tool` | `search_nodes` | FTS5 (sem embeddings) |
| `find_large_functions_tool` | `find_large_functions` | `find_complexity_hotspots` |

Também: subcomandos `build`, `update`, `status`, `watch`, `detect-changes`, `impact`, `query`,
`search`; hook de `SessionStart` e hook de git pós-commit para update incremental; skills
`review-changes`/`review-pr`/`review-delta` adaptadas.

Critério de aceite: num repositório real, o fluxo "editar → `detect_changes` →
`get_review_context`" devolve o mesmo conjunto de arquivos/funções afetados que o CRG (via
harness da Fase 2), exceto as subclasses e implementações que só o Rust alcança pela herança em
texto (desde 2026-11-25; o impacto do CRG não segue `INHERITS`/`IMPLEMENTS` com alvo em texto),
e mede menos tokens que ler os arquivos diretamente.

---

## Fase 4 — Análise de grafo ✅

Plano detalhado: `docs/superpowers/plans/2026-11-23-fase4-analise-grafo.md`. As 13 tasks
concluídas (2026-11-24), commits `b705b9b`..`docs: close Fase 4` (`git log 40329ad..`). Ledger
local: `.superpowers/sdd/2026-11-23-fase4-analise-grafo/progress.md`.

Entregue: pós-processo no fim do `finalize` grava `flows`, `flow_memberships`, `communities`,
`nodes.community_id` e `metadata.community_detector` (níveis `full|minimal|none`;
`--skip-flows`/`--skip-postprocess` em `build`/`update`/`index`; env `CODEGRAPH_POSTPROCESS`).
Ferramentas MCP/CLI novas: `list_flows`, `get_flow`, `get_affected_flows`, `list_communities`,
`get_community`, `get_architecture_overview`, `get_bridge_nodes`, `get_knowledge_gaps`,
`get_surprising_connections`, `get_suggested_questions`; `get_hub_nodes` no formato CRG (sem
`node_id`). `detect_changes`, `get_review_context` e `get_minimal_context` trazem `risk_score`,
`risk_signals`, nível `risk`, `review_priorities`, `include_churn` e `churn_status` do CRG.

Paridade (`docs/parity/baseline.md`, CRG `bbdda4b` com igraph): onde CALLS é 1.000
(typescript, go, rust, java, sonda python) entry points, membros de flow e ARI das comunidades
são 1.000 e |Δ criticality| = 0. Python do corpus (CALLS 0.923): entry points 0.750, membros
0.833 (mín. 0.500), ARI 0.403; sonda python-imports (CALLS 0.684): entry points 1.000, membros
0.757, ARI 0.821. A divergência vem só das chamadas que faltam (Fase 2).

Medição (2026-11-24, este repo, binário debug, `codegraph build .`, 3432 nós / 40898 arestas):
build total 20,7 s; pós-processo `flows_s` 0,48 s (inclui carregar o `AnalysisGraph`) e
`communities_s` 0,12 s; 305 flows, 162 comunidades (detector `leiden`).
`get_architecture_overview` `minimal`: 20.174 bytes de JSON (162 comunidades, 45 pares, 5 avisos).

Fica para depois (vários itens foram fechados na P1; ver a seção P1):

- ✅ Flows incrementais (P1 Task 12): `flows.id` estável; o traço segue completo, só a escrita é
  incremental.
- Igualdade com o igraph: o Leiden à mão não é igual ao do igraph; o ARI fica só registrado
  (Decisão 3 do plano). Desde a P1 é independente do diretório de trabalho e dá 1.000 em todas as
  sondas e no corpus.
- Gaps de import não portados: ciclos de import quase nunca aparecem em bancos indexados pelo
  Rust (resolução de módulo Rust entre arquivos pendente, Fase 2). Medido no ledger da Task 10:
  8 de 1831 arestas IMPORTS_FROM deste repo ligavam dois `File`; depois do rebuild de 2026-11-24,
  141 de 1860 (o sufixo `@L1` que sujava 174 dos 200 nós `File` foi corrigido, ver abaixo). Com a
  resolução de módulos Rust (2026-11-24), 271 pares distintos `File` → `File`, os mesmos do CRG. O
  parser Rust nunca grava `edges.extra.import_context`,
  então não há filtro de import type-only/pacote-pai/deferred, `load_time` é sempre true e nós
  `extra.virtual` não são excluídos do conjunto de arquivos dos ciclos.
- Risco: o cache de churn por HEAD e o timeout persistente foram portados (ver abaixo); falhas
  de churn só vão para o log em nível debug. ✅ Fallbacks de flow_count e migrations portados na
  P1 Task 13 (risco 32/35, alvo 34/35 não atingido; ver P1).
- ✅ Cache de `Arc<AnalysisGraph>` por `data_version` e cache de churn por (raiz, HEAD)
  (plano `docs/superpowers/plans/2026-11-24-cache-analise-churn.md`). `GraphQuery` guarda o
  `AnalysisGraph` por marcador de mudança (`data_version` + `total_changes`); o churn é guardado
  por (raiz, HEAD), no máximo 32 entradas, e só o timeout do `git log` é lembrado, por 5 minutos
  (ou até `clear_churn_cache()`; sem commits ou sem `git` falha rápido e se recupera). As chaves de churn
  cobrem a raiz canônica, então raiz com symlink não zera mais o churn. Medido neste repo
  (release): `hub_nodes` 172 ms → 6,5 ms na segunda chamada (a carga do grafo, ~165 ms, deixa de
  se repetir entre ferramentas); churn 118 ms → 1,3 ms. O Brandes das ferramentas de bridge
  continua rodando a cada chamada que não bate no cache de resultado do executor.
- ✅ `insights.rs` dividido em um módulo por análise (P1 Task 14, `dbd9f51`).
- ✅ `nodes.extra` agora é mesclado no re-parse (P1 Task 13, `55cbd7b`).
- ✅ `GraphQuery::get_hub_nodes` legado removido (P1 Task 14, `b81b294`).
- ✅ Pós-processo medido a 50k nós (`docs/parity/scale.md`): comunidades e memória lineares,
  memberships de flow ~n^1,8 (igual ao CRG).
- ✅ Sufixo `@L1` nos nós `File` (plano `docs/superpowers/plans/2026-11-24-higiene-licenca-e-sufixo-l1.md`):
  o writer dava `base@L<linha>` enquanto um UUID antigo ainda ocupava o nome e o mantinha para
  sempre. `cg_nodes.base_qualified` + normalização no `finalize` (nós, `cg_nodes` e arestas);
  `GRAPH_SHAPE_VERSION` virou `crg-shape-10`. Este repo: 0 nós `File` com `@L`.
- Não relacionado à Fase 4: o Rust grava nós `Directory` e CONTAINS raiz → subdiretório que o
  CRG não tem (CONTAINS da sonda python 0.958 → 0.902, sonda python-imports 1.000 → 0.909).

1. Flows: `list_flows`, `get_flow`, `get_affected_flows` (portar `flows.py`; usar a base de
   call chain).
2. Comunidades: `list_communities`, `get_community`, `get_bridge_nodes`,
   `get_architecture_overview`. Não há crate madura de Leiden: implementar Louvain/Leiden
   sobre `petgraph` com seed fixa (reprodutível) e manter o fallback por arquivo do CRG.
3. Insights: `get_hub_nodes` (já existe), `get_knowledge_gaps`,
   `get_surprising_connections`, `get_suggested_questions`.
4. `risk_index`: portar o cálculo de risco usado no review context.

---

## Fase 5 — Produto e extras

- ✅ `refactor` / `apply_refactor` (2026-12-01, planos
  `docs/superpowers/plans/2026-12-01-fase5-refactor-1-dead-code.md` e
  `2026-12-01-fase5-refactor-2-rename-apply.md`, spec
  `docs/superpowers/specs/2026-12-01-fase5-refactor-design.md`): `dead_code`, `suggest`,
  `rename` (preview com sites por AST via tree-sitter) e `apply_refactor` (dry-run, TTL de
  600 s em `refactors.db`, cortes de `max_diff_files`). Paridade
  (`docs/parity/refactor.md`): goldens do CRG no corpus de rename byte a byte (8 alvos +
  dry-run, diffs unificados idênticos) e, no `graph.db` real deste repo, dead_code 738=738,
  suggest 775=775 e renames idênticos. Inventário MCP: 28 de 30 com equivalente.
- ✅ Multi-repo (plano `docs/superpowers/plans/2026-12-01-fase5-multi-repo.md`, commits
  `2f70f86..1067480`): registro `$CRG_HOME/registry.json` (senão `~/.code-review-graph/registry.json`,
  compartilhado com o CRG), comandos `register`/`unregister`/`repos` e ferramentas `list_repos` e
  `cross_repo_search` (busca FTS por repositório, intercalada por rank). Fica para depois:
  `serve --multi-repo`/`repo_root` por chamada, `set_data_dir`/`--data-dir` no `register`. Revisão final: registro ilegível não é mais
  sobrescrito.
- ✅ Wiki (plano `docs/superpowers/plans/2026-12-01-fase5-wiki.md`, commits `50a031b..2494c9d`):
  `codegraph wiki` e as ferramentas `generate_wiki`, `get_wiki_page` e `get_docs_section`, port de
  `wiki.py`/`tools/docs.py`, sem LLM. Páginas por comunidade mais `index.md` em
  `.code-review-graph/wiki/`, só reescreve o que mudou (`--force` reescreve tudo). Paridade
  (`docs/parity/wiki.md`): goldens do CRG na fixture e, sobre o mesmo `graph.db` deste repo, 203
  páginas idênticas byte a byte (0 diferenças; `compare_wiki.py`). `get_wiki_page` confina a leitura
  a `wiki/` e ordena o casamento parcial; `get_docs_section` serve a referência embutida reescrita
  para o `codegraph` (sem a seção `embeddings`). Fica para depois: wiki por `serve --multi-repo`,
  tempo em release (medido só em debug: 5,7 s contra 0,93 s do CRG).
- ✅ Visualização HTML e exports (plano `docs/superpowers/plans/2026-11-30-fase5-visualizacao.md`,
  7 tasks, commits `b9a23dc`..`docs: close Fase 5 visualization`; ledger
  `.superpowers/sdd/2026-11-30-fase5-visualizacao/progress.md`): `codegraph visualize`, port do
  `code-review-graph visualize` v2.4.0. Modos `auto|full|community|file`, vizinhança por
  `--seed-symbol`/`--seed-file`/`--seed-changed`/`--seed-flow`/`--path-from --path-to` com
  `--depth`/`--render-depth`/`--max-nodes`, `--sidecar`, `--serve` (só `127.0.0.1:8765`, só os
  arquivos gerados) e `--format json|graphml|cypher|obsidian`. Templates e D3 copiados verbatim
  (avisos MIT/ISC em `assets/visualize/`). Só CLI, como no CRG. Paridade
  (`docs/parity/visualize.md`): goldens do próprio CRG sobre a mesma fixture (graphml, cypher e
  obsidian byte a byte) e, sobre o mesmo `graph.db`, 0 diferenças no `graphData` nos 4 casos
  (`full`, `community`, `file`, seed) neste repo (4490 nós) e no do CRG (12556 nós). Release:
  `--mode full` 0,34 s contra 0,81 s do CRG neste repo. Fica para depois: leitura dirigida da
  vizinhança (hoje monta o payload completo e extrai: ≈ 0,3 s e 110 MiB aqui, contra 0,23 s e
  46 MiB do CRG), `--format svg` e as divergências menores listadas em `docs/parity/visualize.md`.
  ✅ Feitos depois (2026-11-30): `--data-dir` como local do banco e `--seed-changed` no formato do
  `get_changed_files` do CRG (não rastreados, fallback para `git status`, sem erro fora do git);
  o store grava o `.gitignore` (`*`) do diretório do banco, como o CRG.
- ✅ Instalação para Claude Code e Codex, por projeto (plano
  `docs/superpowers/plans/2026-11-24-install-doctor-readme.md`): `init` instala hooks,
  instruções e as skills de revisão (`.claude/skills/`), `init --mcp` registra o MCP (`.mcp.json`,
  `.codex/config.toml`), `codegraph uninstall` desfaz só o reconhecível e `codegraph doctor`
  diagnostica (8 verificações, `--json`, exit 1 com `fail`). Fica para depois: as demais
  plataformas do CRG (`skills.py:PLATFORMS`: cursor, windsurf, zed, continue, opencode,
  gemini-cli, qwen, kiro, copilot…), skills para o Codex e instalação global.
- ✅ Distribuição: release com binários (Linux/macOS), Homebrew, GitHub Action
  equivalente ao `action.yml` do CRG (ver Próximos passos, item 3; falta cortar o primeiro release).
- ✅ `README.md` reescrito e `install-codegraph.sh` simplificado (as 3 variantes saíram); os guias legados de `docs/` ganharam aviso e seguem pendentes de reescrita. O renomear do binário/crates foi cancelado (Decisão 2).


---

## Fase 6 — Ideias trazidas do graphify (depois do P0)

Plano: `docs/superpowers/plans/2026-12-13-fase6-ideias-do-graphify.md`. Origem: comparação com o
graphify em 2026-12-13. Três itens, sem LLM e sem rede no caminho MCP:

- ⏳ **6.1 Confiança nas arestas**: o schema v15 já tem `confidence`/`confidence_tier`, mas
  `write.rs` grava sempre `EXTRACTED` (o `INFERRED` do `spring.rs` se perde). Gravar o tier pela
  forma de resolução (`EXTRACTED`/`INFERRED`/`AMBIGUOUS`), expor nas ferramentas de travessia com
  `path_confidence` (elo mais fraco) e filtro opcional `min_confidence`.
- ⏳ **6.2 Nós de justificativa e decisões**: comentários `WHY:`/`NOTE:`/`HACK:`... e ADRs
  (`docs/adr/NNNN-*.md`, citações `ADR-NNNN`/`RFC NNNN`) viram nós ligados ao código, com redação
  de segredos; ferramenta `get_rationale` e seção no contexto de revisão. Desligado por padrão;
  decisão de schema (kinds em `nodes` ou tabela `cg_*`) em aberto, ver item 5 de "Decisões em aberto".
- ⏳ **6.3 `pr-conflicts`**: pares de PRs/branches que mexem no mesmo nó, no raio de impacto um do
  outro, no mesmo flow ou na mesma comunidade. Offline por refs git; `--gh` opcional só na CLI.
- ⏳ **6.4 README novo e instalação fácil**: README reescrito para quem chega de fora (o que é,
  por que usar, instalar em 2 passos, primeiro uso, como funciona); `codegraph init --agent
  claude|codex|opencode|all`, com suporte novo a OpenCode (`opencode.json` + `AGENTS.md`),
  coberto por `doctor` e `uninstall`.

---

## Decisões em aberto

1. ~~**Compatibilidade de banco**~~: decidido na Fase 1 — mesmo schema v15, mesmo
   `.code-review-graph/graph.db` do CRG.
2. ~~**Nome do binário**~~: decidido (2026-11-24) — fica `codegraph` (binário e crates). O item
   "renomear o binário/crates" da Fase 5 está cancelado; resta só definir o texto do projeto
   nos docs.
3. ~~**Tiers com LSP**~~: decidido por padrão — manter `balanced`/`full`, com `fast` como padrão.
4. ~~**Licença do fork**~~: decidido — `MIT OR Apache-2.0` em todos os crates; `LICENSE-MIT` e
   `LICENSE-APACHE` na raiz (copyright do upstream e do fork).
5. **Schema dos nós de justificativa (Fase 6.2)**: kinds `Rationale`/`Decision` em `nodes`, com as
   análises excluindo-os (recomendado), ou tabela `cg_rationale` só do Rust. Fechar antes de
   codar a 6.2.

## Próximos passos (decididos em 2026-11-24)

Em ordem; cada item ganha plano próprio em `docs/superpowers/plans/`:

1. ✅ **Resolução de módulos Rust entre arquivos** (`_resolve_rust_module_file`: raiz do crate por
   `lib.rs`/`main.rs`, `crate::`/`super::`/dependências do `Cargo.toml`, `use m::f`). Traz
   `IMPLEMENTS`/`X::m` para itens de outro arquivo e fecha o critério da Fase 3 em Rust
   (0.897) e os ciclos de import da Fase 4. Feito em 2026-11-24 (plano
   `docs/superpowers/plans/2026-11-24-fase2-rust-modulos.md`): `impacted` do cenário Rust da
   Fase 3 0.897 → 0.948; 271 arestas `File` → `File` iguais ao CRG neste repo. O que resta está
   na Fase 2, item 4.
2. ✅ **`INHERITS` no `GraphQuery`**: resolver alvos de texto por nome, para as ferramentas
   seguirem herança (TS/JS, Go, Java, Python). Feito em 2026-11-25 (plano
   `docs/superpowers/plans/2026-11-25-inherits-graphquery.md`): `Snapshot::load` liga o texto de
   `INHERITS`/`IMPLEMENTS` (último segmento após `.`/`::`, sem argumentos de tipo `<…>`) a um nó
   de tipo de linguagem compatível — mesmo arquivo, depois arquivos importados, depois o
   repositório; a primeira camada com candidato decide e vários candidatos = ambíguo, sem
   aresta. Nada muda no SQLite. Novo padrão `query_graph` `inheritors_of`. Sonda
   `scripts/parity/probes/inheritance` contra o CRG em `docs/parity/baseline.md` ("INHERITS no
   GraphQuery"). O que resta:
   - Quais ferramentas seguem a herança. As que usam o `Snapshot` seguem: `get_impact_radius`,
     `get_review_context`/`get_minimal_context` (impacto e contagem de `dependents`),
     `traverse_graph`, `query_graph`, dependências diretas/reversas e ciclos, acoplamento
     (`calculate_coupling_metrics`) e o `risk_score` de `find_complexity_hotspots`. As que usam
     o `AnalysisGraph` (flows, comunidades, `risk_scores` de `detect_changes` e da revisão,
     `review_priorities`, a ferramenta `get_hub_nodes`, pontes, lacunas, conexões
     surpreendentes, perguntas sugeridas) continuam ignorando, como o CRG. Só o método de
     biblioteca `GraphQuery::get_hub_nodes` usa o `Snapshot`, e nenhuma ferramenta o chama.
   - Por isso o impacto do Rust é um superconjunto do impacto do CRG quando um arquivo alterado
     define uma base com subclasses no repo. O impacto do CRG junta arestas por
     `qualified_name` e nunca casa alvo em texto. Aceito como melhoria intencional, sem flag;
     o critério da Fase 3 passou a excluir essas subclasses/implementações. Remedição em
     `docs/parity/changes.md`: os cenários da Fase 3 não mudaram; editando `errors.py` do CRG,
     o único nó só no Rust é a subclasse `CorruptGraphDatabaseError`.
   - Limitação conhecida da camada (c) (repositório inteiro): uma base importada de fora do
     repo pode ser ligada a uma classe homônima sem relação dentro do repo. Exemplos: Python
     `from django.db import Model; class X(Model)` com outro `Model` no repo; Go `shared.Shared`
     de `vendor/shared` com um único `Shared` Go no repo. O import externo não vira aresta
     `File → File`, então a camada (b) não decide. O `inheritors_of` do CRG faz o mesmo
     (fallback por nome solto).
   - Python `Base[int]`/`Generic[T]` e Kotlin `Base()` não ligam (o texto tem subscrito ou
     chamada); só perde arestas, não cria erradas.
   - Base ambígua (dois `Shared` sem import que desempate) não ganha aresta; o CRG lista todos
     os candidatos em `inheritors_of` com `inferred_by: "bare_name"`. O Rust só conta em
     `unresolved`.
   - Go: só embedding (`INHERITS` texto); satisfação estrutural de interface não existe.
   - Qualificador pontuado além do último segmento (`a.Shared` vs `b.Shared`) não desempata.
   - `OVERRIDES` não é gerado nem seguido.
3. ✅ **Distribuição** (plano `docs/superpowers/plans/2026-11-25-distribuicao.md`): release com
   binários (Linux/macOS; 4 alvos), Homebrew, GitHub Action, README final. Entregue:
   `.github/workflows/release.yml` (tag `v*`, 4 alvos, `.sha256` e `SHA256SUMS`, dry-run por
   `workflow_dispatch`), `scripts/release/{package,render-formula}.sh`, `install.sh` (Linux/macOS,
   com checksum), fórmula Homebrew publicada no tap por um job, `codegraph pr-report` (exit 0/1/3),
   `action.yml` com comentário sticky, `docs/GITHUB_ACTION.md`, README/CONTRIBUTING/CHANGELOG
   atualizados e workflows legados removidos. Falta: cortar o primeiro tag/release; criar o
   repositório do tap e o secret `HOMEBREW_TAP_TOKEN`; os workflows YAML nunca rodaram num runner
   e `ruby -c`/`brew` nunca foram executados; o relatório v1 não tem seções de impacto nem de
   lacunas de teste porque o `detect_changes` real não retorna esses dados; o Windows não é
   suportado ainda (revisão final: não compila; precisa corrigir `mmap.rs` (`windows_sys`) e mover
   `nix` para `[target.'cfg(unix)'.dependencies]` com guardas `cfg(unix)` em `process.rs` e
   `codegraph.rs`). Feito em 2026-12-01 (commit `d3d583b`): workspace compila para
   `x86_64-pc-windows-gnu` com 0 erros em `--all-targets`; o release continua sem alvo Windows
   (decidir se vira 5º alvo).

Adiado ("por ora não"): demais itens da Fase 5 (plataformas extras de instalação; a
visualização saiu em 2026-11-30 e o `refactor`/`apply_refactor` em 2026-12-01, ver Fase 5).
As linguagens restantes e a paridade de risco entraram na P1.

## P1 — Paridade e qualidade ✅ (2026-11-25 a 2026-11-27)

Plano `docs/superpowers/plans/2026-11-25-p1-paridade-e-qualidade.md` (15 tasks, commits
`8ced807..HEAD`); ledger `.superpowers/sdd/2026-11-25-p1-paridade-e-qualidade/progress.md`.
Fechamento e critério de aceite em `docs/parity/p1-baseline.md`; `scripts/parity/check_p1.py`
guarda 151 pisos, elevados aos valores finais.

Entregue:

- Linha de base congelada e detector de regressão (`p1_snapshot.sh`, `check_p1.py`).
- `qualified_name` canônico: idêntico indexando por `.`, caminho absoluto ou `./../fx/.`.
- Python: receptor tipado (anotação, construtor, `q.lib.f()`, `mod.Thing().go()`), reexportação de
  pacote e shims `sys.modules`, imports no corpo da função valendo para o arquivo. Corpus python
  CALLS 0.923 → 1.000, ARI 0.403 → 1.000; sonda python-imports CALLS 0.684 → 0.909.
- Rust: re-exports, `#[path]`, `super::` limitado à raiz do crate, receptor tipado.
- TS/JS: JSX/TSX, `memo`/`forwardRef`, `require`/`import()`, aliases npm/workspaces, funções
  atribuídas a membro, guarda morta. Go: import do diretório do pacote via `go.mod`/`replace`/
  `vendor`. Java: receptor de outro arquivo, WebFlux funcional e eventos Spring.
- Tier `balanced` (LSP) avaliado e recusado: só rust-analyzer disponível, CALLS cai para 0.429
  (`docs/parity/lsp-tier.md`). `fast` segue padrão.
- Imports nas 7 linguagens restantes (Fase 2, item 6).
- Semântica do impacto acertada (`tests` dentro de `depth`, `affected_files` sem os alterados).
- Flows com ID estável (356/356 entre builds) e escrita incremental; `import_context` nas arestas
  de import e filtro de ciclos igual ao CRG; fallbacks de risco (flow_count, migrations); merge de
  `nodes.extra` em vez de sobrescrever.
- Análises determinísticas: desempate por chave relativa ao repo (comunidades, flows, hubs,
  pontes, lacunas, surpresas); `insights.rs` dividido; `GraphQuery::get_hub_nodes` legado removido.
- Escala medida a 12k/25k/50k nós (`docs/parity/scale.md`). Herança no `AnalysisGraph` medida e
  recusada; `OVERRIDES` descartado (o CRG não emite): `docs/parity/analysis-heritage.md`.
- Inventário MCP (número final da Fase 5): 28 das 30 ferramentas do CRG com equivalente
  (`refactor` e `apply_refactor` entraram na Fase 5), 2 ausentes por desenho
  (`embed_graph`, `run_postprocess`), 7 só no Rust (`docs/parity/mcp-inventory.md`).
  Antes da Fase 5 eram 23 com equivalente e 7 ausentes (incluíam `refactor`,
  `apply_refactor`, `embed_graph`, `run_postprocess`).

Alvos não atingidos (medidos e documentados, sem plano):

- Risco por função no cenário 1: 32/35, alvo 34/35. Causa: CALLS/flows/comunidades, não os
  fallbacks (R17).
- Entry points Python no repo do CRG: 199 contra 167 (alvo Δ ≤ 5%). Faltam receptor por anotação
  de retorno/atributo `self.x` e nomes de `def` aninhado.
- `update` de 2 arquivos: release dentro de 1,2× o CRG; debug 66 s contra 15 s do CRG (alvo de
  debug descartado, R11). O custo é `resolution_exact_lexical`, que re-resolve todas as arestas a
  cada `update`.

Pendências menores registradas no ledger: `REFERENCES` desligado no `fast` (ligá-lo cresce o grafo
7,9%); inserts em lote de `flow_memberships` (`flows_store_s` 219 s a 50k); ordem de pontes com
empate difere da do CRG; `python_module_files` sem normalizar `.`.

## Ordem sugerida e marcos

1. ~~Fechar a Fase 0~~ ✅.
2. ~~Fase 1 (storage)~~ ✅.
3. ~~Harness da Fase 2 antes de qualquer ferramenta nova~~ ✅.
4. ~~Fase 2.5 (IDs canônicos, `line` das arestas, convivência com o CRG v9)~~ ✅.
5. ~~Fase 3 → **MVP**: binário instalável que substitui o CRG no fluxo de revisão do Claude Code~~ ✅.
6. ~~Fase 4 (análise de grafo)~~ ✅; Fase 5 conforme o uso real pedir.
7. ~~Distribuição (release, Homebrew, Action)~~ ✅ entregue; resta o primeiro release.
8. ~~P1 (paridade e qualidade)~~ ✅. Próximo: P0 (primeiro release — com `check_p1.py`
   como gate manual antes da tag —, tap Homebrew, CI verde no runner e decisão de quem
   manda na versão/CHANGELOG; Windows compila) — o `refactor`/`apply_refactor` da Fase 5
   fechou (ver `STATUS.md`).
9. Fase 6 (ideias do graphify), depois do P0: 6.1 confiança nas arestas → 6.3 `pr-conflicts` →
   6.2 nós de justificativa e ADRs → 6.4 README novo e instalação para Claude Code, Codex e
   OpenCode.
