# Quadro único e controlador da v3

Funcionalidade `BB-F-051` · requisito `RF-BB-051` · versão documentada **2.0.1** · código `244bda6b9f8245f36ada6aac503b1c4bc02a8fe2`.

## Finalidade

Substituir os três painéis da v2 por um único Project por repositório (ADR-0023), onde cada cartão mostra o estado registrado nos recibos da própria issue e só muda por transições validadas pelas regras da v3, com portões conforme o modo.

## Atores

Dono e IAs pelo comando bb move; o controlador da esteira (eventos de issue, push, pull request e agenda); a Fundação F4 com bb board labels e bb board create.

## Pré-condições

Projeto com board.model = single e o número do Project em board.number; token do gh com escopo project; issue com exatamente uma label de tipo (type:epic, type:task, type:test, type:docs ou type:bug).

## Fluxo principal

bb board create cria ou completa o Project, liga ao repositório, cria os campos e as visões Board, Table e Roadmap; bb move reúne os fatos no GitHub, valida a transição (states) e o aprovador do portão (policy), grava o recibo e aplica os efeitos; o controlador transforma push em Coding, PR aberto em In Review, merge em Done com a issue fechada e a posse liberada, e label de decisão em avanço automático; a agenda reconcilia o quadro e projeta posses vencidas como stale.

## Validações

Transição fora das regras, portão do dono sem decisão registrada, impedimento ativo ou retorno de Rejected diferente do registrado são recusados com o motivo; evento repetido com o mesmo identificador não grava nada novo; itens de outros repositórios no Project são ignorados.

## Alternativas e erros

Arrastar um cartão no Project de conta pessoal não gera evento: a reconciliação devolve o cartão ao estado registrado e comenta na issue como mover corretamente; recusas do controlador não são erros, apenas não movem.

## Permissões

O controlador é o único escritor das travas e do quadro; label de decisão continua exclusiva do dono (bb decision); o Project público continua somente leitura para visitantes.

## Resultados

Um quadro único coerente com o histórico auditável das issues, tarefas fechadas no merge, progresso nativo correto e retrabalho registrado com motivo, origem, retorno e tentativas.

## Referência da implementação

Os símbolos abaixo compõem o inventário real do módulo, incluindo auxiliares internos; não representam APIs públicas independentes.

### board.py

