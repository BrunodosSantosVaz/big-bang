# Regras puras da esteira

Funcionalidade `BB-F-019` · requisito `RF-BB-019` · versão documentada **2.0.1** · código `9c73feb3e357a1216011eaf64bf4b5d944827087`.

## Finalidade

Calcular prontidão, branches, revisão, SemVer, changelog, matriz e nomes de artefatos sem executar deploy.

## Atores

Pessoa responsável pelo projeto, IA com posse confirmada e automações explicitamente autorizadas.

## Pré-condições

Repositório e raiz corretos, versão instalada e configuração compatível. Para operações de escrita, exige-se autorização vigente, branch adequada e acesso ao recurso envolvido; consultas não conferem permissão adicional.

## Fluxo principal

Interpretar campos de issues e títulos de PR; aplicar as invariantes do modelo; retornar decisões que os scripts orquestram.

## Validações

Mudança incompatível, feat e manutenção determinam versões; promoção remove rc do nome mantendo os bytes; caminhos sensíveis exigem revisão.

## Alternativas e erros

Entrada fora do padrão, dependência pendente ou release mal classificada impede prosseguimento.

## Permissões

Leitura usa permissões mínimas do repositório. Operações locais respeitam a posse e worktree; escrita no GitHub exige acesso explícito. Esta funcionalidade não concede novas permissões a visitantes nem substitui decisões exigidas pelo fluxo.

## Resultados

Resultado esperado: Calcular prontidão, branches, revisão, SemVer, changelog, matriz e nomes de artefatos sem executar deploy. O retorno e os arquivos afetados são conferidos pelos cenários rastreados abaixo; falha impede considerar a operação concluída.

## Referência da implementação

Os símbolos abaixo compõem o inventário real do módulo, incluindo auxiliares internos; não representam APIs públicas independentes.

### pipeline.py

