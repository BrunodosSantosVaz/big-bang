# Fluxo agrupador e entrega da v3

Funcionalidade `BB-F-052` · requisito `RF-BB-052` · versão documentada **2.0.1** · código `a60482e41f4c99e31b2e7611554fd0f7d7c923fc`.

## Finalidade

Executar o modelo de trabalho B (ADR-0022): o épico agrupa tarefas que nascem da develop e fecham no merge; a release é cortada da develop e o que mudou o artefato sem homologação vai para produção com a feature flag desligada; a publicação promove os mesmos bytes da candidata.

## Atores

Dono (decisões registradas: seleção, homologação, aprovação do ambiente de produção), IAs com posse confirmada, o controlador e os botões Start sprint, Create branches, Merge PR, Cut release, Candidate, Publish, Publish maintenance, QA reject e Cleanup.

## Pré-condições

Projeto com workflow.model = grouping, quadro único, branch develop, decisão de flag do épico quando ele muda o artefato e o mecanismo de flags declarado pela stack; token do projeto com permissão de escrita.

## Fluxo principal

bb sprint start cria teste, tarefas e documentação como sub-issues com dependências nativas e a branch de teste da develop; bb branches cria as desbloqueadas; bb merge mescla PR aprovado com o gate verde no SHA exato; bb release cut corta release/x.y.z com trava de versão e milestone; a candidata leva os épicos para QA; bb release publish confere o portão, mescla na main, promove a candidata, conclui os épicos entregues, fecha o milestone e devolve a main para a develop.

## Validações

Merge nunca na main; aprovação nos dois idiomas; portão da release exige épico homologado ou com a flag desligada, testes de aceite pendentes só de épicos no escuro, nenhuma issue que bloqueie produção, candidata igual à ponta da release e PR da release verde; manutenção só sem mudança de artefato.

## Alternativas e erros

Reprovação na homologação registrada pelo dono (qa:rejected) cria uma tarefa de correção a partir da release e uma nova candidata; conflito ao devolver a main abre um PR de sync com conflict; promoção que falha não conclui nenhum épico; publicar de novo não duplica nada. No QA delegado (qa:agent, risco que o modo permite delegar), um agente sem posse no épico nem nas tarefas registra o veredito com bb qa verdict; com qa:human a homologação é sempre do dono.

## Permissões

Publicação só depois da aprovação do ambiente production; correções e reprovações exigem a decisão registrada do dono; quem entrega nunca homologa; a faxina nunca apaga main, develop, releases, tags nem refs de trava (só relata posses vencidas há mais de uma semana) e só remove branches mescladas de issues fechadas sem PR aberto.

## Resultados

Entregas com escopo controlado por flag, tarefas concluídas no merge, homologação sobre a candidata exata, produção com o artefato homologado e o repositório limpo depois de cada ciclo.

## Referência da implementação

Os símbolos abaixo compõem o inventário real do módulo, incluindo auxiliares internos; não representam APIs públicas independentes.

### flags.py

