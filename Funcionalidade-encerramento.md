# Encerramento e faxina

Funcionalidade `BB-F-040` · requisito `RF-BB-040` · versão documentada **2.0.1** · código `40dbac7236dafdc0453a8c427fff5666a7f55da4`.

## Finalidade

Encerrar sprints e releases sem abandonar branches e sem apagar trabalho ainda não integrado.

## Atores

Pessoa responsável pelo projeto, IA com posse confirmada e automações explicitamente autorizadas.

## Pré-condições

Repositório e raiz corretos, versão instalada e configuração compatível. Para operações de escrita, exige-se autorização vigente, branch adequada e acesso ao recurso envolvido; consultas não conferem permissão adicional.

## Fluxo principal

Confirmar tag e Release estáveis, integração em main/develop e issues resolvidas; fechar milestone e mover cards; listar sobras; apagar somente branches terminadas que satisfaçam os bloqueios.

## Validações

main, develop, dependabot e tags são preservados; posse ativa, PR aberto, branch divergente ou CI ausente impede exclusão.

## Alternativas e erros

Faxina inconclusiva reporta bloqueio; FAXINA_EXIGIR_LIMPA impede declarar sprint encerrada com sobras injustificadas.

## Permissões

Leitura usa permissões mínimas do repositório. Operações locais respeitam a posse e worktree; escrita no GitHub exige acesso explícito. Esta funcionalidade não concede novas permissões a visitantes nem substitui decisões exigidas pelo fluxo.

## Resultados

Resultado esperado: Encerrar sprints e releases sem abandonar branches e sem apagar trabalho ainda não integrado. O retorno e os arquivos afetados são conferidos pelos cenários rastreados abaixo; falha impede considerar a operação concluída.

## Referência da implementação

Os símbolos abaixo compõem o inventário real do módulo, incluindo auxiliares internos; não representam APIs públicas independentes.

### encerrar.sh

[Implementação revisada](https://github.com/BrunodosSantosVaz/big-bang/blob/40dbac7236dafdc0453a8c427fff5666a7f55da4/.bigbang/esteira/nucleo/scripts/encerrar.sh).

### faxina.sh

[Implementação revisada](https://github.com/BrunodosSantosVaz/big-bang/blob/40dbac7236dafdc0453a8c427fff5666a7f55da4/.bigbang/esteira/nucleo/scripts/faxina.sh).

### faxina-framework.sh

[Implementação revisada](https://github.com/BrunodosSantosVaz/big-bang/blob/40dbac7236dafdc0453a8c427fff5666a7f55da4/.bigbang/esteira/nucleo/scripts/faxina-framework.sh).


## Cenários e rastreabilidade

- [`.bigbang/tests/test_faxina.py:test_apaga_o_que_terminou_e_avisa_o_resto`](https://github.com/BrunodosSantosVaz/big-bang/blob/40dbac7236dafdc0453a8c427fff5666a7f55da4/.bigbang/tests/test_faxina.py)
- [`.bigbang/tests/test_faxina.py:test_simular_nao_apaga`](https://github.com/BrunodosSantosVaz/big-bang/blob/40dbac7236dafdc0453a8c427fff5666a7f55da4/.bigbang/tests/test_faxina.py)

[Requisitos](Requisitos) · [Matriz de rastreabilidade](Rastreabilidade) · [Referência CLI](Referencia-CLI)

## Fontes rastreadas

- [`.bigbang/esteira/nucleo/scripts/encerrar.sh`](https://github.com/BrunodosSantosVaz/big-bang/blob/40dbac7236dafdc0453a8c427fff5666a7f55da4/.bigbang/esteira/nucleo/scripts/encerrar.sh)
- [`.bigbang/esteira/nucleo/scripts/faxina.sh`](https://github.com/BrunodosSantosVaz/big-bang/blob/40dbac7236dafdc0453a8c427fff5666a7f55da4/.bigbang/esteira/nucleo/scripts/faxina.sh)
- [`.bigbang/esteira/nucleo/scripts/faxina-framework.sh`](https://github.com/BrunodosSantosVaz/big-bang/blob/40dbac7236dafdc0453a8c427fff5666a7f55da4/.bigbang/esteira/nucleo/scripts/faxina-framework.sh)
