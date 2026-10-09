# Decisões e revisão rastreáveis

Funcionalidade `BB-F-007` · requisito `RF-BB-007` · versão documentada **2.0.1** · código `9c73feb3e357a1216011eaf64bf4b5d944827087`.

## Finalidade

Registrar a decisão autorizada do dono e impedir aprovação automática de PR que exija revisão humana.

## Atores

Pessoa responsável pelo projeto, IA com posse confirmada e automações explicitamente autorizadas.

## Pré-condições

Repositório e raiz corretos, versão instalada e configuração compatível. Para operações de escrita, exige-se autorização vigente, branch adequada e acesso ao recurso envolvido; consultas não conferem permissão adicional.

## Fluxo principal

Comentar a frase explícita do dono antes de modificar a label; verificar bloqueios de revisão; incluir pr-aprovado quando a modalidade permite.

## Validações

A conta GitHub compartilhada não comprova autor humano; a evidência da conversa precede a label.

## Alternativas e erros

Frase vazia, label indevida ou revisão-humana sem decisão válida impedem a alteração.

## Permissões

Leitura usa permissões mínimas do repositório. Operações locais respeitam a posse e worktree; escrita no GitHub exige acesso explícito. Esta funcionalidade não concede novas permissões a visitantes nem substitui decisões exigidas pelo fluxo.

## Resultados

Resultado esperado: Registrar a decisão autorizada do dono e impedir aprovação automática de PR que exija revisão humana. O retorno e os arquivos afetados são conferidos pelos cenários rastreados abaixo; falha impede considerar a operação concluída.

## Referência da implementação

Os símbolos abaixo compõem o inventário real do módulo, incluindo auxiliares internos; não representam APIs públicas independentes.

### decisions.py

