# Quadro único e controlador da v3

Funcionalidade `BB-F-051` · requisito `RF-BB-051` · versão documentada **2.0.1** · código `39da568ec0255bcd0ee319e5018e9d7035450d18`.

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

Na esteira própria do framework, a guarda do conteúdo do PR usa a política identificada pela configuração confiável da base. A ausência de STACK.md no manifesto desse framework só permite conteúdo sem dependências diretas de execução; pacotes sem tabela e ecossistemas não suportados são recusados. Projetos de sistema mantêm a guarda documental anterior, mesmo que o PR acrescente uma configuração exclusiva falsa.

Na origem do framework, a busca de dependências inclui o código e os manifestos dentro de .bigbang/, além da raiz do repositório. Os exemplos de desenvolvimento em .bigbang/tests/ são fixtures de teste e não declaram pacotes de execução. A mesma abrangência vale quando uma tabela STACK.md estiver declarada. Sistemas conservam a exclusão do framework herdado e todos os demais comportamentos anteriores.

## Alternativas e erros

Arrastar um cartão no Project de conta pessoal não gera evento: a reconciliação devolve o cartão ao estado registrado e comenta na issue como mover corretamente; recusas do controlador não são erros, apenas não movem. O controlador só ignora recusas das regras; erro de transporte falha o run. A posse só é liberada depois que o cartão saiu de In Review, e um evento `closed` atrasado de um PR reaberto não muda nada.

## Permissões

O controlador é o único escritor das travas e do quadro; label de decisão continua exclusiva do dono (bb decision); o Project público continua somente leitura para visitantes.

## Resultados

Um quadro único coerente com o histórico auditável das issues, tarefas fechadas no merge, progresso nativo correto e retrabalho registrado com motivo, origem, retorno e tentativas.

## Referência da implementação

Os símbolos abaixo compõem o inventário real do módulo, incluindo auxiliares internos; não representam APIs públicas independentes.

### board.py

