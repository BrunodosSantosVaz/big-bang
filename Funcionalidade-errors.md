# Retornos estáveis

Funcionalidade `BB-F-012` · requisito `RF-BB-012` · versão documentada **2.0.0** · código `7756aa9e355c3d6387a023fe38794f9299b0fdd1`.

## Finalidade

Diferenciar sucesso, uso incorreto, configuração inválida e falhas externas para que scripts não interpretem erro como entrega.

## Atores

Pessoa responsável pelo projeto, IA com posse confirmada e automações explicitamente autorizadas.

## Pré-condições

Repositório e raiz corretos, versão instalada e configuração compatível. Para operações de escrita, exige-se autorização vigente, branch adequada e acesso ao recurso envolvido; consultas não conferem permissão adicional.

## Fluxo principal

BbError carrega mensagem e código; a CLI captura falhas esperadas e devolve o código correspondente ao chamador.

## Validações

Os códigos 0 a 7 permanecem estáveis; somente 0 representa sucesso.

## Alternativas e erros

Exceções inesperadas usam o código 1; integrações externas reprovadas usam diagnóstico em português.

## Permissões

Leitura usa permissões mínimas do repositório. Operações locais respeitam a posse e worktree; escrita no GitHub exige acesso explícito. Esta funcionalidade não concede novas permissões a visitantes nem substitui decisões exigidas pelo fluxo.

## Resultados

Resultado esperado: Diferenciar sucesso, uso incorreto, configuração inválida e falhas externas para que scripts não interpretem erro como entrega. O retorno e os arquivos afetados são conferidos pelos cenários rastreados abaixo; falha impede considerar a operação concluída.

## Referência da implementação

Os símbolos abaixo compõem o inventário real do módulo, incluindo auxiliares internos; não representam APIs públicas independentes.

### errors.py

[Implementação revisada](https://github.com/BrunodosSantosVaz/big-bang/blob/7756aa9e355c3d6387a023fe38794f9299b0fdd1/.bigbang/bb/errors.py).

| Símbolo | Linha |
| --- | --- |
| `BbError` | 13 |
| `__init__` | 16 |


## Cenários e rastreabilidade

- [`.bigbang/tests/test_bb_config.py:test_exemplo_valido`](https://github.com/BrunodosSantosVaz/big-bang/blob/7756aa9e355c3d6387a023fe38794f9299b0fdd1/.bigbang/tests/test_bb_config.py)
- [`.bigbang/tests/test_bb_config.py:test_compilado_valido_sem_secao_deploy`](https://github.com/BrunodosSantosVaz/big-bang/blob/7756aa9e355c3d6387a023fe38794f9299b0fdd1/.bigbang/tests/test_bb_config.py)
- [`.bigbang/tests/test_bb_config.py:test_chaves_opcionais_do_deploy`](https://github.com/BrunodosSantosVaz/big-bang/blob/7756aa9e355c3d6387a023fe38794f9299b0fdd1/.bigbang/tests/test_bb_config.py)
- [`.bigbang/tests/test_bb_config.py:test_recusa_chave_e_secao_desconhecidas`](https://github.com/BrunodosSantosVaz/big-bang/blob/7756aa9e355c3d6387a023fe38794f9299b0fdd1/.bigbang/tests/test_bb_config.py)
- [`.bigbang/tests/test_bb_config.py:test_recusa_chave_obrigatoria_ausente`](https://github.com/BrunodosSantosVaz/big-bang/blob/7756aa9e355c3d6387a023fe38794f9299b0fdd1/.bigbang/tests/test_bb_config.py)
- [`.bigbang/tests/test_bb_config.py:test_secao_do_perfil_ativo_e_obrigatoria`](https://github.com/BrunodosSantosVaz/big-bang/blob/7756aa9e355c3d6387a023fe38794f9299b0fdd1/.bigbang/tests/test_bb_config.py)
- [`.bigbang/tests/test_bb_config.py:test_build_de_cada_sistema`](https://github.com/BrunodosSantosVaz/big-bang/blob/7756aa9e355c3d6387a023fe38794f9299b0fdd1/.bigbang/tests/test_bb_config.py)
- [`.bigbang/tests/test_bb_config.py:test_alvo_conforme_o_perfil`](https://github.com/BrunodosSantosVaz/big-bang/blob/7756aa9e355c3d6387a023fe38794f9299b0fdd1/.bigbang/tests/test_bb_config.py)
- [`.bigbang/tests/test_bb_config.py:test_esquema_de_alvos_e_extensivel_capacidades_sao_do_gerador`](https://github.com/BrunodosSantosVaz/big-bang/blob/7756aa9e355c3d6387a023fe38794f9299b0fdd1/.bigbang/tests/test_bb_config.py)
- [`.bigbang/tests/test_bb_config.py:test_publico_exige_licenca`](https://github.com/BrunodosSantosVaz/big-bang/blob/7756aa9e355c3d6387a023fe38794f9299b0fdd1/.bigbang/tests/test_bb_config.py)
- [`.bigbang/tests/test_bb_config.py:test_tipos`](https://github.com/BrunodosSantosVaz/big-bang/blob/7756aa9e355c3d6387a023fe38794f9299b0fdd1/.bigbang/tests/test_bb_config.py)
- [`.bigbang/tests/test_bb_config.py:test_versao_igual_ao_framework`](https://github.com/BrunodosSantosVaz/big-bang/blob/7756aa9e355c3d6387a023fe38794f9299b0fdd1/.bigbang/tests/test_bb_config.py)
- [`.bigbang/tests/test_bb_config.py:test_repositorio_do_dono`](https://github.com/BrunodosSantosVaz/big-bang/blob/7756aa9e355c3d6387a023fe38794f9299b0fdd1/.bigbang/tests/test_bb_config.py)
- [`.bigbang/tests/test_bb_config.py:test_valores`](https://github.com/BrunodosSantosVaz/big-bang/blob/7756aa9e355c3d6387a023fe38794f9299b0fdd1/.bigbang/tests/test_bb_config.py)
- [`.bigbang/tests/test_bb_config.py:test_codigos_de_saida`](https://github.com/BrunodosSantosVaz/big-bang/blob/7756aa9e355c3d6387a023fe38794f9299b0fdd1/.bigbang/tests/test_bb_config.py)
- [`.bigbang/tests/test_bb_config.py:test_config_invalida`](https://github.com/BrunodosSantosVaz/big-bang/blob/7756aa9e355c3d6387a023fe38794f9299b0fdd1/.bigbang/tests/test_bb_config.py)
- [`.bigbang/tests/test_bb_config.py:test_toml_quebrado`](https://github.com/BrunodosSantosVaz/big-bang/blob/7756aa9e355c3d6387a023fe38794f9299b0fdd1/.bigbang/tests/test_bb_config.py)

[Requisitos](Requisitos) · [Matriz de rastreabilidade](Rastreabilidade) · [Referência CLI](Referencia-CLI)

## Fontes rastreadas

- [`.bigbang/bb/errors.py`](https://github.com/BrunodosSantosVaz/big-bang/blob/7756aa9e355c3d6387a023fe38794f9299b0fdd1/.bigbang/bb/errors.py)
