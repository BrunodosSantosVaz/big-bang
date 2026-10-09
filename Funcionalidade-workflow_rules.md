# Controles das Actions

Funcionalidade `BB-F-029` · requisito `RF-BB-029` · versão documentada **2.0.0** · código `89d2c98fbeaa721f4e2ed5acf2c0d65f8b3de9f9`.

## Finalidade

Verificar permissões mínimas, versões imutáveis e restrições contra execução insegura em workflows.

## Atores

Pessoa responsável pelo projeto, IA com posse confirmada e automações explicitamente autorizadas.

## Pré-condições

Repositório e raiz corretos, versão instalada e configuração compatível. Para operações de escrita, exige-se autorização vigente, branch adequada e acesso ao recurso envolvido; consultas não conferem permissão adicional.

## Fluxo principal

Ler o workflow como texto, aplicar regras de eventos, permissões e referências de actions e retornar infrações em português.

## Validações

Actions externas usam SHA fixo; fluxo de PR não obtém autorização implícita para escrever ou publicar.

## Alternativas e erros

Regra violada reprova bb verificar e CI; não há mecanismo de desativar scanner para fazer o PR passar.

## Permissões

Leitura usa permissões mínimas do repositório. Operações locais respeitam a posse e worktree; escrita no GitHub exige acesso explícito. Esta funcionalidade não concede novas permissões a visitantes nem substitui decisões exigidas pelo fluxo.

## Resultados

Resultado esperado: Verificar permissões mínimas, versões imutáveis e restrições contra execução insegura em workflows. O retorno e os arquivos afetados são conferidos pelos cenários rastreados abaixo; falha impede considerar a operação concluída.

## Referência da implementação

Os símbolos abaixo compõem o inventário real do módulo, incluindo auxiliares internos; não representam APIs públicas independentes.

### workflow_rules.py

[Implementação revisada](https://github.com/BrunodosSantosVaz/big-bang/blob/89d2c98fbeaa721f4e2ed5acf2c0d65f8b3de9f9/.bigbang/bb/workflow_rules.py).

| Símbolo | Linha |
| --- | --- |
| `problems` | 12 |


## Cenários e rastreabilidade

- [`.bigbang/tests/test_workflows.py:test_wiki_verification_has_only_read_token_at_its_step`](https://github.com/BrunodosSantosVaz/big-bang/blob/89d2c98fbeaa721f4e2ed5acf2c0d65f8b3de9f9/.bigbang/tests/test_workflows.py)
- [`.bigbang/tests/test_workflows.py:test_existe_a_ci_do_framework`](https://github.com/BrunodosSantosVaz/big-bang/blob/89d2c98fbeaa721f4e2ed5acf2c0d65f8b3de9f9/.bigbang/tests/test_workflows.py)
- [`.bigbang/tests/test_workflows.py:test_nome_com_prefixo_bb`](https://github.com/BrunodosSantosVaz/big-bang/blob/89d2c98fbeaa721f4e2ed5acf2c0d65f8b3de9f9/.bigbang/tests/test_workflows.py)
- [`.bigbang/tests/test_workflows.py:test_actions_fixadas_por_sha_com_versao_em_comentario`](https://github.com/BrunodosSantosVaz/big-bang/blob/89d2c98fbeaa721f4e2ed5acf2c0d65f8b3de9f9/.bigbang/tests/test_workflows.py)
- [`.bigbang/tests/test_workflows.py:test_runner_em_versao_fixa`](https://github.com/BrunodosSantosVaz/big-bang/blob/89d2c98fbeaa721f4e2ed5acf2c0d65f8b3de9f9/.bigbang/tests/test_workflows.py)
- [`.bigbang/tests/test_workflows.py:test_permissoes_minimas_no_topo`](https://github.com/BrunodosSantosVaz/big-bang/blob/89d2c98fbeaa721f4e2ed5acf2c0d65f8b3de9f9/.bigbang/tests/test_workflows.py)
- [`.bigbang/tests/test_workflows.py:test_regras_do_bb_verificar`](https://github.com/BrunodosSantosVaz/big-bang/blob/89d2c98fbeaa721f4e2ed5acf2c0d65f8b3de9f9/.bigbang/tests/test_workflows.py)
- [`.bigbang/tests/test_workflows.py:test_sem_pull_request_target`](https://github.com/BrunodosSantosVaz/big-bang/blob/89d2c98fbeaa721f4e2ed5acf2c0d65f8b3de9f9/.bigbang/tests/test_workflows.py)
- [`.bigbang/tests/test_workflows.py:test_concorrencia_sem_cancelar`](https://github.com/BrunodosSantosVaz/big-bang/blob/89d2c98fbeaa721f4e2ed5acf2c0d65f8b3de9f9/.bigbang/tests/test_workflows.py)
- [`.bigbang/tests/test_workflows.py:test_jobs_do_framework_so_rodam_no_repositorio_do_big_bang`](https://github.com/BrunodosSantosVaz/big-bang/blob/89d2c98fbeaa721f4e2ed5acf2c0d65f8b3de9f9/.bigbang/tests/test_workflows.py)
- [`.bigbang/tests/test_workflows.py:test_kanban_nao_descarta_eventos_diferentes`](https://github.com/BrunodosSantosVaz/big-bang/blob/89d2c98fbeaa721f4e2ed5acf2c0d65f8b3de9f9/.bigbang/tests/test_workflows.py)
- [`.bigbang/tests/test_workflows.py:test_regras_julga_com_a_ponta_atual_do_destino`](https://github.com/BrunodosSantosVaz/big-bang/blob/89d2c98fbeaa721f4e2ed5acf2c0d65f8b3de9f9/.bigbang/tests/test_workflows.py)
- [`.bigbang/tests/test_workflows.py:test_recusa_tag_e_aceita_sha`](https://github.com/BrunodosSantosVaz/big-bang/blob/89d2c98fbeaa721f4e2ed5acf2c0d65f8b3de9f9/.bigbang/tests/test_workflows.py)
- [`.bigbang/tests/test_workflows.py:test_comentario_de_versao`](https://github.com/BrunodosSantosVaz/big-bang/blob/89d2c98fbeaa721f4e2ed5acf2c0d65f8b3de9f9/.bigbang/tests/test_workflows.py)
- [`.bigbang/tests/test_workflows.py:test_separa_jobs`](https://github.com/BrunodosSantosVaz/big-bang/blob/89d2c98fbeaa721f4e2ed5acf2c0d65f8b3de9f9/.bigbang/tests/test_workflows.py)
- [`.bigbang/tests/test_workflows.py:test_nenhum_grep_q_no_fim_de_pipeline`](https://github.com/BrunodosSantosVaz/big-bang/blob/89d2c98fbeaa721f4e2ed5acf2c0d65f8b3de9f9/.bigbang/tests/test_workflows.py)

[Requisitos](Requisitos) · [Matriz de rastreabilidade](Rastreabilidade) · [Referência CLI](Referencia-CLI)

## Fontes rastreadas

- [`.bigbang/bb/workflow_rules.py`](https://github.com/BrunodosSantosVaz/big-bang/blob/89d2c98fbeaa721f4e2ed5acf2c0d65f8b3de9f9/.bigbang/bb/workflow_rules.py)
