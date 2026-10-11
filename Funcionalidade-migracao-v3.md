# Migração guiada para a v3

Funcionalidade `BB-F-057` · requisito `RF-BB-057` · versão documentada **2.0.1** · código `84aa7291d1b0d04e9961fddbd9c004a36f21314b`.

## Finalidade

Adotar a v3 opcionalmente, sem que bb update mude o fluxo do cliente. Cada parte produz seu próprio PR revisado: config → board → workflow → labels. A esteira legada continua lendo labels em português até a troca final.

## Atores

Dono e IA implementadora; revisor independente de cada PR; conta autorizada do GitHub para Project e labels. Decisões e segredos permanecem com o dono.

## Pré-condições

Framework atualizado; cópia protegida da configuração e do AGENTS.md; acesso de leitura aos três painéis. Antes de aplicar, rever o plano e escolher um arquivo novo de snapshot. Não migrar no meio de QA/publicação ou de uma sprint ativa. A troca de workflow exige branches epico/* sem commits à frente da develop.

## Fluxo principal

1. `bb migrate config --dry-run`: traduz os nomes preservando três painéis, epic-branch e labels legacy; remove só o trecho do próprio framework herdado em AGENTS.md. Aplicar com `--snapshot config.json`, gerar, revisar e mesclar o PR.
2. `bb migrate board --dry-run`: lê os três painéis e mapeia os cartões por evidência. Aplicar com `--snapshot board.json --yes`; mantém os painéis antigos e aponta board.model para single. Cada cartão ganha um recibo de migração, inclusive quando fica no estado inicial. Revisar e mesclar o PR.
3. `bb migrate workflow --dry-run`: confere branches epico/* e lista as mudanças de controles. Aplicar com `--snapshot workflow.json`, gerar e revisar o PR. O dono confirma gate, ambiente production restrito e PROJECT_*.
4. `bb migrate labels --dry-run`: planeja renomes e cópias quando as duas labels existem. Aplicar com `--snapshot labels.json --yes`, preservando associações antigas quando copiadas; completa o catálogo e grava board.labels=v3. Revisar e mesclar o PR. Conferir um ciclo completo antes de o dono arquivar painéis antigos.

## Validações

A ordem é conferida pelo dialeto da configuração, pelo quadro single e pelo workflow grouping. Escritas no GitHub exigem --yes na CLI e todo apply/rollback exige --snapshot. Snapshots existentes não são sobrescritos. A restauração recusa outra parte ou outro repositório. A migração do quadro usa aprovação de refinamento/protótipo, posse, PR aberto, fechamento e candidata como evidências; não infere aprovação a partir da execução da IA.

## Alternativas e erros

--dry-run não grava arquivos, labels, cartões ou recibos. Sem --yes, board/labels mostram apenas o plano. Execução repetida concluída não duplica recibos nem troca o snapshot original. Para voltar, use --rollback com o snapshot correspondente, em ordem inversa labels → workflow → board → config, por PR revisado. Painéis antigos não são apagados; o Project novo e os recibos de migração permanecem como histórico.

## Permissões

A CLI só usa o repositório e o dono configurados. Não aplica rulesets, ambiente ou segredos automaticamente: owner_steps prepara instruções para preservar revisores, políticas e checks. Valores de segredo nunca aparecem no snapshot ou na saída. Nenhuma publicação, aprovação de produção ou decisão humana é concedida pela migração.

## Resultados

Configuração v3 em inglês, quadro único com recibos, agrupador com checks e ambiente conferidos pelo dono, e labels v3 com histórico preservado. Cada etapa possui simulação, snapshot e volta. Projetos que não adotarem a migração mantêm o comportamento legado.

## Referência da implementação

Os símbolos abaixo compõem o inventário real do módulo, incluindo auxiliares internos; não representam APIs públicas independentes.

### migrate.py

[Implementação revisada](https://github.com/BrunodosSantosVaz/big-bang/blob/84aa7291d1b0d04e9961fddbd9c004a36f21314b/.bigbang/bb/migrate.py).

| Símbolo | Linha |
| --- | --- |
| `_iso` | 21 |
| `_config_text` | 25 |
| `_write_config` | 29 |
| `_section_bounds` | 37 |
| `set_key` | 45 |
| `drop_key` | 58 |
| `_require` | 64 |
| `_save` | 70 |
| `_load_snapshot` | 79 |
| `clean_agents` | 94 |
| `config_part` | 99 |
| `_labels_of` | 134 |
| `labels_part` | 138 |
| `_has` | 198 |
| `_claimed` | 202 |
| `map_card` | 206 |
| `_facts` | 248 |
| `board_part` | 261 |
| `owner_steps` | 325 |
| `workflow_part` | 341 |


## Cenários e rastreabilidade

- [`.bigbang/tests/test_migrate_v3.py:test_existing_snapshot_is_never_overwritten`](https://github.com/BrunodosSantosVaz/big-bang/blob/84aa7291d1b0d04e9961fddbd9c004a36f21314b/.bigbang/tests/test_migrate_v3.py)
- [`.bigbang/tests/test_migrate_v3.py:test_snapshot_restores_config_and_agents_exactly`](https://github.com/BrunodosSantosVaz/big-bang/blob/84aa7291d1b0d04e9961fddbd9c004a36f21314b/.bigbang/tests/test_migrate_v3.py)
- [`.bigbang/tests/test_migrate_v3.py:test_dry_run_changes_nothing`](https://github.com/BrunodosSantosVaz/big-bang/blob/84aa7291d1b0d04e9961fddbd9c004a36f21314b/.bigbang/tests/test_migrate_v3.py)
- [`.bigbang/tests/test_migrate_v3.py:test_rewrites_in_english_keeping_the_behavior`](https://github.com/BrunodosSantosVaz/big-bang/blob/84aa7291d1b0d04e9961fddbd9c004a36f21314b/.bigbang/tests/test_migrate_v3.py)
- [`.bigbang/tests/test_migrate_v3.py:test_removes_the_inherited_framework_section_and_keeps_the_project_part`](https://github.com/BrunodosSantosVaz/big-bang/blob/84aa7291d1b0d04e9961fddbd9c004a36f21314b/.bigbang/tests/test_migrate_v3.py)
- [`.bigbang/tests/test_migrate_v3.py:test_second_run_is_a_no_op`](https://github.com/BrunodosSantosVaz/big-bang/blob/84aa7291d1b0d04e9961fddbd9c004a36f21314b/.bigbang/tests/test_migrate_v3.py)
- [`.bigbang/tests/test_migrate_v3.py:test_foreign_snapshot_refuses_before_any_write`](https://github.com/BrunodosSantosVaz/big-bang/blob/84aa7291d1b0d04e9961fddbd9c004a36f21314b/.bigbang/tests/test_migrate_v3.py)
- [`.bigbang/tests/test_migrate_v3.py:test_needs_the_workflow_part_first`](https://github.com/BrunodosSantosVaz/big-bang/blob/84aa7291d1b0d04e9961fddbd9c004a36f21314b/.bigbang/tests/test_migrate_v3.py)
- [`.bigbang/tests/test_migrate_v3.py:test_renames_keeping_the_issues_copies_when_both_exist_and_creates_the_catalog`](https://github.com/BrunodosSantosVaz/big-bang/blob/84aa7291d1b0d04e9961fddbd9c004a36f21314b/.bigbang/tests/test_migrate_v3.py)
- [`.bigbang/tests/test_migrate_v3.py:test_rollback_restores_the_names`](https://github.com/BrunodosSantosVaz/big-bang/blob/84aa7291d1b0d04e9961fddbd9c004a36f21314b/.bigbang/tests/test_migrate_v3.py)
- [`.bigbang/tests/test_migrate_v3.py:test_dry_run_changes_nothing`](https://github.com/BrunodosSantosVaz/big-bang/blob/84aa7291d1b0d04e9961fddbd9c004a36f21314b/.bigbang/tests/test_migrate_v3.py)
- [`.bigbang/tests/test_migrate_v3.py:test_initial_cards_also_receive_a_migration_receipt`](https://github.com/BrunodosSantosVaz/big-bang/blob/84aa7291d1b0d04e9961fddbd9c004a36f21314b/.bigbang/tests/test_migrate_v3.py)
- [`.bigbang/tests/test_migrate_v3.py:test_legacy_labels_are_mapped_before_the_label_migration`](https://github.com/BrunodosSantosVaz/big-bang/blob/84aa7291d1b0d04e9961fddbd9c004a36f21314b/.bigbang/tests/test_migrate_v3.py)
- [`.bigbang/tests/test_migrate_v3.py:test_needs_the_config_part_first`](https://github.com/BrunodosSantosVaz/big-bang/blob/84aa7291d1b0d04e9961fddbd9c004a36f21314b/.bigbang/tests/test_migrate_v3.py)
- [`.bigbang/tests/test_migrate_v3.py:test_maps_every_card_by_evidence_with_a_migration_receipt`](https://github.com/BrunodosSantosVaz/big-bang/blob/84aa7291d1b0d04e9961fddbd9c004a36f21314b/.bigbang/tests/test_migrate_v3.py)
- [`.bigbang/tests/test_migrate_v3.py:test_snapshot_keeps_the_old_boards_and_rollback_restores_them`](https://github.com/BrunodosSantosVaz/big-bang/blob/84aa7291d1b0d04e9961fddbd9c004a36f21314b/.bigbang/tests/test_migrate_v3.py)
- [`.bigbang/tests/test_migrate_v3.py:test_dry_run_writes_nothing`](https://github.com/BrunodosSantosVaz/big-bang/blob/84aa7291d1b0d04e9961fddbd9c004a36f21314b/.bigbang/tests/test_migrate_v3.py)
- [`.bigbang/tests/test_migrate_v3.py:test_second_run_does_not_duplicate_receipts`](https://github.com/BrunodosSantosVaz/big-bang/blob/84aa7291d1b0d04e9961fddbd9c004a36f21314b/.bigbang/tests/test_migrate_v3.py)
- [`.bigbang/tests/test_migrate_v3.py:test_snapshot_rollback_restores_the_original_configuration`](https://github.com/BrunodosSantosVaz/big-bang/blob/84aa7291d1b0d04e9961fddbd9c004a36f21314b/.bigbang/tests/test_migrate_v3.py)
- [`.bigbang/tests/test_migrate_v3.py:test_needs_the_board_part_first`](https://github.com/BrunodosSantosVaz/big-bang/blob/84aa7291d1b0d04e9961fddbd9c004a36f21314b/.bigbang/tests/test_migrate_v3.py)
- [`.bigbang/tests/test_migrate_v3.py:test_refuses_while_epic_branches_carry_unmerged_work`](https://github.com/BrunodosSantosVaz/big-bang/blob/84aa7291d1b0d04e9961fddbd9c004a36f21314b/.bigbang/tests/test_migrate_v3.py)
- [`.bigbang/tests/test_migrate_v3.py:test_switches_to_grouping_and_lists_the_owner_steps`](https://github.com/BrunodosSantosVaz/big-bang/blob/84aa7291d1b0d04e9961fddbd9c004a36f21314b/.bigbang/tests/test_migrate_v3.py)
- [`.bigbang/tests/test_migrate_v3.py:test_config_alias_dry_run_never_writes_or_contacts_github`](https://github.com/BrunodosSantosVaz/big-bang/blob/84aa7291d1b0d04e9961fddbd9c004a36f21314b/.bigbang/tests/test_migrate_v3.py)
- [`.bigbang/tests/test_migrate_v3.py:test_github_parts_default_to_the_plan_without_yes`](https://github.com/BrunodosSantosVaz/big-bang/blob/84aa7291d1b0d04e9961fddbd9c004a36f21314b/.bigbang/tests/test_migrate_v3.py)
- [`.bigbang/tests/test_migrate_v3.py:test_real_run_without_snapshot_refuses_before_mutation`](https://github.com/BrunodosSantosVaz/big-bang/blob/84aa7291d1b0d04e9961fddbd9c004a36f21314b/.bigbang/tests/test_migrate_v3.py)
- [`.bigbang/tests/test_migrate_v3.py:test_config_roundtrip_from_cli`](https://github.com/BrunodosSantosVaz/big-bang/blob/84aa7291d1b0d04e9961fddbd9c004a36f21314b/.bigbang/tests/test_migrate_v3.py)

[Requisitos](Requisitos) · [Matriz de rastreabilidade](Rastreabilidade) · [Referência CLI](Referencia-CLI)


## Fontes rastreadas

- [`.bigbang/bb/migrate.py`](https://github.com/BrunodosSantosVaz/big-bang/blob/84aa7291d1b0d04e9961fddbd9c004a36f21314b/.bigbang/bb/migrate.py)
