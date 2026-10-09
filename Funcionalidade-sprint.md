# Planejamento e abertura de branches

Funcionalidade `BB-F-033` · requisito `RF-BB-033` · versão documentada **2.0.0** · código `89d2c98fbeaa721f4e2ed5acf2c0d65f8b3de9f9`.

## Finalidade

Abrir sprint e tarefas dependentes somente quando o épico satisfaz a Definition of Ready.

## Atores

Pessoa responsável pelo projeto, IA com posse confirmada e automações explicitamente autorizadas.

## Pré-condições

Repositório e raiz corretos, versão instalada e configuração compatível. Para operações de escrita, exige-se autorização vigente, branch adequada e acesso ao recurso envolvido; consultas não conferem permissão adicional.

## Fluxo principal

Ler épicos em Próxima sprint, conferir refinamento e protótipo quando exigido, criar Sprint e branch de épico, gerar subissues de testes, tarefas e documentação e abrir branches desbloqueadas.

## Validações

Tarefas aguardam o PR dos testes e dependências; documentação aguarda as tarefas; execução repetida não duplica Sprint ou issues.

## Alternativas e erros

Épico sem aprovação ou sem tarefas recebe motivo; concorrência e dependências impedem abertura prematura.

## Permissões

Leitura usa permissões mínimas do repositório. Operações locais respeitam a posse e worktree; escrita no GitHub exige acesso explícito. Esta funcionalidade não concede novas permissões a visitantes nem substitui decisões exigidas pelo fluxo.

## Resultados

Resultado esperado: Abrir sprint e tarefas dependentes somente quando o épico satisfaz a Definition of Ready. O retorno e os arquivos afetados são conferidos pelos cenários rastreados abaixo; falha impede considerar a operação concluída.

## Referência da implementação

Os símbolos abaixo compõem o inventário real do módulo, incluindo auxiliares internos; não representam APIs públicas independentes.

### iniciar-sprint.sh

[Implementação revisada](https://github.com/BrunodosSantosVaz/big-bang/blob/89d2c98fbeaa721f4e2ed5acf2c0d65f8b3de9f9/.bigbang/esteira/nucleo/scripts/iniciar-sprint.sh).

### criar-branches.sh

[Implementação revisada](https://github.com/BrunodosSantosVaz/big-bang/blob/89d2c98fbeaa721f4e2ed5acf2c0d65f8b3de9f9/.bigbang/esteira/nucleo/scripts/criar-branches.sh).


## Cenários e rastreabilidade

- [`.bigbang/tests/test_sprint_branches.py:test_monta_o_epico`](https://github.com/BrunodosSantosVaz/big-bang/blob/89d2c98fbeaa721f4e2ed5acf2c0d65f8b3de9f9/.bigbang/tests/test_sprint_branches.py)
- [`.bigbang/tests/test_sprint_branches.py:test_rodar_de_novo_nao_duplica`](https://github.com/BrunodosSantosVaz/big-bang/blob/89d2c98fbeaa721f4e2ed5acf2c0d65f8b3de9f9/.bigbang/tests/test_sprint_branches.py)
- [`.bigbang/tests/test_sprint_branches.py:test_proxima_sprint_numera`](https://github.com/BrunodosSantosVaz/big-bang/blob/89d2c98fbeaa721f4e2ed5acf2c0d65f8b3de9f9/.bigbang/tests/test_sprint_branches.py)
- [`.bigbang/tests/test_sprint_branches.py:test_recusa_epico_fora_da_definition_of_ready`](https://github.com/BrunodosSantosVaz/big-bang/blob/89d2c98fbeaa721f4e2ed5acf2c0d65f8b3de9f9/.bigbang/tests/test_sprint_branches.py)
- [`.bigbang/tests/test_sprint_branches.py:test_sem_epicos`](https://github.com/BrunodosSantosVaz/big-bang/blob/89d2c98fbeaa721f4e2ed5acf2c0d65f8b3de9f9/.bigbang/tests/test_sprint_branches.py)
- [`.bigbang/tests/test_sprint_branches.py:test_simular_nao_cria`](https://github.com/BrunodosSantosVaz/big-bang/blob/89d2c98fbeaa721f4e2ed5acf2c0d65f8b3de9f9/.bigbang/tests/test_sprint_branches.py)
- [`.bigbang/tests/test_sprint_branches.py:test_ordem_teste_tarefas_documentacao`](https://github.com/BrunodosSantosVaz/big-bang/blob/89d2c98fbeaa721f4e2ed5acf2c0d65f8b3de9f9/.bigbang/tests/test_sprint_branches.py)

[Requisitos](Requisitos) · [Matriz de rastreabilidade](Rastreabilidade) · [Referência CLI](Referencia-CLI)

## Fontes rastreadas

- [`.bigbang/esteira/nucleo/scripts/iniciar-sprint.sh`](https://github.com/BrunodosSantosVaz/big-bang/blob/89d2c98fbeaa721f4e2ed5acf2c0d65f8b3de9f9/.bigbang/esteira/nucleo/scripts/iniciar-sprint.sh)
- [`.bigbang/esteira/nucleo/scripts/criar-branches.sh`](https://github.com/BrunodosSantosVaz/big-bang/blob/89d2c98fbeaa721f4e2ed5acf2c0d65f8b3de9f9/.bigbang/esteira/nucleo/scripts/criar-branches.sh)
