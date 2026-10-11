# Quadro único e controlador da v3

Funcionalidade `BB-F-051` · requisito `RF-BB-051` · versão documentada **2.0.1** · código `94155836a981e9912a59f2c826afcff7baa4f073`.

## Finalidade

Substituir os três painéis da v2 por um único Project por repositório (ADR-0023), onde cada cartão mostra o estado registrado nos recibos da própria issue e só muda por transições validadas pelas regras da v3, com portões conforme o modo.

## Atores

Dono e IAs pelo comando bb move; o controlador da esteira (eventos de issue, push, pull request e agenda); a Fundação F4 com bb board labels e bb board create.

## Pré-condições

Projeto com board.model = single e o número do Project em board.number; token do gh com escopo project; issue com exatamente uma label de tipo (type:epic, type:task, type:test, type:docs ou type:bug).

## Fluxo principal

bb board create cria ou completa o Project, liga ao repositório, cria os campos e as visões Board, Table e Roadmap; bb move reúne os fatos no GitHub, valida a transição (states) e o aprovador do portão (policy), grava o recibo e aplica os efeitos; o controlador transforma push em Coding, PR aberto em In Review, merge em Done com a issue fechada e a posse liberada, e label de decisão em avanço automático; a agenda reconcilia o quadro e projeta posses vencidas como stale.

## Validações

Transição fora das regras, portão do dono sem decisão registrada, impedimento ativo ou retorno de Rejected diferente do registrado são recusados com o motivo; evento repetido com o mesmo identificador não grava nada novo; itens de outros repositórios no Project são ignorados. A identidade de quem roda o comando nunca aprova um portão (numa conta pessoal o dono e as IAs a compartilham): portão do dono exige a decisão registrada com `bb decision` — `approved:backlog`, `approved:refinement`, `approved:prototype`, `approved:selection`, `qa:approved`, `qa:rejected` (reprovação de QA) ou `approved:cancel` (cancelar épico). Os efeitos acontecem antes do recibo; as tentativas vêm dos recibos e, no limite, o cartão fica em Rejected com `blocked`. Uma reprovação — ou uma volta sem reprovação (Ready → Refinement, Selected → Ready) — retira as decisões do dono da etapa de retorno em diante (refinamento, protótipo, seleção, QA): uma aprovação de um ciclo anterior nunca aprova o seguinte. O risco de QA e publicação vem dos arquivos dos PRs mesclados do épico e das suas sub-issues; no Flash, um portão de planejamento delegado pelo risco conta como aprovação. O QA nunca é dispensado: com `qa:human` a homologação é sempre do dono, em qualquer modo e risco; com o QA delegado, o cartão só avança com um recibo de QA aprovado da candidata atual, registrado depois de entrar em QA por um agente declarado em `agents.names` que não move o cartão nem teve posse no épico ou nas sub-issues (quem entrega nunca homologa). O risco de entrega lê só os PRs atualizados desde a criação do cartão ou da sua sub-issue mais antiga. A capacidade de posses conta as travas das issues abertas, não as labels de projeção; um evento de merge repetido nunca solta uma posse tomada depois do merge.

## Alternativas e erros

Arrastar um cartão no Project de conta pessoal não gera evento: a reconciliação devolve o cartão ao estado registrado e comenta na issue como mover corretamente; recusas do controlador não são erros, apenas não movem. O controlador só ignora recusas das regras; erro de transporte falha o run. A posse só é liberada depois que o cartão saiu de In Review, e um evento `closed` atrasado de um PR reaberto não muda nada.

## Permissões

O controlador é o único escritor das travas e do quadro; label de decisão continua exclusiva do dono (bb decision); o Project público continua somente leitura para visitantes.

## Resultados

Um quadro único coerente com o histórico auditável das issues, tarefas fechadas no merge, progresso nativo correto e retrabalho registrado com motivo, origem, retorno e tentativas.

## Referência da implementação

Os símbolos abaixo compõem o inventário real do módulo, incluindo auxiliares internos; não representam APIs públicas independentes.

### board.py

