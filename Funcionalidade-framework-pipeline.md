# Esteira própria do framework

Funcionalidade `BB-F-056` · requisito `RF-BB-056` · versão documentada **2.0.1** · código `919e50058d5f2c8aae2126963ca29369dee3eb6f`.

## Finalidade

Gerenciar o próprio framework pelo fluxo agrupador da v3, sem fundar o template nem instalar a esteira dos sistemas antes da F5.

## Atores

O dono dispara os botões de release; as IAs implementam tarefas; o controlador acompanha o quadro; o GitHub Actions verifica e publica candidatas.

## Pré-condições

O repositório deve ser BrunodosSantosVaz/big-bang. A configuração exclusiva `.bigbang-framework.toml` usa schema em inglês, perfil compiled, sistema universal, fluxo grouping e modo flash. O quadro único e os controles GitHub exigem bootstrap explícito do dono; o número zero indica configuração pendente.

## Fluxo principal

`bb generate --framework` compõe os workflows v3 com prefixo bb-framework- e guarda de repositório em cada job. As skills e instruções iniciais continuam disponíveis no template. Antes da primeira escrita, o preparo exige manifesto documental válido, inventário completo de fontes rastreadas e não rastreadas e hashes atuais; manifesto ausente/inválido ou fonte sem cobertura recusa o corte. O corte grava a versão e `bb framework prepare` atualiza VERSION, o modelo, snapshots de clientes, workflows e CHECKSUMS. A candidata publica pacote reprodutível, arquivo .sha256, SBOM e atestação. A publicação passa pelo portão do fluxo agrupador e promove os mesmos bytes.

## Validações

Actions permanecem fixadas por SHA, runners por versão e permissões são declaradas. Gate agrega os testes do framework, Docker real, shellcheck, gitleaks e regras de PR; a documentação e comunidade remota são verificadas. O pacote é reconstruído e comparado na candidata. A promoção confere SHA-256 antes de criar a release.

## Alternativas e erros

Templates sem identidade Git permanecem não fundados. Fora da origem, verify recusa a configuração exclusiva. Init remove essa configuração; F5 remove todos os workflows bb-framework-. Uma candidata adulterada não é promovida. Os workflows atuais continuam ao lado da esteira nova durante a transição.

## Permissões

Nenhum comando local muda ambientes, secrets, rulesets ou configurações do quadro. Os botões usam o PROJECT_TOKEN já configurado; publicação exige decisão registrada e aprovação do ambiente production. A simulação continua padrão nos botões.

## Resultados

O lançador continua template → init → generate --pipeline → verify. Assets publicados mantêm bigbang-vX.Y.Z.tar.gz e bigbang-vX.Y.Z.tar.gz.sha256, sem renomear para rc ou universal. Os clientes seguem baixando os mesmos nomes pelo bb update.

A implantação é dividida: primeiro o bootstrap coloca o suporte e os templates na develop confiável, sem a configuração exclusiva na raiz nem workflows novos ativos; comandos que exigem configuração leem o fixture interno revisado apenas na origem. Leituras opcionais e geração explícita mantêm a exigência do arquivo exclusivo. A ativação adiciona a configuração exclusiva na raiz e os 13 workflows gerados; o suporte previamente mesclado permite ao gate avaliar esse PR pela base confiável. O gate conserva os checks e executa regras usando código da base. Preparar a versão confere os hashes documentais atuais antes de alterar qualquer arquivo e atualiza somente os hashes derivados dessa mudança de versão; alterações funcionais sem documentação são recusadas.

## Referência da implementação

Os símbolos abaixo compõem o inventário real do módulo, incluindo auxiliares internos; não representam APIs públicas independentes.

### framework.py

