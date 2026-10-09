# Status e flags

Funcionalidade `BB-F-023` · requisito `RF-BB-023` · versão documentada **2.0.0** · código `89d2c98fbeaa721f4e2ed5acf2c0d65f8b3de9f9`.

## Finalidade

Mostrar posses e flags de leitura e sinalizar tarefas abandonadas somente pela automação específica.

## Atores

Pessoa responsável pelo projeto, IA com posse confirmada e automações explicitamente autorizadas.

## Pré-condições

Repositório e raiz corretos, versão instalada e configuração compatível. Para operações de escrita, exige-se autorização vigente, branch adequada e acesso ao recurso envolvido; consultas não conferem permissão adicional.

## Fluxo principal

Consultar sessões, última atividade e flags; produzir relatório da situação; a operação explícita de marcar vencidas aplica labels de recuperação.

## Validações

Consulta de status não toma posse nem altera decisões do dono; expiração usa dados do GitHub.

## Alternativas e erros

Acesso indisponível ou configuração inválida não vira relatório de tudo concluído.

## Permissões

Leitura usa permissões mínimas do repositório. Operações locais respeitam a posse e worktree; escrita no GitHub exige acesso explícito. Esta funcionalidade não concede novas permissões a visitantes nem substitui decisões exigidas pelo fluxo.

## Resultados

Resultado esperado: Mostrar posses e flags de leitura e sinalizar tarefas abandonadas somente pela automação específica. O retorno e os arquivos afetados são conferidos pelos cenários rastreados abaixo; falha impede considerar a operação concluída.

## Referência da implementação

Os símbolos abaixo compõem o inventário real do módulo, incluindo auxiliares internos; não representam APIs públicas independentes.

### status.py

[Implementação revisada](https://github.com/BrunodosSantosVaz/big-bang/blob/89d2c98fbeaa721f4e2ed5acf2c0d65f8b3de9f9/.bigbang/bb/status.py).

| Símbolo | Linha |
| --- | --- |
| `possessions` | 10 |
| `mark_stale` | 24 |
| `_date` | 41 |
| `flags` | 47 |
| `report` | 84 |


## Cenários e rastreabilidade

- [`.bigbang/tests/test_status_posses.py:test_status_le_so_e_marcacao_e_idempotente`](https://github.com/BrunodosSantosVaz/big-bang/blob/89d2c98fbeaa721f4e2ed5acf2c0d65f8b3de9f9/.bigbang/tests/test_status_posses.py)
- [`.bigbang/tests/test_status_posses.py:test_push_renova_mesmo_quando_commit_foi_escrito_antes`](https://github.com/BrunodosSantosVaz/big-bang/blob/89d2c98fbeaa721f4e2ed5acf2c0d65f8b3de9f9/.bigbang/tests/test_status_posses.py)
- [`.bigbang/tests/test_status_posses.py:test_push_concorrente_com_liberacao_nao_reabre_sessao`](https://github.com/BrunodosSantosVaz/big-bang/blob/89d2c98fbeaa721f4e2ed5acf2c0d65f8b3de9f9/.bigbang/tests/test_status_posses.py)
- [`.bigbang/tests/test_status_posses.py:test_push_entre_conferencia_e_marcacao_nao_deixa_label_parada`](https://github.com/BrunodosSantosVaz/big-bang/blob/89d2c98fbeaa721f4e2ed5acf2c0d65f8b3de9f9/.bigbang/tests/test_status_posses.py)
- [`.bigbang/tests/test_status_posses.py:test_push_durante_retomada_preserva_a_sessao_renovada`](https://github.com/BrunodosSantosVaz/big-bang/blob/89d2c98fbeaa721f4e2ed5acf2c0d65f8b3de9f9/.bigbang/tests/test_status_posses.py)
- [`.bigbang/tests/test_status_posses.py:test_forcar_exige_ordem_e_posse_vencida`](https://github.com/BrunodosSantosVaz/big-bang/blob/89d2c98fbeaa721f4e2ed5acf2c0d65f8b3de9f9/.bigbang/tests/test_status_posses.py)
- [`.bigbang/tests/test_status_posses.py:test_sem_nome_valido_nao_deve_revogar_a_posse`](https://github.com/BrunodosSantosVaz/big-bang/blob/89d2c98fbeaa721f4e2ed5acf2c0d65f8b3de9f9/.bigbang/tests/test_status_posses.py)
- [`.bigbang/tests/test_status_posses.py:test_bb_status_e_somente_leitura`](https://github.com/BrunodosSantosVaz/big-bang/blob/89d2c98fbeaa721f4e2ed5acf2c0d65f8b3de9f9/.bigbang/tests/test_status_posses.py)
- [`.bigbang/tests/test_status_posses.py:test_vencida_producao_antiga_e_ativa`](https://github.com/BrunodosSantosVaz/big-bang/blob/89d2c98fbeaa721f4e2ed5acf2c0d65f8b3de9f9/.bigbang/tests/test_status_posses.py)
- [`.bigbang/tests/test_status_posses.py:test_flag_invalida_nao_desaparece_do_relatorio`](https://github.com/BrunodosSantosVaz/big-bang/blob/89d2c98fbeaa721f4e2ed5acf2c0d65f8b3de9f9/.bigbang/tests/test_status_posses.py)
- [`.bigbang/tests/test_status_posses.py:test_merge_libera_label_e_preserva_comentario`](https://github.com/BrunodosSantosVaz/big-bang/blob/89d2c98fbeaa721f4e2ed5acf2c0d65f8b3de9f9/.bigbang/tests/test_status_posses.py)

[Requisitos](Requisitos) · [Matriz de rastreabilidade](Rastreabilidade) · [Referência CLI](Referencia-CLI)

## Fontes rastreadas

- [`.bigbang/bb/status.py`](https://github.com/BrunodosSantosVaz/big-bang/blob/89d2c98fbeaa721f4e2ed5acf2c0d65f8b3de9f9/.bigbang/bb/status.py)
