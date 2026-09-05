# Módulo de Avaliação de Risco de Reidentificação em Redes Sociais Anonimizadas

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.20973364.svg)](https://doi.org/10.5281/zenodo.20973364)

> Para citar este software, use o **concept DOI** `10.5281/zenodo.20973364`
> (todas as versões) ou o widget "Cite this repository" do GitHub
> ([`CITATION.cff`](CITATION.cff)).

> Aferidor experimental para medir, de forma agregada e reprodutível, a resistência
> efetiva de técnicas de anonimização estrutural de redes sociais a cenários formais
> de reidentificação. Componente preparatório da tese de doutorado em geração de
> redes sociais sintéticas — PPGInf/UFPR.
>
> **Estado:** escopo Mínimo (S1–S5) e escopo Desejável — D-08 (d-sweep k×d), S9
> (dataset secundário Email-Enron) e entropia (métrica/ataque) — concluídos;
> consolidação documental (S10) **concluída**, incluindo a produção acadêmica:
> relatório técnico (#174) e artigo (#175) redigidos e revisados
> (fase S10-W — ver §4) — o **artigo foi aceito na KDMiLe 2026** (18/08/2026;
> Accept 5 + 2× Weak accept 4; pareceres e checklist do camera-ready na issue
> [#239](https://github.com/chrisjulio/moduloreidentificacao/issues/239)).
> Os textos acadêmicos vivem em `academic/` (privado);
> a rastreabilidade do processo de escrita é pública em `docs/`.
> **Revisão pós-entrega (D1–D3, jun/2026):** a pedido dos avaliadores externos,
> o trabalho foi reposicionado explicitamente como **baseline de avaliação de
> risco** para k-anonimato estrutural de grafos, com defesa conceitual frente à
> Privacidade Diferencial e atualização bibliográfica (> 2020). Reflexo público
> na §12 (referências) e na rastreabilidade em `docs/`; o texto vive em
> `academic/`.
> **Processamento experimental congelado:** nenhuma execução em aberto.
> Frentes não executadas (entropia não uniforme, otimização do subgrafo em escala,
> Nettleton & Salas) permanecem registradas como **trabalho futuro**.
> Repositório em condições de entrega acadêmica.
> Última revisão: 05/09/2026.

![CI](https://github.com/chrisjulio/moduloreidentificacao/actions/workflows/ci.yml/badge.svg)

---

## 1. Posicionamento

Este repositório implementa o pipeline `anonimização → ataque → métrica` sobre
redes sociais reais, produzindo uma **curva privacidade-vs-utilidade** por
parâmetro de anonimização.

O módulo é um **aferidor**: opera como adversário formal — uma construção
metodológica de pior caso, sem alvo real — contra anonimizações conhecidas, e
produz números sobre a resistência efetiva de cada técnica. O ciclo experimental
é fechado e autocontido: tanto o grafo original quanto o grafo anonimizado são
artefatos que o próprio experimento gera e controla. A "taxa de reidentificação"
mede acerto contra rótulos internos de nós no experimento — **não** identificação
de pessoas reais.

O objetivo **não** é propor um novo mecanismo de privacidade, mas fornecer um
instrumento de aferição que orientará a deliberação metodológica futura sobre o
mecanismo de privacidade do framework integrado da tese. A unidade de progresso
é o **gráfico defensável**.

> A fronteira deste módulo é dupla: para trás, não substitui a deliberação
> metodológica da tese; para o lado, não é uma ferramenta ofensiva. O documento
> [`docs/scope.md`](docs/scope.md) fixa essa distinção de forma citável.
>
> A documentação formal da tese (proposta de pesquisa, artigo decisório, registros
> de orientação) não é publicada neste repositório, por ser ambiente aberto;
> referências a esses documentos devem ser lidas como apontadores internos.

---

## 2. Escopo

| Eixo | Decisão | Justificativa breve |
|---|---|---|
| Temporal | Estático | Replicação direta de [He et al. (2009)](https://doi.org/10.1109/WI-IAT.2009.108); extensão temporal é Fase 2 da tese. |
| Dataset principal | Facebook Ego-Nets (SNAP) | Ego-redes de [Leskovec & McAuley (2012)](https://dl.acm.org/doi/10.5555/2999134.2999195); validação alinhada com a literatura contemporânea de privacidade. |
| Dataset secundário | Email-Enron (SNAP) ✅ | Implementado e executado no S9 (tier Desejável); projeção direcionado→não-dir. por simetrização OR (D-11). Amplia a validade externa para fora da topologia de ego-rede. |
| Anonimização primária | [He et al. (2009)](https://doi.org/10.1109/WI-IAT.2009.108) | Algoritmo mais simples e mais bem documentado; ponto de entrada limpo. |
| Ataques | Grau → Subgrafos → Entropia | Ordem de complexidade crescente; os dois primeiros são o compromisso mínimo. |

<details>
<summary>Legenda das colunas</summary>

| Coluna | Significado |
|---|---|
| `Eixo` | Dimensão do escopo sendo definida (ex.: dataset, algoritmo de anonimização, tipo de ataque). |
| `Decisão` | Escolha adotada para esse eixo no escopo corrente do módulo. |
| `Justificativa breve` | Razão objetiva da escolha, com referência bibliográfica quando aplicável. |

Definições completas dos parâmetros em [`docs/data_dictionary.md`](docs/data_dictionary.md).
</details>

### Parâmetro principal

`k ∈ {2, 5, 10, 20}` — da anonimização fraca (k=2) à forte (k=20).

### Métricas

**Privacidade**
- Taxa de reidentificação por ataque (proporção de nós-alvo corretamente
  associados a seu rótulo interno).
- Tamanho médio e mediano dos grupos de equivalência produzidos pela anonimização
  (vocabulário de k-anonimato tabular, [Sweeney, 2002](https://doi.org/10.1142/S0218488502001648)).

**Utilidade**
- KS-test (estatística D) sobre a distribuição de grau (original vs. anonimizado).
- Variação relativa do coeficiente de clustering médio.

Definições operacionais completas em [`docs/metrics_definitions.md`](docs/metrics_definitions.md).

---

## 3. Como reproduzir o baseline

Procedimento completo, com os dois cenários (ambiente de desenvolvimento existente
e máquina limpa) e troubleshooting, em [`docs/reproducibility.md`](docs/reproducibility.md).
O resumo operacional está abaixo.

### 3.1 Pré-requisitos

| Componente | Requisito |
|---|---|
| Python | 3.11 ou 3.12 (`requires-python = ">=3.11"`; CI testa 3.11 e 3.12) |
| Git | qualquer versão recente |
| Acesso à internet | necessário na etapa de download do dataset (SNAP) |

<details>
<summary>Legenda das colunas</summary>

| Coluna | Significado |
|---|---|
| `Componente` | Nome do software ou recurso necessário para reprodução do experimento. |
| `Requisito` | Versão mínima aceita ou condição de disponibilidade exigida para execução. |

Definições completas dos parâmetros de configuração em [`docs/data_dictionary.md`](docs/data_dictionary.md) §1.
</details>

O backend de particionamento `pymetis` (multilevel *k*-way de
[Karypis & Kumar, 1998](https://doi.org/10.1137/S1064827595287997)) é **opcional**. Quando ausente, o algoritmo
recai automaticamente para o backend Kernighan-Lin (decisão **D-04** — ver
[`docs/decision_log.md`](docs/decision_log.md)). Essa escolha **afeta a
reprodução**: backends diferentes produzem partições diferentes. Em Windows,
`pip install pymetis` falha; consulte [`windows_pymetis.md`](windows_pymetis.md)
para instalar via Conda e configurar o VS Code.

### 3.2 Ambiente

```bash
# Criar e ativar ambiente virtual
python -m venv .venv
source .venv/bin/activate          # Linux/macOS
# .venv\Scripts\Activate.ps1       # Windows (PowerShell)

# Instalar dependências de produção e de desenvolvimento
python -m pip install --upgrade pip
pip install -r requirements.txt -r requirements-dev.txt

# Sanidade do ambiente
ruff check .
pytest -q
```

### 3.3 Pipeline canônico

Todos os comandos rodam a partir da raiz do repositório, com o `.venv` ativado.

```bash
# 1. Download do dataset (uma única vez; saída não versionada)
python -m src.loaders.download

# 2. Experimento baseline (12 runs: k ∈ {2,5,10,20} × 3 sementes)
python -m experiments.run --config experiments/configs/he2009_facebook_baseline.yml

# 3. Gráfico privacidade-vs-utilidade (PDF + PNG em results/plots/)
python -m src.visualization.privacy_utility \
    --logs experiments/logs/he2009_facebook_baseline \
    --dataset facebook --out results/plots

# 4. Tabelas CSV por (dataset, ataque) em results/tables/
python -m src.visualization.tables \
    --logs experiments/logs/he2009_facebook_baseline \
    --dataset facebook --out results/tables

# 5. Conferência dos resultados: comparar as tabelas geradas em results/tables/
#    com os valores de referência em docs/results_baseline.md
#    (procedimento detalhado em docs/reproducibility.md §6).
```

Tempo estimado do baseline em hardware típico: ~6–12 min (dominado pelo ataque por
subgrafo). Detalhamento por etapa em [`docs/pipeline.md`](docs/pipeline.md) §5.

### 3.4 Determinismo e reprodutibilidade

- Sementes (`42, 1337, 2718`) fixadas e versionadas no YAML de configuração —
  nunca hardcoded no código.
- Mínimo de 3 execuções independentes por configuração `(k, dataset, ataque)`,
  para barras de erro.
- Outputs (gráficos, tabelas) gerados a partir de logs JSONL estruturados em
  `experiments/logs/`, não de execução interativa.
- Datasets baixados por script versionado; **não** comitados no repositório.
- Reprodutibilidade end-to-end validada (issue #27): clone limpo → `pip install`
  → execução → outputs verificados contra `docs/results_baseline.md`.
- Registro acumulativo de bugs em `/bugs/` (execução + explicação + decisão tomada),
  consultável para diagnóstico de divergências na reprodução.

Três fatores fora das sementes podem fazer os resultados divergirem e devem ser
controlados na reprodução: o backend de partição (D-04), o timeout de 60 s do
ataque por subgrafo (sensível a hardware) e a versão das bibliotecas numéricas.
Ver [`docs/reproducibility.md`](docs/reproducibility.md) §8.

---

## 4. Status do projeto

**Atualizado em 05/09/2026.** Escopo Mínimo (S1–S5) concluído e escopo Desejável
integralmente concluído (dataset secundário Email-Enron + métrica/ataque por entropia).
A consolidação documental (S10) está **concluída**, incluindo a redação e revisão
do relatório técnico (#174) e do artigo (#175) — ver o bloco **S10** abaixo.
Após S10: resultados complementares do d-sweep Enron (issues #214/#215) e reexecução
do baseline Facebook com pymetis (issue #211) — ver blocos abaixo.

**Aceite na KDMiLe 2026 (18/08/2026).** O artigo produzido na fase S10-W
(#175) foi aceito na KDMiLe 2026 com recomendações **Accept (5) + 2× Weak
accept (4)**. Pareceres verbatim, quadro de notas por critério e checklist do
camera-ready registrados na issue
[#239](https://github.com/chrisjulio/moduloreidentificacao/issues/239);
registro da deliberação em `docs/progress.md` (PR #240). Ponto fraco
convergente dos pareceres — Originality — alinhado ao reposicionamento D1
(baseline de avaliação de risco, não contribuição original). A edição do
camera-ready aguarda deliberação do autor com os orientadores.

| Fase | Período planejado | Status |
|---|---|---|
| S1: Setup + loader + leitura He et al. | 15–22/05 | ✅ Concluída |
| S2: Implementação He et al. + validação k-anonimato | 22–29/05 | ✅ Concluída (marco 29/05 cumprido em 21/05) |
| S3: Ataques + métricas + experimento baseline | 29/05–05/06 | ✅ Concluída (adiantada para 22–23/05) |
| S4: Gráficos, tabelas e documentação técnica | 05–12/06 | ✅ Concluída (adiantada para 25/05) |
| S5: Polimento, reprodutibilidade e entrega | 12–14/06 | ✅ Concluída (em 26/05) |

<details>
<summary>Legenda das colunas</summary>

| Coluna | Significado |
|---|---|
| `Fase` | Sprint de desenvolvimento, identificada por código (`S1`–`S5`) e descrição funcional do escopo da etapa. |
| `Período planejado` | Intervalo de datas originalmente previsto no planejamento inicial. |
| `Status` | Estado de conclusão: ✅ Concluída (com indicação de adiantamento quando aplicável). A data efetiva consta do [`docs/progress.md`](docs/progress.md). |

</details>

**Marco intermediário não-negociável cumprido:** 21/05/2026 (antecipado em 8 dias).
k-anonimato empiricamente atingido em todas as configurações do Mínimo
(k ∈ {2, 5, 10, 20}), com `satisfied_fraction ≥ 0.9962` em k ∈ {2, 5, 10} e
`satisfied_fraction = 0.9774` no pior caso (k=20) — critério DL-01 aprovado em
todas as configurações. Ver [`docs/validacao_k_anonimato.md`](docs/validacao_k_anonimato.md)
e [`docs/decision_log.md`](docs/decision_log.md).

**D-08 — d-sweep (He et al., d > 1): CONCLUÍDO em 02/06/2026.**
Varredura completa do grid k ∈ {2, 5, 10, 20} × d ∈ {1, 2, 5, 10} × 3 sementes
(48 runs, 100% sem erros, backend pymetis em todos). Ciclo composto pelas issues
#72–#78, #80, #88 e #93, encerradas em 7 fases. Decisões D-08, D-09, D-10 e
DL-02 registradas em [`docs/decision_log.md`](docs/decision_log.md). Relatório
consolidado com matriz d×k, análise e ameaças à validade em
[`docs/results_dsweep.md`](docs/results_dsweep.md). Limitação §1.3 de
[`docs/limitations.md`](docs/limitations.md) marcada como **parcialmente resolvida**.
Encaminhamentos pós-D-08 consolidados na issue
[#99](https://github.com/chrisjulio/moduloreidentificacao/issues/99) (fechada).

**S9 — Email-Enron (dataset secundário, tier Desejável): CONCLUÍDO em 06/06/2026.**
Loader do Email-Enron (SNAP) com projeção direcionado→não-direcionado por
simetrização OR (D-11) e execução secundária sobre a maior componente conexa
(n=33.696, m=180.811): 12 runs (k ∈ {2, 5, 10, 20} × 3 sementes), backend pymetis
em todas, ataque por subgrafo *full* (hop=1) viabilizado por bucketing de WL-hash
(D-16), `subgraph_timeout_count = 0`. Milestone fechado (9/9 issues #122–#129, #139);
issue-mãe [#29](https://github.com/chrisjulio/moduloreidentificacao/issues/29)
encerrada. Decisões D-11 a D-16 e DL-04 em
[`docs/decision_log.md`](docs/decision_log.md); relatório consolidado e comparativo
Facebook × Enron em [`docs/results_enron.md`](docs/results_enron.md).

**Entropia — métrica/ataque por entropia (tier Desejável): CONCLUÍDO em 06/06/2026.**
Métrica de privacidade por entropia implementada e classificada formalmente como
*métrica* (residência primária em `src/metrics/entropy.py`), com o nome "ataque por
entropia" preservado como sua leitura adversarial em `src/attacks/entropy.py`
(ponteiro de referência cruzada). Fundamentação na literatura de entropia-como-anonimato
([Serjantov & Danezis, 2002](https://doi.org/10.1007/3-540-36467-6_4);
[Díaz et al., 2002](https://doi.org/10.1007/3-540-36467-6_5)); decisão **D-17** em
[`docs/decision_log.md`](docs/decision_log.md). Modelo uniforme `H = log₂(n_r)`;
ciclo encerrado pelas PRs #149, #150 e #151. Issue
[#30](https://github.com/chrisjulio/moduloreidentificacao/issues/30) **fechada**.

Com isso, o escopo **Desejável** está integralmente concluído. O escopo Aspiracional
([Nettleton & Salas, 2016](https://doi.org/10.1016/j.eswa.2016.02.004)) não é
perseguido — ver [Seção 6 — Entregáveis](#6-entregáveis).

**S10 — consolidação documental e produção acadêmica: CONCLUÍDO em 10/06/2026.**
Fase final, executada com o processamento experimental **congelado** (somente
análise e documentação). Em duas camadas:

1. **Infraestrutura de escrita** (issues #140, #141, #154–#158, #161, #177):
   checklist prospectivo de verificações pré-redação
   ([`docs/artifact_writing_checklist.md`](docs/artifact_writing_checklist.md))
   com os itens `W-01..W-06` populados e **todos resolvidos** antes da redação;
   mapa estrutural de rastreabilidade A01–A06
   ([`docs/mapa_estrutural.md`](docs/mapa_estrutural.md)); e catálogo
   bibliográfico completo — as 14 referências da §12 baixadas para
   `/references/` (PDFs não versionados; catálogo público em
   `references/README.md`), com correção de um DOI incorreto (Wörlein) achada
   na auditoria bibliográfica.
2. **Produção acadêmica (fase S10-W):** redação e revisão dos dois artefatos,
   ambos derivados exclusivamente dos artefatos versionados do repositório
   (relatórios de resultados, decisões `D-xx`/`DL-xx`, figuras de `docs/assets/`):
   - **Relatório técnico ([#174](https://github.com/chrisjulio/moduloreidentificacao/issues/174))** —
     redigido em 6 etapas incrementais (desdobramento S10-W1a..f), uma etapa
     por sessão, cada uma entregue por PR (#181–#187) com bloqueio verificado
     antes de iniciar; a etapa final de revisão integrada conferiu todos os
     números do texto contra os relatórios versionados (`results_baseline.md`,
     `results_enron.md`, `results_dsweep.md`). Fechado em 10/06/2026.
   - **Artigo ([#175](https://github.com/chrisjulio/moduloreidentificacao/issues/175))** —
     derivado do relatório (mesma evidência, narrativa comprimida), redigido
     sob o mesmo protocolo em 6 etapas (S10-W2a..f, PRs #188–#197). Fechado
     em 10/06/2026.

**Regra de privacidade da produção acadêmica (decisão do autor, DoDs emendadas):**
o texto substantivo dos dois documentos vive em `academic/` (gitignorado;
backup externo do autor) e **não é versionado** — o repositório é aberto e a
destinação formal dos documentos no fluxo da tese ainda não está definida. O
que se versiona é a **rastreabilidade do processo**: as matrizes
seção → fontes → `W-NN` → figuras
([`docs/relatorio_rastreabilidade.md`](docs/relatorio_rastreabilidade.md),
[`docs/artigo_rastreabilidade.md`](docs/artigo_rastreabilidade.md)) e os
registros de execução etapa a etapa
([`docs/relatorio_execucoes.md`](docs/relatorio_execucoes.md),
[`docs/artigo_execucoes.md`](docs/artigo_execucoes.md)).

**Enron d-sweep — visualização e resultados (issues #214/#215): CONCLUÍDO em 25/06/2026.**
Tabela consolidada e figuras canônicas do d-sweep Enron (k ∈ {2,5,10,20} × d ∈ {1,2,5,10}
× 3 sementes = 48 runs, todos `SUCCESS_PARTIAL`). Script `experiments/make_enron_dsweep_table.py`
gera [`docs/results_enron_dsweep.md`](docs/results_enron_dsweep.md) com médias ± dp por célula
`(k, d)`, grid de cobertura, tabela bruta e análise de tendências. Figuras canônicas
adicionadas a `docs/assets/`: `enron_dsweep_series.{pdf,png}` (layout `series`, cor por d)
e `enron_dsweep_facets.{pdf,png}` (grade 2×d, via `--anchor-logs`). Contraste com o
Facebook d-sweep: a escala do Enron (n=33.696) não produz `FAILURE_LOW_COVERAGE` em nenhum
dos 48 runs.

**Baseline Facebook com pymetis — reexecução E1 (issue #211): CONCLUÍDO em 25/06/2026.**
Reexecução do baseline Facebook com `allow_kl_fallback: false` (backend pymetis exclusivo,
config `he2009_facebook_baseline_pymetis.yml`). 12/12 runs pymetis; k=2/5 `SUCCESS_PARTIAL`;
k=10/20 `FAILURE_LOW_COVERAGE` (cobertura 86,5%). **Achado D-19:** motor afeta resultados
mesmo em `d=1` — `rr_subgrafo` k=2 cai de 0,7914 (KL) para 0,1454 (pymetis); gap ~6× vs.
~30× original. `docs/results_baseline.md` atualizado com tabelas pymetis e seção histórica
KL. Decisão registrada como D-19 em [`docs/decision_log.md`](docs/decision_log.md).

### Componentes implementados

**S1–S2 — anonimização e validação**
- `src/anonymization/he2009.py` — pipeline completo: `partition_graph`,
  `_group_local_structures` (FSM+MF — FSM na linha de [Wörlein et al., 2005](https://doi.org/10.1007/11564126_32)),
  `_modify_structure`, `_reconnect_inter_edges`,
  `anonymize(g, k, d, seed)`. Backend de particionamento em
  `src/anonymization/_partition_backend.py`.
- `src/anonymization/validation.py` — auditor independente
  `validate_k_anonymity(groups, k) → dict` (36 testes). Campos DL-01:
  `coverage_fraction`, `uncovered_fraction`, `deficit_fully_structural`.
- `src/loaders/facebook_ego.py` — loader Facebook Ego-Nets (SNAP).
- `src/loaders/download.py` — script versionado para download automático dos datasets.
- `experiments/run_validacao_k_anonimato.py` — script de validação do k-anonimato
  (marco 21/05; k=5, egonet_id=3437, n=532, m=4812).
- `experiments/run_k_sweep.py` — k-sweep k ∈ {2, 5, 10, 20}; todos aprovados
  pelo critério DL-01.
- `docs/decision_log.md` — registro de decisões técnicas (DL-01, D-04 a D-07).
- `docs/progress.md` — log de progresso sessão a sessão.
- CI: GitHub Actions + pre-commit (ruff v0.15.13).

**S3 — ataques, métricas e experimento baseline**
- `src/attacks/degree.py` — ataque por grau
  (`degree_attack(g_orig, g_anon, target, tolerance=0) → bool`).
- `src/attacks/subgraph.py` — ataque por subgrafos via VF2
  ([Cordella et al., 2004](https://doi.org/10.1109/TPAMI.2004.75))
  (`subgraph_attack(g_orig, g_anon, target, hop=1, timeout=None) → bool`).
- `src/metrics/` — 5 métricas: `reidentification_rate`, `equivalence_group_size`,
  `ks_test_degree`, `clustering_variation` e `entropy_metrics` (ver bloco Entropia).
- `experiments/run.py` — runner orquestrador CLI
  (`python -m experiments.run --config <yaml>`).
- `experiments/configs/he2009_facebook_baseline.yml` — config do experimento baseline.
- `docs/results_baseline.md` — tabela bruta e agregações do baseline.

**S4 — visualização e documentação técnica**
- `src/visualization/privacy_utility.py` — gráfico privacidade-vs-utilidade
  (2 painéis, barras de erro), saída PDF+PNG em `results/plots/`.
- `src/visualization/tables.py` — tabelas CSV por `(dataset, ataque)`
  em `results/tables/`.
- `docs/pipeline.md` — documentação técnica do pipeline com diagramas Mermaid,
  comandos reproduzíveis e lista de outputs.
- `docs/limitations.md` — limitações metodológicas documentadas.
- `docs/reproducibility.md` — protocolo de reprodutibilidade end-to-end.
- `docs/preprocessing_decision.md` — decisões de pré-processamento dos datasets.
- `docs/algorithm_notes.md` e `docs/metrics_definitions.md` — revisados e
  cross-referenciados.

**S5 — validação final e entrega**
- `docs/scope.md` — escopo, não-escopo e condições de contorno ética (citável).
- `docs/entregaveis.md` — lista consolidada de entregáveis por nível.
- Revisão global de README, `CLAUDE.md` e `docs/` (issue #28).

**D-08 — d-sweep e diagnóstico (issues #72–#78, #80, #88, #93)**
- `experiments/configs/he2009_facebook_dsweep.yml` — config do d-sweep
  (k ∈ {2,5,10,20} × d ∈ {1,2,5,10}, 3 sementes, pymetis obrigatório via
  `allow_kl_fallback: false`).
- `experiments/configs/he2009_facebook_dsweep_k20_diag.yml` — reexecução
  opcional das 6 células k=20 com instrumentação DL-02 (issue #93).
- `src/attacks/subgraph.py` — atualizado com instrumentação DL-02:
  `subgraph_timeout_count` (nós cujo VF2 atingiu timeout, tratados como
  não-reidentificados) e `subgraph_candidate_counts` (`mean`/`std`/`max`
  de candidatos por nó). Esses campos tornam a distinção entre zero por
  ausência de candidatos e zero por timeout diretamente observável em logs
  pós-PR #97. **Atenção:** logs pré-PR #97 têm semântica diferente de
  `verdict=ERROR` — ver nota de comparabilidade DL-02 em
  [`docs/decision_log.md`](docs/decision_log.md) e
  [`docs/results_dsweep.md`](docs/results_dsweep.md) §5.7.
- `docs/results_dsweep.md` — relatório consolidado final do d-sweep: matriz
  d×k com médias e desvios-padrão de todas as métricas, análise das tendências,
  combos degenerados (d=2 D-08; d=10/k=20 D-10), diagnóstico H3 (zeros de
  reid_sub em k=20) e ameaças à validade.
- `docs/dsweep_previa_garantia_dados.md` — snapshot histórico do estado
  intermediário do d-sweep; substituído por `results_dsweep.md` como
  documento canônico.

**S9 — dataset secundário Email-Enron (issues #122–#129, #139)**
- `src/loaders/download_enron.py` — downloader idempotente do Email-Enron (SNAP),
  com verificação SHA-256 e descompressão gzip.
- `src/loaders/enron.py` — loader do Email-Enron com simetrização OR
  (direcionado → não-direcionado; aresta `{u,v}` se houver e-mail em qualquer
  direção — D-11) e recorte da maior componente conexa.
- `experiments/run.py` — `load_dataset` estendido com o branch `enron`.
- `experiments/configs/he2009_enron_secondary.yml` — config do experimento
  secundário (d=1, sigma=0.5, s_max=4, k ∈ {2,5,10,20}, 3 sementes, pymetis).
- `src/attacks/subgraph.py` — caminho rápido por bucketing de WL-hash
  ([Shervashidze et al., 2011](https://www.jmlr.org/papers/v12/shervashidze11a.html); D-16),
  que torna o ataque por subgrafo *full* viável em grafos grandes (resolve D-15).
- `experiments/make_enron_table.py` — gerador de `docs/results_enron.md` a partir
  do log JSONL do Enron.
- `src/visualization/comparison.py` — painel comparativo normalizado Facebook ×
  Enron (DL-04); snapshot versionado em `docs/assets/comparison_fb_enron.{png,pdf,csv}`.
- `docs/results_enron.md` — relatório consolidado do experimento secundário:
  tabelas por k, comparativo Facebook × Enron e leitura por tendências.

**Entropia — métrica/ataque por entropia (D-17, issue #30; PRs #149, #150, #151)**
- `src/metrics/entropy.py` — métrica de privacidade por entropia (`entropy_metrics`):
  incerteza residual em bits (`H = log₂(n_r)`, modelo uniforme) reutilizando a
  partição de grupos de equivalência do pipeline He et al., além de grau de anonimato
  normalizado. Não reexecuta experimentos nem usa conhecimento de fundo sobre `G_orig`.
- `src/attacks/entropy.py` — ponteiro de referência cruzada que reexporta
  `entropy_metrics` como leitura adversarial da métrica (D-17), por analogia de
  interface com os demais ataques em `src/attacks/`.
- Fundamentação na literatura de entropia-como-anonimato
  ([Serjantov & Danezis, 2002](https://doi.org/10.1007/3-540-36467-6_4);
  [Díaz et al., 2002](https://doi.org/10.1007/3-540-36467-6_5)); detalhes em
  `docs/metrics_definitions.md`, `docs/algorithm_notes.md` §4.4 e
  [`docs/decision_log.md`](docs/decision_log.md) (D-17).

**S10 — consolidação documental e produção acadêmica (issues #140, #174, #175, #177)**
- [`docs/artifact_writing_checklist.md`](docs/artifact_writing_checklist.md) —
  fila *prospectiva* de verificações a confirmar/declarar antes de redigir cada
  seção dos artefatos finais (relatório + artigo); complementa, sem substituir,
  os documentos retrospectivos (`achados_divergencias.md`, `decision_log.md`,
  `limitations.md`). Itens `W-01..W-06` populados e resolvidos (#141).
- [`docs/mapa_estrutural.md`](docs/mapa_estrutural.md) — mapa de
  rastreabilidade A01–A06 → produto documental (#161).
- [`docs/relatorio_rastreabilidade.md`](docs/relatorio_rastreabilidade.md) e
  [`docs/relatorio_execucoes.md`](docs/relatorio_execucoes.md) —
  rastreabilidade pública da redação do relatório técnico (#174):
  matriz seção → fontes → `W-NN` → figuras e registro das 6 etapas S10-W1a..f
  (PRs #181–#187).
- [`docs/artigo_rastreabilidade.md`](docs/artigo_rastreabilidade.md) e
  [`docs/artigo_execucoes.md`](docs/artigo_execucoes.md) — rastreabilidade
  pública da redação do artigo (#175): matriz com mapa de compressão
  relatório → artigo (seção → insumo no relatório → fontes → figuras) e
  registro das 6 etapas S10-W2a..f (PRs #188–#197).
- `references/README.md` — catálogo público da bibliografia (14 entradas:
  arquivo, referência, DOI/link, fonte); PDFs em `/references/` não
  versionados (#177).
- `academic/` — textos do relatório e do artigo (conteúdo privado; só
  `academic/README.md` é versionado — ver §7).

**Enron d-sweep e baseline pymetis (issues #211, #214/#215)**
- `experiments/configs/he2009_enron_dsweep.yml` — config do d-sweep Enron
  (k ∈ {2,5,10,20} × d ∈ {2,5,10} × 3 sementes; pymetis obrigatório).
- `experiments/make_enron_dsweep_table.py` — gera `docs/results_enron_dsweep.md`
  a partir do log JSONL, com âncora d=1 do secundário (`--anchor-logs`).
- `experiments/configs/he2009_facebook_baseline_pymetis.yml` — reexecução do
  baseline Facebook com `allow_kl_fallback: false` (E1 / issue #211).
- `docs/results_enron_dsweep.md` — relatório consolidado d-sweep Enron: 48 runs,
  tabelas por k, tendências e grid de cobertura.
- `docs/assets/enron_dsweep_{series,facets}.{pdf,png}` — figuras canônicas do
  d-sweep Enron (layouts `series` e `facets`).
- `scripts/article_figures.py` — regenera as figuras do artigo (KDMiLe) a partir
  de dados congelados; tipografia 16 pt, linhas ~1,2 pt, export PDF vetorial.
  Opt-in `--bw` para preto-e-branco. Saída em `docs/assets/eng-*.{pdf,png}`.

**Scripts de replicação end-to-end (issue #184)**
- `scripts/replication/` — invólucros finos de linha de comando (Linux/macOS
  em `.sh`, Windows em `.ps1`) sobre um único driver Python
  ([`replicate.py`](scripts/replication/replicate.py)) que chama os pontos de
  entrada já existentes (`experiments.run`, `src.loaders.download`,
  `src.visualization.*`). Reproduz o pipeline canônico do §3 sem
  reimplementar lógica científica; wrappers Bash validados em Linux (Python 3.12),
  wrappers PowerShell por espelhamento (validação em Windows pendente).
  Etapas: `prepare_data` → `run_experiment` → `generate_results` (mais
  `check_environment`).
- [`scripts/replication/README.md`](scripts/replication/README.md) — roteiro de
  replicação via terminal, independente de IDE.

**Regras de projeto e histórico arquivado (`docs/`)**
- [`docs/regras_anonimizacao.md`](docs/regras_anonimizacao.md) — regras de
  anonimização (validação obrigatória de k-anonimato; escopo `src/anonymization/`).
- [`docs/regras_experimentos.md`](docs/regras_experimentos.md) — regras de
  experimentos e outputs (outputs regenerados de logs; escopo `experiments/`).
- [`docs/regras_sementes.md`](docs/regras_sementes.md) — regras de sementes
  aleatórias (sementes do YAML, nunca hardcoded; escopo `src/`, `experiments/`).
- [`docs/progress_archive.md`](docs/progress_archive.md) — histórico arquivado
  de sessões (migrado do `progress.md` na repaginação de 2026-06-27).

---

## 5. Resultados

> **Leitura-chave (achado B1).** No regime `d=1` (baseline mínimo — §5.1), os
> resultados rotulados como "He et al. *structure-aware*" equivalem a
> **k-anonimato de grau**: com `d=1` a estrutura local de cada nó reduz-se ao seu
> próprio grau, e o isomorfismo de vizinhança degenera em igualdade de grau. A
> propriedade *structure-aware* propriamente dita só é exercida no **d-sweep**
> (`d ∈ {5, 10}` — §5.2). **O contraste `d=1` vs. `d ∈ {5, 10}` é a evidência
> empírica de que o módulo afere privacidade estrutural — e deve ser lido como
> tal, não como detalhe de configuração.** Ver D-02 em
> [`docs/decision_log.md`](docs/decision_log.md); `algorithm_notes.md` §5.3, §6.5,
> §9.1; `limitations.md` §1.3.

### 5.1 Baseline — `d=1` (âncora)

> ⚠️ **DEPRECATED (motor KL) — não usar como referência canônica.** A tabela
> abaixo vem do run **Kernighan-Lin** original (issue #23), **substituído** pelo
> run **pymetis** (E1 / issue #211 / D-19) como dado canônico do artigo. Os
> números KL ficam apenas como histórico: o `rr_subgrafo` k=2 de `0.791`
> (gap ~30×) foi superado por `0.1454` (gap ~6×) sob pymetis. Dados canônicos em
> [`docs/results_baseline.md`](docs/results_baseline.md) §pymetis; ver
> [D-19](docs/decision_log.md).

**Dataset:** Facebook Ego-Net 3437 (n=532, m=4812). **Parâmetros:** He et al.
(2009), `d=1`, `sigma=0.5`, `k ∈ {2, 5, 10, 20}`, 3 sementes (42, 1337, 2718).
**Ataques:** grau e subgrafo 1-hop (timeout 60 s). Valores: médias sobre sementes.

| k | Veredito | coverage_fraction | rr_grau | rr_subgrafo | KS-D | clustering_var |
|---|---|---|---|---|---|---|
| 2 | SUCCESS_FULL | 1.0000 | 0.026 | 0.791 | 0.000 | 0.000 |
| 5 | SUCCESS_PARTIAL | 0.9962 | 0.008 | 0.406 | 0.048 | 0.067 |
| 10 | SUCCESS_PARTIAL | 0.9962 | 0.023 | 0.140 | 0.236 | 0.158 |
| 20 | SUCCESS_PARTIAL | 0.9774 | 0.099 | 0.000 | 0.649 | 0.090 |

<details>
<summary>Legenda das colunas</summary>

> `rr_grau` e `rr_subgrafo` são taxas de acerto contra rótulos internos de nós no experimento fechado — não identificação de pessoas reais.

| Coluna | Significado |
|---|---|
| `k` | Parâmetro de k-anonimato configurado na anonimização He et al. (2009). Define o tamanho mínimo dos grupos de equivalência estrutural. Valores testados: `{2, 5, 10, 20}` — do mais fraco ao mais forte. |
| `Veredito` | Resultado da auditoria do verificador independente (`validation.py`). `SUCCESS_FULL` = cobertura total (todos os nós em grupos ≥ k). `SUCCESS_PARTIAL` = cobertura ≥ 0.9 com nós residuais atribuíveis ao grupo incompleto estrutural (D-06). |
| `coverage_fraction` | Fração dos nós do grafo anonimizado `G'` em grupos de equivalência com tamanho ≥ k. `1.0` = cobertura total; valores < `1.0` indicam nós residuais do grupo incompleto final (D-06 — aceitável). |
| `rr_grau` | Taxa de reidentificação por grau: `N_correto / N_total` usando apenas a assinatura de grau do nó (`tolerance=0`). Modelo adversarial mais fraco — linha de base; análogo ao k-degree anonymity de [Liu & Terzi (2008)](https://doi.org/10.1145/1376616.1376629). |
| `rr_subgrafo` | Taxa de reidentificação por subgrafo: `N_correto / N_total` por isomorfismo de vizinhança 1-hop (ataque de vizinhança na linha de [Zhou & Pei, 2008](https://doi.org/10.1109/ICDE.2008.4497459); VF2, `timeout=60 s`). Modelo mais próximo do adversarial de He et al. Cota teórica: `≤ 1/k` sob k-anonimato pleno. |
| `KS-D` | Estatística D do KS-test entre distribuições de grau de `G` e `G'`. `0.0` = idênticas (utilidade máxima); `1.0` = completamente distintas. |
| `clustering_var` | Variação relativa do clustering médio: `|CC(G') − CC(G)| / CC(G)`. `0.0` = clustering totalmente preservado. |

Definições operacionais formais em [`docs/metrics_definitions.md`](docs/metrics_definitions.md) e [`docs/data_dictionary.md`](docs/data_dictionary.md) §2–3.
</details>

Análise completa e tabela bruta em [`docs/results_baseline.md`](docs/results_baseline.md).

> **Nota do motor (D-19).** A tabela acima usa o backend KL (fallback D-04 ativo, por
> ausência de `pymetis` no ambiente original). A reexecução E1 com pymetis exclusivo
> (config `he2009_facebook_baseline_pymetis.yml`) mostra que o motor afeta os resultados
> mesmo em `d=1`: `rr_subgrafo` k=2 cai de 0,7914 → 0,1454 (gap ~6× vs. ~30× no KL);
> k=10/20 retorna `FAILURE_LOW_COVERAGE` (86,5% de cobertura). O run **pymetis** é a
> referência canônica do artigo, inclusive no comparativo com o Enron (que também usa
> pymetis); a tabela KL acima fica apenas como histórico. Os números pymetis e o
> histórico KL estão em `docs/results_baseline.md` §pymetis. Ver D-19 em
> [`docs/decision_log.md`](docs/decision_log.md).

### 5.2 d-sweep — `d ∈ {1, 2, 5, 10}` (48 runs, backend pymetis)

Varredura completa do grid k × d. Valores `d=1` replicam o baseline com novo
timeout (120 s/nó) e servem de âncora de comparação. **`d=5` é o valor primário**
para análise structure-aware. `d=2` é degenerate para esta ego-rede (D-08) e
`d=10/k=20` é combo deliberadamente extremo (D-10) — ambos documentados, não
excluídos.

**Coluna `d=5` — médias ± dp sobre 3 sementes:**

| k | coverage_fraction | rr_subgrafo | rr_grau | KS-D | clustering_var | veredito |
|---|---|---|---|---|---|---|
| 2 | 0.989 | 0.211 ± 0.016 | 0.036 ± 0.011 | 0.031 ± 0.003 | 0.031 ± 0.009 | SUCCESS_PARTIAL |
| 5 | 0.949 | 0.056 ± 0.005 | 0.012 ± 0.004 | 0.229 ± 0.028 | 0.210 ± 0.020 | SUCCESS_PARTIAL |
| 10 | 0.846 | 0.015 ± 0.015 | 0.219 ± 0.116 | 0.745 ± 0.029 | 0.043 ± 0.027 | ⚠️ FAILURE_LOW_COVERAGE |
| 20 | 0.752 | 0.000 ± 0.000 | 0.055 ± 0.000 | 0.927 ± 0.000 | 0.403 ± 0.007 | ⚠️ FAILURE_LOW_COVERAGE |

<details>
<summary>Legenda das colunas</summary>

> Colunas com formato `média ± dp` reportam média e desvio-padrão sobre as 3 sementes (42, 1337, 2718). `coverage_fraction` não tem desvio-padrão — calculada sobre a estrutura do grafo, não sensível a semente.
>
> `rr_grau` e `rr_subgrafo` são taxas de acerto contra rótulos internos de nós no experimento fechado — não identificação de pessoas reais.

| Coluna | Significado |
|---|---|
| `k` | Parâmetro de k-anonimato (idêntico à tabela baseline). |
| `coverage_fraction` | Fração de nós cobertos por grupos de equivalência com tamanho ≥ k (idêntico à tabela baseline, sem variação por semente). |
| `rr_subgrafo` | Taxa de reidentificação por subgrafo — `média ± dp` sobre 3 sementes. `timeout=120 s/nó` (elevado em relação ao baseline para acomodar grafos mais densos com `d > 1`). |
| `rr_grau` | Taxa de reidentificação por grau — `média ± dp` sobre 3 sementes. |
| `KS-D` | Estatística KS — `média ± dp` sobre 3 sementes. |
| `clustering_var` | Variação do clustering — `média ± dp` sobre 3 sementes. |
| `veredito` | `SUCCESS_PARTIAL` = k-anonimato satisfeito com nós residuais aceitáveis. `⚠️ FAILURE_LOW_COVERAGE` = `coverage_fraction < 0.9` — combinação k×d excessivamente restritiva para esta ego-rede. **Este veredito não aparece no baseline `d=1`** — é específico de configurações com `d > 1`. |

Definições operacionais formais em [`docs/metrics_definitions.md`](docs/metrics_definitions.md) e [`docs/data_dictionary.md`](docs/data_dictionary.md) §2–5.
</details>

**Achados principais:**

- **Tendências opostas dos ataques em k.** `rr_subgrafo` cai com k (de ~0.14–0.21
  em k=2 para ~0.00–0.04 em k=20): grupos maiores criam mais candidatos
  indistinguíveis. `rr_grau` sobe com k (de ~0.02–0.04 em k=2 para ~0.05–0.36
  em k=20): a anonimização para k alto distorce fortemente a distribuição de
  graus (KS-D → 0.75–0.93), criando assinaturas mais singulares. Aumentar `k`
  **desloca** o vetor de ataque mais eficaz — não garante melhora monotônica de
  privacidade.
- **Zeros de `rr_subgrafo` em k=20 são genuínos** (diagnóstico #93 / DL-02).
  Hipótese de timeout mascarando zeros (H3) descartada: nenhum `verdict=ERROR`
  nos 48 runs do log pré-DL-02, provando que nenhuma chamada VF2 atingiu os
  120 s. Os zeros refletem ausência de correspondência única em `G'` sob grupos
  de equivalência grandes (EGS ≈ k·d).
- **Nota de comparabilidade de logs (DL-02).** Em logs **pós-PR #97**, a
  semântica do sentinela de timeout muda: `TimeoutError` é capturado por nó e
  acumulado em `subgraph_timeout_count`; `verdict=ERROR` deixa de ser prova de
  timeout. Comparações cruzadas entre logs de épocas diferentes devem verificar
  o campo `subgraph_timeout_count`, não a ausência de `verdict=ERROR`. Ver
  [`docs/decision_log.md`](docs/decision_log.md) (DL-02) e
  [`docs/results_dsweep.md`](docs/results_dsweep.md) §5.7.

Matriz completa k × d (todas as métricas, combos degenerados, ameaças à
validade) em [`docs/results_dsweep.md`](docs/results_dsweep.md). Gráficos
d-aware em `results/plots/` (não versionados; regeneráveis — ver §3.3).

### 5.3 Email-Enron — dataset secundário (`d=1`)

**Dataset:** Email-Enron (SNAP), projeção não-direcionada por simetrização OR
(D-11), maior componente conexa (n=33.696, m=180.811). **Parâmetros:** He et al.
(2009), `d=1`, `sigma=0.5`, `k ∈ {2, 5, 10, 20}`, 3 sementes. **Ataques:** grau e
subgrafo 1-hop *full* (bucketing de WL-hash, D-16; `subgraph_timeout_count=0`).
Backend pymetis em 12/12 runs. Valores: médias sobre sementes.

| k | Veredito | coverage_fraction | rr_grau | rr_subgrafo | KS-D | clustering_var |
|---|---|---|---|---|---|---|
| 2 | SUCCESS_PARTIAL | 0.9999 | 0.0033 | 0.1241 | 0.0382 | 0.0170 |
| 5 | SUCCESS_PARTIAL | 0.9994 | 0.0023 | 0.1024 | 0.0273 | 0.0514 |
| 10 | SUCCESS_PARTIAL | 0.9983 | 0.0027 | 0.0787 | 0.0387 | 0.0609 |
| 20 | SUCCESS_PARTIAL | 0.9960 | 0.0019 | 0.0569 | 0.1303 | 0.0929 |

<details>
<summary>Legenda das colunas</summary>

> `rr_grau` e `rr_subgrafo` são taxas de acerto contra rótulos internos de nós no experimento fechado — não identificação de pessoas reais. Colunas idênticas às da tabela baseline (§5.1); definições em [`docs/data_dictionary.md`](docs/data_dictionary.md) §1.1–3.

</details>

**Leitura.** As magnitudes Facebook × Enron **não são diretamente comparáveis**
(escala ~63×, densidade, origem direcionada/OR e motor de partição não-pareado —
KL no baseline, pymetis aqui); a leitura conjunta deve focar **tendências**, não
níveis. Tendências robustas em ambas as redes: o ataque por subgrafo domina o de
grau (~40× em k=2 no Enron) e o `rr_subgrafo` cai monotonicamente com k. Como
`d=1` afere k-anonimato **de grau** e não a estrutura 1-hop (achado B1), a cota
`rr_subgrafo ≤ 1/k` **pode ser violada** em k alto — p.ex. k=20 (0,057 > 0,050),
o que é esperado, não um bug.

Análise completa, tabela bruta por semente, comparativo e painel normalizado em
[`docs/results_enron.md`](docs/results_enron.md).

### 5.4 Enron d-sweep — `d ∈ {1, 2, 5, 10}` (48 runs, backend pymetis)

**Dataset:** Email-Enron (SNAP), projeção OR/D-11, LCC (n=33.696, m=180.811).
**Parâmetros:** He et al. (2009), `sigma=0.5`, `k ∈ {2, 5, 10, 20}`,
`d ∈ {1, 2, 5, 10}`, 3 sementes. **Âncora d=1:** logs do experimento secundário
(`he2009_enron_secondary.yml`). Backend pymetis em 48/48 runs.

**Coluna `d=5` — médias ± dp sobre 3 sementes:**

| k | coverage_fraction | rr_subgrafo | rr_grau | KS-D | clustering_var | veredito |
|---|---|---|---|---|---|---|
| 2 | 0.9997 | 0.080±0.001 | 0.004±0.000 | 0.069±0.001 | 0.018±0.002 | SUCCESS_PARTIAL |
| 5 | 0.9992 | 0.049±0.000 | 0.002±0.000 | 0.045±0.001 | 0.124±0.002 | SUCCESS_PARTIAL |
| 10 | 0.9983 | 0.035±0.000 | 0.002±0.000 | 0.052±0.002 | 0.148±0.004 | SUCCESS_PARTIAL |
| 20 | 0.9954 | 0.027±0.001 | 0.002±0.000 | 0.184±0.003 | 0.148±0.003 | SUCCESS_PARTIAL |

**Achados principais:**

- **Nenhum `FAILURE_LOW_COVERAGE` em 48 runs.** Contraste direto com o Facebook d-sweep
  (§5.2), onde `d ∈ {5, 10}` provoca falhas em k≥10. A escala do Enron (n=33.696) acomoda
  grupos de equivalência grandes sem esgotamento topológico.
- **`rr_subgrafo` cai monotonicamente com k e com d.** Cada incremento de d reduz
  a taxa ~20–40% (k=2: 0,124 → 0,098 → 0,080 → 0,053); padrão uniforme em todos os k,
  sem inversão — contraste com o Facebook, onde `rr_grau` sobe com k.
- **`rr_grau` estável e muito baixo (~0,002–0,004).** Não cresce com k como no Facebook
  (0,099 em k=20), pois o Enron denso não distorce graus de forma singular.
- **EGS ≈ k·d** confirmado: k=10 d=10 → EGS ≈ 99,4; k=20 d=10 → EGS ≈ 198,2.
- **B1 generaliza para o d-sweep Enron:** `rr_subgrafo ≫ rr_grau` em todo o grid —
  a estrutura 1-hop é o vetor adversarial dominante também em escala real.

Matriz completa k × d (todas as métricas, tendências) em
[`docs/results_enron_dsweep.md`](docs/results_enron_dsweep.md). Gráficos canônicos
em `docs/assets/enron_dsweep_{series,facets}.{pdf,png}`.

---

## 6. Entregáveis

Dois níveis perseguidos, com linha firme entre **Mínimo** e **Desejável**. Status
consolidado em [`docs/entregaveis.md`](docs/entregaveis.md).

- **Mínimo defensável (✅ concluído).** Pipeline funcional sobre Facebook Ego-Nets
  aplicando [He et al. (2009)](https://doi.org/10.1109/WI-IAT.2009.108) com `k ∈ {2, 5, 10, 20}`; ataques por grau e por
  subgrafos; quatro métricas; mínimo de 3 sementes por configuração; gráfico
  privacidade-vs-utilidade com barras de erro; repositório versionado com README
  operacional e configuração reproduzível.
- **Desejável (✅ concluído).** Execução adicional sobre Email-Enron ✅ concluída no
  S9 (dataset secundário, simetrização OR/D-11, comparativo Facebook × Enron); e
  métrica/ataque por entropia ✅ concluída (D-17, classificada como métrica de
  privacidade; [#30](https://github.com/chrisjulio/moduloreidentificacao/issues/30)
  fechada).

- **Produção acadêmica (✅ concluída).** Relatório técnico
  ([#174](https://github.com/chrisjulio/moduloreidentificacao/issues/174)) e
  artigo ([#175](https://github.com/chrisjulio/moduloreidentificacao/issues/175))
  redigidos e revisados na fase S10-W (ver §4); o **artigo foi aceito na KDMiLe
  2026** (18/08/2026 — ver §4). Textos em `academic/`
  (privados); processo de produção rastreável publicamente em `docs/`.

O Mínimo é entregável defensável em si; o Desejável agrega validade externa e uma
métrica de privacidade adicional; a produção acadêmica consolida ambos em
documentos de circulação restrita.

---

## 7. Estrutura do repositório

```
/data/
  /raw/                      # datasets originais (não versionados; baixados por script)
  /processed/                # datasets após pré-processamento
/src/
  /anonymization/            # He et al. (2009) [implementado]; backend de partição (pymetis/KL)
  /attacks/                  # ataques por grau, subgrafos e entropia (ponteiro D-17)
  /metrics/                  # cálculo das cinco métricas (inclui entropia)
  /loaders/                  # carregadores Facebook Ego-Nets e Email-Enron + scripts de download
  /visualization/            # gráfico privacy-vs-utility, tabelas CSV e comparativo FB × Enron
/experiments/
  /configs/                  # arquivos de configuração (YAML): baseline, baseline pymetis, full, d-sweep Facebook, d-sweep Enron (+ probe), diagnóstico k=20, k-sweep (k2/k10/k20), validação, Enron secundário
  /logs/                     # logs estruturados JSONL das execuções (não versionados)
  run.py                     # runner orquestrador CLI
  run_k_sweep.py             # k-sweep k ∈ {2,5,10,20} (issue #17)
  run_validacao_k_anonimato.py  # validação k-anonimato marco 21/05 (issue #16)
  make_baseline_table.py     # gera docs/results_baseline.md a partir do log do baseline
  make_enron_table.py        # gera docs/results_enron.md a partir do log do Enron
  make_enron_dsweep_table.py # gera docs/results_enron_dsweep.md (d-sweep Enron, âncora d=1 via --anchor-logs)
/results/
  /tables/                   # tabelas em CSV (não versionadas; regeneráveis)
  /plots/                    # gráficos em PDF/PNG (não versionados; regeneráveis)
/tests/                      # suíte de testes (espelha a estrutura de src/)
/scripts/                    # utilitários: setup de ambiente (Conda/Windows, VS Code), medição de ego-nets, figuras do artigo e replicação end-to-end
  article_figures.py         # regenera figuras do artigo (KDMiLe) com tipografia dedicada; opt-in --bw
  measure_egonets.py         # mede todas as ego-redes Facebook e seleciona a mediana (pré-processamento)
  setup-dev.ps1              # setup de ambiente de desenvolvimento (Windows/PowerShell)
  setup_conda_windows.ps1   # ambiente Conda no Windows (caminho alternativo com METIS)
  /replication/              # invólucros de linha de comando para replicação end-to-end (issue #184)
    replicate.py             # driver único que chama os pontos de entrada existentes
    prepare_data.{sh,ps1}    # wrapper: download do dataset
    run_experiment.{sh,ps1}  # wrapper: execução do experimento
    generate_results.{sh,ps1} # wrapper: geração de gráficos e tabelas
    check_environment.{sh,ps1} # wrapper: verificação do ambiente
/bugs/                       # registro acumulativo de bugs (execução + explicação + decisão)
/academic/                   # documentos acadêmicos (relatório técnico, artigo) — conteúdo NÃO versionado; só o README.md da pasta é público (ver academic/README.md)
/references/                 # bibliografia CITADA (§12 + refs de método); fecha citação↔lista; PDFs não versionados; catálogo público em references/README.md
/publications/               # leitura de contexto/horizonte da tese, NÃO citada como referência direta; PDFs não versionados; catálogo público em publications/README.md
/docs/
  scope.md                   # escopo, não-escopo e condições de contorno ética
  algorithm_notes.md         # notas sobre a implementação de He et al. (inclui k-sweep e d>1)
  metrics_definitions.md     # definições operacionais das métricas
  data_dictionary.md         # dicionário de parâmetros, datasets (§1.1) e métricas
  decision_log.md            # registro formal de decisões técnicas (DL-01 a DL-07, D-04 a D-19)
  achados_divergencias.md    # síntese de divergências proposto × executado (insumo para os artefatos acadêmicos)
  artifact_writing_checklist.md  # fila prospectiva de verificações pré-redação dos artefatos (S10)
  mapa_estrutural.md         # mapa de rastreabilidade A01–A06 → produto documental (S10)
  relatorio_rastreabilidade.md  # matriz pública de rastreabilidade do relatório técnico (#174)
  relatorio_execucoes.md     # registro das 6 etapas de redação do relatório (S10-W1a..f)
  artigo_rastreabilidade.md  # matriz pública de rastreabilidade do artigo (#175), com mapa de compressão relatório → artigo
  artigo_execucoes.md        # registro das 6 etapas de redação do artigo (S10-W2a..f)
  progress.md                # log de progresso sessão a sessão
  validacao_k_anonimato.md   # resultados consolidados da validação empírica de k-anonimato
  results_baseline.md        # tabela bruta + agregações do experimento baseline (d=1)
  results_dsweep.md          # relatório consolidado do d-sweep — matriz k×d, análise, ameaças
  results_enron.md           # relatório do dataset secundário Email-Enron + comparativo FB × Enron
  results_enron_dsweep.md    # relatório d-sweep Enron: 48 runs k×d, tendências e grid de cobertura (issue #214)
  dsweep_previa_garantia_dados.md  # snapshot histórico intermediário do d-sweep (não canônico)
  milestones_moduloreidentificacao.md  # acompanhamento de issues por milestone
  pipeline.md                # documentação técnica do pipeline com diagramas Mermaid
  limitations.md             # limitações metodológicas (§1.3 parcialmente resolvida)
  reproducibility.md         # guia de reprodução end-to-end
  preprocessing_decision.md  # decisões de pré-processamento dos datasets
  entregaveis.md             # entregáveis consolidados por nível
  regras_anonimizacao.md     # regras de projeto — anonimização (validação de k-anonimato)
  regras_experimentos.md    # regras de projeto — experimentos e outputs (outputs vêm de logs)
  regras_sementes.md        # regras de projeto — sementes aleatórias (sementes do YAML)
  progress_archive.md        # histórico arquivado de sessões (migrado do progress.md na repaginação de 2026-06-27)
  assets/                    # snapshots versionados: comparison_fb_enron.{png,pdf,csv}; enron_dsweep_{series,facets}.{pdf,png}; eng-*.{pdf,png}
  img/                       # figuras versionadas (fluxogramas de reprodutibilidade)
README.md                    # este arquivo — visão operacional canônica
CLAUDE.md                    # instruções de desenvolvimento para sessões de agente
WORKFLOW.md                  # protocolo de orquestração entre interfaces de trabalho
windows_pymetis.md           # ajustes Windows: ambiente Conda e backend pymetis
pyproject.toml               # metadados do projeto + configuração de ruff e pytest
requirements.txt             # dependências de produção
requirements-dev.txt         # dependências de desenvolvimento (lint, testes)
config_example.yml           # modelo de configuração de experimento
environment.yml              # ambiente Conda (caminho alternativo no Windows, com METIS)
.pre-commit-config.yaml      # hooks de pre-commit (ruff)
.gitattributes               # atributos do Git (normalização de fim de linha)
LICENSE                      # licença do repositório (MIT)
CITATION.cff                 # metadados de citação (widget "Cite this repository"; concept DOI Zenodo pendente)
.zenodo.json                 # metadados do depósito Zenodo (autor, título, licença, keywords)
issues.json                  # snapshot dos issues do repositório (exportado para consulta offline; não editável manualmente)
```

> **Duas prateleiras bibliográficas (papéis distintos).** `references/` guarda o
> que é **citado** — a §12 e as refs de método, a espinha que fecha
> citação↔lista. `publications/` guarda **leitura de contexto/horizonte** da
> tese, **não citada** como referência direta. Regra: *citou → `references/`; é
> horizonte → `publications/`*; uma obra é **promovida** de uma para a outra,
> nunca duplicada. Detalhe e fronteira recíproca nos READMEs de cada pasta.

A organização foi pensada para permitir migração futura para o repositório do
framework integrado da tese (EpiCNet) sem refatoração estrutural significativa.
A integração, quando ocorrer, deve dar-se apenas por interfaces explícitas e
schemas documentados — o módulo permanece arquiteturalmente independente.

---

## 8. Limitações e ameaças à validade

Registro completo e categorizado em [`docs/limitations.md`](docs/limitations.md).
Em resumo:

- **Validade interna.** Aproximações na implementação de [He et al. (2009)](https://doi.org/10.1109/WI-IAT.2009.108): FSM
  simplificado, fallback de particionamento (D-04), grupos incompletos residuais
  aceitáveis sob D-06, e custo/timeout do ataque por subgrafo.
- **Validade externa.** Baseline (`d=1`) restrito a uma ego-rede específica; o
  d-sweep (`d ∈ {1,2,5,10}`) resolve parcialmente a limitação §1.3 mas ainda
  opera sobre a mesma ego-rede 3437. O dataset secundário **Email-Enron** (S9)
  amplia a validade externa para fora da topologia de ego-rede (n=33.696), mas o
  comparativo cruza motores de partição não-pareados (KL × pymetis, baixa
  magnitude — C2). Sem redes temporais e sem dados sintéticos nesta fase.
- **Validade de construção.** A "reidentificação" medida é acerto contra rótulos
  internos de nós, não identificação de pessoas — ao contrário da de-anonimização
  real de datasets ([Backstrom et al., 2007](https://doi.org/10.1145/1242572.1242598);
  [Narayanan & Shmatikov, 2008](https://doi.org/10.1109/SP.2008.33)) e da
  de-anonimização estrutural de redes sociais por grafo auxiliar
  ([Narayanan & Shmatikov, 2009](https://doi.org/10.1109/SP.2009.22)); similaridade
  estrutural não é identidade.
- **Validade ética.** O módulo opera apenas com datasets públicos desidentificados,
  em ciclo experimental fechado, sem cruzamento com bases pessoais externas e com
  saídas agregadas.

O baseline é **estático**: generalizações para redes temporais ou sintéticas
exigem novo experimento e pertencem à Fase 2 da tese.

---

## 9. Premissas

- **Linguagem.** Python 3.11+. NetworkX como padrão da área; alternativas
  (igraph, graph-tool) são aceitáveis mas exigem justificativa.
- **Hardware.** Razoável; sem requisito de GPU.
- **Datasets.** Públicos via SNAP, desidentificados pela fonte; uso dentro das
  condições de licença e de propósito acadêmico.

---

## 10. O que este módulo não faz

- Não decide o mecanismo de privacidade do framework integrado da tese — produz
  medições que orientarão essa deliberação metodológica.
- Não estende a anonimização para o contexto temporal (Fase 2 da tese).
- Não implementa o gerador de redes sintéticas.
- Não pretende contribuição original de pesquisa em privacidade — é instrumento
  de validação empírica.
- Não ingere dados de redes sociais "vivas", de produção ou vazados; não realiza
  cruzamento com bases pessoais externas; não tenta identificar pessoas reais.

---

## 11. Licença e uso de dados

A licença do código está no arquivo [`LICENSE`](LICENSE).

O uso de dados públicos desidentificados (Facebook Ego-Nets, SNAP) dispensa
aprovação de Comitê de Ética em Pesquisa nos termos da Resolução CNS 510/2016
(Art. 1º, §único, III). O enquadramento ético completo está registrado em
[`docs/scope.md`](docs/scope.md) §7.

---


> **Usuários Windows:** para instalar `pymetis` via Conda e configurar o VS Code,
> consulte [`windows_pymetis.md`](windows_pymetis.md).

---

## 12. Referências
[1] [BACKSTROM, L.; DWORK, C.; KLEINBERG, J.](https://doi.org/10.1145/1242572.1242598) Wherefore art thou R3579X? Anonymized social networks, hidden patterns, and structural steganography. In: *Proceedings of the 16th International Conference on World Wide Web (WWW 2007)*. New York: ACM, 2007. p. 181–190.

[2] [BRITO, F. T.; MACHADO, J. C.](https://sol.sbc.org.br/index.php/sbbd_estendido/article/view/30791) Differentially private release of count-weighted graphs. In: *Anais Estendidos do XXXIX Simpósio Brasileiro de Bancos de Dados (SBBD 2024)*. Porto Alegre: SBC, 2024. p. 183–189.

[3] [CORDELLA, L. P.; FOGGIA, P.; SANSONE, C.; VENTO, M.](https://doi.org/10.1109/TPAMI.2004.75) A (sub)graph isomorphism algorithm for matching large graphs. *IEEE Transactions on Pattern Analysis and Machine Intelligence*, v. 26, n. 10, p. 1367–1372, 2004.

[4] [DÍAZ, C.; SEYS, S.; CLAESSENS, J.; PRENEEL, B.](https://doi.org/10.1007/3-540-36467-6_5) Towards measuring anonymity. In: *Privacy Enhancing Technologies (PET 2002)*. Berlin: Springer, 2003. p. 54–68. (Lecture Notes in Computer Science, v. 2482).

[5] [HAO, Y.; LI, L.; CHANG, L.; GU, T.](https://doi.org/10.1007/s11704-023-2759-8) MLDA: a multi-level k-degree anonymity scheme on directed social network graphs. *Frontiers of Computer Science*, v. 18, n. 2, art. 182814, 2024.

[6] [HE, X. et al.](https://doi.org/10.1109/WI-IAT.2009.108) Preserving privacy in social networks: A structure-aware approach. In: *IEEE/WIC/ACM International Joint Conference on Web Intelligence and Intelligent Agent Technology (WI-IAT 2009)*. [S. l.]: IEEE, 2009. p. 647–654.

[7] [KARYPIS, G.; KUMAR, V.](https://doi.org/10.1137/S1064827595287997) A fast and high quality multilevel scheme for partitioning irregular graphs. *SIAM Journal on Scientific Computing*, v. 20, n. 1, p. 359–392, 1998.

[8] [LESKOVEC, J.; MCAULEY, J. J.](https://dl.acm.org/doi/10.5555/2999134.2999195) Learning to discover social circles in ego networks. In: *Advances in Neural Information Processing Systems (NIPS 2012)*. [S. l.]: Curran Associates, 2012. p. 539–547.

[9] [LIU, K.; TERZI, E.](https://doi.org/10.1145/1376616.1376629) Towards identity anonymization on graphs. In: *Proceedings of the 2008 ACM SIGMOD International Conference on Management of Data (SIGMOD 2008)*. New York: ACM, 2008. p. 93–106.

[10] [MENDONÇA, A. L. C.; BRITO, F. T.; MACHADO, J. C.](https://sol.sbc.org.br/index.php/sbbd_estendido/article/view/25632) Privacy-preserving techniques for social network analysis. In: *Anais Estendidos do XXXVIII Simpósio Brasileiro de Bancos de Dados (SBBD 2023)*. Porto Alegre: SBC, 2023. p. 174–178.

[11] [MUELLER, T. T.; USYNIN, D.; PAETZOLD, J. C.; RUECKERT, D.; KAISSIS, G.](https://arxiv.org/abs/2203.09205) SoK: Differential privacy on graph-structured data. *arXiv preprint* arXiv:2203.09205, 2022.

[12] [NARAYANAN, A.; SHMATIKOV, V.](https://doi.org/10.1109/SP.2008.33) Robust de-anonymization of large sparse datasets. In: *IEEE Symposium on Security and Privacy (S&P 2008)*. [S. l.]: IEEE, 2008. p. 111–125.

[13] [NARAYANAN, A.; SHMATIKOV, V.](https://doi.org/10.1109/SP.2009.22) De-anonymizing social networks. In: *2009 30th IEEE Symposium on Security and Privacy (S&P 2009)*. [S. l.]: IEEE, 2009. p. 173–187.

[14] [NETTLETON, D. F.; SALAS, J.](https://doi.org/10.1016/j.eswa.2016.02.004) A data driven anonymization system for information rich online social network graphs. *Expert Systems with Applications*, v. 55, p. 87–105, 2016.

[15] [SERJANTOV, A.; DANEZIS, G.](https://doi.org/10.1007/3-540-36467-6_4) Towards an information theoretic metric for anonymity. In: *Privacy Enhancing Technologies (PET 2002)*. Berlin: Springer, 2003. p. 41–53. (Lecture Notes in Computer Science, v. 2482).

[16] [SHERVASHIDZE, N.; SCHWEITZER, P.; VAN LEEUWEN, E. J.; MEHLHORN, K.; BORGWARDT, K. M.](https://www.jmlr.org/papers/v12/shervashidze11a.html) Weisfeiler-Lehman graph kernels. *Journal of Machine Learning Research*, v. 12, p. 2539–2561, 2011.

[17] [SWEENEY, L.](https://doi.org/10.1142/S0218488502001648) k-anonymity: A model for protecting privacy. *International Journal of Uncertainty, Fuzziness and Knowledge-Based Systems*, v. 10, n. 5, p. 557–570, 2002.

[18] [WANG, H.; YANG, W.; MAN, D.; WANG, W.; LV, J.](https://doi.org/10.1109/TDSC.2023.3242009) Anchor link prediction for privacy leakage via de-anonymization in multiple social networks. *IEEE Transactions on Dependable and Secure Computing*, v. 20, n. 6, p. 5197–5213, 2023.

[19] [WÖRLEIN, M. et al.](https://doi.org/10.1007/11564126_39) A quantitative comparison of the subgraph miners MoFa, gSpan, FFSM, and Gaston. In: *Knowledge Discovery in Databases: PKDD 2005*. Berlin: Springer, 2005. p. 392–403. (Lecture Notes in Computer Science, v. 3721).

[20] [YUAN, Q.; ZHANG, Z.; DU, L.; CHEN, M.; CHENG, P.; SUN, M.](https://www.usenix.org/conference/usenixsecurity23/presentation/yuan-quan) PrivGraph: Differentially private graph data publication by exploiting community information. In: *Proceedings of the 32nd USENIX Security Symposium (USENIX Security 2023)*. [S. l.]: USENIX Association, 2023. p. 3241–3258.

[21] [ZHOU, B.; PEI, J.](https://doi.org/10.1109/ICDE.2008.4497459) Preserving privacy in social networks against neighborhood attacks. In: *2008 IEEE 24th International Conference on Data Engineering (ICDE 2008)*. [S. l.]: IEEE, 2008. p. 506–515.

---

- Documentação interna do projeto (não pública): artigo decisório da tese
  (Seções 4.3 e 7) e proposta original.

---

*Repositório associado à tese de doutorado em geração de redes sociais sintéticas
— PPGInf/UFPR.*
