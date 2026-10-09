# Fundação inicial

Funcionalidade `BB-F-015` · requisito `RF-BB-015` · versão documentada **2.0.1** · código `9c73feb3e357a1216011eaf64bf4b5d944827087`.

## Finalidade

Preparar F0 com identidade, modo padrão ou Flash, configuração e arquivos comunitários sem destruir conteúdo do projeto.

## Atores

Pessoa responsável pelo projeto, IA com posse confirmada e automações explicitamente autorizadas.

## Pré-condições

Repositório e raiz corretos, versão instalada e configuração compatível. Para operações de escrita, exige-se autorização vigente, branch adequada e acesso ao recurso envolvido; consultas não conferem permissão adicional.

## Fluxo principal

Validar opções e ambiente Python; para público conferir Wiki inicializada antes de mover arquivos; gerar configuração e README correspondente à visibilidade.

## Validações

Não existe código do sistema antes de F2; a nova matriz pública começa incompleta e deve ser preenchida nas etapas seguintes.

## Alternativas e erros

Repositório incorreto, Wiki ausente ou pré-condição inválida interrompe a inicialização preservando os documentos existentes.

## Permissões

Leitura usa permissões mínimas do repositório. Operações locais respeitam a posse e worktree; escrita no GitHub exige acesso explícito. Esta funcionalidade não concede novas permissões a visitantes nem substitui decisões exigidas pelo fluxo.

## Resultados

Resultado esperado: Preparar F0 com identidade, modo padrão ou Flash, configuração e arquivos comunitários sem destruir conteúdo do projeto. O retorno e os arquivos afetados são conferidos pelos cenários rastreados abaixo; falha impede considerar a operação concluída.

## Referência da implementação

Os símbolos abaixo compõem o inventário real do módulo, incluindo auxiliares internos; não representam APIs públicas independentes.

### init.py

[Implementação revisada](https://github.com/BrunodosSantosVaz/big-bang/blob/9c73feb3e357a1216011eaf64bf4b5d944827087/.bigbang/bb/init.py).

| Símbolo | Linha |
| --- | --- |
| `hook_python_problem` | 35 |
| `slugify` | 55 |
| `set_value` | 60 |
| `_repository_from_git` | 82 |
| `resolve_options` | 91 |
| `build_config_text` | 106 |
| `plan_steps` | 121 |
| `run` | 137 |
| `_license_text` | 181 |
| `_github_steps` | 191 |
| `keep_comment_column` | 68 |


## Cenários e rastreabilidade

- [`.bigbang/tests/test_bb_init.py:test_privado`](https://github.com/BrunodosSantosVaz/big-bang/blob/9c73feb3e357a1216011eaf64bf4b5d944827087/.bigbang/tests/test_bb_init.py)
- [`.bigbang/tests/test_bb_init.py:test_publico_cria_licenca_do_sistema`](https://github.com/BrunodosSantosVaz/big-bang/blob/9c73feb3e357a1216011eaf64bf4b5d944827087/.bigbang/tests/test_bb_init.py)
- [`.bigbang/tests/test_bb_init.py:test_publico_sem_licenca`](https://github.com/BrunodosSantosVaz/big-bang/blob/9c73feb3e357a1216011eaf64bf4b5d944827087/.bigbang/tests/test_bb_init.py)
- [`.bigbang/tests/test_bb_init.py:test_nao_roda_duas_vezes`](https://github.com/BrunodosSantosVaz/big-bang/blob/9c73feb3e357a1216011eaf64bf4b5d944827087/.bigbang/tests/test_bb_init.py)
- [`.bigbang/tests/test_bb_init.py:test_issue_de_f0_existente_nao_duplica`](https://github.com/BrunodosSantosVaz/big-bang/blob/9c73feb3e357a1216011eaf64bf4b5d944827087/.bigbang/tests/test_bb_init.py)
- [`.bigbang/tests/test_bb_init.py:test_falha_no_github_nao_altera_arquivos`](https://github.com/BrunodosSantosVaz/big-bang/blob/9c73feb3e357a1216011eaf64bf4b5d944827087/.bigbang/tests/test_bb_init.py)
- [`.bigbang/tests/test_bb_init.py:test_simular_nao_faz_nada`](https://github.com/BrunodosSantosVaz/big-bang/blob/9c73feb3e357a1216011eaf64bf4b5d944827087/.bigbang/tests/test_bb_init.py)
- [`.bigbang/tests/test_bb_init.py:test_sem_github`](https://github.com/BrunodosSantosVaz/big-bang/blob/9c73feb3e357a1216011eaf64bf4b5d944827087/.bigbang/tests/test_bb_init.py)
- [`.bigbang/tests/test_bb_init.py:test_slug`](https://github.com/BrunodosSantosVaz/big-bang/blob/9c73feb3e357a1216011eaf64bf4b5d944827087/.bigbang/tests/test_bb_init.py)
- [`.bigbang/tests/test_bb_init.py:test_set_value_mantem_comentario_e_secao`](https://github.com/BrunodosSantosVaz/big-bang/blob/9c73feb3e357a1216011eaf64bf4b5d944827087/.bigbang/tests/test_bb_init.py)
- [`.bigbang/tests/test_bb_init.py:test_set_value_mantem_a_coluna_do_comentario`](https://github.com/BrunodosSantosVaz/big-bang/blob/9c73feb3e357a1216011eaf64bf4b5d944827087/.bigbang/tests/test_bb_init.py)
- [`.bigbang/tests/test_bb_init.py:test_sem_python`](https://github.com/BrunodosSantosVaz/big-bang/blob/9c73feb3e357a1216011eaf64bf4b5d944827087/.bigbang/tests/test_bb_init.py)
- [`.bigbang/tests/test_bb_init.py:test_python_antigo`](https://github.com/BrunodosSantosVaz/big-bang/blob/9c73feb3e357a1216011eaf64bf4b5d944827087/.bigbang/tests/test_bb_init.py)
- [`.bigbang/tests/test_bb_init.py:test_python_certo`](https://github.com/BrunodosSantosVaz/big-bang/blob/9c73feb3e357a1216011eaf64bf4b5d944827087/.bigbang/tests/test_bb_init.py)

[Requisitos](Requisitos) · [Matriz de rastreabilidade](Rastreabilidade) · [Referência CLI](Referencia-CLI)

## Fontes rastreadas

- [`.bigbang/bb/init.py`](https://github.com/BrunodosSantosVaz/big-bang/blob/9c73feb3e357a1216011eaf64bf4b5d944827087/.bigbang/bb/init.py)
