# Alvo VPS com Docker Compose

Funcionalidade `BB-F-043` · requisito `RF-BB-043` · versão documentada **2.0.0** · código `7756aa9e355c3d6387a023fe38794f9299b0fdd1`.

## Finalidade

Atualizar serviços publicados em servidor existente por SSH, preservando serviços não publicados e permitindo voltar.

## Atores

Pessoa responsável pelo projeto, IA com posse confirmada e automações explicitamente autorizadas.

## Pré-condições

Repositório e raiz corretos, versão instalada e configuração compatível. Para operações de escrita, exige-se autorização vigente, branch adequada e acesso ao recurso envolvido; consultas não conferem permissão adicional.

## Fluxo principal

Ler conjunto imutável; preparar acesso, executar precheck e migração da nova imagem antes da troca; gravar conjunto anterior; iniciar serviços definidos; conferir saúde; voltar pelo digest da release anterior.

## Validações

Banco e proxy fora de deploy.servicos não são recriados; falha de migração mantém a versão em execução; rollback não roda migração inversa.

## Alternativas e erros

SSH, precheck, migração, digest ou saúde inválidos geram falha; recuperação de dados depende do backup documentado pelo projeto.

## Permissões

Leitura usa permissões mínimas do repositório. Operações locais respeitam a posse e worktree; escrita no GitHub exige acesso explícito. Esta funcionalidade não concede novas permissões a visitantes nem substitui decisões exigidas pelo fluxo.

## Resultados

Resultado esperado: Atualizar serviços publicados em servidor existente por SSH, preservando serviços não publicados e permitindo voltar. O retorno e os arquivos afetados são conferidos pelos cenários rastreados abaixo; falha impede considerar a operação concluída.

## Referência da implementação

Os símbolos abaixo compõem o inventário real do módulo, incluindo auxiliares internos; não representam APIs públicas independentes.

### alvo.sh

[Implementação revisada](https://github.com/BrunodosSantosVaz/big-bang/blob/7756aa9e355c3d6387a023fe38794f9299b0fdd1/.bigbang/esteira/perfis/deploy/alvos/vps-docker/scripts/alvo.sh).


## Cenários e rastreabilidade

- [`.bigbang/tests/test_alvo_vps.py:test_publicar_por_digest`](https://github.com/BrunodosSantosVaz/big-bang/blob/7756aa9e355c3d6387a023fe38794f9299b0fdd1/.bigbang/tests/test_alvo_vps.py)
- [`.bigbang/tests/test_alvo_vps.py:test_sudo_e_env_do_servidor`](https://github.com/BrunodosSantosVaz/big-bang/blob/7756aa9e355c3d6387a023fe38794f9299b0fdd1/.bigbang/tests/test_alvo_vps.py)
- [`.bigbang/tests/test_alvo_vps.py:test_recusa_tag_e_servidor_sem_chave_conhecida`](https://github.com/BrunodosSantosVaz/big-bang/blob/7756aa9e355c3d6387a023fe38794f9299b0fdd1/.bigbang/tests/test_alvo_vps.py)
- [`.bigbang/tests/test_alvo_vps.py:test_migrar_antes_com_a_imagem_nova`](https://github.com/BrunodosSantosVaz/big-bang/blob/7756aa9e355c3d6387a023fe38794f9299b0fdd1/.bigbang/tests/test_alvo_vps.py)
- [`.bigbang/tests/test_alvo_vps.py:test_ambiente_invalido`](https://github.com/BrunodosSantosVaz/big-bang/blob/7756aa9e355c3d6387a023fe38794f9299b0fdd1/.bigbang/tests/test_alvo_vps.py)
- [`.bigbang/tests/test_alvo_vps.py:test_publicar_por_digest`](https://github.com/BrunodosSantosVaz/big-bang/blob/7756aa9e355c3d6387a023fe38794f9299b0fdd1/.bigbang/tests/test_alvo_vps.py)
- [`.bigbang/tests/test_alvo_vps.py:test_sudo_e_env_do_servidor`](https://github.com/BrunodosSantosVaz/big-bang/blob/7756aa9e355c3d6387a023fe38794f9299b0fdd1/.bigbang/tests/test_alvo_vps.py)
- [`.bigbang/tests/test_alvo_vps.py:test_conjunto_incompleto_ou_por_tag`](https://github.com/BrunodosSantosVaz/big-bang/blob/7756aa9e355c3d6387a023fe38794f9299b0fdd1/.bigbang/tests/test_alvo_vps.py)
- [`.bigbang/tests/test_alvo_vps.py:test_recusa_tag_e_servidor_sem_chave_conhecida`](https://github.com/BrunodosSantosVaz/big-bang/blob/7756aa9e355c3d6387a023fe38794f9299b0fdd1/.bigbang/tests/test_alvo_vps.py)
- [`.bigbang/tests/test_alvo_vps.py:test_migrar_antes_com_a_imagem_nova`](https://github.com/BrunodosSantosVaz/big-bang/blob/7756aa9e355c3d6387a023fe38794f9299b0fdd1/.bigbang/tests/test_alvo_vps.py)
- [`.bigbang/tests/test_alvo_vps.py:test_pre_checagem_que_falha_nao_troca_a_versao`](https://github.com/BrunodosSantosVaz/big-bang/blob/7756aa9e355c3d6387a023fe38794f9299b0fdd1/.bigbang/tests/test_alvo_vps.py)
- [`.bigbang/tests/test_alvo_vps.py:test_saude_no_caminho_configurado`](https://github.com/BrunodosSantosVaz/big-bang/blob/7756aa9e355c3d6387a023fe38794f9299b0fdd1/.bigbang/tests/test_alvo_vps.py)
- [`.bigbang/tests/test_alvo_vps.py:test_voltar_restaura_o_conjunto_da_release`](https://github.com/BrunodosSantosVaz/big-bang/blob/7756aa9e355c3d6387a023fe38794f9299b0fdd1/.bigbang/tests/test_alvo_vps.py)
- [`.bigbang/tests/test_alvo_vps.py:test_ambiente_invalido`](https://github.com/BrunodosSantosVaz/big-bang/blob/7756aa9e355c3d6387a023fe38794f9299b0fdd1/.bigbang/tests/test_alvo_vps.py)
- [`.bigbang/tests/test_alvo_vps.py:test_ciclo_completo`](https://github.com/BrunodosSantosVaz/big-bang/blob/7756aa9e355c3d6387a023fe38794f9299b0fdd1/.bigbang/tests/test_alvo_vps.py)

[Requisitos](Requisitos) · [Matriz de rastreabilidade](Rastreabilidade) · [Referência CLI](Referencia-CLI)

## Fontes rastreadas

- [`.bigbang/esteira/perfis/deploy/alvos/vps-docker/scripts/alvo.sh`](https://github.com/BrunodosSantosVaz/big-bang/blob/7756aa9e355c3d6387a023fe38794f9299b0fdd1/.bigbang/esteira/perfis/deploy/alvos/vps-docker/scripts/alvo.sh)

O [modelo Compose](https://github.com/BrunodosSantosVaz/big-bang/blob/7756aa9e355c3d6387a023fe38794f9299b0fdd1/.bigbang/modelos/compose.yaml) é contrato funcional para configurar o projeto, não uma instalação automática de banco ou servidor.
