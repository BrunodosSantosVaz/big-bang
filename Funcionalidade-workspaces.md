# Isolamento das IAs

Funcionalidade `BB-F-030` · requisito `RF-BB-030` · versão documentada **2.0.1** · código `9c73feb3e357a1216011eaf64bf4b5d944827087`.

## Finalidade

Criar worktree próprio somente depois de confirmar posse da tarefa e guardar recibos em metadados Git.

## Atores

Pessoa responsável pelo projeto, IA com posse confirmada e automações explicitamente autorizadas.

## Pré-condições

Repositório e raiz corretos, versão instalada e configuração compatível. Para operações de escrita, exige-se autorização vigente, branch adequada e acesso ao recurso envolvido; consultas não conferem permissão adicional.

## Fluxo principal

Conferir sessão vencedora, branch e remotes; criar pasta isolada; registrar receipt com sessão e issue; recuperar a evidência local ao operar.

## Validações

Código não é escrito na pasta compartilhada de outra IA; recibos de sessão não são commitados no sistema.

## Alternativas e erros

Branch ausente, posse não confirmada ou pasta incompatível impede isolamento; não apaga mudanças de terceiros.

## Permissões

Leitura usa permissões mínimas do repositório. Operações locais respeitam a posse e worktree; escrita no GitHub exige acesso explícito. Esta funcionalidade não concede novas permissões a visitantes nem substitui decisões exigidas pelo fluxo.

## Resultados

Resultado esperado: Criar worktree próprio somente depois de confirmar posse da tarefa e guardar recibos em metadados Git. O retorno e os arquivos afetados são conferidos pelos cenários rastreados abaixo; falha impede considerar a operação concluída.

## Referência da implementação

Os símbolos abaixo compõem o inventário real do módulo, incluindo auxiliares internos; não representam APIs públicas independentes.

### workspaces.py

[Implementação revisada](https://github.com/BrunodosSantosVaz/big-bang/blob/9c73feb3e357a1216011eaf64bf4b5d944827087/.bigbang/bb/workspaces.py).

| Símbolo | Linha |
| --- | --- |
| `git` | 11 |
| `_update_local` | 18 |
| `_bug_branch` | 35 |
| `isolate` | 48 |
| `receipt` | 73 |


## Cenários e rastreabilidade

- [`.bigbang/tests/test_status_posses.py:test_status_le_so_e_marcacao_e_idempotente`](https://github.com/BrunodosSantosVaz/big-bang/blob/9c73feb3e357a1216011eaf64bf4b5d944827087/.bigbang/tests/test_status_posses.py)
- [`.bigbang/tests/test_status_posses.py:test_push_renova_mesmo_quando_commit_foi_escrito_antes`](https://github.com/BrunodosSantosVaz/big-bang/blob/9c73feb3e357a1216011eaf64bf4b5d944827087/.bigbang/tests/test_status_posses.py)
- [`.bigbang/tests/test_status_posses.py:test_push_concorrente_com_liberacao_nao_reabre_sessao`](https://github.com/BrunodosSantosVaz/big-bang/blob/9c73feb3e357a1216011eaf64bf4b5d944827087/.bigbang/tests/test_status_posses.py)
- [`.bigbang/tests/test_status_posses.py:test_push_entre_conferencia_e_marcacao_nao_deixa_label_parada`](https://github.com/BrunodosSantosVaz/big-bang/blob/9c73feb3e357a1216011eaf64bf4b5d944827087/.bigbang/tests/test_status_posses.py)
- [`.bigbang/tests/test_status_posses.py:test_push_durante_retomada_preserva_a_sessao_renovada`](https://github.com/BrunodosSantosVaz/big-bang/blob/9c73feb3e357a1216011eaf64bf4b5d944827087/.bigbang/tests/test_status_posses.py)
- [`.bigbang/tests/test_status_posses.py:test_forcar_exige_ordem_e_posse_vencida`](https://github.com/BrunodosSantosVaz/big-bang/blob/9c73feb3e357a1216011eaf64bf4b5d944827087/.bigbang/tests/test_status_posses.py)
- [`.bigbang/tests/test_status_posses.py:test_sem_nome_valido_nao_deve_revogar_a_posse`](https://github.com/BrunodosSantosVaz/big-bang/blob/9c73feb3e357a1216011eaf64bf4b5d944827087/.bigbang/tests/test_status_posses.py)
- [`.bigbang/tests/test_status_posses.py:test_bb_status_e_somente_leitura`](https://github.com/BrunodosSantosVaz/big-bang/blob/9c73feb3e357a1216011eaf64bf4b5d944827087/.bigbang/tests/test_status_posses.py)
- [`.bigbang/tests/test_status_posses.py:test_vencida_producao_antiga_e_ativa`](https://github.com/BrunodosSantosVaz/big-bang/blob/9c73feb3e357a1216011eaf64bf4b5d944827087/.bigbang/tests/test_status_posses.py)
- [`.bigbang/tests/test_status_posses.py:test_flag_invalida_nao_desaparece_do_relatorio`](https://github.com/BrunodosSantosVaz/big-bang/blob/9c73feb3e357a1216011eaf64bf4b5d944827087/.bigbang/tests/test_status_posses.py)
- [`.bigbang/tests/test_status_posses.py:test_merge_libera_label_e_preserva_comentario`](https://github.com/BrunodosSantosVaz/big-bang/blob/9c73feb3e357a1216011eaf64bf4b5d944827087/.bigbang/tests/test_status_posses.py)

[Requisitos](Requisitos) · [Matriz de rastreabilidade](Rastreabilidade) · [Referência CLI](Referencia-CLI)

## Fontes rastreadas

- [`.bigbang/bb/workspaces.py`](https://github.com/BrunodosSantosVaz/big-bang/blob/9c73feb3e357a1216011eaf64bf4b5d944827087/.bigbang/bb/workspaces.py)