[Implementação revisada](https://github.com/BrunodosSantosVaz/big-bang/blob/39da568ec0255bcd0ee319e5018e9d7035450d18/.bigbang/bb/board.py).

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

[Implementação revisada](https://github.com/BrunodosSantosVaz/big-bang/blob/39da568ec0255bcd0ee319e5018e9d7035450d18/.bigbang/bb/controller.py).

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

[Implementação revisada](https://github.com/BrunodosSantosVaz/big-bang/blob/39da568ec0255bcd0ee319e5018e9d7035450d18/.bigbang/bb/flow_cli.py).

| Símbolo | Linha |
| --- | --- |
| `register` | 9 |
| `_migrate` | 125 |
| `_load` | 157 |
| `_context` | 163 |
| `_labels` | 175 |
| `_create` | 182 |
| `_refuse_autonomy` | 197 |
| `_autonomy_check` | 206 |
| `_reconcile` | 214 |
| `_show` | 223 |
| `_move` | 233 |
| `_today` | 242 |
| `_sprint_start` | 247 |
| `_branches` | 258 |
| `_merge` | 266 |
| `_release_cut` | 274 |
| `_release_items` | 287 |
| `_release_gate` | 296 |
| `_flag_path` | 309 |
| `_flag_list` | 314 |
| `_flag_switch` | 325 |
| `_flags_by_agent` | 337 |
| `_pr_rules` | 343 |
| `_escaping_links` | 380 |
| `_content_problems` | 395 |
| `_actor` | 414 |
| `_candidate_ready` | 418 |
| `_release_publish` | 427 |
| `_release_maintenance` | 459 |
| `_qa_reject` | 474 |
| `_qa_verdict` | 486 |
| `_cleanup` | 497 |
| `_controller` | 512 |
| `promote` | 440 |
| `open_project` | 140 |
| `create_project` | 142 |


## Cenários e rastreabilidade

- [`.bigbang/tests/test_board_v3.py:test_catalog_covers_every_v3_label_the_rules_read`](https://github.com/BrunodosSantosVaz/big-bang/blob/39da568ec0255bcd0ee319e5018e9d7035450d18/.bigbang/tests/test_board_v3.py)
- [`.bigbang/tests/test_board_v3.py:test_labels_command_is_idempotent`](https://github.com/BrunodosSantosVaz/big-bang/blob/39da568ec0255bcd0ee319e5018e9d7035450d18/.bigbang/tests/test_board_v3.py)
- [`.bigbang/tests/test_board_v3.py:test_project_fields_and_fifteen_states`](https://github.com/BrunodosSantosVaz/big-bang/blob/39da568ec0255bcd0ee319e5018e9d7035450d18/.bigbang/tests/test_board_v3.py)
- [`.bigbang/tests/test_board_v3.py:test_initial_state_by_kind`](https://github.com/BrunodosSantosVaz/big-bang/blob/39da568ec0255bcd0ee319e5018e9d7035450d18/.bigbang/tests/test_board_v3.py)
- [`.bigbang/tests/test_board_v3.py:test_owner_moves_epic_through_planning_with_receipts_and_board`](https://github.com/BrunodosSantosVaz/big-bang/blob/39da568ec0255bcd0ee319e5018e9d7035450d18/.bigbang/tests/test_board_v3.py)
- [`.bigbang/tests/test_board_v3.py:test_agent_cannot_pass_an_owner_gate_in_normal_mode`](https://github.com/BrunodosSantosVaz/big-bang/blob/39da568ec0255bcd0ee319e5018e9d7035450d18/.bigbang/tests/test_board_v3.py)
- [`.bigbang/tests/test_board_v3.py:test_claiming_to_be_the_owner_is_not_an_approval`](https://github.com/BrunodosSantosVaz/big-bang/blob/39da568ec0255bcd0ee319e5018e9d7035450d18/.bigbang/tests/test_board_v3.py)
- [`.bigbang/tests/test_board_v3.py:test_flash_sensitive_refinement_goes_to_the_owner`](https://github.com/BrunodosSantosVaz/big-bang/blob/39da568ec0255bcd0ee319e5018e9d7035450d18/.bigbang/tests/test_board_v3.py)
- [`.bigbang/tests/test_board_v3.py:test_qa_rejection_and_epic_cancellation_need_the_owner_decision`](https://github.com/BrunodosSantosVaz/big-bang/blob/39da568ec0255bcd0ee319e5018e9d7035450d18/.bigbang/tests/test_board_v3.py)
- [`.bigbang/tests/test_board_v3.py:test_a_rejection_withdraws_the_decisions_from_the_return_stage_on`](https://github.com/BrunodosSantosVaz/big-bang/blob/39da568ec0255bcd0ee319e5018e9d7035450d18/.bigbang/tests/test_board_v3.py)
- [`.bigbang/tests/test_board_v3.py:test_qa_and_publish_risk_come_from_the_changed_paths`](https://github.com/BrunodosSantosVaz/big-bang/blob/39da568ec0255bcd0ee319e5018e9d7035450d18/.bigbang/tests/test_board_v3.py)
- [`.bigbang/tests/test_board_v3.py:test_flash_qa_human_stays_with_the_owner_at_any_risk`](https://github.com/BrunodosSantosVaz/big-bang/blob/39da568ec0255bcd0ee319e5018e9d7035450d18/.bigbang/tests/test_board_v3.py)
- [`.bigbang/tests/test_board_v3.py:test_flash_delegated_qa_needs_an_independent_qa_receipt`](https://github.com/BrunodosSantosVaz/big-bang/blob/39da568ec0255bcd0ee319e5018e9d7035450d18/.bigbang/tests/test_board_v3.py)
- [`.bigbang/tests/test_board_v3.py:test_qa_verdict_needs_a_declared_agent_and_the_current_candidate`](https://github.com/BrunodosSantosVaz/big-bang/blob/39da568ec0255bcd0ee319e5018e9d7035450d18/.bigbang/tests/test_board_v3.py)
- [`.bigbang/tests/test_board_v3.py:test_delegated_qa_rejection_needs_evidence_and_a_candidate`](https://github.com/BrunodosSantosVaz/big-bang/blob/39da568ec0255bcd0ee319e5018e9d7035450d18/.bigbang/tests/test_board_v3.py)
- [`.bigbang/tests/test_board_v3.py:test_without_a_current_candidate_no_verdict_counts`](https://github.com/BrunodosSantosVaz/big-bang/blob/39da568ec0255bcd0ee319e5018e9d7035450d18/.bigbang/tests/test_board_v3.py)
- [`.bigbang/tests/test_board_v3.py:test_going_back_without_rejection_also_withdraws_the_decisions`](https://github.com/BrunodosSantosVaz/big-bang/blob/39da568ec0255bcd0ee319e5018e9d7035450d18/.bigbang/tests/test_board_v3.py)
- [`.bigbang/tests/test_board_v3.py:test_delivery_paths_read_only_prs_updated_since_the_children_exist`](https://github.com/BrunodosSantosVaz/big-bang/blob/39da568ec0255bcd0ee319e5018e9d7035450d18/.bigbang/tests/test_board_v3.py)
- [`.bigbang/tests/test_board_v3.py:test_a_child_attached_late_still_counts_its_older_prs`](https://github.com/BrunodosSantosVaz/big-bang/blob/39da568ec0255bcd0ee319e5018e9d7035450d18/.bigbang/tests/test_board_v3.py)
- [`.bigbang/tests/test_board_v3.py:test_prs_of_the_epic_itself_count_even_before_its_children`](https://github.com/BrunodosSantosVaz/big-bang/blob/39da568ec0255bcd0ee319e5018e9d7035450d18/.bigbang/tests/test_board_v3.py)
- [`.bigbang/tests/test_board_v3.py:test_effects_happen_before_the_receipt`](https://github.com/BrunodosSantosVaz/big-bang/blob/39da568ec0255bcd0ee319e5018e9d7035450d18/.bigbang/tests/test_board_v3.py)
- [`.bigbang/tests/test_board_v3.py:test_attempts_come_from_receipts_and_the_limit_blocks`](https://github.com/BrunodosSantosVaz/big-bang/blob/39da568ec0255bcd0ee319e5018e9d7035450d18/.bigbang/tests/test_board_v3.py)
- [`.bigbang/tests/test_board_v3.py:test_agent_passes_common_gates_in_flash`](https://github.com/BrunodosSantosVaz/big-bang/blob/39da568ec0255bcd0ee319e5018e9d7035450d18/.bigbang/tests/test_board_v3.py)
- [`.bigbang/tests/test_board_v3.py:test_decision_label_is_the_owner_approval`](https://github.com/BrunodosSantosVaz/big-bang/blob/39da568ec0255bcd0ee319e5018e9d7035450d18/.bigbang/tests/test_board_v3.py)
- [`.bigbang/tests/test_board_v3.py:test_task_done_closes_the_issue_and_cancelled_is_not_planned`](https://github.com/BrunodosSantosVaz/big-bang/blob/39da568ec0255bcd0ee319e5018e9d7035450d18/.bigbang/tests/test_board_v3.py)
- [`.bigbang/tests/test_board_v3.py:test_rejection_records_reason_label_and_return`](https://github.com/BrunodosSantosVaz/big-bang/blob/39da568ec0255bcd0ee319e5018e9d7035450d18/.bigbang/tests/test_board_v3.py)
- [`.bigbang/tests/test_board_v3.py:test_replayed_event_writes_nothing_new`](https://github.com/BrunodosSantosVaz/big-bang/blob/39da568ec0255bcd0ee319e5018e9d7035450d18/.bigbang/tests/test_board_v3.py)
- [`.bigbang/tests/test_board_v3.py:test_blocked_task_cannot_start`](https://github.com/BrunodosSantosVaz/big-bang/blob/39da568ec0255bcd0ee319e5018e9d7035450d18/.bigbang/tests/test_board_v3.py)
- [`.bigbang/tests/test_board_v3.py:test_facts_from_github`](https://github.com/BrunodosSantosVaz/big-bang/blob/39da568ec0255bcd0ee319e5018e9d7035450d18/.bigbang/tests/test_board_v3.py)
- [`.bigbang/tests/test_board_v3.py:test_new_issue_enters_the_board_in_its_initial_state`](https://github.com/BrunodosSantosVaz/big-bang/blob/39da568ec0255bcd0ee319e5018e9d7035450d18/.bigbang/tests/test_board_v3.py)
- [`.bigbang/tests/test_board_v3.py:test_epic_form_answers_become_v3_labels_and_native_dependencies`](https://github.com/BrunodosSantosVaz/big-bang/blob/39da568ec0255bcd0ee319e5018e9d7035450d18/.bigbang/tests/test_board_v3.py)
- [`.bigbang/tests/test_board_v3.py:test_pr_lifecycle_moves_the_task_and_closes_it_on_merge`](https://github.com/BrunodosSantosVaz/big-bang/blob/39da568ec0255bcd0ee319e5018e9d7035450d18/.bigbang/tests/test_board_v3.py)
- [`.bigbang/tests/test_board_v3.py:test_pr_closed_without_merge_goes_back_to_coding`](https://github.com/BrunodosSantosVaz/big-bang/blob/39da568ec0255bcd0ee319e5018e9d7035450d18/.bigbang/tests/test_board_v3.py)
- [`.bigbang/tests/test_board_v3.py:test_foreign_branches_and_events_are_ignored`](https://github.com/BrunodosSantosVaz/big-bang/blob/39da568ec0255bcd0ee319e5018e9d7035450d18/.bigbang/tests/test_board_v3.py)
- [`.bigbang/tests/test_board_v3.py:test_backlog_and_selection_decisions_advance_the_epic`](https://github.com/BrunodosSantosVaz/big-bang/blob/39da568ec0255bcd0ee319e5018e9d7035450d18/.bigbang/tests/test_board_v3.py)
- [`.bigbang/tests/test_board_v3.py:test_merge_refused_keeps_the_claim`](https://github.com/BrunodosSantosVaz/big-bang/blob/39da568ec0255bcd0ee319e5018e9d7035450d18/.bigbang/tests/test_board_v3.py)
- [`.bigbang/tests/test_board_v3.py:test_retried_merge_event_releases_a_claim_left_behind`](https://github.com/BrunodosSantosVaz/big-bang/blob/39da568ec0255bcd0ee319e5018e9d7035450d18/.bigbang/tests/test_board_v3.py)
- [`.bigbang/tests/test_board_v3.py:test_retried_merge_event_keeps_a_claim_taken_after_the_merge`](https://github.com/BrunodosSantosVaz/big-bang/blob/39da568ec0255bcd0ee319e5018e9d7035450d18/.bigbang/tests/test_board_v3.py)
- [`.bigbang/tests/test_board_v3.py:test_bugfix_branches_are_read_by_the_controller`](https://github.com/BrunodosSantosVaz/big-bang/blob/39da568ec0255bcd0ee319e5018e9d7035450d18/.bigbang/tests/test_board_v3.py)
- [`.bigbang/tests/test_board_v3.py:test_late_closed_event_of_a_reopened_pr_is_ignored`](https://github.com/BrunodosSantosVaz/big-bang/blob/39da568ec0255bcd0ee319e5018e9d7035450d18/.bigbang/tests/test_board_v3.py)
- [`.bigbang/tests/test_board_v3.py:test_decision_label_advances_the_epic`](https://github.com/BrunodosSantosVaz/big-bang/blob/39da568ec0255bcd0ee319e5018e9d7035450d18/.bigbang/tests/test_board_v3.py)
- [`.bigbang/tests/test_board_v3.py:test_schedule_reconciles_the_board_and_marks_stale_claims`](https://github.com/BrunodosSantosVaz/big-bang/blob/39da568ec0255bcd0ee319e5018e9d7035450d18/.bigbang/tests/test_board_v3.py)
- [`.bigbang/tests/test_board_v3.py:test_fields_are_created_and_status_options_replaced_keeping_ids`](https://github.com/BrunodosSantosVaz/big-bang/blob/39da568ec0255bcd0ee319e5018e9d7035450d18/.bigbang/tests/test_board_v3.py)
- [`.bigbang/tests/test_board_v3.py:test_set_values_by_type`](https://github.com/BrunodosSantosVaz/big-bang/blob/39da568ec0255bcd0ee319e5018e9d7035450d18/.bigbang/tests/test_board_v3.py)
- [`.bigbang/tests/test_board_v3.py:test_items_of_other_repositories_are_ignored`](https://github.com/BrunodosSantosVaz/big-bang/blob/39da568ec0255bcd0ee319e5018e9d7035450d18/.bigbang/tests/test_board_v3.py)
- [`.bigbang/tests/test_framework_stack.py:test_public_framework_without_runtime_packages_passes_the_content_gate`](https://github.com/BrunodosSantosVaz/big-bang/blob/39da568ec0255bcd0ee319e5018e9d7035450d18/.bigbang/tests/test_framework_stack.py)
- [`.bigbang/tests/test_framework_stack.py:test_framework_runtime_package_without_an_approved_table_is_refused`](https://github.com/BrunodosSantosVaz/big-bang/blob/39da568ec0255bcd0ee319e5018e9d7035450d18/.bigbang/tests/test_framework_stack.py)
- [`.bigbang/tests/test_framework_stack.py:test_framework_unreadable_dependency_ecosystem_is_still_refused`](https://github.com/BrunodosSantosVaz/big-bang/blob/39da568ec0255bcd0ee319e5018e9d7035450d18/.bigbang/tests/test_framework_stack.py)
- [`.bigbang/tests/test_framework_stack.py:test_pr_content_cannot_select_the_framework_policy_for_a_system_base`](https://github.com/BrunodosSantosVaz/big-bang/blob/39da568ec0255bcd0ee319e5018e9d7035450d18/.bigbang/tests/test_framework_stack.py)
- [`.bigbang/tests/test_framework_stack.py:test_a_declared_stack_page_is_required_even_for_the_framework`](https://github.com/BrunodosSantosVaz/big-bang/blob/39da568ec0255bcd0ee319e5018e9d7035450d18/.bigbang/tests/test_framework_stack.py)
- [`.bigbang/tests/test_framework_stack.py:test_a_declared_stack_keeps_the_normal_approved_package_table`](https://github.com/BrunodosSantosVaz/big-bang/blob/39da568ec0255bcd0ee319e5018e9d7035450d18/.bigbang/tests/test_framework_stack.py)
- [`.bigbang/tests/test_framework_stack.py:test_standalone_framework_stack_guard_uses_the_same_checks`](https://github.com/BrunodosSantosVaz/big-bang/blob/39da568ec0255bcd0ee319e5018e9d7035450d18/.bigbang/tests/test_framework_stack.py)
- [`.bigbang/tests/test_framework_stack.py:test_public_framework_without_runtime_packages_passes_the_content_gate`](https://github.com/BrunodosSantosVaz/big-bang/blob/39da568ec0255bcd0ee319e5018e9d7035450d18/.bigbang/tests/test_framework_stack.py)
- [`.bigbang/tests/test_framework_stack.py:test_framework_runtime_package_without_an_approved_table_is_refused`](https://github.com/BrunodosSantosVaz/big-bang/blob/39da568ec0255bcd0ee319e5018e9d7035450d18/.bigbang/tests/test_framework_stack.py)
- [`.bigbang/tests/test_framework_stack.py:test_framework_unreadable_dependency_ecosystem_is_still_refused`](https://github.com/BrunodosSantosVaz/big-bang/blob/39da568ec0255bcd0ee319e5018e9d7035450d18/.bigbang/tests/test_framework_stack.py)
- [`.bigbang/tests/test_framework_stack.py:test_pr_content_cannot_select_the_framework_policy_for_a_system_base`](https://github.com/BrunodosSantosVaz/big-bang/blob/39da568ec0255bcd0ee319e5018e9d7035450d18/.bigbang/tests/test_framework_stack.py)
- [`.bigbang/tests/test_framework_stack.py:test_a_declared_stack_page_is_required_even_for_the_framework`](https://github.com/BrunodosSantosVaz/big-bang/blob/39da568ec0255bcd0ee319e5018e9d7035450d18/.bigbang/tests/test_framework_stack.py)
- [`.bigbang/tests/test_framework_stack.py:test_a_declared_stack_keeps_the_normal_approved_package_table`](https://github.com/BrunodosSantosVaz/big-bang/blob/39da568ec0255bcd0ee319e5018e9d7035450d18/.bigbang/tests/test_framework_stack.py)
- [`.bigbang/tests/test_framework_stack.py:test_standalone_framework_stack_guard_uses_the_same_checks`](https://github.com/BrunodosSantosVaz/big-bang/blob/39da568ec0255bcd0ee319e5018e9d7035450d18/.bigbang/tests/test_framework_stack.py)
- [`.bigbang/tests/test_framework_stack.py:test_framework_runtime_manifests_inside_bigbang_are_refused_by_both_gates`](https://github.com/BrunodosSantosVaz/big-bang/blob/39da568ec0255bcd0ee319e5018e9d7035450d18/.bigbang/tests/test_framework_stack.py)
- [`.bigbang/tests/test_framework_stack.py:test_framework_unsupported_ecosystem_inside_bigbang_is_refused`](https://github.com/BrunodosSantosVaz/big-bang/blob/39da568ec0255bcd0ee319e5018e9d7035450d18/.bigbang/tests/test_framework_stack.py)
- [`.bigbang/tests/test_framework_stack.py:test_framework_test_fixtures_are_not_runtime_dependency_declarations`](https://github.com/BrunodosSantosVaz/big-bang/blob/39da568ec0255bcd0ee319e5018e9d7035450d18/.bigbang/tests/test_framework_stack.py)
- [`.bigbang/tests/test_framework_stack.py:test_a_declared_stack_checks_approved_and_unapproved_framework_packages`](https://github.com/BrunodosSantosVaz/big-bang/blob/39da568ec0255bcd0ee319e5018e9d7035450d18/.bigbang/tests/test_framework_stack.py)
- [`.bigbang/tests/test_framework_stack.py:test_normal_system_stack_guard_keeps_ignoring_the_inherited_framework`](https://github.com/BrunodosSantosVaz/big-bang/blob/39da568ec0255bcd0ee319e5018e9d7035450d18/.bigbang/tests/test_framework_stack.py)
- [`.bigbang/tests/test_framework_stack.py:test_packaged_framework_directories_are_not_skipped_as_system_build_outputs`](https://github.com/BrunodosSantosVaz/big-bang/blob/39da568ec0255bcd0ee319e5018e9d7035450d18/.bigbang/tests/test_framework_stack.py)

[Requisitos](Requisitos) · [Matriz de rastreabilidade](Rastreabilidade) · [Referência CLI](Referencia-CLI)


## Fontes rastreadas

- [`.bigbang/bb/board.py`](https://github.com/BrunodosSantosVaz/big-bang/blob/39da568ec0255bcd0ee319e5018e9d7035450d18/.bigbang/bb/board.py)
- [`.bigbang/bb/controller.py`](https://github.com/BrunodosSantosVaz/big-bang/blob/39da568ec0255bcd0ee319e5018e9d7035450d18/.bigbang/bb/controller.py)
- [`.bigbang/bb/flow_cli.py`](https://github.com/BrunodosSantosVaz/big-bang/blob/39da568ec0255bcd0ee319e5018e9d7035450d18/.bigbang/bb/flow_cli.py)