[Implementação revisada](https://github.com/BrunodosSantosVaz/big-bang/blob/a60482e41f4c99e31b2e7611554fd0f7d7c923fc/.bigbang/bb/flags.py).

| Símbolo | Linha |
| --- | --- |
| `_field` | 16 |
| `parse` | 20 |
| `switch` | 58 |
| `_by_epic` | 80 |
| `release_problems` | 84 |
| `pending_problems` | 98 |

### flows.py

[Implementação revisada](https://github.com/BrunodosSantosVaz/big-bang/blob/a60482e41f4c99e31b2e7611554fd0f7d7c923fc/.bigbang/bb/flows.py).

| Símbolo | Linha |
| --- | --- |
| `_trusted` | 17 |
| `_sprint_option` | 21 |
| `_children_by_role` | 32 |
| `_legacy_view` | 41 |
| `start_sprint` | 45 |
| `_block` | 108 |
| `create_branches` | 115 |
| `_has` | 143 |
| `merge_pr` | 147 |
| `current_version` | 182 |
| `release_items` | 187 |
| `cut_release` | 198 |
| `release_gate` | 236 |
| `child` | 73 |

### delivery.py

[Implementação revisada](https://github.com/BrunodosSantosVaz/big-bang/blob/a60482e41f4c99e31b2e7611554fd0f7d7c923fc/.bigbang/bb/delivery.py).

| Símbolo | Linha |
| --- | --- |
| `_now` | 19 |
| `_trusted` | 23 |
| `_milestone` | 27 |
| `_epics` | 34 |
| `_has` | 38 |
| `candidate_ready` | 42 |
| `_flags` | 72 |
| `_green` | 80 |
| `_return_main` | 86 |
| `_latest_candidate` | 98 |
| `publish` | 107 |
| `publish_maintenance` | 171 |
| `correction_task` | 188 |
| `cleanup` | 215 |


## Cenários e rastreabilidade

- [`.bigbang/tests/test_grouping_v3.py:test_both_languages_read_the_same`](https://github.com/BrunodosSantosVaz/big-bang/blob/a60482e41f4c99e31b2e7611554fd0f7d7c923fc/.bigbang/tests/test_grouping_v3.py)
- [`.bigbang/tests/test_grouping_v3.py:test_invalid_entries_are_refused`](https://github.com/BrunodosSantosVaz/big-bang/blob/a60482e41f4c99e31b2e7611554fd0f7d7c923fc/.bigbang/tests/test_grouping_v3.py)
- [`.bigbang/tests/test_grouping_v3.py:test_switch_keeps_the_file_and_its_language`](https://github.com/BrunodosSantosVaz/big-bang/blob/a60482e41f4c99e31b2e7611554fd0f7d7c923fc/.bigbang/tests/test_grouping_v3.py)
- [`.bigbang/tests/test_grouping_v3.py:test_release_gate`](https://github.com/BrunodosSantosVaz/big-bang/blob/a60482e41f4c99e31b2e7611554fd0f7d7c923fc/.bigbang/tests/test_grouping_v3.py)
- [`.bigbang/tests/test_grouping_v3.py:test_pending_acceptance_only_for_dark_epics`](https://github.com/BrunodosSantosVaz/big-bang/blob/a60482e41f4c99e31b2e7611554fd0f7d7c923fc/.bigbang/tests/test_grouping_v3.py)
- [`.bigbang/tests/test_grouping_v3.py:test_v3_targets`](https://github.com/BrunodosSantosVaz/big-bang/blob/a60482e41f4c99e31b2e7611554fd0f7d7c923fc/.bigbang/tests/test_grouping_v3.py)
- [`.bigbang/tests/test_grouping_v3.py:test_start_sprint_creates_children_dependencies_and_test_branch`](https://github.com/BrunodosSantosVaz/big-bang/blob/a60482e41f4c99e31b2e7611554fd0f7d7c923fc/.bigbang/tests/test_grouping_v3.py)
- [`.bigbang/tests/test_grouping_v3.py:test_start_sprint_is_idempotent`](https://github.com/BrunodosSantosVaz/big-bang/blob/a60482e41f4c99e31b2e7611554fd0f7d7c923fc/.bigbang/tests/test_grouping_v3.py)
- [`.bigbang/tests/test_grouping_v3.py:test_epic_without_readiness_is_refused_with_reasons`](https://github.com/BrunodosSantosVaz/big-bang/blob/a60482e41f4c99e31b2e7611554fd0f7d7c923fc/.bigbang/tests/test_grouping_v3.py)
- [`.bigbang/tests/test_grouping_v3.py:test_create_branches_from_develop_when_unblocked`](https://github.com/BrunodosSantosVaz/big-bang/blob/a60482e41f4c99e31b2e7611554fd0f7d7c923fc/.bigbang/tests/test_grouping_v3.py)
- [`.bigbang/tests/test_grouping_v3.py:test_docs_branch_only_after_every_task`](https://github.com/BrunodosSantosVaz/big-bang/blob/a60482e41f4c99e31b2e7611554fd0f7d7c923fc/.bigbang/tests/test_grouping_v3.py)
- [`.bigbang/tests/test_grouping_v3.py:test_merge_needs_approval_and_a_green_gate_on_the_exact_head`](https://github.com/BrunodosSantosVaz/big-bang/blob/a60482e41f4c99e31b2e7611554fd0f7d7c923fc/.bigbang/tests/test_grouping_v3.py)
- [`.bigbang/tests/test_grouping_v3.py:test_legacy_spelling_of_the_approval_counts`](https://github.com/BrunodosSantosVaz/big-bang/blob/a60482e41f4c99e31b2e7611554fd0f7d7c923fc/.bigbang/tests/test_grouping_v3.py)
- [`.bigbang/tests/test_grouping_v3.py:test_never_into_main_and_never_outside_the_branch_model`](https://github.com/BrunodosSantosVaz/big-bang/blob/a60482e41f4c99e31b2e7611554fd0f7d7c923fc/.bigbang/tests/test_grouping_v3.py)
- [`.bigbang/tests/test_grouping_v3.py:test_human_test_review_needs_the_owner_decision`](https://github.com/BrunodosSantosVaz/big-bang/blob/a60482e41f4c99e31b2e7611554fd0f7d7c923fc/.bigbang/tests/test_grouping_v3.py)
- [`.bigbang/tests/test_grouping_v3.py:test_cut_release_from_develop_with_version_lock_and_milestone`](https://github.com/BrunodosSantosVaz/big-bang/blob/a60482e41f4c99e31b2e7611554fd0f7d7c923fc/.bigbang/tests/test_grouping_v3.py)
- [`.bigbang/tests/test_grouping_v3.py:test_release_items_for_the_changelog`](https://github.com/BrunodosSantosVaz/big-bang/blob/a60482e41f4c99e31b2e7611554fd0f7d7c923fc/.bigbang/tests/test_grouping_v3.py)
- [`.bigbang/tests/test_grouping_v3.py:test_nothing_to_release`](https://github.com/BrunodosSantosVaz/big-bang/blob/a60482e41f4c99e31b2e7611554fd0f7d7c923fc/.bigbang/tests/test_grouping_v3.py)
- [`.bigbang/tests/test_grouping_v3.py:test_release_gate_reads_flags_and_pending_marks`](https://github.com/BrunodosSantosVaz/big-bang/blob/a60482e41f4c99e31b2e7611554fd0f7d7c923fc/.bigbang/tests/test_grouping_v3.py)
- [`.bigbang/tests/test_grouping_v3.py:test_flash_delegates_sensitive_review_unless_human_was_asked`](https://github.com/BrunodosSantosVaz/big-bang/blob/a60482e41f4c99e31b2e7611554fd0f7d7c923fc/.bigbang/tests/test_grouping_v3.py)
- [`.bigbang/tests/test_grouping_v3.py:test_no_release_epic_cannot_change_the_artifact`](https://github.com/BrunodosSantosVaz/big-bang/blob/a60482e41f4c99e31b2e7611554fd0f7d7c923fc/.bigbang/tests/test_grouping_v3.py)
- [`.bigbang/tests/test_grouping_v3.py:test_release_pr_skips_the_acceptance_lock`](https://github.com/BrunodosSantosVaz/big-bang/blob/a60482e41f4c99e31b2e7611554fd0f7d7c923fc/.bigbang/tests/test_grouping_v3.py)
- [`.bigbang/tests/test_grouping_v3.py:test_clean_task_pr`](https://github.com/BrunodosSantosVaz/big-bang/blob/a60482e41f4c99e31b2e7611554fd0f7d7c923fc/.bigbang/tests/test_grouping_v3.py)
- [`.bigbang/tests/test_grouping_v3.py:test_branch_title_and_refs`](https://github.com/BrunodosSantosVaz/big-bang/blob/a60482e41f4c99e31b2e7611554fd0f7d7c923fc/.bigbang/tests/test_grouping_v3.py)
- [`.bigbang/tests/test_grouping_v3.py:test_artifact_code_needs_the_epic_flag_decision`](https://github.com/BrunodosSantosVaz/big-bang/blob/a60482e41f4c99e31b2e7611554fd0f7d7c923fc/.bigbang/tests/test_grouping_v3.py)
- [`.bigbang/tests/test_grouping_v3.py:test_no_release_follows_the_artifact_paths`](https://github.com/BrunodosSantosVaz/big-bang/blob/a60482e41f4c99e31b2e7611554fd0f7d7c923fc/.bigbang/tests/test_grouping_v3.py)
- [`.bigbang/tests/test_grouping_v3.py:test_sensitive_paths_ask_for_the_owner_unless_he_said_otherwise`](https://github.com/BrunodosSantosVaz/big-bang/blob/a60482e41f4c99e31b2e7611554fd0f7d7c923fc/.bigbang/tests/test_grouping_v3.py)
- [`.bigbang/tests/test_grouping_v3.py:test_acceptance_lock`](https://github.com/BrunodosSantosVaz/big-bang/blob/a60482e41f4c99e31b2e7611554fd0f7d7c923fc/.bigbang/tests/test_grouping_v3.py)
- [`.bigbang/tests/test_grouping_v3.py:test_v3_tree_is_generated_and_verified`](https://github.com/BrunodosSantosVaz/big-bang/blob/a60482e41f4c99e31b2e7611554fd0f7d7c923fc/.bigbang/tests/test_grouping_v3.py)
- [`.bigbang/tests/test_delivery_v3.py:test_epics_go_to_qa_or_releasing_and_the_release_pr_opens_once`](https://github.com/BrunodosSantosVaz/big-bang/blob/a60482e41f4c99e31b2e7611554fd0f7d7c923fc/.bigbang/tests/test_delivery_v3.py)
- [`.bigbang/tests/test_delivery_v3.py:test_an_epic_with_open_tasks_does_not_enter_qa`](https://github.com/BrunodosSantosVaz/big-bang/blob/a60482e41f4c99e31b2e7611554fd0f7d7c923fc/.bigbang/tests/test_delivery_v3.py)
- [`.bigbang/tests/test_delivery_v3.py:test_the_same_candidate_is_promoted_after_the_merge`](https://github.com/BrunodosSantosVaz/big-bang/blob/a60482e41f4c99e31b2e7611554fd0f7d7c923fc/.bigbang/tests/test_delivery_v3.py)
- [`.bigbang/tests/test_delivery_v3.py:test_failed_promotion_concludes_nothing`](https://github.com/BrunodosSantosVaz/big-bang/blob/a60482e41f4c99e31b2e7611554fd0f7d7c923fc/.bigbang/tests/test_delivery_v3.py)
- [`.bigbang/tests/test_delivery_v3.py:test_open_blocking_issue_refuses`](https://github.com/BrunodosSantosVaz/big-bang/blob/a60482e41f4c99e31b2e7611554fd0f7d7c923fc/.bigbang/tests/test_delivery_v3.py)
- [`.bigbang/tests/test_delivery_v3.py:test_release_changed_after_the_candidate_refuses`](https://github.com/BrunodosSantosVaz/big-bang/blob/a60482e41f4c99e31b2e7611554fd0f7d7c923fc/.bigbang/tests/test_delivery_v3.py)
- [`.bigbang/tests/test_delivery_v3.py:test_dark_epic_ships_but_stays_in_qa_until_approved`](https://github.com/BrunodosSantosVaz/big-bang/blob/a60482e41f4c99e31b2e7611554fd0f7d7c923fc/.bigbang/tests/test_delivery_v3.py)
- [`.bigbang/tests/test_delivery_v3.py:test_approved_epic_with_flag_on_is_done`](https://github.com/BrunodosSantosVaz/big-bang/blob/a60482e41f4c99e31b2e7611554fd0f7d7c923fc/.bigbang/tests/test_delivery_v3.py)
- [`.bigbang/tests/test_delivery_v3.py:test_gate_refuses_flag_on_without_approval`](https://github.com/BrunodosSantosVaz/big-bang/blob/a60482e41f4c99e31b2e7611554fd0f7d7c923fc/.bigbang/tests/test_delivery_v3.py)
- [`.bigbang/tests/test_delivery_v3.py:test_gate_refuses_a_red_release_pr`](https://github.com/BrunodosSantosVaz/big-bang/blob/a60482e41f4c99e31b2e7611554fd0f7d7c923fc/.bigbang/tests/test_delivery_v3.py)
- [`.bigbang/tests/test_delivery_v3.py:test_conflict_returning_main_opens_a_sync_pr`](https://github.com/BrunodosSantosVaz/big-bang/blob/a60482e41f4c99e31b2e7611554fd0f7d7c923fc/.bigbang/tests/test_delivery_v3.py)
- [`.bigbang/tests/test_delivery_v3.py:test_publishing_twice_is_harmless`](https://github.com/BrunodosSantosVaz/big-bang/blob/a60482e41f4c99e31b2e7611554fd0f7d7c923fc/.bigbang/tests/test_delivery_v3.py)
- [`.bigbang/tests/test_delivery_v3.py:test_maintenance_merges_into_main_without_artifact_changes`](https://github.com/BrunodosSantosVaz/big-bang/blob/a60482e41f4c99e31b2e7611554fd0f7d7c923fc/.bigbang/tests/test_delivery_v3.py)
- [`.bigbang/tests/test_delivery_v3.py:test_artifact_change_needs_a_release`](https://github.com/BrunodosSantosVaz/big-bang/blob/a60482e41f4c99e31b2e7611554fd0f7d7c923fc/.bigbang/tests/test_delivery_v3.py)
- [`.bigbang/tests/test_delivery_v3.py:test_qa_rejection_creates_a_correction_task_on_the_release_branch`](https://github.com/BrunodosSantosVaz/big-bang/blob/a60482e41f4c99e31b2e7611554fd0f7d7c923fc/.bigbang/tests/test_delivery_v3.py)
- [`.bigbang/tests/test_delivery_v3.py:test_deletes_only_merged_branches_of_closed_issues_and_reports_old_claims`](https://github.com/BrunodosSantosVaz/big-bang/blob/a60482e41f4c99e31b2e7611554fd0f7d7c923fc/.bigbang/tests/test_delivery_v3.py)
- [`.bigbang/tests/test_delivery_v3.py:test_dry_run_changes_nothing`](https://github.com/BrunodosSantosVaz/big-bang/blob/a60482e41f4c99e31b2e7611554fd0f7d7c923fc/.bigbang/tests/test_delivery_v3.py)
- [`.bigbang/tests/test_delivery_v3.py:test_independent_agent_records_the_verdict_of_a_candidate`](https://github.com/BrunodosSantosVaz/big-bang/blob/a60482e41f4c99e31b2e7611554fd0f7d7c923fc/.bigbang/tests/test_delivery_v3.py)
- [`.bigbang/tests/test_delivery_v3.py:test_unknown_agent_cannot_record_a_verdict`](https://github.com/BrunodosSantosVaz/big-bang/blob/a60482e41f4c99e31b2e7611554fd0f7d7c923fc/.bigbang/tests/test_delivery_v3.py)

[Requisitos](Requisitos) · [Matriz de rastreabilidade](Rastreabilidade) · [Referência CLI](Referencia-CLI)


## Fontes rastreadas

- [`.bigbang/bb/flags.py`](https://github.com/BrunodosSantosVaz/big-bang/blob/a60482e41f4c99e31b2e7611554fd0f7d7c923fc/.bigbang/bb/flags.py)
- [`.bigbang/bb/flows.py`](https://github.com/BrunodosSantosVaz/big-bang/blob/a60482e41f4c99e31b2e7611554fd0f7d7c923fc/.bigbang/bb/flows.py)
- [`.bigbang/bb/delivery.py`](https://github.com/BrunodosSantosVaz/big-bang/blob/a60482e41f4c99e31b2e7611554fd0f7d7c923fc/.bigbang/bb/delivery.py)