[Implementação revisada](https://github.com/BrunodosSantosVaz/big-bang/blob/919e50058d5f2c8aae2126963ca29369dee3eb6f/.bigbang/bb/framework.py).

| Símbolo | Linha |
| --- | --- |
| `repository` | 17 |
| `load` | 28 |
| `problems` | 60 |
| `prepare` | 76 |
| `candidate` | 129 |
| `promote` | 136 |
| `register` | 173 |
| `_prepare` | 184 |
| `_candidate` | 189 |

### config.toml

[Implementação revisada](https://github.com/BrunodosSantosVaz/big-bang/blob/919e50058d5f2c8aae2126963ca29369dee3eb6f/.bigbang/pipeline/framework/config.toml).

### bb-candidate.yml.tmpl

[Implementação revisada](https://github.com/BrunodosSantosVaz/big-bang/blob/919e50058d5f2c8aae2126963ca29369dee3eb6f/.bigbang/pipeline/framework/files/.github/workflows/bb-candidate.yml.tmpl).

### bb-gate.yml

[Implementação revisada](https://github.com/BrunodosSantosVaz/big-bang/blob/919e50058d5f2c8aae2126963ca29369dee3eb6f/.bigbang/pipeline/framework/files/.github/workflows/bb-gate.yml).

### testes-candidata.sh

[Implementação revisada](https://github.com/BrunodosSantosVaz/big-bang/blob/919e50058d5f2c8aae2126963ca29369dee3eb6f/.bigbang/pipeline/framework/scripts/testes-candidata.sh).

### bb-framework-board-report.yml

[Implementação revisada](https://github.com/BrunodosSantosVaz/big-bang/blob/919e50058d5f2c8aae2126963ca29369dee3eb6f/.github/workflows/bb-framework-board-report.yml).

### bb-framework-candidate.yml

[Implementação revisada](https://github.com/BrunodosSantosVaz/big-bang/blob/919e50058d5f2c8aae2126963ca29369dee3eb6f/.github/workflows/bb-framework-candidate.yml).

### bb-framework-cleanup.yml

[Implementação revisada](https://github.com/BrunodosSantosVaz/big-bang/blob/919e50058d5f2c8aae2126963ca29369dee3eb6f/.github/workflows/bb-framework-cleanup.yml).

### bb-framework-codeql.yml

[Implementação revisada](https://github.com/BrunodosSantosVaz/big-bang/blob/919e50058d5f2c8aae2126963ca29369dee3eb6f/.github/workflows/bb-framework-codeql.yml).

### bb-framework-controller.yml

[Implementação revisada](https://github.com/BrunodosSantosVaz/big-bang/blob/919e50058d5f2c8aae2126963ca29369dee3eb6f/.github/workflows/bb-framework-controller.yml).

### bb-framework-create-branches.yml

[Implementação revisada](https://github.com/BrunodosSantosVaz/big-bang/blob/919e50058d5f2c8aae2126963ca29369dee3eb6f/.github/workflows/bb-framework-create-branches.yml).

### bb-framework-cut-release.yml

[Implementação revisada](https://github.com/BrunodosSantosVaz/big-bang/blob/919e50058d5f2c8aae2126963ca29369dee3eb6f/.github/workflows/bb-framework-cut-release.yml).

### bb-framework-gate.yml

[Implementação revisada](https://github.com/BrunodosSantosVaz/big-bang/blob/919e50058d5f2c8aae2126963ca29369dee3eb6f/.github/workflows/bb-framework-gate.yml).

### bb-framework-merge-pr.yml

[Implementação revisada](https://github.com/BrunodosSantosVaz/big-bang/blob/919e50058d5f2c8aae2126963ca29369dee3eb6f/.github/workflows/bb-framework-merge-pr.yml).

### bb-framework-publish-maintenance.yml

[Implementação revisada](https://github.com/BrunodosSantosVaz/big-bang/blob/919e50058d5f2c8aae2126963ca29369dee3eb6f/.github/workflows/bb-framework-publish-maintenance.yml).

### bb-framework-publish.yml

[Implementação revisada](https://github.com/BrunodosSantosVaz/big-bang/blob/919e50058d5f2c8aae2126963ca29369dee3eb6f/.github/workflows/bb-framework-publish.yml).

### bb-framework-qa-reject.yml

[Implementação revisada](https://github.com/BrunodosSantosVaz/big-bang/blob/919e50058d5f2c8aae2126963ca29369dee3eb6f/.github/workflows/bb-framework-qa-reject.yml).

### bb-framework-start-sprint.yml

[Implementação revisada](https://github.com/BrunodosSantosVaz/big-bang/blob/919e50058d5f2c8aae2126963ca29369dee3eb6f/.github/workflows/bb-framework-start-sprint.yml).

### .bigbang-framework.toml

[Implementação revisada](https://github.com/BrunodosSantosVaz/big-bang/blob/919e50058d5f2c8aae2126963ca29369dee3eb6f/.bigbang-framework.toml).


## Cenários e rastreabilidade

- [`.bigbang/tests/test_framework_pipeline.py:test_framework_config_is_v3_grouping_flash_and_universal`](https://github.com/BrunodosSantosVaz/big-bang/blob/919e50058d5f2c8aae2126963ca29369dee3eb6f/.bigbang/tests/test_framework_pipeline.py)
- [`.bigbang/tests/test_framework_pipeline.py:test_trusted_base_can_read_bootstrap_config_before_workflow_activation`](https://github.com/BrunodosSantosVaz/big-bang/blob/919e50058d5f2c8aae2126963ca29369dee3eb6f/.bigbang/tests/test_framework_pipeline.py)
- [`.bigbang/tests/test_framework_pipeline.py:test_generate_framework_is_idempotent_guarded_and_preserves_legacy`](https://github.com/BrunodosSantosVaz/big-bang/blob/919e50058d5f2c8aae2126963ca29369dee3eb6f/.bigbang/tests/test_framework_pipeline.py)
- [`.bigbang/tests/test_framework_pipeline.py:test_foreign_repository_refuses_the_framework_configuration`](https://github.com/BrunodosSantosVaz/big-bang/blob/919e50058d5f2c8aae2126963ca29369dee3eb6f/.bigbang/tests/test_framework_pipeline.py)
- [`.bigbang/tests/test_framework_pipeline.py:test_init_removes_framework_file_and_f5_removes_its_workflows`](https://github.com/BrunodosSantosVaz/big-bang/blob/919e50058d5f2c8aae2126963ca29369dee3eb6f/.bigbang/tests/test_framework_pipeline.py)
- [`.bigbang/tests/test_framework_pipeline.py:test_prepare_version_rewrites_version_checksums_and_expected`](https://github.com/BrunodosSantosVaz/big-bang/blob/919e50058d5f2c8aae2126963ca29369dee3eb6f/.bigbang/tests/test_framework_pipeline.py)
- [`.bigbang/tests/test_framework_pipeline.py:test_prepare_refreshes_documented_hashes_for_the_version_change`](https://github.com/BrunodosSantosVaz/big-bang/blob/919e50058d5f2c8aae2126963ca29369dee3eb6f/.bigbang/tests/test_framework_pipeline.py)
- [`.bigbang/tests/test_framework_pipeline.py:test_prepare_refuses_to_relabel_unreviewed_source_changes`](https://github.com/BrunodosSantosVaz/big-bang/blob/919e50058d5f2c8aae2126963ca29369dee3eb6f/.bigbang/tests/test_framework_pipeline.py)
- [`.bigbang/tests/test_framework_pipeline.py:test_prepare_requires_the_documentation_manifest_before_any_write`](https://github.com/BrunodosSantosVaz/big-bang/blob/919e50058d5f2c8aae2126963ca29369dee3eb6f/.bigbang/tests/test_framework_pipeline.py)
- [`.bigbang/tests/test_framework_pipeline.py:test_prepare_refuses_new_sources_without_documentary_coverage`](https://github.com/BrunodosSantosVaz/big-bang/blob/919e50058d5f2c8aae2126963ca29369dee3eb6f/.bigbang/tests/test_framework_pipeline.py)
- [`.bigbang/tests/test_framework_pipeline.py:test_prepare_rejects_an_invalid_documentation_manifest_before_any_write`](https://github.com/BrunodosSantosVaz/big-bang/blob/919e50058d5f2c8aae2126963ca29369dee3eb6f/.bigbang/tests/test_framework_pipeline.py)
- [`.bigbang/tests/test_framework_pipeline.py:test_prepare_refuses_untracked_sources_in_all_declared_roots`](https://github.com/BrunodosSantosVaz/big-bang/blob/919e50058d5f2c8aae2126963ca29369dee3eb6f/.bigbang/tests/test_framework_pipeline.py)
- [`.bigbang/tests/test_framework_pipeline.py:test_candidate_and_promotion_keep_updater_names`](https://github.com/BrunodosSantosVaz/big-bang/blob/919e50058d5f2c8aae2126963ca29369dee3eb6f/.bigbang/tests/test_framework_pipeline.py)
- [`.bigbang/tests/test_framework_pipeline.py:test_framework_community_keeps_auditing_the_existing_boards`](https://github.com/BrunodosSantosVaz/big-bang/blob/919e50058d5f2c8aae2126963ca29369dee3eb6f/.bigbang/tests/test_framework_pipeline.py)
- [`.bigbang/tests/test_framework_pipeline.py:test_documentation_cli_keeps_the_framework_board_audit`](https://github.com/BrunodosSantosVaz/big-bang/blob/919e50058d5f2c8aae2126963ca29369dee3eb6f/.bigbang/tests/test_framework_pipeline.py)
- [`.bigbang/tests/test_framework_pipeline.py:test_callbacks_and_candidate_ci_use_the_framework_namespace`](https://github.com/BrunodosSantosVaz/big-bang/blob/919e50058d5f2c8aae2126963ca29369dee3eb6f/.bigbang/tests/test_framework_pipeline.py)
- [`.bigbang/tests/test_framework_pipeline.py:test_cli_framework_and_pipeline_are_exclusive`](https://github.com/BrunodosSantosVaz/big-bang/blob/919e50058d5f2c8aae2126963ca29369dee3eb6f/.bigbang/tests/test_framework_pipeline.py)
- [`.bigbang/tests/test_launcher.py:test_template_is_not_founded`](https://github.com/BrunodosSantosVaz/big-bang/blob/919e50058d5f2c8aae2126963ca29369dee3eb6f/.bigbang/tests/test_launcher.py)
- [`.bigbang/tests/test_launcher.py:test_template_ships_only_guarded_framework_workflows`](https://github.com/BrunodosSantosVaz/big-bang/blob/919e50058d5f2c8aae2126963ca29369dee3eb6f/.bigbang/tests/test_launcher.py)
- [`.bigbang/tests/test_launcher.py:test_guard_check_rejects_unguarded_jobs`](https://github.com/BrunodosSantosVaz/big-bang/blob/919e50058d5f2c8aae2126963ca29369dee3eb6f/.bigbang/tests/test_launcher.py)
- [`.bigbang/tests/test_launcher.py:test_every_root_entry_has_a_foundation_decision`](https://github.com/BrunodosSantosVaz/big-bang/blob/919e50058d5f2c8aae2126963ca29369dee3eb6f/.bigbang/tests/test_launcher.py)
- [`.bigbang/tests/test_launcher.py:test_private_default_mode`](https://github.com/BrunodosSantosVaz/big-bang/blob/919e50058d5f2c8aae2126963ca29369dee3eb6f/.bigbang/tests/test_launcher.py)
- [`.bigbang/tests/test_launcher.py:test_private_flash_mode`](https://github.com/BrunodosSantosVaz/big-bang/blob/919e50058d5f2c8aae2126963ca29369dee3eb6f/.bigbang/tests/test_launcher.py)
- [`.bigbang/tests/test_launcher.py:test_autonomous_mode_needs_the_v3_workflow`](https://github.com/BrunodosSantosVaz/big-bang/blob/919e50058d5f2c8aae2126963ca29369dee3eb6f/.bigbang/tests/test_launcher.py)
- [`.bigbang/tests/test_launcher.py:test_previous_workflow_stays_available`](https://github.com/BrunodosSantosVaz/big-bang/blob/919e50058d5f2c8aae2126963ca29369dee3eb6f/.bigbang/tests/test_launcher.py)
- [`.bigbang/tests/test_launcher.py:test_public_gets_its_own_manifest`](https://github.com/BrunodosSantosVaz/big-bang/blob/919e50058d5f2c8aae2126963ca29369dee3eb6f/.bigbang/tests/test_launcher.py)
- [`.bigbang/tests/test_launcher.py:test_compiled_profile_after_f2`](https://github.com/BrunodosSantosVaz/big-bang/blob/919e50058d5f2c8aae2126963ca29369dee3eb6f/.bigbang/tests/test_launcher.py)

[Requisitos](Requisitos) · [Matriz de rastreabilidade](Rastreabilidade) · [Referência CLI](Referencia-CLI)


## Fontes rastreadas

- [`.bigbang/bb/framework.py`](https://github.com/BrunodosSantosVaz/big-bang/blob/919e50058d5f2c8aae2126963ca29369dee3eb6f/.bigbang/bb/framework.py)
- [`.bigbang/pipeline/framework/config.toml`](https://github.com/BrunodosSantosVaz/big-bang/blob/919e50058d5f2c8aae2126963ca29369dee3eb6f/.bigbang/pipeline/framework/config.toml)
- [`.bigbang/pipeline/framework/files/.github/workflows/bb-candidate.yml.tmpl`](https://github.com/BrunodosSantosVaz/big-bang/blob/919e50058d5f2c8aae2126963ca29369dee3eb6f/.bigbang/pipeline/framework/files/.github/workflows/bb-candidate.yml.tmpl)
- [`.bigbang/pipeline/framework/files/.github/workflows/bb-gate.yml`](https://github.com/BrunodosSantosVaz/big-bang/blob/919e50058d5f2c8aae2126963ca29369dee3eb6f/.bigbang/pipeline/framework/files/.github/workflows/bb-gate.yml)
- [`.bigbang/pipeline/framework/scripts/testes-candidata.sh`](https://github.com/BrunodosSantosVaz/big-bang/blob/919e50058d5f2c8aae2126963ca29369dee3eb6f/.bigbang/pipeline/framework/scripts/testes-candidata.sh)
- [`.github/workflows/bb-framework-board-report.yml`](https://github.com/BrunodosSantosVaz/big-bang/blob/919e50058d5f2c8aae2126963ca29369dee3eb6f/.github/workflows/bb-framework-board-report.yml)
- [`.github/workflows/bb-framework-candidate.yml`](https://github.com/BrunodosSantosVaz/big-bang/blob/919e50058d5f2c8aae2126963ca29369dee3eb6f/.github/workflows/bb-framework-candidate.yml)
- [`.github/workflows/bb-framework-cleanup.yml`](https://github.com/BrunodosSantosVaz/big-bang/blob/919e50058d5f2c8aae2126963ca29369dee3eb6f/.github/workflows/bb-framework-cleanup.yml)
- [`.github/workflows/bb-framework-codeql.yml`](https://github.com/BrunodosSantosVaz/big-bang/blob/919e50058d5f2c8aae2126963ca29369dee3eb6f/.github/workflows/bb-framework-codeql.yml)
- [`.github/workflows/bb-framework-controller.yml`](https://github.com/BrunodosSantosVaz/big-bang/blob/919e50058d5f2c8aae2126963ca29369dee3eb6f/.github/workflows/bb-framework-controller.yml)
- [`.github/workflows/bb-framework-create-branches.yml`](https://github.com/BrunodosSantosVaz/big-bang/blob/919e50058d5f2c8aae2126963ca29369dee3eb6f/.github/workflows/bb-framework-create-branches.yml)
- [`.github/workflows/bb-framework-cut-release.yml`](https://github.com/BrunodosSantosVaz/big-bang/blob/919e50058d5f2c8aae2126963ca29369dee3eb6f/.github/workflows/bb-framework-cut-release.yml)
- [`.github/workflows/bb-framework-gate.yml`](https://github.com/BrunodosSantosVaz/big-bang/blob/919e50058d5f2c8aae2126963ca29369dee3eb6f/.github/workflows/bb-framework-gate.yml)
- [`.github/workflows/bb-framework-merge-pr.yml`](https://github.com/BrunodosSantosVaz/big-bang/blob/919e50058d5f2c8aae2126963ca29369dee3eb6f/.github/workflows/bb-framework-merge-pr.yml)
- [`.github/workflows/bb-framework-publish-maintenance.yml`](https://github.com/BrunodosSantosVaz/big-bang/blob/919e50058d5f2c8aae2126963ca29369dee3eb6f/.github/workflows/bb-framework-publish-maintenance.yml)
- [`.github/workflows/bb-framework-publish.yml`](https://github.com/BrunodosSantosVaz/big-bang/blob/919e50058d5f2c8aae2126963ca29369dee3eb6f/.github/workflows/bb-framework-publish.yml)
- [`.github/workflows/bb-framework-qa-reject.yml`](https://github.com/BrunodosSantosVaz/big-bang/blob/919e50058d5f2c8aae2126963ca29369dee3eb6f/.github/workflows/bb-framework-qa-reject.yml)
- [`.github/workflows/bb-framework-start-sprint.yml`](https://github.com/BrunodosSantosVaz/big-bang/blob/919e50058d5f2c8aae2126963ca29369dee3eb6f/.github/workflows/bb-framework-start-sprint.yml)
- [`.bigbang-framework.toml`](https://github.com/BrunodosSantosVaz/big-bang/blob/919e50058d5f2c8aae2126963ca29369dee3eb6f/.bigbang-framework.toml)
