# Caminhos e texto portável

Funcionalidade `BB-F-018` · requisito `RF-BB-018` · versão documentada **2.0.0** · código `7756aa9e355c3d6387a023fe38794f9299b0fdd1`.

## Finalidade

Localizar raiz, configuração e versão e tratar texto de forma consistente nos sistemas suportados.

## Atores

Pessoa responsável pelo projeto, IA com posse confirmada e automações explicitamente autorizadas.

## Pré-condições

Repositório e raiz corretos, versão instalada e configuração compatível. Para operações de escrita, exige-se autorização vigente, branch adequada e acesso ao recurso envolvido; consultas não conferem permissão adicional.

## Fluxo principal

Derivar a raiz do pacote instalado, construir caminhos, converter separadores e normalizar CRLF na leitura de arquivos.

## Validações

A camada do projeto é resolvida pela raiz explícita quando fornecida; normalização não altera conteúdo funcional.

## Alternativas e erros

Arquivo ausente é propagado ao consumidor com diagnóstico; não há download ou deploy nesta camada.

## Permissões

Leitura usa permissões mínimas do repositório. Operações locais respeitam a posse e worktree; escrita no GitHub exige acesso explícito. Esta funcionalidade não concede novas permissões a visitantes nem substitui decisões exigidas pelo fluxo.

## Resultados

Resultado esperado: Localizar raiz, configuração e versão e tratar texto de forma consistente nos sistemas suportados. O retorno e os arquivos afetados são conferidos pelos cenários rastreados abaixo; falha impede considerar a operação concluída.

## Referência da implementação

Os símbolos abaixo compõem o inventário real do módulo, incluindo auxiliares internos; não representam APIs públicas independentes.

### paths.py

[Implementação revisada](https://github.com/BrunodosSantosVaz/big-bang/blob/7756aa9e355c3d6387a023fe38794f9299b0fdd1/.bigbang/bb/paths.py).

| Símbolo | Linha |
| --- | --- |
| `framework_dir` | 8 |
| `config_path` | 12 |
| `framework_version` | 16 |
| `default_root` | 21 |
| `to_posix` | 26 |
| `read_text` | 30 |
| `write_text` | 36 |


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

- [`.bigbang/bb/paths.py`](https://github.com/BrunodosSantosVaz/big-bang/blob/7756aa9e355c3d6387a023fe38794f9299b0fdd1/.bigbang/bb/paths.py)
