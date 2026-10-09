# Configuração estrita

Funcionalidade `BB-F-006` · requisito `RF-BB-006` · versão documentada **2.0.1** · código `e1f90ccbb55aa88045f3e26690f44540a7ced763`.

## Finalidade

Ler bigbang.toml sem aceitar erros de digitação que silenciem controles do projeto.

## Atores

Pessoa responsável pelo projeto, IA com posse confirmada e automações explicitamente autorizadas.

## Pré-condições

Repositório e raiz corretos, versão instalada e configuração compatível. Para operações de escrita, exige-se autorização vigente, branch adequada e acesso ao recurso envolvido; consultas não conferem permissão adicional.

## Fluxo principal

Interpretar TOML, validar seções, campos, tipos, modos e perfil; retornar valores escalares ou listas pelo config get.

## Validações

Chaves desconhecidas são recusadas; perfil e alvo devem formar um contrato compatível e instalado.

## Alternativas e erros

Configuração inválida retorna erro específico; consulta a chave inexistente não substitui seu valor por um padrão silencioso.

## Permissões

Leitura usa permissões mínimas do repositório. Operações locais respeitam a posse e worktree; escrita no GitHub exige acesso explícito. Esta funcionalidade não concede novas permissões a visitantes nem substitui decisões exigidas pelo fluxo.

## Resultados

Resultado esperado: Ler bigbang.toml sem aceitar erros de digitação que silenciem controles do projeto. O retorno e os arquivos afetados são conferidos pelos cenários rastreados abaixo; falha impede considerar a operação concluída.

## Referência da implementação

Os símbolos abaixo compõem o inventário real do módulo, incluindo auxiliares internos; não representam APIs públicas independentes.

### config.py