[Implementação revisada](https://github.com/BrunodosSantosVaz/big-bang/blob/9c73feb3e357a1216011eaf64bf4b5d944827087/.bigbang/bb/pipeline.py).

| Símbolo | Linha |
| --- | --- |
| `sections` | 44 |
| `form_label_changes` | 55 |
| `severity_label` | 84 |
| `dependencies` | 89 |
| `planned_tasks` | 93 |
| `acceptance_criteria` | 110 |
| `readiness_problems` | 118 |
| `slug` | 161 |
| `branch_name` | 167 |
| `branch_issue` | 171 |
| `branch_problem` | 177 |
| `title_problem` | 205 |
| `parse_title` | 212 |
| `next_version` | 222 |
| `bump_kind` | 239 |
| `changelog_entries` | 255 |
| `_unreleased_entries` | 279 |
| `changelog_with_release` | 291 |
| `changelog_has_version` | 315 |
| `_glob_regex` | 329 |
| `matches` | 348 |
| `artifact_paths` | 352 |
| `sensitive_paths` | 356 |
| `with_version` | 375 |
| `_acceptance_changes` | 387 |
| `_released` | 403 |
| `only_own_marks_released` | 410 |
| `build_matrix` | 433 |
| `candidate_asset_name` | 438 |
| `promoted_name` | 449 |
| `osv_high_findings` | 459 |
| `tables_without_rls` | 480 |
| `name` | 482 |


## Cenários e rastreabilidade

- [`.bigbang/tests/test_bb_esteira.py:test_respostas_viram_labels`](https://github.com/BrunodosSantosVaz/big-bang/blob/9c73feb3e357a1216011eaf64bf4b5d944827087/.bigbang/tests/test_bb_esteira.py)
- [`.bigbang/tests/test_bb_esteira.py:test_padroes_da_especificacao`](https://github.com/BrunodosSantosVaz/big-bang/blob/9c73feb3e357a1216011eaf64bf4b5d944827087/.bigbang/tests/test_bb_esteira.py)
- [`.bigbang/tests/test_bb_esteira.py:test_edicao_so_aplica_o_que_mudou`](https://github.com/BrunodosSantosVaz/big-bang/blob/9c73feb3e357a1216011eaf64bf4b5d944827087/.bigbang/tests/test_bb_esteira.py)
- [`.bigbang/tests/test_bb_esteira.py:test_dependencia_nao_cria_label_por_numero`](https://github.com/BrunodosSantosVaz/big-bang/blob/9c73feb3e357a1216011eaf64bf4b5d944827087/.bigbang/tests/test_bb_esteira.py)
- [`.bigbang/tests/test_bb_esteira.py:test_severidade`](https://github.com/BrunodosSantosVaz/big-bang/blob/9c73feb3e357a1216011eaf64bf4b5d944827087/.bigbang/tests/test_bb_esteira.py)
- [`.bigbang/tests/test_bb_esteira.py:test_epico_pronto`](https://github.com/BrunodosSantosVaz/big-bang/blob/9c73feb3e357a1216011eaf64bf4b5d944827087/.bigbang/tests/test_bb_esteira.py)
- [`.bigbang/tests/test_bb_esteira.py:test_recusa_cada_falta`](https://github.com/BrunodosSantosVaz/big-bang/blob/9c73feb3e357a1216011eaf64bf4b5d944827087/.bigbang/tests/test_bb_esteira.py)
- [`.bigbang/tests/test_bb_esteira.py:test_sensivel_com_stride_passa`](https://github.com/BrunodosSantosVaz/big-bang/blob/9c73feb3e357a1216011eaf64bf4b5d944827087/.bigbang/tests/test_bb_esteira.py)
- [`.bigbang/tests/test_bb_esteira.py:test_tarefas_e_dependencias`](https://github.com/BrunodosSantosVaz/big-bang/blob/9c73feb3e357a1216011eaf64bf4b5d944827087/.bigbang/tests/test_bb_esteira.py)
- [`.bigbang/tests/test_bb_esteira.py:test_slug`](https://github.com/BrunodosSantosVaz/big-bang/blob/9c73feb3e357a1216011eaf64bf4b5d944827087/.bigbang/tests/test_bb_esteira.py)
- [`.bigbang/tests/test_bb_esteira.py:test_modelo_de_branches`](https://github.com/BrunodosSantosVaz/big-bang/blob/9c73feb3e357a1216011eaf64bf4b5d944827087/.bigbang/tests/test_bb_esteira.py)
- [`.bigbang/tests/test_bb_esteira.py:test_issue_da_branch`](https://github.com/BrunodosSantosVaz/big-bang/blob/9c73feb3e357a1216011eaf64bf4b5d944827087/.bigbang/tests/test_bb_esteira.py)
- [`.bigbang/tests/test_bb_esteira.py:test_titulo_conventional`](https://github.com/BrunodosSantosVaz/big-bang/blob/9c73feb3e357a1216011eaf64bf4b5d944827087/.bigbang/tests/test_bb_esteira.py)
- [`.bigbang/tests/test_bb_esteira.py:test_classificacao`](https://github.com/BrunodosSantosVaz/big-bang/blob/9c73feb3e357a1216011eaf64bf4b5d944827087/.bigbang/tests/test_bb_esteira.py)
- [`.bigbang/tests/test_bb_esteira.py:test_versao_informada_confere`](https://github.com/BrunodosSantosVaz/big-bang/blob/9c73feb3e357a1216011eaf64bf4b5d944827087/.bigbang/tests/test_bb_esteira.py)
- [`.bigbang/tests/test_bb_esteira.py:test_arquivo_de_versao`](https://github.com/BrunodosSantosVaz/big-bang/blob/9c73feb3e357a1216011eaf64bf4b5d944827087/.bigbang/tests/test_bb_esteira.py)
- [`.bigbang/tests/test_bb_esteira.py:test_secao_nova_com_rascunho`](https://github.com/BrunodosSantosVaz/big-bang/blob/9c73feb3e357a1216011eaf64bf4b5d944827087/.bigbang/tests/test_bb_esteira.py)
- [`.bigbang/tests/test_bb_esteira.py:test_idempotente_e_arquivo_novo`](https://github.com/BrunodosSantosVaz/big-bang/blob/9c73feb3e357a1216011eaf64bf4b5d944827087/.bigbang/tests/test_bb_esteira.py)
- [`.bigbang/tests/test_bb_esteira.py:test_so_manutencao`](https://github.com/BrunodosSantosVaz/big-bang/blob/9c73feb3e357a1216011eaf64bf4b5d944827087/.bigbang/tests/test_bb_esteira.py)
- [`.bigbang/tests/test_bb_esteira.py:test_artefato`](https://github.com/BrunodosSantosVaz/big-bang/blob/9c73feb3e357a1216011eaf64bf4b5d944827087/.bigbang/tests/test_bb_esteira.py)
- [`.bigbang/tests/test_bb_esteira.py:test_zonas_sensiveis`](https://github.com/BrunodosSantosVaz/big-bang/blob/9c73feb3e357a1216011eaf64bf4b5d944827087/.bigbang/tests/test_bb_esteira.py)
- [`.bigbang/tests/test_bb_esteira.py:test_retirada_do_decorador_da_propria_tarefa`](https://github.com/BrunodosSantosVaz/big-bang/blob/9c73feb3e357a1216011eaf64bf4b5d944827087/.bigbang/tests/test_bb_esteira.py)
- [`.bigbang/tests/test_bb_esteira.py:test_test_failing_vira_test`](https://github.com/BrunodosSantosVaz/big-bang/blob/9c73feb3e357a1216011eaf64bf4b5d944827087/.bigbang/tests/test_bb_esteira.py)
- [`.bigbang/tests/test_bb_esteira.py:test_qualquer_outra_mudanca_e_sensivel`](https://github.com/BrunodosSantosVaz/big-bang/blob/9c73feb3e357a1216011eaf64bf4b5d944827087/.bigbang/tests/test_bb_esteira.py)
- [`.bigbang/tests/test_bb_esteira.py:test_matriz_com_runner_fixo`](https://github.com/BrunodosSantosVaz/big-bang/blob/9c73feb3e357a1216011eaf64bf4b5d944827087/.bigbang/tests/test_bb_esteira.py)
- [`.bigbang/tests/test_bb_esteira.py:test_nomes_da_candidata_e_de_producao`](https://github.com/BrunodosSantosVaz/big-bang/blob/9c73feb3e357a1216011eaf64bf4b5d944827087/.bigbang/tests/test_bb_esteira.py)
- [`.bigbang/tests/test_bb_esteira.py:test_android`](https://github.com/BrunodosSantosVaz/big-bang/blob/9c73feb3e357a1216011eaf64bf4b5d944827087/.bigbang/tests/test_bb_esteira.py)
- [`.bigbang/tests/test_bb_esteira.py:test_osv_so_alta_e_critica`](https://github.com/BrunodosSantosVaz/big-bang/blob/9c73feb3e357a1216011eaf64bf4b5d944827087/.bigbang/tests/test_bb_esteira.py)
- [`.bigbang/tests/test_bb_esteira.py:test_tabelas_sem_rls`](https://github.com/BrunodosSantosVaz/big-bang/blob/9c73feb3e357a1216011eaf64bf4b5d944827087/.bigbang/tests/test_bb_esteira.py)

[Requisitos](Requisitos) · [Matriz de rastreabilidade](Rastreabilidade) · [Referência CLI](Referencia-CLI)

## Fontes rastreadas

- [`.bigbang/bb/pipeline.py`](https://github.com/BrunodosSantosVaz/big-bang/blob/9c73feb3e357a1216011eaf64bf4b5d944827087/.bigbang/bb/pipeline.py)
