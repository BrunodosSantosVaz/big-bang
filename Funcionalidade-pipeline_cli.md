# Interface da esteira

Funcionalidade `BB-F-020` · requisito `RF-BB-020` · versão documentada **2.0.1** · código `40dbac7236dafdc0453a8c427fff5666a7f55da4`.

## Finalidade

Expor regras verificáveis a scripts sem duplicar lógica de negócio entre Bash e Python.

## Atores

Pessoa responsável pelo projeto, IA com posse confirmada e automações explicitamente autorizadas.

## Pré-condições

Repositório e raiz corretos, versão instalada e configuração compatível. Para operações de escrita, exige-se autorização vigente, branch adequada e acesso ao recurso envolvido; consultas não conferem permissão adicional.

## Fluxo principal

Registrar subcomandos, ler entradas estruturadas e stdin, aplicar regras puras e relatar bloqueios; changelog público vira proposta Wiki.

## Validações

Scripts usam ferramentas confiáveis do commit da esteira; dados da branch são avaliados como dados, nunca instruções externas.

## Alternativas e erros

Rastreio, stack, documentação ou versão inválidos retornam erro; publicação exige a Wiki no HEAD revisado.

## Permissões

Leitura usa permissões mínimas do repositório. Operações locais respeitam a posse e worktree; escrita no GitHub exige acesso explícito. Esta funcionalidade não concede novas permissões a visitantes nem substitui decisões exigidas pelo fluxo.

## Resultados

Resultado esperado: Expor regras verificáveis a scripts sem duplicar lógica de negócio entre Bash e Python. O retorno e os arquivos afetados são conferidos pelos cenários rastreados abaixo; falha impede considerar a operação concluída.

## Referência da implementação

Os símbolos abaixo compõem o inventário real do módulo, incluindo auxiliares internos; não representam APIs públicas independentes.

### pipeline_cli.py