[Implementação revisada](https://github.com/BrunodosSantosVaz/big-bang/blob/e1f90ccbb55aa88045f3e26690f44540a7ced763/.bigbang/bb/config.py).

| Símbolo | Linha |
| --- | --- |
| `_string` | 33 |
| `_integer` | 47 |
| `_boolean` | 59 |
| `_string_list` | 63 |
| `_regex` | 80 |
| `validate` | 153 |
| `_validate_section` | 176 |
| `_cross_checks` | 201 |
| `parse` | 225 |
| `load` | 232 |
| `get` | 251 |
| `format_value` | 266 |
| `check` | 34 |
| `check` | 48 |
| `check` | 64 |


## Cenários e rastreabilidade

- [`.bigbang/tests/test_bb_config.py:test_exemplo_valido`](https://github.com/BrunodosSantosVaz/big-bang/blob/e1f90ccbb55aa88045f3e26690f44540a7ced763/.bigbang/tests/test_bb_config.py)
- [`.bigbang/tests/test_bb_config.py:test_compilado_valido_sem_secao_deploy`](https://github.com/BrunodosSantosVaz/big-bang/blob/e1f90ccbb55aa88045f3e26690f44540a7ced763/.bigbang/tests/test_bb_config.py)
- [`.bigbang/tests/test_bb_config.py:test_chaves_opcionais_do_deploy`](https://github.com/BrunodosSantosVaz/big-bang/blob/e1f90ccbb55aa88045f3e26690f44540a7ced763/.bigbang/tests/test_bb_config.py)
- [`.bigbang/tests/test_bb_config.py:test_recusa_chave_e_secao_desconhecidas`](https://github.com/BrunodosSantosVaz/big-bang/blob/e1f90ccbb55aa88045f3e26690f44540a7ced763/.bigbang/tests/test_bb_config.py)
- [`.bigbang/tests/test_bb_config.py:test_recusa_chave_obrigatoria_ausente`](https://github.com/BrunodosSantosVaz/big-bang/blob/e1f90ccbb55aa88045f3e26690f44540a7ced763/.bigbang/tests/test_bb_config.py)
- [`.bigbang/tests/test_bb_config.py:test_secao_do_perfil_ativo_e_obrigatoria`](https://github.com/BrunodosSantosVaz/big-bang/blob/e1f90ccbb55aa88045f3e26690f44540a7ced763/.bigbang/tests/test_bb_config.py)
- [`.bigbang/tests/test_bb_config.py:test_build_de_cada_sistema`](https://github.com/BrunodosSantosVaz/big-bang/blob/e1f90ccbb55aa88045f3e26690f44540a7ced763/.bigbang/tests/test_bb_config.py)
- [`.bigbang/tests/test_bb_config.py:test_alvo_conforme_o_perfil`](https://github.com/BrunodosSantosVaz/big-bang/blob/e1f90ccbb55aa88045f3e26690f44540a7ced763/.bigbang/tests/test_bb_config.py)
- [`.bigbang/tests/test_bb_config.py:test_esquema_de_alvos_e_extensivel_capacidades_sao_do_gerador`](https://github.com/BrunodosSantosVaz/big-bang/blob/e1f90ccbb55aa88045f3e26690f44540a7ced763/.bigbang/tests/test_bb_config.py)
- [`.bigbang/tests/test_bb_config.py:test_publico_exige_licenca`](https://github.com/BrunodosSantosVaz/big-bang/blob/e1f90ccbb55aa88045f3e26690f44540a7ced763/.bigbang/tests/test_bb_config.py)
- [`.bigbang/tests/test_bb_config.py:test_tipos`](https://github.com/BrunodosSantosVaz/big-bang/blob/e1f90ccbb55aa88045f3e26690f44540a7ced763/.bigbang/tests/test_bb_config.py)
- [`.bigbang/tests/test_bb_config.py:test_versao_igual_ao_framework`](https://github.com/BrunodosSantosVaz/big-bang/blob/e1f90ccbb55aa88045f3e26690f44540a7ced763/.bigbang/tests/test_bb_config.py)
- [`.bigbang/tests/test_bb_config.py:test_repositorio_do_dono`](https://github.com/BrunodosSantosVaz/big-bang/blob/e1f90ccbb55aa88045f3e26690f44540a7ced763/.bigbang/tests/test_bb_config.py)
- [`.bigbang/tests/test_bb_config.py:test_valores`](https://github.com/BrunodosSantosVaz/big-bang/blob/e1f90ccbb55aa88045f3e26690f44540a7ced763/.bigbang/tests/test_bb_config.py)
- [`.bigbang/tests/test_bb_config.py:test_codigos_de_saida`](https://github.com/BrunodosSantosVaz/big-bang/blob/e1f90ccbb55aa88045f3e26690f44540a7ced763/.bigbang/tests/test_bb_config.py)
- [`.bigbang/tests/test_bb_config.py:test_config_invalida`](https://github.com/BrunodosSantosVaz/big-bang/blob/e1f90ccbb55aa88045f3e26690f44540a7ced763/.bigbang/tests/test_bb_config.py)
- [`.bigbang/tests/test_bb_config.py:test_toml_quebrado`](https://github.com/BrunodosSantosVaz/big-bang/blob/e1f90ccbb55aa88045f3e26690f44540a7ced763/.bigbang/tests/test_bb_config.py)

[Requisitos](Requisitos) · [Matriz de rastreabilidade](Rastreabilidade) · [Referência CLI](Referencia-CLI)

## Fontes rastreadas

- [`.bigbang/bb/config.py`](https://github.com/BrunodosSantosVaz/big-bang/blob/e1f90ccbb55aa88045f3e26690f44540a7ced763/.bigbang/bb/config.py)
- [`.bigbang/modelos/bigbang.toml.exemplo`](https://github.com/BrunodosSantosVaz/big-bang/blob/e1f90ccbb55aa88045f3e26690f44540a7ced763/.bigbang/modelos/bigbang.toml.exemplo)
- [`.bigbang/modelos/flags.toml`](https://github.com/BrunodosSantosVaz/big-bang/blob/e1f90ccbb55aa88045f3e26690f44540a7ced763/.bigbang/modelos/flags.toml)

## Exemplo da versão 2.0.1

O exemplo de bigbang.toml agora declara 2.0.1, igual ao VERSION do pacote. A validação de versão permanece ativa e rejeita divergência, como demonstrou a CI quando o exemplo ainda declarava 2.0.0. A correção atualiza o exemplo e regenera snapshots, preservando as asserções existentes.
