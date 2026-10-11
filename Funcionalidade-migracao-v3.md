# Migração guiada para a v3

Funcionalidade `BB-F-057` · requisito `RF-BB-057` · versão documentada **3.0.0** · código `d857f66912706c6620823b3155888c4bc6b64bbf`.

## Finalidade

Adotar a v3 opcionalmente, sem que bb update mude o fluxo do cliente. Cada parte produz seu próprio PR revisado: config → board → workflow → labels. A esteira legada continua lendo labels em português até a troca final.

## Atores

Dono e IA implementadora; revisor independente de cada PR; conta autorizada do GitHub para Project e labels. Decisões e segredos permanecem com o dono.

## Pré-condições

Framework atualizado; cópia protegida da configuração e do AGENTS.md; acesso de leitura aos três painéis. Antes de aplicar, rever o plano e escolher um arquivo novo de snapshot. Não migrar no meio de QA/publicação ou de uma sprint ativa. A troca de workflow exige branches epico/* sem commits à frente da develop.

## Fluxo principal

1. `bb migrate config --dry-run`: traduz os nomes preservando três painéis, epic-branch e labels legacy; remove o trecho do próprio framework herdado em AGENTS.md, incluindo todas as linhas consecutivas da citação; preserva a seção Projeto, suas subseções seguintes e notas independentes do projeto. Aplicar com `--snapshot config.json`, gerar, revisar e mesclar o PR.
2. `bb migrate board --dry-run`: lê os três painéis e mapeia os cartões por evidência. Aplicar com `--snapshot board.json --yes`; mantém os painéis antigos e aponta board.model para single. Cada cartão ganha um recibo de migração, inclusive quando fica no estado inicial. Revisar e mesclar o PR.
3. `bb migrate workflow --dry-run`: confere branches epico/* e lista as mudanças de controles. Aplicar com `--snapshot workflow.json`, gerar e revisar o PR. O dono confirma gate, ambiente production restrito e PROJECT_*.
4. `bb migrate labels --dry-run`: planeja renomes e cópias quando as duas labels existem. Aplicar com `--snapshot labels.json --yes`, preservando associações antigas quando copiadas; completa o catálogo e grava board.labels=v3. Revisar e mesclar o PR. Conferir um ciclo completo antes de o dono arquivar painéis antigos.

## Validações

A ordem é conferida pelo dialeto da configuração, pelo quadro single e pelo workflow grouping. Escritas no GitHub exigem --yes na CLI e todo apply/rollback exige --snapshot. Snapshots existentes não são sobrescritos. A limpeza de AGENTS.md cobre a citação real de três linhas e a variante de uma linha; termina antes de uma subseção seguinte, inclusive sem linha em branco. O snapshot permite restaurar exatamente a configuração e o AGENTS.md originais. A restauração recusa outra parte ou outro repositório. A migração do quadro usa aprovação de refinamento/protótipo, posse com lease vigente (lock ou comentário confiável com data do servidor), PR aberto/mesclado, workflow agrupador, fechamento, candidata e publicação estável como evidências; não infere aprovação a partir da execução da IA.

## Alternativas e erros

--dry-run não grava arquivos, labels, cartões ou recibos. Sem --yes, board/labels mostram apenas o plano. Execução repetida concluída não duplica recibos nem troca o snapshot original. Para voltar, use --rollback com o snapshot correspondente, em ordem inversa labels → workflow → board → config, por PR revisado. Após rollback, uma nova tentativa calcula evidências atuais e grava recibos com outro identificador; o snapshot anterior permanece protegido. Bugs sem posse ficam Selected, estado permitido pelo núcleo, pois Todo é exclusivo de tarefas. O rollback de labels tolera aplicação parcial e repetição; as associações copiadas incluem issues e PRs. Painéis antigos não são apagados; o Project novo e os recibos de migração permanecem como histórico.

## Permissões

A CLI só usa o repositório e o dono configurados. Não aplica rulesets, ambiente ou segredos automaticamente: owner_steps prepara instruções para preservar revisores, políticas e checks. Valores de segredo nunca aparecem no snapshot ou na saída. Nenhuma publicação, aprovação de produção ou decisão humana é concedida pela migração.

## Resultados

Configuração v3 em inglês, quadro único com recibos, agrupador com checks e ambiente conferidos pelo dono, e labels v3 com histórico preservado. Cada etapa possui simulação, snapshot e volta. Projetos que não adotarem a migração mantêm o comportamento legado.

## Referência da implementação

Os símbolos abaixo compõem o inventário real do módulo, incluindo auxiliares internos; não representam APIs públicas independentes.

### migrate.py

[Implementação revisada](https://github.com/BrunodosSantosVaz/big-bang/blob/d857f66912706c6620823b3155888c4bc6b64bbf/.bigbang/bb/migrate.py).

| Símbolo | Linha |
| --- | --- |
| `_iso` | 25 |
| `_config_text` | 29 |
| `_write_config` | 33 |
| `_section_bounds` | 41 |
| `set_key` | 49 |
| `drop_key` | 62 |
| `_require` | 68 |
| `_save` | 74 |
| `_load_snapshot` | 83 |
| `clean_agents` | 98 |
| `_rollback_order` | 103 |
| `config_part` | 115 |
| `_labels_of` | 151 |
| `labels_part` | 155 |
| `_has` | 217 |
| `_claimed` | 221 |
| `map_card` | 249 |
| `_facts` | 291 |
| `board_part` | 315 |
| `owner_steps` | 378 |
| `workflow_part` | 394 |


## Cenários e rastreabilidade

- [`.bigbang/tests/test_migrate_v3.py:test_real_three_line_framework_quote_is_removed_and_rollback_is_exact`](https://github.com/BrunodosSantosVaz/big-bang/blob/d857f66912706c6620823b3155888c4bc6b64bbf/.bigbang/tests/test_migrate_v3.py)
- [`.bigbang/tests/test_migrate_v3.py:test_single_line_framework_quote_preserves_following_project_subsection`](https://github.com/BrunodosSantosVaz/big-bang/blob/d857f66912706c6620823b3155888c4bc6b64bbf/.bigbang/tests/test_migrate_v3.py)
- [`.bigbang/tests/test_migrate_v3.py:test_framework_quote_preserves_later_subsections_and_unrelated_quote`](https://github.com/BrunodosSantosVaz/big-bang/blob/d857f66912706c6620823b3155888c4bc6b64bbf/.bigbang/tests/test_migrate_v3.py)
- [`.bigbang/tests/test_migrate_v3.py:test_existing_snapshot_is_never_overwritten`](https://github.com/BrunodosSantosVaz/big-bang/blob/d857f66912706c6620823b3155888c4bc6b64bbf/.bigbang/tests/test_migrate_v3.py)
- [`.bigbang/tests/test_migrate_v3.py:test_snapshot_restores_config_and_agents_exactly`](https://github.com/BrunodosSantosVaz/big-bang/blob/d857f66912706c6620823b3155888c4bc6b64bbf/.bigbang/tests/test_migrate_v3.py)
- [`.bigbang/tests/test_migrate_v3.py:test_dry_run_changes_nothing`](https://github.com/BrunodosSantosVaz/big-bang/blob/d857f66912706c6620823b3155888c4bc6b64bbf/.bigbang/tests/test_migrate_v3.py)
- [`.bigbang/tests/test_migrate_v3.py:test_rewrites_in_english_keeping_the_behavior`](https://github.com/BrunodosSantosVaz/big-bang/blob/d857f66912706c6620823b3155888c4bc6b64bbf/.bigbang/tests/test_migrate_v3.py)
- [`.bigbang/tests/test_migrate_v3.py:test_removes_the_inherited_framework_section_and_keeps_the_project_part`](https://github.com/BrunodosSantosVaz/big-bang/blob/d857f66912706c6620823b3155888c4bc6b64bbf/.bigbang/tests/test_migrate_v3.py)
- [`.bigbang/tests/test_migrate_v3.py:test_second_run_is_a_no_op`](https://github.com/BrunodosSantosVaz/big-bang/blob/d857f66912706c6620823b3155888c4bc6b64bbf/.bigbang/tests/test_migrate_v3.py)
- [`.bigbang/tests/test_migrate_v3.py:test_rollback_after_a_partial_rename_is_idempotent`](https://github.com/BrunodosSantosVaz/big-bang/blob/d857f66912706c6620823b3155888c4bc6b64bbf/.bigbang/tests/test_migrate_v3.py)
- [`.bigbang/tests/test_migrate_v3.py:test_copying_existing_labels_includes_pull_requests`](https://github.com/BrunodosSantosVaz/big-bang/blob/d857f66912706c6620823b3155888c4bc6b64bbf/.bigbang/tests/test_migrate_v3.py)
- [`.bigbang/tests/test_migrate_v3.py:test_foreign_snapshot_refuses_before_any_write`](https://github.com/BrunodosSantosVaz/big-bang/blob/d857f66912706c6620823b3155888c4bc6b64bbf/.bigbang/tests/test_migrate_v3.py)
- [`.bigbang/tests/test_migrate_v3.py:test_needs_the_workflow_part_first`](https://github.com/BrunodosSantosVaz/big-bang/blob/d857f66912706c6620823b3155888c4bc6b64bbf/.bigbang/tests/test_migrate_v3.py)
- [`.bigbang/tests/test_migrate_v3.py:test_renames_keeping_the_issues_copies_when_both_exist_and_creates_the_catalog`](https://github.com/BrunodosSantosVaz/big-bang/blob/d857f66912706c6620823b3155888c4bc6b64bbf/.bigbang/tests/test_migrate_v3.py)
- [`.bigbang/tests/test_migrate_v3.py:test_rollback_restores_the_names`](https://github.com/BrunodosSantosVaz/big-bang/blob/d857f66912706c6620823b3155888c4bc6b64bbf/.bigbang/tests/test_migrate_v3.py)
- [`.bigbang/tests/test_migrate_v3.py:test_dry_run_changes_nothing`](https://github.com/BrunodosSantosVaz/big-bang/blob/d857f66912706c6620823b3155888c4bc6b64bbf/.bigbang/tests/test_migrate_v3.py)
- [`.bigbang/tests/test_migrate_v3.py:test_remigration_after_rollback_uses_current_legacy_evidence`](https://github.com/BrunodosSantosVaz/big-bang/blob/d857f66912706c6620823b3155888c4bc6b64bbf/.bigbang/tests/test_migrate_v3.py)
- [`.bigbang/tests/test_migrate_v3.py:test_closed_epic_without_release_does_not_advance_to_done`](https://github.com/BrunodosSantosVaz/big-bang/blob/d857f66912706c6620823b3155888c4bc6b64bbf/.bigbang/tests/test_migrate_v3.py)
- [`.bigbang/tests/test_migrate_v3.py:test_closed_epic_with_its_stable_tag_is_done`](https://github.com/BrunodosSantosVaz/big-bang/blob/d857f66912706c6620823b3155888c4bc6b64bbf/.bigbang/tests/test_migrate_v3.py)
- [`.bigbang/tests/test_migrate_v3.py:test_bug_without_candidate_does_not_advance_to_qa`](https://github.com/BrunodosSantosVaz/big-bang/blob/d857f66912706c6620823b3155888c4bc6b64bbf/.bigbang/tests/test_migrate_v3.py)
- [`.bigbang/tests/test_migrate_v3.py:test_stale_or_unverified_claim_does_not_advance_to_coding`](https://github.com/BrunodosSantosVaz/big-bang/blob/d857f66912706c6620823b3155888c4bc6b64bbf/.bigbang/tests/test_migrate_v3.py)
- [`.bigbang/tests/test_migrate_v3.py:test_ready_task_waits_for_workflow_migration_even_with_merged_pr`](https://github.com/BrunodosSantosVaz/big-bang/blob/d857f66912706c6620823b3155888c4bc6b64bbf/.bigbang/tests/test_migrate_v3.py)
- [`.bigbang/tests/test_migrate_v3.py:test_bug_without_claim_uses_a_state_allowed_by_the_runtime`](https://github.com/BrunodosSantosVaz/big-bang/blob/d857f66912706c6620823b3155888c4bc6b64bbf/.bigbang/tests/test_migrate_v3.py)
- [`.bigbang/tests/test_migrate_v3.py:test_initial_cards_also_receive_a_migration_receipt`](https://github.com/BrunodosSantosVaz/big-bang/blob/d857f66912706c6620823b3155888c4bc6b64bbf/.bigbang/tests/test_migrate_v3.py)
- [`.bigbang/tests/test_migrate_v3.py:test_legacy_labels_are_mapped_before_the_label_migration`](https://github.com/BrunodosSantosVaz/big-bang/blob/d857f66912706c6620823b3155888c4bc6b64bbf/.bigbang/tests/test_migrate_v3.py)
- [`.bigbang/tests/test_migrate_v3.py:test_needs_the_config_part_first`](https://github.com/BrunodosSantosVaz/big-bang/blob/d857f66912706c6620823b3155888c4bc6b64bbf/.bigbang/tests/test_migrate_v3.py)
- [`.bigbang/tests/test_migrate_v3.py:test_maps_every_card_by_evidence_with_a_migration_receipt`](https://github.com/BrunodosSantosVaz/big-bang/blob/d857f66912706c6620823b3155888c4bc6b64bbf/.bigbang/tests/test_migrate_v3.py)
- [`.bigbang/tests/test_migrate_v3.py:test_snapshot_keeps_the_old_boards_and_rollback_restores_them`](https://github.com/BrunodosSantosVaz/big-bang/blob/d857f66912706c6620823b3155888c4bc6b64bbf/.bigbang/tests/test_migrate_v3.py)
- [`.bigbang/tests/test_migrate_v3.py:test_dry_run_writes_nothing`](https://github.com/BrunodosSantosVaz/big-bang/blob/d857f66912706c6620823b3155888c4bc6b64bbf/.bigbang/tests/test_migrate_v3.py)
- [`.bigbang/tests/test_migrate_v3.py:test_second_run_does_not_duplicate_receipts`](https://github.com/BrunodosSantosVaz/big-bang/blob/d857f66912706c6620823b3155888c4bc6b64bbf/.bigbang/tests/test_migrate_v3.py)
- [`.bigbang/tests/test_migrate_v3.py:test_snapshot_rollback_restores_the_original_configuration`](https://github.com/BrunodosSantosVaz/big-bang/blob/d857f66912706c6620823b3155888c4bc6b64bbf/.bigbang/tests/test_migrate_v3.py)
- [`.bigbang/tests/test_migrate_v3.py:test_needs_the_board_part_first`](https://github.com/BrunodosSantosVaz/big-bang/blob/d857f66912706c6620823b3155888c4bc6b64bbf/.bigbang/tests/test_migrate_v3.py)
- [`.bigbang/tests/test_migrate_v3.py:test_refuses_while_epic_branches_carry_unmerged_work`](https://github.com/BrunodosSantosVaz/big-bang/blob/d857f66912706c6620823b3155888c4bc6b64bbf/.bigbang/tests/test_migrate_v3.py)
- [`.bigbang/tests/test_migrate_v3.py:test_switches_to_grouping_and_lists_the_owner_steps`](https://github.com/BrunodosSantosVaz/big-bang/blob/d857f66912706c6620823b3155888c4bc6b64bbf/.bigbang/tests/test_migrate_v3.py)
- [`.bigbang/tests/test_migrate_v3.py:test_config_alias_dry_run_never_writes_or_contacts_github`](https://github.com/BrunodosSantosVaz/big-bang/blob/d857f66912706c6620823b3155888c4bc6b64bbf/.bigbang/tests/test_migrate_v3.py)
- [`.bigbang/tests/test_migrate_v3.py:test_github_parts_default_to_the_plan_without_yes`](https://github.com/BrunodosSantosVaz/big-bang/blob/d857f66912706c6620823b3155888c4bc6b64bbf/.bigbang/tests/test_migrate_v3.py)
- [`.bigbang/tests/test_migrate_v3.py:test_real_run_without_snapshot_refuses_before_mutation`](https://github.com/BrunodosSantosVaz/big-bang/blob/d857f66912706c6620823b3155888c4bc6b64bbf/.bigbang/tests/test_migrate_v3.py)
- [`.bigbang/tests/test_migrate_v3.py:test_config_roundtrip_from_cli`](https://github.com/BrunodosSantosVaz/big-bang/blob/d857f66912706c6620823b3155888c4bc6b64bbf/.bigbang/tests/test_migrate_v3.py)
- [`.bigbang/tests/test_migrate_v3.py:test_config_and_board_rollbacks_are_refused_while_the_workflow_is_applied`](https://github.com/BrunodosSantosVaz/big-bang/blob/d857f66912706c6620823b3155888c4bc6b64bbf/.bigbang/tests/test_migrate_v3.py)
- [`.bigbang/tests/test_migrate_v3.py:test_workflow_rollback_is_refused_while_the_labels_are_migrated`](https://github.com/BrunodosSantosVaz/big-bang/blob/d857f66912706c6620823b3155888c4bc6b64bbf/.bigbang/tests/test_migrate_v3.py)
- [`.bigbang/tests/test_migrate_v3.py:test_rolling_back_in_reverse_order_works`](https://github.com/BrunodosSantosVaz/big-bang/blob/d857f66912706c6620823b3155888c4bc6b64bbf/.bigbang/tests/test_migrate_v3.py)

[Requisitos](Requisitos) · [Matriz de rastreabilidade](Rastreabilidade) · [Referência CLI](Referencia-CLI)


## Fontes rastreadas

- [`.bigbang/bb/migrate.py`](https://github.com/BrunodosSantosVaz/big-bang/blob/d857f66912706c6620823b3155888c4bc6b64bbf/.bigbang/bb/migrate.py)

## Correção verificada no piloto

O piloto snake-3310 detectou em [#292](https://github.com/BrunodosSantosVaz/big-bang/issues/292) uma remoção parcial da citação herdada: a primeira linha saía e duas continuações permaneciam. O teste de regressão reproduz a entrada real antes da correção, incluindo dry-run sem escrita, preservação das subseções e volta exata. A correção fica na develop; não é uma release publicada nem atualiza automaticamente consumidores. A retomada de [#259](https://github.com/BrunodosSantosVaz/big-bang/issues/259) depende da instrução do dono e de distribuição oficial ou ensaio isolado com a develop.
