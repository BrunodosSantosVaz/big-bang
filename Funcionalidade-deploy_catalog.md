# Catálogo de destinos e artefatos

Funcionalidade `BB-F-008` · requisito `RF-BB-008` · versão documentada **3.0.1** · código `8036f3ebdaf739858c32308cfed3a65572e1ada2`.

## Finalidade

Resolver entregas por contratos instalados, distinguindo suporte implementado de integração reservada. O alvo
`personalizado` permite ao projeto executar seus próprios scripts fora de `.bigbang`, mantendo a identidade imutável
da imagem promovida.

## Atores

Pessoa responsável pelo projeto, IA com posse confirmada e automações explicitamente autorizadas.

## Pré-condições

Repositório e raiz corretos, versão instalada e configuração compatível. O alvo personalizado exige quatro scripts
`.sh` existentes, não vazios, relativos à raiz do projeto e fora de `.bigbang`. Variáveis e segredos são declarados
por nome em `bigbang.toml`; valores sensíveis permanecem nos ambientes do GitHub.

## Fluxo principal

Ler contratos de alvo e artefato, conferir capacidades e compatibilidade e montar a composição antes de gerar
arquivos. No alvo personalizado, staging e produção executam migração, publicação e saúde em ordem, passando aos
scripts um manifesto com os digests dos serviços; rollback usa o manifesto da release e não executa migração.

## Validações

Os quatro caminhos devem permanecer dentro do projeto, sem symlinks que escapem da raiz ou apontem para `.bigbang`.
O manifesto deve conter exatamente um digest SHA-256 imutável por serviço configurado. AWS, PaaS e formatos de
pacote/estático continuam reservados e não são anunciados como implementados.

## Alternativas e erros

Contrato ausente, inválido ou incompatível, script ausente ou manifesto mutável interrompe a geração ou o deploy.
Falha de migração, publicação ou saúde impede o próximo passo do alvo personalizado; falha no rollback não inicia
uma migração.

## Permissões

As Actions injetam apenas as variáveis e referências a segredos declaradas pelo alvo personalizado no job do
runner. Antes de executar qualquer script do projeto, o adaptador usa `env -i` e repassa somente `PATH` e, quando
definidas, `LANG`, `LC_ALL`, `TZ`, `TMPDIR`, `TMP` e `TEMP`. Nenhum segredo do job chega aos scripts: isso inclui
`GH_TOKEN`, `GITHUB_TOKEN`, tokens de runtime e os segredos de deploy declarados em `bigbang.toml`. Scripts que
precisarem de outro dado devem recebê-lo por uma entrada explícita e não secreta do contrato, sem ler o ambiente
do runner. Produção e rollback real continuam atrás da aprovação humana do ambiente `producao`. Esta
funcionalidade não concede novas permissões a visitantes nem substitui decisões exigidas pelo fluxo.

## Resultados

Resultado esperado: workflows gerados chamam os scripts do projeto com o manifesto de imagem conferido, sem copiar
esses scripts para `.bigbang`. O retorno e os arquivos afetados são conferidos pelos cenários rastreados abaixo;
falha impede considerar a operação concluída.

## Configuração do alvo personalizado

Declare os caminhos no `bigbang.toml`, relativos à raiz e fora de `.bigbang`:

```toml
[entrega]
perfil = "deploy"
alvo = "personalizado"

[deploy]
script_publicar = "scripts/deploy/publicar.sh"
script_migrar = "scripts/deploy/migrar.sh"
script_saude = "scripts/deploy/saude.sh"
script_voltar = "scripts/deploy/voltar.sh"
variaveis_personalizado = ["DEPLOY_APP"]
segredos_personalizado = ["DEPLOY_TOKEN"]
```

`publicar` e `migrar` recebem `<ambiente> <manifesto>`; `saude` recebe `<ambiente>`; `voltar` recebe
`<ambiente> <manifesto> <versao>`. O manifesto temporário tem uma linha `servico=imagem@sha256:<64 hex>` por
serviço configurado. O rollback recebe o manifesto recuperado de `imagem.txt` na release escolhida. Cada script
deve sair com código zero ao concluir; ausência, caminho inválido ou falha impede a etapa seguinte.

## Referência da implementação

Os símbolos abaixo compõem o inventário real do módulo, incluindo auxiliares internos; não representam APIs públicas independentes.

### deploy_catalog.py