[Implementação revisada](https://github.com/BrunodosSantosVaz/big-bang/blob/9c73feb3e357a1216011eaf64bf4b5d944827087/.bigbang/bb/decisions.py).

| Símbolo | Linha |
| --- | --- |
| `_now` | 19 |
| `_labels` | 23 |
| `_comment` | 27 |
| `_add_label` | 32 |
| `_remove_label` | 37 |
| `record_decision` | 44 |
| `review_blockers` | 58 |
| `_target_mode` | 80 |
| `approve_review` | 99 |


## Cenários e rastreabilidade

- [`.bigbang/tests/test_decisao_revisao.py:test_comenta_a_frase_e_depois_poe_a_label`](https://github.com/BrunodosSantosVaz/big-bang/blob/9c73feb3e357a1216011eaf64bf4b5d944827087/.bigbang/tests/test_decisao_revisao.py)
- [`.bigbang/tests/test_decisao_revisao.py:test_recusa_label_que_nao_e_decisao_e_frase_vazia`](https://github.com/BrunodosSantosVaz/big-bang/blob/9c73feb3e357a1216011eaf64bf4b5d944827087/.bigbang/tests/test_decisao_revisao.py)
- [`.bigbang/tests/test_decisao_revisao.py:test_large_review_uses_paginated_files_without_diff_endpoint`](https://github.com/BrunodosSantosVaz/big-bang/blob/9c73feb3e357a1216011eaf64bf4b5d944827087/.bigbang/tests/test_decisao_revisao.py)
- [`.bigbang/tests/test_decisao_revisao.py:test_renamed_sensitive_path_still_requires_owner`](https://github.com/BrunodosSantosVaz/big-bang/blob/9c73feb3e357a1216011eaf64bf4b5d944827087/.bigbang/tests/test_decisao_revisao.py)
- [`.bigbang/tests/test_decisao_revisao.py:test_missing_acceptance_patch_fails_before_approval`](https://github.com/BrunodosSantosVaz/big-bang/blob/9c73feb3e357a1216011eaf64bf4b5d944827087/.bigbang/tests/test_decisao_revisao.py)
- [`.bigbang/tests/test_decisao_revisao.py:test_aprova_pr_comum`](https://github.com/BrunodosSantosVaz/big-bang/blob/9c73feb3e357a1216011eaf64bf4b5d944827087/.bigbang/tests/test_decisao_revisao.py)
- [`.bigbang/tests/test_decisao_revisao.py:test_recusa_quando_a_revisao_e_do_dono`](https://github.com/BrunodosSantosVaz/big-bang/blob/9c73feb3e357a1216011eaf64bf4b5d944827087/.bigbang/tests/test_decisao_revisao.py)
- [`.bigbang/tests/test_decisao_revisao.py:test_dono_revisao_ia_prevalece`](https://github.com/BrunodosSantosVaz/big-bang/blob/9c73feb3e357a1216011eaf64bf4b5d944827087/.bigbang/tests/test_decisao_revisao.py)
- [`.bigbang/tests/test_decisao_revisao.py:test_local_flash_cannot_change_target_review_policy`](https://github.com/BrunodosSantosVaz/big-bang/blob/9c73feb3e357a1216011eaf64bf4b5d944827087/.bigbang/tests/test_decisao_revisao.py)
- [`.bigbang/tests/test_decisao_revisao.py:test_target_flash_is_used_even_when_local_config_is_standard`](https://github.com/BrunodosSantosVaz/big-bang/blob/9c73feb3e357a1216011eaf64bf4b5d944827087/.bigbang/tests/test_decisao_revisao.py)
- [`.bigbang/tests/test_decisao_revisao.py:test_destination_config_is_fetched_from_github`](https://github.com/BrunodosSantosVaz/big-bang/blob/9c73feb3e357a1216011eaf64bf4b5d944827087/.bigbang/tests/test_decisao_revisao.py)
- [`.bigbang/tests/test_decisao_revisao.py:test_testes_com_revisao_humana`](https://github.com/BrunodosSantosVaz/big-bang/blob/9c73feb3e357a1216011eaf64bf4b5d944827087/.bigbang/tests/test_decisao_revisao.py)
- [`.bigbang/tests/test_decisao_revisao.py:test_teste_primeiro_depois_a_correcao`](https://github.com/BrunodosSantosVaz/big-bang/blob/9c73feb3e357a1216011eaf64bf4b5d944827087/.bigbang/tests/test_decisao_revisao.py)
- [`.bigbang/tests/test_decisao_revisao.py:test_recusa_correcao_junto_com_o_teste`](https://github.com/BrunodosSantosVaz/big-bang/blob/9c73feb3e357a1216011eaf64bf4b5d944827087/.bigbang/tests/test_decisao_revisao.py)
- [`.bigbang/tests/test_decisao_revisao.py:test_recusa_teste_que_nao_falha`](https://github.com/BrunodosSantosVaz/big-bang/blob/9c73feb3e357a1216011eaf64bf4b5d944827087/.bigbang/tests/test_decisao_revisao.py)
- [`.bigbang/tests/test_decisao_revisao.py:test_teste_em_layout_gradle_conta_como_teste`](https://github.com/BrunodosSantosVaz/big-bang/blob/9c73feb3e357a1216011eaf64bf4b5d944827087/.bigbang/tests/test_decisao_revisao.py)
- [`.bigbang/tests/test_decisao_revisao.py:test_recusa_um_commit_so`](https://github.com/BrunodosSantosVaz/big-bang/blob/9c73feb3e357a1216011eaf64bf4b5d944827087/.bigbang/tests/test_decisao_revisao.py)

[Requisitos](Requisitos) · [Matriz de rastreabilidade](Rastreabilidade) · [Referência CLI](Referencia-CLI)

## Fontes rastreadas

- [`.bigbang/bb/decisions.py`](https://github.com/BrunodosSantosVaz/big-bang/blob/9c73feb3e357a1216011eaf64bf4b5d944827087/.bigbang/bb/decisions.py)