[Implementação revisada](https://github.com/BrunodosSantosVaz/big-bang/blob/40dbac7236dafdc0453a8c427fff5666a7f55da4/.bigbang/bb/pipeline_cli.py).

| Símbolo | Linha |
| --- | --- |
| `register` | 16 |
| `_stdin` | 140 |
| `_lines` | 144 |
| `_form` | 148 |
| `_ready` | 158 |
| `_severity` | 166 |
| `_tasks` | 173 |
| `_dependencies` | 179 |
| `_branch` | 185 |
| `_branch_rule` | 190 |
| `_title` | 198 |
| `_version` | 206 |
| `_changelog` | 214 |
| `_artifact` | 241 |
| `_sensitive` | 248 |
| `_only_release` | 255 |
| `_candidate_name` | 260 |
| `_lock` | 266 |
| `_pending` | 274 |
| `_report` | 281 |
| `_traceability` | 289 |
| `_stack_guard` | 299 |
| `_osv` | 304 |
| `_rls` | 311 |
| `_docs` | 324 |
| `_community` | 351 |
| `_write_version` | 366 |


## Cenários e rastreabilidade

- [`.bigbang/tests/test_bb_esteira.py:test_respostas_viram_labels`](https://github.com/BrunodosSantosVaz/big-bang/blob/40dbac7236dafdc0453a8c427fff5666a7f55da4/.bigbang/tests/test_bb_esteira.py)
- [`.bigbang/tests/test_bb_esteira.py:test_padroes_da_especificacao`](https://github.com/BrunodosSantosVaz/big-bang/blob/40dbac7236dafdc0453a8c427fff5666a7f55da4/.bigbang/tests/test_bb_esteira.py)
- [`.bigbang/tests/test_bb_esteira.py:test_edicao_so_aplica_o_que_mudou`](https://github.com/BrunodosSantosVaz/big-bang/blob/40dbac7236dafdc0453a8c427fff5666a7f55da4/.bigbang/tests/test_bb_esteira.py)
- [`.bigbang/tests/test_bb_esteira.py:test_dependencia_nao_cria_label_por_numero`](https://github.com/BrunodosSantosVaz/big-bang/blob/40dbac7236dafdc0453a8c427fff5666a7f55da4/.bigbang/tests/test_bb_esteira.py)
- [`.bigbang/tests/test_bb_esteira.py:test_severidade`](https://github.com/BrunodosSantosVaz/big-bang/blob/40dbac7236dafdc0453a8c427fff5666a7f55da4/.bigbang/tests/test_bb_esteira.py)
- [`.bigbang/tests/test_bb_esteira.py:test_epico_pronto`](https://github.com/BrunodosSantosVaz/big-bang/blob/40dbac7236dafdc0453a8c427fff5666a7f55da4/.bigbang/tests/test_bb_esteira.py)
- [`.bigbang/tests/test_bb_esteira.py:test_recusa_cada_falta`](https://github.com/BrunodosSantosVaz/big-bang/blob/40dbac7236dafdc0453a8c427fff5666a7f55da4/.bigbang/tests/test_bb_esteira.py)
- [`.bigbang/tests/test_bb_esteira.py:test_sensivel_com_stride_passa`](https://github.com/BrunodosSantosVaz/big-bang/blob/40dbac7236dafdc0453a8c427fff5666a7f55da4/.bigbang/tests/test_bb_esteira.py)
- [`.bigbang/tests/test_bb_esteira.py:test_tarefas_e_dependencias`](https://github.com/BrunodosSantosVaz/big-bang/blob/40dbac7236dafdc0453a8c427fff5666a7f55da4/.bigbang/tests/test_bb_esteira.py)
- [`.bigbang/tests/test_bb_esteira.py:test_slug`](https://github.com/BrunodosSantosVaz/big-bang/blob/40dbac7236dafdc0453a8c427fff5666a7f55da4/.bigbang/tests/test_bb_esteira.py)
- [`.bigbang/tests/test_bb_esteira.py:test_modelo_de_branches`](https://github.com/BrunodosSantosVaz/big-bang/blob/40dbac7236dafdc0453a8c427fff5666a7f55da4/.bigbang/tests/test_bb_esteira.py)
- [`.bigbang/tests/test_bb_esteira.py:test_issue_da_branch`](https://github.com/BrunodosSantosVaz/big-bang/blob/40dbac7236dafdc0453a8c427fff5666a7f55da4/.bigbang/tests/test_bb_esteira.py)
- [`.bigbang/tests/test_bb_esteira.py:test_titulo_conventional`](https://github.com/BrunodosSantosVaz/big-bang/blob/40dbac7236dafdc0453a8c427fff5666a7f55da4/.bigbang/tests/test_bb_esteira.py)
- [`.bigbang/tests/test_bb_esteira.py:test_classificacao`](https://github.com/BrunodosSantosVaz/big-bang/blob/40dbac7236dafdc0453a8c427fff5666a7f55da4/.bigbang/tests/test_bb_esteira.py)
- [`.bigbang/tests/test_bb_esteira.py:test_versao_informada_confere`](https://github.com/BrunodosSantosVaz/big-bang/blob/40dbac7236dafdc0453a8c427fff5666a7f55da4/.bigbang/tests/test_bb_esteira.py)
- [`.bigbang/tests/test_bb_esteira.py:test_arquivo_de_versao`](https://github.com/BrunodosSantosVaz/big-bang/blob/40dbac7236dafdc0453a8c427fff5666a7f55da4/.bigbang/tests/test_bb_esteira.py)
- [`.bigbang/tests/test_bb_esteira.py:test_secao_nova_com_rascunho`](https://github.com/BrunodosSantosVaz/big-bang/blob/40dbac7236dafdc0453a8c427fff5666a7f55da4/.bigbang/tests/test_bb_esteira.py)
- [`.bigbang/tests/test_bb_esteira.py:test_idempotente_e_arquivo_novo`](https://github.com/BrunodosSantosVaz/big-bang/blob/40dbac7236dafdc0453a8c427fff5666a7f55da4/.bigbang/tests/test_bb_esteira.py)
- [`.bigbang/tests/test_bb_esteira.py:test_so_manutencao`](https://github.com/BrunodosSantosVaz/big-bang/blob/40dbac7236dafdc0453a8c427fff5666a7f55da4/.bigbang/tests/test_bb_esteira.py)
- [`.bigbang/tests/test_bb_esteira.py:test_artefato`](https://github.com/BrunodosSantosVaz/big-bang/blob/40dbac7236dafdc0453a8c427fff5666a7f55da4/.bigbang/tests/test_bb_esteira.py)
- [`.bigbang/tests/test_bb_esteira.py:test_zonas_sensiveis`](https://github.com/BrunodosSantosVaz/big-bang/blob/40dbac7236dafdc0453a8c427fff5666a7f55da4/.bigbang/tests/test_bb_esteira.py)
- [`.bigbang/tests/test_bb_esteira.py:test_retirada_do_decorador_da_propria_tarefa`](https://github.com/BrunodosSantosVaz/big-bang/blob/40dbac7236dafdc0453a8c427fff5666a7f55da4/.bigbang/tests/test_bb_esteira.py)
- [`.bigbang/tests/test_bb_esteira.py:test_test_failing_vira_test`](https://github.com/BrunodosSantosVaz/big-bang/blob/40dbac7236dafdc0453a8c427fff5666a7f55da4/.bigbang/tests/test_bb_esteira.py)
- [`.bigbang/tests/test_bb_esteira.py:test_qualquer_outra_mudanca_e_sensivel`](https://github.com/BrunodosSantosVaz/big-bang/blob/40dbac7236dafdc0453a8c427fff5666a7f55da4/.bigbang/tests/test_bb_esteira.py)
- [`.bigbang/tests/test_bb_esteira.py:test_matriz_com_runner_fixo`](https://github.com/BrunodosSantosVaz/big-bang/blob/40dbac7236dafdc0453a8c427fff5666a7f55da4/.bigbang/tests/test_bb_esteira.py)
- [`.bigbang/tests/test_bb_esteira.py:test_nomes_da_candidata_e_de_producao`](https://github.com/BrunodosSantosVaz/big-bang/blob/40dbac7236dafdc0453a8c427fff5666a7f55da4/.bigbang/tests/test_bb_esteira.py)
- [`.bigbang/tests/test_bb_esteira.py:test_android`](https://github.com/BrunodosSantosVaz/big-bang/blob/40dbac7236dafdc0453a8c427fff5666a7f55da4/.bigbang/tests/test_bb_esteira.py)
- [`.bigbang/tests/test_bb_esteira.py:test_osv_so_alta_e_critica`](https://github.com/BrunodosSantosVaz/big-bang/blob/40dbac7236dafdc0453a8c427fff5666a7f55da4/.bigbang/tests/test_bb_esteira.py)
- [`.bigbang/tests/test_bb_esteira.py:test_tabelas_sem_rls`](https://github.com/BrunodosSantosVaz/big-bang/blob/40dbac7236dafdc0453a8c427fff5666a7f55da4/.bigbang/tests/test_bb_esteira.py)

[Requisitos](Requisitos) · [Matriz de rastreabilidade](Rastreabilidade) · [Referência CLI](Referencia-CLI)

## Fontes rastreadas

- [`.bigbang/bb/pipeline_cli.py`](https://github.com/BrunodosSantosVaz/big-bang/blob/40dbac7236dafdc0453a8c427fff5666a7f55da4/.bigbang/bb/pipeline_cli.py)
