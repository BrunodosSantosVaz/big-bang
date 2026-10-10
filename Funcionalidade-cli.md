# Interface de comandos

Funcionalidade `BB-F-004` · requisito `RF-BB-004` · versão documentada **2.0.1** · código `0248cf3a71cd71ff02ef1c143a5fcaf307ba5d1d`.

## Finalidade

Disponibilizar os comandos bb com mensagens em português e retornos estáveis para pessoas e automações.

## Atores

Pessoa responsável pelo projeto, IA com posse confirmada e automações explicitamente autorizadas.

## Pré-condições

Repositório e raiz corretos, versão instalada e configuração compatível. Para operações de escrita, exige-se autorização vigente, branch adequada e acesso ao recurso envolvido; consultas não conferem permissão adicional.

## Fluxo principal

Interpretar --raiz, comando e argumentos; selecionar o handler, carregar a configuração quando necessário e devolver seu resultado. Os comandos e opções têm nome em inglês (`bb generate`, `bb verify`, `bb claim`, `bb decision`, `bb pipeline …`, `--root`, `--dry-run`) e aceitam o nome da v2 como alias, para que os scripts e hábitos dos projetos legados continuem funcionando (ADR-0024).

## Validações

Argumentos desconhecidos ou inválidos não são ignorados; cada comando mantém seus parâmetros explicitados na referência técnica. Cada nome legado tem exatamente um nome v3, definido na tabela única `names.py`; não há alias ambíguo dentro do mesmo comando pai.

## Alternativas e erros

Erro esperado exibe diagnóstico e seu código; exceção inesperada é reportada sem declarar sucesso.

## Permissões

Leitura usa permissões mínimas do repositório. Operações locais respeitam a posse e worktree; escrita no GitHub exige acesso explícito. Esta funcionalidade não concede novas permissões a visitantes nem substitui decisões exigidas pelo fluxo.

## Resultados

Resultado esperado: Disponibilizar os comandos bb com mensagens em português e retornos estáveis para pessoas e automações. O retorno e os arquivos afetados são conferidos pelos cenários rastreados abaixo; falha impede considerar a operação concluída.

## Referência da implementação

Os símbolos abaixo compõem o inventário real do módulo, incluindo auxiliares internos; não representam APIs públicas independentes.

### cli.py