[Implementação revisada](https://github.com/BrunodosSantosVaz/big-bang/blob/94155836a981e9912a59f2c826afcff7baa4f073/.bigbang/bb/board.py).

| Símbolo | Linha |
| --- | --- |
| `ensure_labels` | 96 |
| `ensure_fields` | 101 |
| `_iso` | 109 |
| `_trusted` | 113 |
| `history` | 117 |
| `current_state` | 122 |
| `_label_value` | 131 |
| `facts` | 137 |
| `attempts` | 162 |
| `record_qa` | 178 |
| `_independent_qa` | 196 |
| `_born` | 214 |
| `_gate` | 221 |
| `_epic_paths` | 227 |
| `_gate_decision` | 252 |
| `_approval_problems` | 269 |
| `move` | 294 |
| `_effects` | 363 |
| `reconcile` | 384 |
| `create_project` | 409 |
| `ProjectGraphQL` | 441 |
| `__init__` | 444 |
| `_project` | 448 |
| `_load_fields` | 461 |
| `fields` | 472 |
| `ensure_field` | 476 |
| `_load_items` | 500 |
| `items` | 527 |
| `add` | 530 |
| `set` | 541 |
| `get` | 556 |

### controller.py

[Implementação revisada](https://github.com/BrunodosSantosVaz/big-bang/blob/94155836a981e9912a59f2c826afcff7baa4f073/.bigbang/bb/controller.py).

| Símbolo | Linha |
| --- | --- |
| `_now` | 18 |
| `_try` | 22 |
| `_state` | 33 |
| `_issue_of` | 37 |
| `_parse_time` | 42 |
| `release_on_merge` | 46 |
| `apply_epic_form` | 62 |
| `handle` | 85 |
| `advance` | 91 |

### flow_cli.py

[Implementação revisada](https://github.com/BrunodosSantosVaz/big-bang/blob/94155836a981e9912a59f2c826afcff7baa4f073/.bigbang/bb/flow_cli.py).

| Símbolo | Linha |
| --- | --- |
| `register` | 9 |
| `_load` | 116 |
| `_context` | 122 |
| `_labels` | 134 |
| `_create` | 141 |
| `_refuse_autonomy` | 156 |
| `_autonomy_check` | 165 |
| `_reconcile` | 173 |
| `_show` | 182 |
| `_move` | 192 |
| `_today` | 201 |
| `_sprint_start` | 206 |
| `_branches` | 217 |
| `_merge` | 225 |
| `_release_cut` | 233 |
| `_release_items` | 246 |
| `_release_gate` | 255 |
| `_flag_path` | 268 |
| `_flag_list` | 273 |
| `_flag_switch` | 284 |
| `_flags_by_agent` | 296 |
| `_pr_rules` | 302 |
| `_escaping_links` | 339 |
| `_content_problems` | 354 |
| `_actor` | 371 |
| `_candidate_ready` | 375 |
| `_release_publish` | 384 |
| `_release_maintenance` | 412 |
| `_qa_reject` | 427 |
| `_qa_verdict` | 439 |
| `_cleanup` | 450 |
| `_controller` | 465 |
| `promote` | 397 |


## Cenários e rastreabilidade

- [`.bigbang/tests/test_board_v3.py:test_catalog_covers_every_v3_label_the_rules_read`](https://github.com/BrunodosSantosVaz/big-bang/blob/94155836a981e9912a59f2c826afcff7baa4f073/.bigbang/tests/test_board_v3.py)
- [`.bigbang/tests/test_board_v3.py:test_labels_command_is_idempotent`](https://github.com/BrunodosSantosVaz/big-bang/blob/94155836a981e9912a59f2c826afcff7baa4f073/.bigbang/tests/test_board_v3.py)
- [`.bigbang/tests/test_board_v3.py:test_project_fields_and_fifteen_states`](https://github.com/BrunodosSantosVaz/big-bang/blob/94155836a981e9912a59f2c826afcff7baa4f073/.bigbang/tests/test_board_v3.py)
- [`.bigbang/tests/test_board_v3.py:test_initial_state_by_kind`](https://github.com/BrunodosSantosVaz/big-bang/blob/94155836a981e9912a59f2c826afcff7baa4f073/.bigbang/tests/test_board_v3.py)
- [`.bigbang/tests/test_board_v3.py:test_owner_moves_epic_through_planning_with_receipts_and_board`](https://github.com/BrunodosSantosVaz/big-bang/blob/94155836a981e9912a59f2c826afcff7baa4f073/.bigbang/tests/test_board_v3.py)
- [`.bigbang/tests/test_board_v3.py:test_agent_cannot_pass_an_owner_gate_in_normal_mode`](https://github.com/BrunodosSantosVaz/big-bang/blob/94155836a981e9912a59f2c826afcff7baa4f073/.bigbang/tests/test_board_v3.py)
- [`.bigbang/tests/test_board_v3.py:test_claiming_to_be_the_owner_is_not_an_approval`](https://github.com/BrunodosSantosVaz/big-bang/blob/94155836a981e9912a59f2c826afcff7baa4f073/.bigbang/tests/test_board_v3.py)
- [`.bigbang/tests/test_board_v3.py:test_flash_sensitive_refinement_goes_to_the_owner`](https://github.com/BrunodosSantosVaz/big-bang/blob/94155836a981e9912a59f2c826afcff7baa4f073/.bigbang/tests/test_board_v3.py)
- [`.bigbang/tests/test_board_v3.py:test_qa_rejection_and_epic_cancellation_need_the_owner_decision`](https://github.com/BrunodosSantosVaz/big-bang/blob/94155836a981e9912a59f2c826afcff7baa4f073/.bigbang/tests/test_board_v3.py)
- [`.bigbang/tests/test_board_v3.py:test_a_rejection_withdraws_the_decisions_from_the_return_stage_on`](https://github.com/BrunodosSantosVaz/big-bang/blob/94155836a981e9912a59f2c826afcff7baa4f073/.bigbang/tests/test_board_v3.py)
- [`.bigbang/tests/test_board_v3.py:test_qa_and_publish_risk_come_from_the_changed_paths`](https://github.com/BrunodosSantosVaz/big-bang/blob/94155836a981e9912a59f2c826afcff7baa4f073/.bigbang/tests/test_board_v3.py)
- [`.bigbang/tests/test_board_v3.py:test_flash_qa_human_stays_with_the_owner_at_any_risk`](https://github.com/BrunodosSantosVaz/big-bang/blob/94155836a981e9912a59f2c826afcff7baa4f073/.bigbang/tests/test_board_v3.py)
- [`.bigbang/tests/test_board_v3.py:test_flash_delegated_qa_needs_an_independent_qa_receipt`](https://github.com/BrunodosSantosVaz/big-bang/blob/94155836a981e9912a59f2c826afcff7baa4f073/.bigbang/tests/test_board_v3.py)
- [`.bigbang/tests/test_board_v3.py:test_qa_verdict_needs_a_declared_agent_and_the_current_candidate`](https://github.com/BrunodosSantosVaz/big-bang/blob/94155836a981e9912a59f2c826afcff7baa4f073/.bigbang/tests/test_board_v3.py)
- [`.bigbang/tests/test_board_v3.py:test_delegated_qa_rejection_needs_evidence_and_a_candidate`](https://github.com/BrunodosSantosVaz/big-bang/blob/94155836a981e9912a59f2c826afcff7baa4f073/.bigbang/tests/test_board_v3.py)
- [`.bigbang/tests/test_board_v3.py:test_without_a_current_candidate_no_verdict_counts`](https://github.com/BrunodosSantosVaz/big-bang/blob/94155836a981e9912a59f2c826afcff7baa4f073/.bigbang/tests/test_board_v3.py)
- [`.bigbang/tests/test_board_v3.py:test_going_back_without_rejection_also_withdraws_the_decisions`](https://github.com/BrunodosSantosVaz/big-bang/blob/94155836a981e9912a59f2c826afcff7baa4f073/.bigbang/tests/test_board_v3.py)
- [`.bigbang/tests/test_board_v3.py:test_delivery_paths_read_only_prs_updated_since_the_children_exist`](https://github.com/BrunodosSantosVaz/big-bang/blob/94155836a981e9912a59f2c826afcff7baa4f073/.bigbang/tests/test_board_v3.py)
- [`.bigbang/tests/test_board_v3.py:test_a_child_attached_late_still_counts_its_older_prs`](https://github.com/BrunodosSantosVaz/big-bang/blob/94155836a981e9912a59f2c826afcff7baa4f073/.bigbang/tests/test_board_v3.py)
- [`.bigbang/tests/test_board_v3.py:test_prs_of_the_epic_itself_count_even_before_its_children`](https://github.com/BrunodosSantosVaz/big-bang/blob/94155836a981e9912a59f2c826afcff7baa4f073/.bigbang/tests/test_board_v3.py)
- [`.bigbang/tests/test_board_v3.py:test_effects_happen_before_the_receipt`](https://github.com/BrunodosSantosVaz/big-bang/blob/94155836a981e9912a59f2c826afcff7baa4f073/.bigbang/tests/test_board_v3.py)
- [`.bigbang/tests/test_board_v3.py:test_attempts_come_from_receipts_and_the_limit_blocks`](https://github.com/BrunodosSantosVaz/big-bang/blob/94155836a981e9912a59f2c826afcff7baa4f073/.bigbang/tests/test_board_v3.py)
- [`.bigbang/tests/test_board_v3.py:test_agent_passes_common_gates_in_flash`](https://github.com/BrunodosSantosVaz/big-bang/blob/94155836a981e9912a59f2c826afcff7baa4f073/.bigbang/tests/test_board_v3.py)
- [`.bigbang/tests/test_board_v3.py:test_decision_label_is_the_owner_approval`](https://github.com/BrunodosSantosVaz/big-bang/blob/94155836a981e9912a59f2c826afcff7baa4f073/.bigbang/tests/test_board_v3.py)
- [`.bigbang/tests/test_board_v3.py:test_task_done_closes_the_issue_and_cancelled_is_not_planned`](https://github.com/BrunodosSantosVaz/big-bang/blob/94155836a981e9912a59f2c826afcff7baa4f073/.bigbang/tests/test_board_v3.py)
- [`.bigbang/tests/test_board_v3.py:test_rejection_records_reason_label_and_return`](https://github.com/BrunodosSantosVaz/big-bang/blob/94155836a981e9912a59f2c826afcff7baa4f073/.bigbang/tests/test_board_v3.py)
- [`.bigbang/tests/test_board_v3.py:test_replayed_event_writes_nothing_new`](https://github.com/BrunodosSantosVaz/big-bang/blob/94155836a981e9912a59f2c826afcff7baa4f073/.bigbang/tests/test_board_v3.py)
- [`.bigbang/tests/test_board_v3.py:test_blocked_task_cannot_start`](https://github.com/BrunodosSantosVaz/big-bang/blob/94155836a981e9912a59f2c826afcff7baa4f073/.bigbang/tests/test_board_v3.py)
- [`.bigbang/tests/test_board_v3.py:test_facts_from_github`](https://github.com/BrunodosSantosVaz/big-bang/blob/94155836a981e9912a59f2c826afcff7baa4f073/.bigbang/tests/test_board_v3.py)
- [`.bigbang/tests/test_board_v3.py:test_new_issue_enters_the_board_in_its_initial_state`](https://github.com/BrunodosSantosVaz/big-bang/blob/94155836a981e9912a59f2c826afcff7baa4f073/.bigbang/tests/test_board_v3.py)
- [`.bigbang/tests/test_board_v3.py:test_epic_form_answers_become_v3_labels_and_native_dependencies`](https://github.com/BrunodosSantosVaz/big-bang/blob/94155836a981e9912a59f2c826afcff7baa4f073/.bigbang/tests/test_board_v3.py)
- [`.bigbang/tests/test_board_v3.py:test_pr_lifecycle_moves_the_task_and_closes_it_on_merge`](https://github.com/BrunodosSantosVaz/big-bang/blob/94155836a981e9912a59f2c826afcff7baa4f073/.bigbang/tests/test_board_v3.py)
- [`.bigbang/tests/test_board_v3.py:test_pr_closed_without_merge_goes_back_to_coding`](https://github.com/BrunodosSantosVaz/big-bang/blob/94155836a981e9912a59f2c826afcff7baa4f073/.bigbang/tests/test_board_v3.py)
- [`.bigbang/tests/test_board_v3.py:test_foreign_branches_and_events_are_ignored`](https://github.com/BrunodosSantosVaz/big-bang/blob/94155836a981e9912a59f2c826afcff7baa4f073/.bigbang/tests/test_board_v3.py)
- [`.bigbang/tests/test_board_v3.py:test_backlog_and_selection_decisions_advance_the_epic`](https://github.com/BrunodosSantosVaz/big-bang/blob/94155836a981e9912a59f2c826afcff7baa4f073/.bigbang/tests/test_board_v3.py)
- [`.bigbang/tests/test_board_v3.py:test_merge_refused_keeps_the_claim`](https://github.com/BrunodosSantosVaz/big-bang/blob/94155836a981e9912a59f2c826afcff7baa4f073/.bigbang/tests/test_board_v3.py)
- [`.bigbang/tests/test_board_v3.py:test_retried_merge_event_releases_a_claim_left_behind`](https://github.com/BrunodosSantosVaz/big-bang/blob/94155836a981e9912a59f2c826afcff7baa4f073/.bigbang/tests/test_board_v3.py)
- [`.bigbang/tests/test_board_v3.py:test_retried_merge_event_keeps_a_claim_taken_after_the_merge`](https://github.com/BrunodosSantosVaz/big-bang/blob/94155836a981e9912a59f2c826afcff7baa4f073/.bigbang/tests/test_board_v3.py)
- [`.bigbang/tests/test_board_v3.py:test_bugfix_branches_are_read_by_the_controller`](https://github.com/BrunodosSantosVaz/big-bang/blob/94155836a981e9912a59f2c826afcff7baa4f073/.bigbang/tests/test_board_v3.py)
- [`.bigbang/tests/test_board_v3.py:test_late_closed_event_of_a_reopened_pr_is_ignored`](https://github.com/BrunodosSantosVaz/big-bang/blob/94155836a981e9912a59f2c826afcff7baa4f073/.bigbang/tests/test_board_v3.py)
- [`.bigbang/tests/test_board_v3.py:test_decision_label_advances_the_epic`](https://github.com/BrunodosSantosVaz/big-bang/blob/94155836a981e9912a59f2c826afcff7baa4f073/.bigbang/tests/test_board_v3.py)
- [`.bigbang/tests/test_board_v3.py:test_schedule_reconciles_the_board_and_marks_stale_claims`](https://github.com/BrunodosSantosVaz/big-bang/blob/94155836a981e9912a59f2c826afcff7baa4f073/.bigbang/tests/test_board_v3.py)
- [`.bigbang/tests/test_board_v3.py:test_fields_are_created_and_status_options_replaced_keeping_ids`](https://github.com/BrunodosSantosVaz/big-bang/blob/94155836a981e9912a59f2c826afcff7baa4f073/.bigbang/tests/test_board_v3.py)
- [`.bigbang/tests/test_board_v3.py:test_set_values_by_type`](https://github.com/BrunodosSantosVaz/big-bang/blob/94155836a981e9912a59f2c826afcff7baa4f073/.bigbang/tests/test_board_v3.py)
- [`.bigbang/tests/test_board_v3.py:test_items_of_other_repositories_are_ignored`](https://github.com/BrunodosSantosVaz/big-bang/blob/94155836a981e9912a59f2c826afcff7baa4f073/.bigbang/tests/test_board_v3.py)

[Requisitos](Requisitos) · [Matriz de rastreabilidade](Rastreabilidade) · [Referência CLI](Referencia-CLI)


## Fontes rastreadas

- [`.bigbang/bb/board.py`](https://github.com/BrunodosSantosVaz/big-bang/blob/94155836a981e9912a59f2c826afcff7baa4f073/.bigbang/bb/board.py)
- [`.bigbang/bb/controller.py`](https://github.com/BrunodosSantosVaz/big-bang/blob/94155836a981e9912a59f2c826afcff7baa4f073/.bigbang/bb/controller.py)
- [`.bigbang/bb/flow_cli.py`](https://github.com/BrunodosSantosVaz/big-bang/blob/94155836a981e9912a59f2c826afcff7baa4f073/.bigbang/bb/flow_cli.py)

## Integração com a esteira própria (#251)

A publicação do perfil framework delega a promoção ao verificador de pacote/.sha256, sem reconstruir nem renomear os assets do atualizador.