[Implementação revisada](https://github.com/BrunodosSantosVaz/big-bang/blob/244bda6b9f8245f36ada6aac503b1c4bc02a8fe2/.bigbang/bb/board.py).

| Símbolo | Linha |
| --- | --- |
| `ensure_labels` | 90 |
| `ensure_fields` | 95 |
| `_iso` | 103 |
| `_trusted` | 107 |
| `history` | 111 |
| `current_state` | 116 |
| `_label_value` | 125 |
| `facts` | 131 |
| `_role` | 156 |
| `_approval_problems` | 160 |
| `move` | 174 |
| `_effects` | 214 |
| `reconcile` | 229 |
| `create_project` | 254 |
| `ProjectGraphQL` | 286 |
| `__init__` | 289 |
| `_project` | 293 |
| `_load_fields` | 306 |
| `fields` | 317 |
| `ensure_field` | 321 |
| `_load_items` | 345 |
| `items` | 372 |
| `add` | 375 |
| `set` | 386 |
| `get` | 401 |

### controller.py

[Implementação revisada](https://github.com/BrunodosSantosVaz/big-bang/blob/244bda6b9f8245f36ada6aac503b1c4bc02a8fe2/.bigbang/bb/controller.py).

| Símbolo | Linha |
| --- | --- |
| `_now` | 17 |
| `_try` | 21 |
| `_state` | 29 |
| `_issue_of` | 33 |
| `release_on_merge` | 38 |
| `handle` | 50 |
| `advance` | 56 |

### flow_cli.py

[Implementação revisada](https://github.com/BrunodosSantosVaz/big-bang/blob/244bda6b9f8245f36ada6aac503b1c4bc02a8fe2/.bigbang/bb/flow_cli.py).

| Símbolo | Linha |
| --- | --- |
| `register` | 9 |
| `_context` | 34 |
| `_labels` | 46 |
| `_create` | 53 |
| `_reconcile` | 66 |
| `_show` | 75 |
| `_move` | 85 |
| `_controller` | 94 |


## Cenários e rastreabilidade

- [`.bigbang/tests/test_board_v3.py:test_catalog_covers_every_v3_label_the_rules_read`](https://github.com/BrunodosSantosVaz/big-bang/blob/244bda6b9f8245f36ada6aac503b1c4bc02a8fe2/.bigbang/tests/test_board_v3.py)
- [`.bigbang/tests/test_board_v3.py:test_labels_command_is_idempotent`](https://github.com/BrunodosSantosVaz/big-bang/blob/244bda6b9f8245f36ada6aac503b1c4bc02a8fe2/.bigbang/tests/test_board_v3.py)
- [`.bigbang/tests/test_board_v3.py:test_project_fields_and_fifteen_states`](https://github.com/BrunodosSantosVaz/big-bang/blob/244bda6b9f8245f36ada6aac503b1c4bc02a8fe2/.bigbang/tests/test_board_v3.py)
- [`.bigbang/tests/test_board_v3.py:test_initial_state_by_kind`](https://github.com/BrunodosSantosVaz/big-bang/blob/244bda6b9f8245f36ada6aac503b1c4bc02a8fe2/.bigbang/tests/test_board_v3.py)
- [`.bigbang/tests/test_board_v3.py:test_owner_moves_epic_through_planning_with_receipts_and_board`](https://github.com/BrunodosSantosVaz/big-bang/blob/244bda6b9f8245f36ada6aac503b1c4bc02a8fe2/.bigbang/tests/test_board_v3.py)
- [`.bigbang/tests/test_board_v3.py:test_agent_cannot_pass_an_owner_gate_in_normal_mode`](https://github.com/BrunodosSantosVaz/big-bang/blob/244bda6b9f8245f36ada6aac503b1c4bc02a8fe2/.bigbang/tests/test_board_v3.py)
- [`.bigbang/tests/test_board_v3.py:test_agent_passes_common_gates_in_flash`](https://github.com/BrunodosSantosVaz/big-bang/blob/244bda6b9f8245f36ada6aac503b1c4bc02a8fe2/.bigbang/tests/test_board_v3.py)
- [`.bigbang/tests/test_board_v3.py:test_decision_label_is_the_owner_approval`](https://github.com/BrunodosSantosVaz/big-bang/blob/244bda6b9f8245f36ada6aac503b1c4bc02a8fe2/.bigbang/tests/test_board_v3.py)
- [`.bigbang/tests/test_board_v3.py:test_task_done_closes_the_issue_and_cancelled_is_not_planned`](https://github.com/BrunodosSantosVaz/big-bang/blob/244bda6b9f8245f36ada6aac503b1c4bc02a8fe2/.bigbang/tests/test_board_v3.py)
- [`.bigbang/tests/test_board_v3.py:test_rejection_records_reason_label_and_return`](https://github.com/BrunodosSantosVaz/big-bang/blob/244bda6b9f8245f36ada6aac503b1c4bc02a8fe2/.bigbang/tests/test_board_v3.py)
- [`.bigbang/tests/test_board_v3.py:test_replayed_event_writes_nothing_new`](https://github.com/BrunodosSantosVaz/big-bang/blob/244bda6b9f8245f36ada6aac503b1c4bc02a8fe2/.bigbang/tests/test_board_v3.py)
- [`.bigbang/tests/test_board_v3.py:test_blocked_task_cannot_start`](https://github.com/BrunodosSantosVaz/big-bang/blob/244bda6b9f8245f36ada6aac503b1c4bc02a8fe2/.bigbang/tests/test_board_v3.py)
- [`.bigbang/tests/test_board_v3.py:test_facts_from_github`](https://github.com/BrunodosSantosVaz/big-bang/blob/244bda6b9f8245f36ada6aac503b1c4bc02a8fe2/.bigbang/tests/test_board_v3.py)
- [`.bigbang/tests/test_board_v3.py:test_new_issue_enters_the_board_in_its_initial_state`](https://github.com/BrunodosSantosVaz/big-bang/blob/244bda6b9f8245f36ada6aac503b1c4bc02a8fe2/.bigbang/tests/test_board_v3.py)
- [`.bigbang/tests/test_board_v3.py:test_pr_lifecycle_moves_the_task_and_closes_it_on_merge`](https://github.com/BrunodosSantosVaz/big-bang/blob/244bda6b9f8245f36ada6aac503b1c4bc02a8fe2/.bigbang/tests/test_board_v3.py)
- [`.bigbang/tests/test_board_v3.py:test_pr_closed_without_merge_goes_back_to_coding`](https://github.com/BrunodosSantosVaz/big-bang/blob/244bda6b9f8245f36ada6aac503b1c4bc02a8fe2/.bigbang/tests/test_board_v3.py)
- [`.bigbang/tests/test_board_v3.py:test_foreign_branches_and_events_are_ignored`](https://github.com/BrunodosSantosVaz/big-bang/blob/244bda6b9f8245f36ada6aac503b1c4bc02a8fe2/.bigbang/tests/test_board_v3.py)
- [`.bigbang/tests/test_board_v3.py:test_decision_label_advances_the_epic`](https://github.com/BrunodosSantosVaz/big-bang/blob/244bda6b9f8245f36ada6aac503b1c4bc02a8fe2/.bigbang/tests/test_board_v3.py)
- [`.bigbang/tests/test_board_v3.py:test_schedule_reconciles_the_board_and_marks_stale_claims`](https://github.com/BrunodosSantosVaz/big-bang/blob/244bda6b9f8245f36ada6aac503b1c4bc02a8fe2/.bigbang/tests/test_board_v3.py)
- [`.bigbang/tests/test_board_v3.py:test_fields_are_created_and_status_options_replaced_keeping_ids`](https://github.com/BrunodosSantosVaz/big-bang/blob/244bda6b9f8245f36ada6aac503b1c4bc02a8fe2/.bigbang/tests/test_board_v3.py)
- [`.bigbang/tests/test_board_v3.py:test_set_values_by_type`](https://github.com/BrunodosSantosVaz/big-bang/blob/244bda6b9f8245f36ada6aac503b1c4bc02a8fe2/.bigbang/tests/test_board_v3.py)
- [`.bigbang/tests/test_board_v3.py:test_items_of_other_repositories_are_ignored`](https://github.com/BrunodosSantosVaz/big-bang/blob/244bda6b9f8245f36ada6aac503b1c4bc02a8fe2/.bigbang/tests/test_board_v3.py)

[Requisitos](Requisitos) · [Matriz de rastreabilidade](Rastreabilidade) · [Referência CLI](Referencia-CLI)


## Fontes rastreadas

- [`.bigbang/bb/board.py`](https://github.com/BrunodosSantosVaz/big-bang/blob/244bda6b9f8245f36ada6aac503b1c4bc02a8fe2/.bigbang/bb/board.py)
- [`.bigbang/bb/controller.py`](https://github.com/BrunodosSantosVaz/big-bang/blob/244bda6b9f8245f36ada6aac503b1c4bc02a8fe2/.bigbang/bb/controller.py)
- [`.bigbang/bb/flow_cli.py`](https://github.com/BrunodosSantosVaz/big-bang/blob/244bda6b9f8245f36ada6aac503b1c4bc02a8fe2/.bigbang/bb/flow_cli.py)
