# Contrato dos testes de aceite

Funcionalidade `BB-F-001` · requisito `RF-BB-001` · versão documentada **2.0.1** · código `40dbac7236dafdc0453a8c427fff5666a7f55da4`.

## Finalidade

Liberar somente as marcas de pendência da tarefa e impedir alterações indevidas nos testes existentes.

## Atores

Pessoa responsável pelo projeto, IA com posse confirmada e automações explicitamente autorizadas.

## Pré-condições

Repositório e raiz corretos, versão instalada e configuração compatível. Para operações de escrita, exige-se autorização vigente, branch adequada e acesso ao recurso envolvido; consultas não conferem permissão adicional.

## Fluxo principal

Localizar marcas que citam a issue, preservar as outras linhas e verificar o diff do PR contra a política da branch.

## Validações

Aprovação do dono é necessária para alterar linhas existentes; uma tarefa não libera marcas de outra.

## Alternativas e erros

Mudança proibida ou tarefa sem marca produz diagnóstico; o código do teste não é reescrito para passar.

## Permissões

Leitura usa permissões mínimas do repositório. Operações locais respeitam a posse e worktree; escrita no GitHub exige acesso explícito. Esta funcionalidade não concede novas permissões a visitantes nem substitui decisões exigidas pelo fluxo.

## Resultados

Resultado esperado: Liberar somente as marcas de pendência da tarefa e impedir alterações indevidas nos testes existentes. O retorno e os arquivos afetados são conferidos pelos cenários rastreados abaixo; falha impede considerar a operação concluída.

## Referência da implementação

Os símbolos abaixo compõem o inventário real do módulo, incluindo auxiliares internos; não representam APIs públicas independentes.

### acceptance.py

[Implementação revisada](https://github.com/BrunodosSantosVaz/big-bang/blob/40dbac7236dafdc0453a8c427fff5666a7f55da4/.bigbang/bb/acceptance.py).

| Símbolo | Linha |
| --- | --- |
| `_acceptance_files` | 13 |
| `release_marks` | 25 |
| `lock_problems` | 45 |
| `pending_marks` | 63 |


## Cenários e rastreabilidade

- [`.bigbang/tests/test_aceite.py:test_libera_so_as_marcas_da_tarefa_e_o_diff_passa_na_trava`](https://github.com/BrunodosSantosVaz/big-bang/blob/40dbac7236dafdc0453a8c427fff5666a7f55da4/.bigbang/tests/test_aceite.py)
- [`.bigbang/tests/test_aceite.py:test_marca_embutida_do_jest`](https://github.com/BrunodosSantosVaz/big-bang/blob/40dbac7236dafdc0453a8c427fff5666a7f55da4/.bigbang/tests/test_aceite.py)
- [`.bigbang/tests/test_aceite.py:test_pendentes`](https://github.com/BrunodosSantosVaz/big-bang/blob/40dbac7236dafdc0453a8c427fff5666a7f55da4/.bigbang/tests/test_aceite.py)
- [`.bigbang/tests/test_aceite.py:test_pr_de_teste_pode_acrescentar_mas_nao_alterar`](https://github.com/BrunodosSantosVaz/big-bang/blob/40dbac7236dafdc0453a8c427fff5666a7f55da4/.bigbang/tests/test_aceite.py)
- [`.bigbang/tests/test_aceite.py:test_tarefa_nao_pode_enfraquecer_nem_mexer_em_marca_alheia`](https://github.com/BrunodosSantosVaz/big-bang/blob/40dbac7236dafdc0453a8c427fff5666a7f55da4/.bigbang/tests/test_aceite.py)
- [`.bigbang/tests/test_aceite.py:test_bug_pode_acrescentar_regressao`](https://github.com/BrunodosSantosVaz/big-bang/blob/40dbac7236dafdc0453a8c427fff5666a7f55da4/.bigbang/tests/test_aceite.py)
- [`.bigbang/tests/test_aceite.py:test_teste_alterado_aprovado_libera`](https://github.com/BrunodosSantosVaz/big-bang/blob/40dbac7236dafdc0453a8c427fff5666a7f55da4/.bigbang/tests/test_aceite.py)
- [`.bigbang/tests/test_aceite.py:test_sem_mudanca_em_aceite`](https://github.com/BrunodosSantosVaz/big-bang/blob/40dbac7236dafdc0453a8c427fff5666a7f55da4/.bigbang/tests/test_aceite.py)

[Requisitos](Requisitos) · [Matriz de rastreabilidade](Rastreabilidade) · [Referência CLI](Referencia-CLI)

## Fontes rastreadas

- [`.bigbang/bb/acceptance.py`](https://github.com/BrunodosSantosVaz/big-bang/blob/40dbac7236dafdc0453a8c427fff5666a7f55da4/.bigbang/bb/acceptance.py)