[Implementação revisada](https://github.com/BrunodosSantosVaz/big-bang/blob/0248cf3a71cd71ff02ef1c143a5fcaf307ba5d1d/.bigbang/bb/cli.py).

| Símbolo | Linha |
| --- | --- |
| `_Parser` | 13 |
| `build_parser` | 19 |
| `_init` | 132 |
| `_ia` | 153 |
| `_testes` | 158 |
| `_assumir` | 164 |
| `_liberar` | 180 |
| `_status` | 190 |
| `_decisao` | 205 |
| `_revisao_aprovar` | 213 |
| `_checklist_producao` | 225 |
| `_aceite_liberar` | 240 |
| `_verificar` | 252 |
| `_atualizar` | 263 |
| `_pacote` | 270 |
| `_checksums` | 281 |
| `_gerar` | 291 |
| `_alvos` | 311 |
| `_config_get` | 330 |
| `main` | 336 |
| `error` | 14 |

### __init__.py

[Implementação revisada](https://github.com/BrunodosSantosVaz/big-bang/blob/0248cf3a71cd71ff02ef1c143a5fcaf307ba5d1d/.bigbang/bb/__init__.py).

### bb.py

[Implementação revisada](https://github.com/BrunodosSantosVaz/big-bang/blob/0248cf3a71cd71ff02ef1c143a5fcaf307ba5d1d/.bigbang/bin/bb.py).

### bb

[Implementação revisada](https://github.com/BrunodosSantosVaz/big-bang/blob/0248cf3a71cd71ff02ef1c143a5fcaf307ba5d1d/.bigbang/bin/bb).


## Cenários e rastreabilidade

- [`.bigbang/tests/test_bb_config.py:test_exemplo_valido`](https://github.com/BrunodosSantosVaz/big-bang/blob/0248cf3a71cd71ff02ef1c143a5fcaf307ba5d1d/.bigbang/tests/test_bb_config.py)
- [`.bigbang/tests/test_bb_config.py:test_compilado_valido_sem_secao_deploy`](https://github.com/BrunodosSantosVaz/big-bang/blob/0248cf3a71cd71ff02ef1c143a5fcaf307ba5d1d/.bigbang/tests/test_bb_config.py)
- [`.bigbang/tests/test_bb_config.py:test_chaves_opcionais_do_deploy`](https://github.com/BrunodosSantosVaz/big-bang/blob/0248cf3a71cd71ff02ef1c143a5fcaf307ba5d1d/.bigbang/tests/test_bb_config.py)
- [`.bigbang/tests/test_bb_config.py:test_recusa_chave_e_secao_desconhecidas`](https://github.com/BrunodosSantosVaz/big-bang/blob/0248cf3a71cd71ff02ef1c143a5fcaf307ba5d1d/.bigbang/tests/test_bb_config.py)
- [`.bigbang/tests/test_bb_config.py:test_recusa_chave_obrigatoria_ausente`](https://github.com/BrunodosSantosVaz/big-bang/blob/0248cf3a71cd71ff02ef1c143a5fcaf307ba5d1d/.bigbang/tests/test_bb_config.py)
- [`.bigbang/tests/test_bb_config.py:test_secao_do_perfil_ativo_e_obrigatoria`](https://github.com/BrunodosSantosVaz/big-bang/blob/0248cf3a71cd71ff02ef1c143a5fcaf307ba5d1d/.bigbang/tests/test_bb_config.py)
- [`.bigbang/tests/test_bb_config.py:test_build_de_cada_sistema`](https://github.com/BrunodosSantosVaz/big-bang/blob/0248cf3a71cd71ff02ef1c143a5fcaf307ba5d1d/.bigbang/tests/test_bb_config.py)
- [`.bigbang/tests/test_bb_config.py:test_alvo_conforme_o_perfil`](https://github.com/BrunodosSantosVaz/big-bang/blob/0248cf3a71cd71ff02ef1c143a5fcaf307ba5d1d/.bigbang/tests/test_bb_config.py)
- [`.bigbang/tests/test_bb_config.py:test_esquema_de_alvos_e_extensivel_capacidades_sao_do_gerador`](https://github.com/BrunodosSantosVaz/big-bang/blob/0248cf3a71cd71ff02ef1c143a5fcaf307ba5d1d/.bigbang/tests/test_bb_config.py)
- [`.bigbang/tests/test_bb_config.py:test_publico_exige_licenca`](https://github.com/BrunodosSantosVaz/big-bang/blob/0248cf3a71cd71ff02ef1c143a5fcaf307ba5d1d/.bigbang/tests/test_bb_config.py)
- [`.bigbang/tests/test_bb_config.py:test_tipos`](https://github.com/BrunodosSantosVaz/big-bang/blob/0248cf3a71cd71ff02ef1c143a5fcaf307ba5d1d/.bigbang/tests/test_bb_config.py)
- [`.bigbang/tests/test_bb_config.py:test_versao_igual_ao_framework`](https://github.com/BrunodosSantosVaz/big-bang/blob/0248cf3a71cd71ff02ef1c143a5fcaf307ba5d1d/.bigbang/tests/test_bb_config.py)
- [`.bigbang/tests/test_bb_config.py:test_repositorio_do_dono`](https://github.com/BrunodosSantosVaz/big-bang/blob/0248cf3a71cd71ff02ef1c143a5fcaf307ba5d1d/.bigbang/tests/test_bb_config.py)
- [`.bigbang/tests/test_bb_config.py:test_valores`](https://github.com/BrunodosSantosVaz/big-bang/blob/0248cf3a71cd71ff02ef1c143a5fcaf307ba5d1d/.bigbang/tests/test_bb_config.py)
- [`.bigbang/tests/test_bb_config.py:test_codigos_de_saida`](https://github.com/BrunodosSantosVaz/big-bang/blob/0248cf3a71cd71ff02ef1c143a5fcaf307ba5d1d/.bigbang/tests/test_bb_config.py)
- [`.bigbang/tests/test_bb_config.py:test_config_invalida`](https://github.com/BrunodosSantosVaz/big-bang/blob/0248cf3a71cd71ff02ef1c143a5fcaf307ba5d1d/.bigbang/tests/test_bb_config.py)
- [`.bigbang/tests/test_bb_config.py:test_toml_quebrado`](https://github.com/BrunodosSantosVaz/big-bang/blob/0248cf3a71cd71ff02ef1c143a5fcaf307ba5d1d/.bigbang/tests/test_bb_config.py)
- [`.bigbang/tests/test_names_config.py:test_config_get_in_both_languages_and_both_option_spellings`](https://github.com/BrunodosSantosVaz/big-bang/blob/0248cf3a71cd71ff02ef1c143a5fcaf307ba5d1d/.bigbang/tests/test_names_config.py)
- [`.bigbang/tests/test_names_config.py:test_generate_and_verify_by_either_name`](https://github.com/BrunodosSantosVaz/big-bang/blob/0248cf3a71cd71ff02ef1c143a5fcaf307ba5d1d/.bigbang/tests/test_names_config.py)
- [`.bigbang/tests/test_names_config.py:test_pipeline_subcommands_by_either_name`](https://github.com/BrunodosSantosVaz/big-bang/blob/0248cf3a71cd71ff02ef1c143a5fcaf307ba5d1d/.bigbang/tests/test_names_config.py)

[Requisitos](Requisitos) · [Matriz de rastreabilidade](Rastreabilidade) · [Referência CLI](Referencia-CLI)


## Fontes rastreadas

- [`.bigbang/bb/cli.py`](https://github.com/BrunodosSantosVaz/big-bang/blob/0248cf3a71cd71ff02ef1c143a5fcaf307ba5d1d/.bigbang/bb/cli.py)
- [`.bigbang/bb/__init__.py`](https://github.com/BrunodosSantosVaz/big-bang/blob/0248cf3a71cd71ff02ef1c143a5fcaf307ba5d1d/.bigbang/bb/__init__.py)
- [`.bigbang/bin/bb.py`](https://github.com/BrunodosSantosVaz/big-bang/blob/0248cf3a71cd71ff02ef1c143a5fcaf307ba5d1d/.bigbang/bin/bb.py)
- [`.bigbang/bin/bb`](https://github.com/BrunodosSantosVaz/big-bang/blob/0248cf3a71cd71ff02ef1c143a5fcaf307ba5d1d/.bigbang/bin/bb)