[Implementação revisada](https://github.com/BrunodosSantosVaz/big-bang/blob/8036f3ebdaf739858c32308cfed3a65572e1ada2/.bigbang/bb/deploy_catalog.py).

| Símbolo | Linha |
| --- | --- |
| `Target` | 29 |
| `Artifact` | 42 |
| `_fail` | 51 |
| `_inside` | 55 |
| `_base` | 61 |
| `_read` | 65 |
| `_names` | 90 |
| `_file` | 100 |
| `read_target` | 106 |
| `read_artifact` | 130 |
| `_custom_script` | 150 |
| `_customize_target` | 169 |
| `resolve` | 190 |
| `entries` | 210 |
| `problems` | 227 |

### artefato.toml

[Implementação revisada](https://github.com/BrunodosSantosVaz/big-bang/blob/8036f3ebdaf739858c32308cfed3a65572e1ada2/.bigbang/esteira/perfis/deploy/artefatos/estatico/artefato.toml).

### artefato.toml

[Implementação revisada](https://github.com/BrunodosSantosVaz/big-bang/blob/8036f3ebdaf739858c32308cfed3a65572e1ada2/.bigbang/esteira/perfis/deploy/artefatos/imagem/artefato.toml).

### artefato.toml

[Implementação revisada](https://github.com/BrunodosSantosVaz/big-bang/blob/8036f3ebdaf739858c32308cfed3a65572e1ada2/.bigbang/esteira/perfis/deploy/artefatos/pacote/artefato.toml).

### alvo.toml

[Implementação revisada](https://github.com/BrunodosSantosVaz/big-bang/blob/8036f3ebdaf739858c32308cfed3a65572e1ada2/.bigbang/esteira/perfis/deploy/alvos/aws/alvo.toml).

### alvo.toml

[Implementação revisada](https://github.com/BrunodosSantosVaz/big-bang/blob/8036f3ebdaf739858c32308cfed3a65572e1ada2/.bigbang/esteira/perfis/deploy/alvos/paas/alvo.toml).

### alvo.toml

[Implementação revisada](https://github.com/BrunodosSantosVaz/big-bang/blob/8036f3ebdaf739858c32308cfed3a65572e1ada2/.bigbang/esteira/perfis/deploy/alvos/personalizado/alvo.toml).

### alvo.toml

[Implementação revisada](https://github.com/BrunodosSantosVaz/big-bang/blob/8036f3ebdaf739858c32308cfed3a65572e1ada2/.bigbang/esteira/perfis/deploy/alvos/tsuru/alvo.toml).

### alvo.toml

[Implementação revisada](https://github.com/BrunodosSantosVaz/big-bang/blob/8036f3ebdaf739858c32308cfed3a65572e1ada2/.bigbang/esteira/perfis/deploy/alvos/vps-docker/alvo.toml).

### config.py

[Implementação revisada](https://github.com/BrunodosSantosVaz/big-bang/blob/8036f3ebdaf739858c32308cfed3a65572e1ada2/.bigbang/bb/config.py).

| Símbolo | Linha |
| --- | --- |
| `_string` | 37 |
| `_integer` | 51 |
| `_boolean` | 63 |
| `_string_list` | 67 |
| `_regex` | 84 |
| `validate` | 167 |
| `_validate_legacy` | 180 |
| `_validate_section` | 202 |
| `_cross_checks` | 227 |
| `dialect` | 265 |
| `_message_to_v3` | 280 |
| `_v3_to_legacy` | 287 |
| `_legacy_to_v3` | 357 |
| `_with_optional` | 372 |
| `views` | 382 |
| `text_to_v3` | 415 |
| `parse` | 449 |
| `load` | 456 |
| `_consistent` | 479 |
| `get` | 495 |
| `_get` | 526 |
| `format_value` | 540 |
| `check` | 38 |

### names.py

[Implementação revisada](https://github.com/BrunodosSantosVaz/big-bang/blob/8036f3ebdaf739858c32308cfed3a65572e1ada2/.bigbang/bb/names.py).

| Símbolo | Linha |
| --- | --- |
| `cli_name` | 103 |
| `cli_option` | 109 |
| `is_build_key` | 171 |
| `key_to_v3` | 175 |
| `key_to_legacy` | 184 |
| `value_to_v3` | 202 |
| `value_to_legacy` | 206 |
| `label_dialect` | 214 |
| `label` | 220 |

### README.md

[Implementação revisada](https://github.com/BrunodosSantosVaz/big-bang/blob/8036f3ebdaf739858c32308cfed3a65572e1ada2/.bigbang/esteira/perfis/deploy/README.md).

### alvo.sh

[Implementação revisada](https://github.com/BrunodosSantosVaz/big-bang/blob/8036f3ebdaf739858c32308cfed3a65572e1ada2/.bigbang/esteira/perfis/deploy/alvos/personalizado/scripts/alvo.sh).

### promover.sh

[Implementação revisada](https://github.com/BrunodosSantosVaz/big-bang/blob/8036f3ebdaf739858c32308cfed3a65572e1ada2/.bigbang/esteira/perfis/deploy/scripts/promover.sh).


## Cenários e rastreabilidade

- [`.bigbang/tests/test_deploy_catalog.py:test_configuracao_atual_resolve_imagem_sem_chave_nova`](https://github.com/BrunodosSantosVaz/big-bang/blob/8036f3ebdaf739858c32308cfed3a65572e1ada2/.bigbang/tests/test_deploy_catalog.py)
- [`.bigbang/tests/test_deploy_catalog.py:test_novo_alvo_sem_editar_enum_ou_nucleo`](https://github.com/BrunodosSantosVaz/big-bang/blob/8036f3ebdaf739858c32308cfed3a65572e1ada2/.bigbang/tests/test_deploy_catalog.py)
- [`.bigbang/tests/test_deploy_catalog.py:test_formato_tem_sua_camada_antes_do_alvo`](https://github.com/BrunodosSantosVaz/big-bang/blob/8036f3ebdaf739858c32308cfed3a65572e1ada2/.bigbang/tests/test_deploy_catalog.py)
- [`.bigbang/tests/test_deploy_catalog.py:test_alvo_desconhecido_ou_reservado_nao_grava_nada`](https://github.com/BrunodosSantosVaz/big-bang/blob/8036f3ebdaf739858c32308cfed3a65572e1ada2/.bigbang/tests/test_deploy_catalog.py)
- [`.bigbang/tests/test_deploy_catalog.py:test_adaptador_sem_script_e_recusado_antes_de_gerar`](https://github.com/BrunodosSantosVaz/big-bang/blob/8036f3ebdaf739858c32308cfed3a65572e1ada2/.bigbang/tests/test_deploy_catalog.py)
- [`.bigbang/tests/test_deploy_catalog.py:test_artefato_reservado_ou_desconhecido_e_recusado`](https://github.com/BrunodosSantosVaz/big-bang/blob/8036f3ebdaf739858c32308cfed3a65572e1ada2/.bigbang/tests/test_deploy_catalog.py)
- [`.bigbang/tests/test_deploy_catalog.py:test_capacidade_incompativel_e_recusada`](https://github.com/BrunodosSantosVaz/big-bang/blob/8036f3ebdaf739858c32308cfed3a65572e1ada2/.bigbang/tests/test_deploy_catalog.py)
- [`.bigbang/tests/test_deploy_catalog.py:test_artefato_sem_script_de_promocao_e_recusado`](https://github.com/BrunodosSantosVaz/big-bang/blob/8036f3ebdaf739858c32308cfed3a65572e1ada2/.bigbang/tests/test_deploy_catalog.py)
- [`.bigbang/tests/test_deploy_catalog.py:test_formato_por_hashes_nao_e_entregue_pela_esteira_de_imagens`](https://github.com/BrunodosSantosVaz/big-bang/blob/8036f3ebdaf739858c32308cfed3a65572e1ada2/.bigbang/tests/test_deploy_catalog.py)
- [`.bigbang/tests/test_deploy_catalog.py:test_verificar_detecta_contrato_invalido_no_template`](https://github.com/BrunodosSantosVaz/big-bang/blob/8036f3ebdaf739858c32308cfed3a65572e1ada2/.bigbang/tests/test_deploy_catalog.py)
- [`.bigbang/tests/test_deploy_catalog.py:test_contrato_invalido_e_recusado`](https://github.com/BrunodosSantosVaz/big-bang/blob/8036f3ebdaf739858c32308cfed3a65572e1ada2/.bigbang/tests/test_deploy_catalog.py)
- [`.bigbang/tests/test_deploy_catalog.py:test_nao_le_script_por_link_fora_do_adaptador`](https://github.com/BrunodosSantosVaz/big-bang/blob/8036f3ebdaf739858c32308cfed3a65572e1ada2/.bigbang/tests/test_deploy_catalog.py)
- [`.bigbang/tests/test_deploy_catalog.py:test_nome_nao_escapa_do_catalogo`](https://github.com/BrunodosSantosVaz/big-bang/blob/8036f3ebdaf739858c32308cfed3a65572e1ada2/.bigbang/tests/test_deploy_catalog.py)
- [`.bigbang/tests/test_deploy_catalog.py:test_catalogo_funciona_antes_da_fundacao_e_nao_escreve`](https://github.com/BrunodosSantosVaz/big-bang/blob/8036f3ebdaf739858c32308cfed3a65572e1ada2/.bigbang/tests/test_deploy_catalog.py)
- [`.bigbang/tests/test_deploy_catalog.py:test_catalogo_exibe_adaptador_quebrado_e_sai_com_falha`](https://github.com/BrunodosSantosVaz/big-bang/blob/8036f3ebdaf739858c32308cfed3a65572e1ada2/.bigbang/tests/test_deploy_catalog.py)
- [`.bigbang/tests/test_deploy_catalog.py:test_troca_de_alvo_remove_arquivo_obsoleto`](https://github.com/BrunodosSantosVaz/big-bang/blob/8036f3ebdaf739858c32308cfed3a65572e1ada2/.bigbang/tests/test_deploy_catalog.py)
- [`.bigbang/tests/test_deploy_catalog.py:test_compilado_nao_depende_de_catalogo_deploy`](https://github.com/BrunodosSantosVaz/big-bang/blob/8036f3ebdaf739858c32308cfed3a65572e1ada2/.bigbang/tests/test_deploy_catalog.py)
- [`.bigbang/tests/test_deploy_catalog.py:test_esquema_recusa_injecao_em_seletores`](https://github.com/BrunodosSantosVaz/big-bang/blob/8036f3ebdaf739858c32308cfed3a65572e1ada2/.bigbang/tests/test_deploy_catalog.py)
- [`.bigbang/tests/test_deploy_custom.py:test_custom_scripts_are_required_before_generation`](https://github.com/BrunodosSantosVaz/big-bang/blob/8036f3ebdaf739858c32308cfed3a65572e1ada2/.bigbang/tests/test_deploy_custom.py)
- [`.bigbang/tests/test_deploy_custom.py:test_custom_script_paths_cannot_escape_project_or_enter_bigbang`](https://github.com/BrunodosSantosVaz/big-bang/blob/8036f3ebdaf739858c32308cfed3a65572e1ada2/.bigbang/tests/test_deploy_custom.py)
- [`.bigbang/tests/test_deploy_custom.py:test_custom_script_symlink_cannot_escape_project`](https://github.com/BrunodosSantosVaz/big-bang/blob/8036f3ebdaf739858c32308cfed3a65572e1ada2/.bigbang/tests/test_deploy_custom.py)
- [`.bigbang/tests/test_deploy_custom.py:test_custom_target_is_generated_with_only_declared_credentials`](https://github.com/BrunodosSantosVaz/big-bang/blob/8036f3ebdaf739858c32308cfed3a65572e1ada2/.bigbang/tests/test_deploy_custom.py)
- [`.bigbang/tests/test_deploy_custom.py:test_custom_scripts_do_not_receive_publication_or_project_secrets`](https://github.com/BrunodosSantosVaz/big-bang/blob/8036f3ebdaf739858c32308cfed3a65572e1ada2/.bigbang/tests/test_deploy_custom.py)
- [`.bigbang/tests/test_deploy_custom.py:test_staging_runs_migration_before_publish_and_health`](https://github.com/BrunodosSantosVaz/big-bang/blob/8036f3ebdaf739858c32308cfed3a65572e1ada2/.bigbang/tests/test_deploy_custom.py)
- [`.bigbang/tests/test_deploy_custom.py:test_migration_failure_stops_staging_before_publish`](https://github.com/BrunodosSantosVaz/big-bang/blob/8036f3ebdaf739858c32308cfed3a65572e1ada2/.bigbang/tests/test_deploy_custom.py)
- [`.bigbang/tests/test_deploy_custom.py:test_publish_failure_stops_staging_before_health`](https://github.com/BrunodosSantosVaz/big-bang/blob/8036f3ebdaf739858c32308cfed3a65572e1ada2/.bigbang/tests/test_deploy_custom.py)
- [`.bigbang/tests/test_deploy_custom.py:test_mutable_image_reference_is_rejected_before_script_execution`](https://github.com/BrunodosSantosVaz/big-bang/blob/8036f3ebdaf739858c32308cfed3a65572e1ada2/.bigbang/tests/test_deploy_custom.py)
- [`.bigbang/tests/test_deploy_custom.py:test_production_health_failure_stops_release_creation`](https://github.com/BrunodosSantosVaz/big-bang/blob/8036f3ebdaf739858c32308cfed3a65572e1ada2/.bigbang/tests/test_deploy_custom.py)
- [`.bigbang/tests/test_deploy_custom.py:test_rollback_uses_release_manifest_and_never_runs_migration`](https://github.com/BrunodosSantosVaz/big-bang/blob/8036f3ebdaf739858c32308cfed3a65572e1ada2/.bigbang/tests/test_deploy_custom.py)

[Requisitos](Requisitos) · [Matriz de rastreabilidade](Rastreabilidade) · [Referência CLI](Referencia-CLI)


## Fontes rastreadas

- [`.bigbang/bb/deploy_catalog.py`](https://github.com/BrunodosSantosVaz/big-bang/blob/8036f3ebdaf739858c32308cfed3a65572e1ada2/.bigbang/bb/deploy_catalog.py)
- [`.bigbang/esteira/perfis/deploy/artefatos/estatico/artefato.toml`](https://github.com/BrunodosSantosVaz/big-bang/blob/8036f3ebdaf739858c32308cfed3a65572e1ada2/.bigbang/esteira/perfis/deploy/artefatos/estatico/artefato.toml)
- [`.bigbang/esteira/perfis/deploy/artefatos/imagem/artefato.toml`](https://github.com/BrunodosSantosVaz/big-bang/blob/8036f3ebdaf739858c32308cfed3a65572e1ada2/.bigbang/esteira/perfis/deploy/artefatos/imagem/artefato.toml)
- [`.bigbang/esteira/perfis/deploy/artefatos/pacote/artefato.toml`](https://github.com/BrunodosSantosVaz/big-bang/blob/8036f3ebdaf739858c32308cfed3a65572e1ada2/.bigbang/esteira/perfis/deploy/artefatos/pacote/artefato.toml)
- [`.bigbang/esteira/perfis/deploy/alvos/aws/alvo.toml`](https://github.com/BrunodosSantosVaz/big-bang/blob/8036f3ebdaf739858c32308cfed3a65572e1ada2/.bigbang/esteira/perfis/deploy/alvos/aws/alvo.toml)
- [`.bigbang/esteira/perfis/deploy/alvos/paas/alvo.toml`](https://github.com/BrunodosSantosVaz/big-bang/blob/8036f3ebdaf739858c32308cfed3a65572e1ada2/.bigbang/esteira/perfis/deploy/alvos/paas/alvo.toml)
- [`.bigbang/esteira/perfis/deploy/alvos/personalizado/alvo.toml`](https://github.com/BrunodosSantosVaz/big-bang/blob/8036f3ebdaf739858c32308cfed3a65572e1ada2/.bigbang/esteira/perfis/deploy/alvos/personalizado/alvo.toml)
- [`.bigbang/esteira/perfis/deploy/alvos/tsuru/alvo.toml`](https://github.com/BrunodosSantosVaz/big-bang/blob/8036f3ebdaf739858c32308cfed3a65572e1ada2/.bigbang/esteira/perfis/deploy/alvos/tsuru/alvo.toml)
- [`.bigbang/esteira/perfis/deploy/alvos/vps-docker/alvo.toml`](https://github.com/BrunodosSantosVaz/big-bang/blob/8036f3ebdaf739858c32308cfed3a65572e1ada2/.bigbang/esteira/perfis/deploy/alvos/vps-docker/alvo.toml)
- [`.bigbang/bb/config.py`](https://github.com/BrunodosSantosVaz/big-bang/blob/8036f3ebdaf739858c32308cfed3a65572e1ada2/.bigbang/bb/config.py)
- [`.bigbang/bb/names.py`](https://github.com/BrunodosSantosVaz/big-bang/blob/8036f3ebdaf739858c32308cfed3a65572e1ada2/.bigbang/bb/names.py)
- [`.bigbang/esteira/perfis/deploy/README.md`](https://github.com/BrunodosSantosVaz/big-bang/blob/8036f3ebdaf739858c32308cfed3a65572e1ada2/.bigbang/esteira/perfis/deploy/README.md)
- [`.bigbang/esteira/perfis/deploy/alvos/personalizado/scripts/alvo.sh`](https://github.com/BrunodosSantosVaz/big-bang/blob/8036f3ebdaf739858c32308cfed3a65572e1ada2/.bigbang/esteira/perfis/deploy/alvos/personalizado/scripts/alvo.sh)
- [`.bigbang/esteira/perfis/deploy/scripts/promover.sh`](https://github.com/BrunodosSantosVaz/big-bang/blob/8036f3ebdaf739858c32308cfed3a65572e1ada2/.bigbang/esteira/perfis/deploy/scripts/promover.sh)
