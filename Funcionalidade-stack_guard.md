# Dependências aprovadas

Funcionalidade `BB-F-022` · requisito `RF-BB-022` · versão documentada **2.0.1** · código `85eb43ae2adbdaca8cc821b644318aa629c8e7e5`.

## Finalidade

Impedir dependências diretas de execução que não estejam na tabela aprovada da stack.

## Atores

Pessoa responsável pelo projeto, IA com posse confirmada e automações explicitamente autorizadas.

## Pré-condições

Repositório e raiz corretos, versão instalada e configuração compatível. Para operações de escrita, exige-se autorização vigente, branch adequada e acesso ao recurso envolvido; consultas não conferem permissão adicional.

## Fluxo principal

Resolver STACK.md pela Wiki em público, ler manifestos dos ecossistemas e catálogos Gradle, normalizar pacotes e comparar a lista aprovada.

## Validações

Dependências de desenvolvimento são livres; ecossistemas não suportados geram erro explícito; aprovação permanece decisão com ADR.

## Alternativas e erros

Pacote novo, tabela ausente ou manifesto ilegível bloqueia o PR sem instalar automaticamente uma tecnologia.

## Permissões

Leitura usa permissões mínimas do repositório. Operações locais respeitam a posse e worktree; escrita no GitHub exige acesso explícito. Esta funcionalidade não concede novas permissões a visitantes nem substitui decisões exigidas pelo fluxo.

## Resultados

Resultado esperado: Impedir dependências diretas de execução que não estejam na tabela aprovada da stack. O retorno e os arquivos afetados são conferidos pelos cenários rastreados abaixo; falha impede considerar a operação concluída.

## Referência da implementação

Os símbolos abaixo compõem o inventário real do módulo, incluindo auxiliares internos; não representam APIs públicas independentes.

### stack_guard.py

[Implementação revisada](https://github.com/BrunodosSantosVaz/big-bang/blob/85eb43ae2adbdaca8cc821b644318aa629c8e7e5/.bigbang/bb/stack_guard.py).

| Símbolo | Linha |
| --- | --- |
| `normalize` | 26 |
| `allowed` | 33 |
| `_package_json` | 52 |
| `_pyproject` | 56 |
| `_requirements` | 65 |
| `_go_mod` | 77 |
| `_cargo` | 93 |
| `_composer` | 101 |
| `_csproj` | 106 |
| `_pom` | 110 |
| `_alias` | 128 |
| `gradle_catalog` | 132 |
| `_gradle` | 149 |
| `_find_catalog` | 172 |
| `dependency_files` | 188 |
| `direct_runtime_dependencies` | 195 |
| `problems` | 229 |


## Cenários e rastreabilidade

- [`.bigbang/tests/test_rastreio_guarda.py:test_tudo_rastreado`](https://github.com/BrunodosSantosVaz/big-bang/blob/85eb43ae2adbdaca8cc821b644318aa629c8e7e5/.bigbang/tests/test_rastreio_guarda.py)
- [`.bigbang/tests/test_rastreio_guarda.py:test_recusa_cada_falha`](https://github.com/BrunodosSantosVaz/big-bang/blob/85eb43ae2adbdaca8cc821b644318aa629c8e7e5/.bigbang/tests/test_rastreio_guarda.py)
- [`.bigbang/tests/test_rastreio_guarda.py:test_projeto_sem_regras_nem_testes`](https://github.com/BrunodosSantosVaz/big-bang/blob/85eb43ae2adbdaca8cc821b644318aa629c8e7e5/.bigbang/tests/test_rastreio_guarda.py)
- [`.bigbang/tests/test_rastreio_guarda.py:test_citacao_nao_confunde_palavras`](https://github.com/BrunodosSantosVaz/big-bang/blob/85eb43ae2adbdaca8cc821b644318aa629c8e7e5/.bigbang/tests/test_rastreio_guarda.py)
- [`.bigbang/tests/test_rastreio_guarda.py:test_dependencias_aprovadas_em_cada_ecossistema`](https://github.com/BrunodosSantosVaz/big-bang/blob/85eb43ae2adbdaca8cc821b644318aa629c8e7e5/.bigbang/tests/test_rastreio_guarda.py)
- [`.bigbang/tests/test_rastreio_guarda.py:test_recusa_dependencia_nova`](https://github.com/BrunodosSantosVaz/big-bang/blob/85eb43ae2adbdaca8cc821b644318aa629c8e7e5/.bigbang/tests/test_rastreio_guarda.py)
- [`.bigbang/tests/test_rastreio_guarda.py:test_ecossistema_nao_suportado_falha_explicitamente`](https://github.com/BrunodosSantosVaz/big-bang/blob/85eb43ae2adbdaca8cc821b644318aa629c8e7e5/.bigbang/tests/test_rastreio_guarda.py)
- [`.bigbang/tests/test_rastreio_guarda.py:test_antes_da_stack`](https://github.com/BrunodosSantosVaz/big-bang/blob/85eb43ae2adbdaca8cc821b644318aa629c8e7e5/.bigbang/tests/test_rastreio_guarda.py)
- [`.bigbang/tests/test_rastreio_guarda.py:test_nomes_python_normalizados`](https://github.com/BrunodosSantosVaz/big-bang/blob/85eb43ae2adbdaca8cc821b644318aa629c8e7e5/.bigbang/tests/test_rastreio_guarda.py)
- [`.bigbang/tests/test_rastreio_guarda.py:test_catalogo_bundle_e_bom_aprovados`](https://github.com/BrunodosSantosVaz/big-bang/blob/85eb43ae2adbdaca8cc821b644318aa629c8e7e5/.bigbang/tests/test_rastreio_guarda.py)
- [`.bigbang/tests/test_rastreio_guarda.py:test_dependencia_do_catalogo_fora_da_tabela`](https://github.com/BrunodosSantosVaz/big-bang/blob/85eb43ae2adbdaca8cc821b644318aa629c8e7e5/.bigbang/tests/test_rastreio_guarda.py)
- [`.bigbang/tests/test_rastreio_guarda.py:test_linha_que_a_guarda_nao_entende_falha_explicitamente`](https://github.com/BrunodosSantosVaz/big-bang/blob/85eb43ae2adbdaca8cc821b644318aa629c8e7e5/.bigbang/tests/test_rastreio_guarda.py)
- [`.bigbang/tests/test_rastreio_guarda.py:test_catalogo_sem_arquivo_falha_explicitamente`](https://github.com/BrunodosSantosVaz/big-bang/blob/85eb43ae2adbdaca8cc821b644318aa629c8e7e5/.bigbang/tests/test_rastreio_guarda.py)
- [`.bigbang/tests/test_rastreio_guarda.py:test_groovy_com_aspas_simples`](https://github.com/BrunodosSantosVaz/big-bang/blob/85eb43ae2adbdaca8cc821b644318aa629c8e7e5/.bigbang/tests/test_rastreio_guarda.py)

[Requisitos](Requisitos) · [Matriz de rastreabilidade](Rastreabilidade) · [Referência CLI](Referencia-CLI)

## Fontes rastreadas

- [`.bigbang/bb/stack_guard.py`](https://github.com/BrunodosSantosVaz/big-bang/blob/85eb43ae2adbdaca8cc821b644318aa629c8e7e5/.bigbang/bb/stack_guard.py)
