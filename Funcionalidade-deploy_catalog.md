# Catálogo de destinos e artefatos

Funcionalidade `BB-F-008` · requisito `RF-BB-008` · versão documentada **2.0.1** · código `e1f90ccbb55aa88045f3e26690f44540a7ced763`.

## Finalidade

Resolver entregas por contratos instalados, distinguindo suporte implementado de integração reservada.

## Atores

Pessoa responsável pelo projeto, IA com posse confirmada e automações explicitamente autorizadas.

## Pré-condições

Repositório e raiz corretos, versão instalada e configuração compatível. Para operações de escrita, exige-se autorização vigente, branch adequada e acesso ao recurso envolvido; consultas não conferem permissão adicional.

## Fluxo principal

Ler contratos de alvo e artefato, conferir capacidades e compatibilidade e montar a composição antes de gerar arquivos.

## Validações

AWS e PaaS reservados não são anunciados como deploy implementado; entradas defeituosas aparecem com diagnóstico.

## Alternativas e erros

Contrato ausente, inválido ou incompatível interrompe a geração antes de qualquer escrita.

## Permissões

Leitura usa permissões mínimas do repositório. Operações locais respeitam a posse e worktree; escrita no GitHub exige acesso explícito. Esta funcionalidade não concede novas permissões a visitantes nem substitui decisões exigidas pelo fluxo.

## Resultados

Resultado esperado: Resolver entregas por contratos instalados, distinguindo suporte implementado de integração reservada. O retorno e os arquivos afetados são conferidos pelos cenários rastreados abaixo; falha impede considerar a operação concluída.

## Referência da implementação

Os símbolos abaixo compõem o inventário real do módulo, incluindo auxiliares internos; não representam APIs públicas independentes.

### deploy_catalog.py

