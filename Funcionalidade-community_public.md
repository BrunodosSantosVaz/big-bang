# Comunidade e painéis públicos

Funcionalidade `BB-F-005` · requisito `RF-BB-005` · versão documentada **2.0.0** · código `7756aa9e355c3d6387a023fe38794f9299b0fdd1`.

## Finalidade

Publicar as boas-vindas da IA sem duplicação e tornar painéis públicos somente após auditoria do conteúdo.

## Atores

Pessoa responsável pelo projeto, IA com posse confirmada e automações explicitamente autorizadas.

## Pré-condições

Repositório e raiz corretos, versão instalada e configuração compatível. Para operações de escrita, exige-se autorização vigente, branch adequada e acesso ao recurso envolvido; consultas não conferem permissão adicional.

## Fluxo principal

Consultar Discussions e seu marcador; criar o post na categoria real quando ausente; auditar os cards e campos; mudar somente public; conferir acesso anônimo read.

## Validações

Rascunhos e itens privados ou ocultos bloqueiam publicação; conteúdo existente exige recibo correspondente ao digest atual.

## Alternativas e erros

Acesso negado, categoria ausente, paginação não auditada ou papel anônimo diferente de leitura tornam a validação inconclusiva ou reprovada.

## Permissões

Leitura usa permissões mínimas do repositório. Operações locais respeitam a posse e worktree; escrita no GitHub exige acesso explícito. Esta funcionalidade não concede novas permissões a visitantes nem substitui decisões exigidas pelo fluxo.

## Resultados

Resultado esperado: Publicar as boas-vindas da IA sem duplicação e tornar painéis públicos somente após auditoria do conteúdo. O retorno e os arquivos afetados são conferidos pelos cenários rastreados abaixo; falha impede considerar a operação concluída.

## Referência da implementação

Os símbolos abaixo compõem o inventário real do módulo, incluindo auxiliares internos; não representam APIs públicas independentes.

### community_public.py

[Implementação revisada](https://github.com/BrunodosSantosVaz/big-bang/blob/7756aa9e355c3d6387a023fe38794f9299b0fdd1/.bigbang/bb/community_public.py).

| Símbolo | Linha |
| --- | --- |
| `discussion_state` | 27 |
| `welcome` | 48 |
| `enable_discussions` | 81 |
| `project_state` | 85 |
| `audit_digest` | 97 |
| `anonymous_project` | 101 |
| `ensure_public_project` | 125 |
| `verify` | 148 |
| `payload` | 111 |


## Cenários e rastreabilidade

- [`.bigbang/tests/test_community_public.py:test_first_post_is_created_in_real_repository_category`](https://github.com/BrunodosSantosVaz/big-bang/blob/7756aa9e355c3d6387a023fe38794f9299b0fdd1/.bigbang/tests/test_community_public.py)
- [`.bigbang/tests/test_community_public.py:test_existing_welcome_is_not_reposted`](https://github.com/BrunodosSantosVaz/big-bang/blob/7756aa9e355c3d6387a023fe38794f9299b0fdd1/.bigbang/tests/test_community_public.py)
- [`.bigbang/tests/test_community_public.py:test_disabled_discussions_is_diagnostic_not_silent_success`](https://github.com/BrunodosSantosVaz/big-bang/blob/7756aa9e355c3d6387a023fe38794f9299b0fdd1/.bigbang/tests/test_community_public.py)
- [`.bigbang/tests/test_community_public.py:test_anonymous_reader_cannot_edit_public_board`](https://github.com/BrunodosSantosVaz/big-bang/blob/7756aa9e355c3d6387a023fe38794f9299b0fdd1/.bigbang/tests/test_community_public.py)
- [`.bigbang/tests/test_community_public.py:test_anonymous_editor_or_login_redirect_blocks_validation`](https://github.com/BrunodosSantosVaz/big-bang/blob/7756aa9e355c3d6387a023fe38794f9299b0fdd1/.bigbang/tests/test_community_public.py)
- [`.bigbang/tests/test_community_public.py:test_new_empty_public_project_can_be_published`](https://github.com/BrunodosSantosVaz/big-bang/blob/7756aa9e355c3d6387a023fe38794f9299b0fdd1/.bigbang/tests/test_community_public.py)
- [`.bigbang/tests/test_community_public.py:test_draft_or_private_item_is_never_published`](https://github.com/BrunodosSantosVaz/big-bang/blob/7756aa9e355c3d6387a023fe38794f9299b0fdd1/.bigbang/tests/test_community_public.py)
- [`.bigbang/tests/test_community_public.py:test_existing_text_requires_reviewed_audit_before_becoming_public`](https://github.com/BrunodosSantosVaz/big-bang/blob/7756aa9e355c3d6387a023fe38794f9299b0fdd1/.bigbang/tests/test_community_public.py)

[Requisitos](Requisitos) · [Matriz de rastreabilidade](Rastreabilidade) · [Referência CLI](Referencia-CLI)

## Fontes rastreadas

- [`.bigbang/bb/community_public.py`](https://github.com/BrunodosSantosVaz/big-bang/blob/7756aa9e355c3d6387a023fe38794f9299b0fdd1/.bigbang/bb/community_public.py)