[Implementação revisada](https://github.com/BrunodosSantosVaz/big-bang/blob/e1f90ccbb55aa88045f3e26690f44540a7ced763/.bigbang/bb/deploy_catalog.py).

| Símbolo | Linha |
| --- | --- |
| `Target` | 22 |
| `Artifact` | 35 |
| `_fail` | 44 |
| `_inside` | 48 |
| `_base` | 54 |
| `_read` | 58 |
| `_names` | 83 |
| `_file` | 93 |
| `read_target` | 99 |
| `read_artifact` | 123 |
| `resolve` | 143 |
| `entries` | 162 |
| `problems` | 179 |


## Cenários e rastreabilidade

- [`.bigbang/tests/test_deploy_catalog.py:test_configuracao_atual_resolve_imagem_sem_chave_nova`](https://github.com/BrunodosSantosVaz/big-bang/blob/e1f90ccbb55aa88045f3e26690f44540a7ced763/.bigbang/tests/test_deploy_catalog.py)
- [`.bigbang/tests/test_deploy_catalog.py:test_novo_alvo_sem_editar_enum_ou_nucleo`](https://github.com/BrunodosSantosVaz/big-bang/blob/e1f90ccbb55aa88045f3e26690f44540a7ced763/.bigbang/tests/test_deploy_catalog.py)
- [`.bigbang/tests/test_deploy_catalog.py:test_formato_tem_sua_camada_antes_do_alvo`](https://github.com/BrunodosSantosVaz/big-bang/blob/e1f90ccbb55aa88045f3e26690f44540a7ced763/.bigbang/tests/test_deploy_catalog.py)
- [`.bigbang/tests/test_deploy_catalog.py:test_alvo_desconhecido_ou_reservado_nao_grava_nada`](https://github.com/BrunodosSantosVaz/big-bang/blob/e1f90ccbb55aa88045f3e26690f44540a7ced763/.bigbang/tests/test_deploy_catalog.py)
- [`.bigbang/tests/test_deploy_catalog.py:test_adaptador_sem_script_e_recusado_antes_de_gerar`](https://github.com/BrunodosSantosVaz/big-bang/blob/e1f90ccbb55aa88045f3e26690f44540a7ced763/.bigbang/tests/test_deploy_catalog.py)
- [`.bigbang/tests/test_deploy_catalog.py:test_artefato_reservado_ou_desconhecido_e_recusado`](https://github.com/BrunodosSantosVaz/big-bang/blob/e1f90ccbb55aa88045f3e26690f44540a7ced763/.bigbang/tests/test_deploy_catalog.py)
- [`.bigbang/tests/test_deploy_catalog.py:test_capacidade_incompativel_e_recusada`](https://github.com/BrunodosSantosVaz/big-bang/blob/e1f90ccbb55aa88045f3e26690f44540a7ced763/.bigbang/tests/test_deploy_catalog.py)
- [`.bigbang/tests/test_deploy_catalog.py:test_artefato_sem_script_de_promocao_e_recusado`](https://github.com/BrunodosSantosVaz/big-bang/blob/e1f90ccbb55aa88045f3e26690f44540a7ced763/.bigbang/tests/test_deploy_catalog.py)
- [`.bigbang/tests/test_deploy_catalog.py:test_formato_por_hashes_nao_e_entregue_pela_esteira_de_imagens`](https://github.com/BrunodosSantosVaz/big-bang/blob/e1f90ccbb55aa88045f3e26690f44540a7ced763/.bigbang/tests/test_deploy_catalog.py)
- [`.bigbang/tests/test_deploy_catalog.py:test_verificar_detecta_contrato_invalido_no_template`](https://github.com/BrunodosSantosVaz/big-bang/blob/e1f90ccbb55aa88045f3e26690f44540a7ced763/.bigbang/tests/test_deploy_catalog.py)
- [`.bigbang/tests/test_deploy_catalog.py:test_contrato_invalido_e_recusado`](https://github.com/BrunodosSantosVaz/big-bang/blob/e1f90ccbb55aa88045f3e26690f44540a7ced763/.bigbang/tests/test_deploy_catalog.py)
- [`.bigbang/tests/test_deploy_catalog.py:test_nao_le_script_por_link_fora_do_adaptador`](https://github.com/BrunodosSantosVaz/big-bang/blob/e1f90ccbb55aa88045f3e26690f44540a7ced763/.bigbang/tests/test_deploy_catalog.py)
- [`.bigbang/tests/test_deploy_catalog.py:test_nome_nao_escapa_do_catalogo`](https://github.com/BrunodosSantosVaz/big-bang/blob/e1f90ccbb55aa88045f3e26690f44540a7ced763/.bigbang/tests/test_deploy_catalog.py)
- [`.bigbang/tests/test_deploy_catalog.py:test_catalogo_funciona_antes_da_fundacao_e_nao_escreve`](https://github.com/BrunodosSantosVaz/big-bang/blob/e1f90ccbb55aa88045f3e26690f44540a7ced763/.bigbang/tests/test_deploy_catalog.py)
- [`.bigbang/tests/test_deploy_catalog.py:test_catalogo_exibe_adaptador_quebrado_e_sai_com_falha`](https://github.com/BrunodosSantosVaz/big-bang/blob/e1f90ccbb55aa88045f3e26690f44540a7ced763/.bigbang/tests/test_deploy_catalog.py)
- [`.bigbang/tests/test_deploy_catalog.py:test_troca_de_alvo_remove_arquivo_obsoleto`](https://github.com/BrunodosSantosVaz/big-bang/blob/e1f90ccbb55aa88045f3e26690f44540a7ced763/.bigbang/tests/test_deploy_catalog.py)
- [`.bigbang/tests/test_deploy_catalog.py:test_compilado_nao_depende_de_catalogo_deploy`](https://github.com/BrunodosSantosVaz/big-bang/blob/e1f90ccbb55aa88045f3e26690f44540a7ced763/.bigbang/tests/test_deploy_catalog.py)
- [`.bigbang/tests/test_deploy_catalog.py:test_esquema_recusa_injecao_em_seletores`](https://github.com/BrunodosSantosVaz/big-bang/blob/e1f90ccbb55aa88045f3e26690f44540a7ced763/.bigbang/tests/test_deploy_catalog.py)

[Requisitos](Requisitos) · [Matriz de rastreabilidade](Rastreabilidade) · [Referência CLI](Referencia-CLI)

## Fontes rastreadas

- [`.bigbang/bb/deploy_catalog.py`](https://github.com/BrunodosSantosVaz/big-bang/blob/e1f90ccbb55aa88045f3e26690f44540a7ced763/.bigbang/bb/deploy_catalog.py)
- [`.bigbang/esteira/perfis/deploy/artefatos/estatico/artefato.toml`](https://github.com/BrunodosSantosVaz/big-bang/blob/e1f90ccbb55aa88045f3e26690f44540a7ced763/.bigbang/esteira/perfis/deploy/artefatos/estatico/artefato.toml)
- [`.bigbang/esteira/perfis/deploy/artefatos/imagem/artefato.toml`](https://github.com/BrunodosSantosVaz/big-bang/blob/e1f90ccbb55aa88045f3e26690f44540a7ced763/.bigbang/esteira/perfis/deploy/artefatos/imagem/artefato.toml)
- [`.bigbang/esteira/perfis/deploy/artefatos/pacote/artefato.toml`](https://github.com/BrunodosSantosVaz/big-bang/blob/e1f90ccbb55aa88045f3e26690f44540a7ced763/.bigbang/esteira/perfis/deploy/artefatos/pacote/artefato.toml)
- [`.bigbang/esteira/perfis/deploy/alvos/aws/alvo.toml`](https://github.com/BrunodosSantosVaz/big-bang/blob/e1f90ccbb55aa88045f3e26690f44540a7ced763/.bigbang/esteira/perfis/deploy/alvos/aws/alvo.toml)
- [`.bigbang/esteira/perfis/deploy/alvos/paas/alvo.toml`](https://github.com/BrunodosSantosVaz/big-bang/blob/e1f90ccbb55aa88045f3e26690f44540a7ced763/.bigbang/esteira/perfis/deploy/alvos/paas/alvo.toml)
- [`.bigbang/esteira/perfis/deploy/alvos/personalizado/alvo.toml`](https://github.com/BrunodosSantosVaz/big-bang/blob/e1f90ccbb55aa88045f3e26690f44540a7ced763/.bigbang/esteira/perfis/deploy/alvos/personalizado/alvo.toml)
- [`.bigbang/esteira/perfis/deploy/alvos/tsuru/alvo.toml`](https://github.com/BrunodosSantosVaz/big-bang/blob/e1f90ccbb55aa88045f3e26690f44540a7ced763/.bigbang/esteira/perfis/deploy/alvos/tsuru/alvo.toml)
- [`.bigbang/esteira/perfis/deploy/alvos/vps-docker/alvo.toml`](https://github.com/BrunodosSantosVaz/big-bang/blob/e1f90ccbb55aa88045f3e26690f44540a7ced763/.bigbang/esteira/perfis/deploy/alvos/vps-docker/alvo.toml)
