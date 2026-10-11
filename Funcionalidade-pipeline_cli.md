# Interface da esteira

Funcionalidade `BB-F-020` · requisito `RF-BB-020` · versão documentada **2.0.1** · código `d31debea19ba2421e19b6999dd3acef49a62ed36`.

## Finalidade

Expor regras verificáveis a scripts sem duplicar lógica de negócio entre Bash e Python.

## Atores

Pessoa responsável pelo projeto, IA com posse confirmada e automações explicitamente autorizadas.

## Pré-condições

Repositório e raiz corretos, versão instalada e configuração compatível. Para operações de escrita, exige-se autorização vigente, branch adequada e acesso ao recurso envolvido; consultas não conferem permissão adicional.

## Fluxo principal

Registrar subcomandos, ler entradas estruturadas e stdin, aplicar regras puras e relatar bloqueios; changelog público vira proposta Wiki. Os subcomandos têm nome em inglês (`form`, `ready`, `branch-rule`, `acceptance-lock`, `traceability`…) com o nome da v2 como alias, usados pelos scripts da esteira legada e da v3. Registra também os comandos v3 do quadro, do controlador e dos fluxos do modelo agrupador.

## Validações

Scripts usam ferramentas confiáveis do commit da esteira; dados da branch são avaliados como dados, nunca instruções externas.

O comando de guarda da stack reconhece a configuração própria do framework na origem, inclusive o fixture do bootstrap, e aplica a mesma validação de dependências do gate de conteúdo. A ausência do documento de Fundação nesse framework não aprova pacotes; qualquer dependência sem tabela ou ecossistema não suportado impede o comando de passar. Nos sistemas, a guarda anterior é preservada.

## Alternativas e erros

Rastreio, stack, documentação ou versão inválidos retornam erro; publicação exige a Wiki no HEAD revisado.

## Permissões

Leitura usa permissões mínimas do repositório. Operações locais respeitam a posse e worktree; escrita no GitHub exige acesso explícito. Esta funcionalidade não concede novas permissões a visitantes nem substitui decisões exigidas pelo fluxo.

## Resultados

Resultado esperado: Expor regras verificáveis a scripts sem duplicar lógica de negócio entre Bash e Python. O retorno e os arquivos afetados são conferidos pelos cenários rastreados abaixo; falha impede considerar a operação concluída.

## Referência da implementação

Os símbolos abaixo compõem o inventário real do módulo, incluindo auxiliares internos; não representam APIs públicas independentes.

### pipeline_cli.py

[Implementação revisada](https://github.com/BrunodosSantosVaz/big-bang/blob/d31debea19ba2421e19b6999dd3acef49a62ed36/.bigbang/bb/pipeline_cli.py).

| Símbolo | Linha |
| --- | --- |
| `register` | 17 |
| `_stdin` | 144 |
| `_lines` | 148 |
| `_form` | 152 |
| `_ready` | 162 |
| `_severity` | 170 |
| `_tasks` | 177 |
| `_dependencies` | 183 |
| `_branch` | 189 |
| `_branch_rule` | 194 |
| `_title` | 202 |
| `_version` | 210 |
| `_changelog` | 218 |
| `_artifact` | 245 |
| `_sensitive` | 252 |
| `_only_release` | 259 |
| `_candidate_name` | 264 |
| `_lock` | 270 |
| `_pending` | 278 |
| `_report` | 285 |
| `_traceability` | 293 |
| `_stack_guard` | 307 |
| `_osv` | 315 |
| `_rls` | 322 |
| `_docs` | 335 |
| `_community` | 363 |
| `_write_version` | 378 |


## Cenários e rastreabilidade

- [`.bigbang/tests/test_framework_stack.py:test_public_framework_without_runtime_packages_passes_the_content_gate`](https://github.com/BrunodosSantosVaz/big-bang/blob/d31debea19ba2421e19b6999dd3acef49a62ed36/.bigbang/tests/test_framework_stack.py)
- [`.bigbang/tests/test_framework_stack.py:test_framework_runtime_package_without_an_approved_table_is_refused`](https://github.com/BrunodosSantosVaz/big-bang/blob/d31debea19ba2421e19b6999dd3acef49a62ed36/.bigbang/tests/test_framework_stack.py)
- [`.bigbang/tests/test_framework_stack.py:test_framework_unreadable_dependency_ecosystem_is_still_refused`](https://github.com/BrunodosSantosVaz/big-bang/blob/d31debea19ba2421e19b6999dd3acef49a62ed36/.bigbang/tests/test_framework_stack.py)
- [`.bigbang/tests/test_framework_stack.py:test_pr_content_cannot_select_the_framework_policy_for_a_system_base`](https://github.com/BrunodosSantosVaz/big-bang/blob/d31debea19ba2421e19b6999dd3acef49a62ed36/.bigbang/tests/test_framework_stack.py)
- [`.bigbang/tests/test_framework_stack.py:test_a_declared_stack_page_is_required_even_for_the_framework`](https://github.com/BrunodosSantosVaz/big-bang/blob/d31debea19ba2421e19b6999dd3acef49a62ed36/.bigbang/tests/test_framework_stack.py)
- [`.bigbang/tests/test_framework_stack.py:test_a_declared_stack_keeps_the_normal_approved_package_table`](https://github.com/BrunodosSantosVaz/big-bang/blob/d31debea19ba2421e19b6999dd3acef49a62ed36/.bigbang/tests/test_framework_stack.py)
- [`.bigbang/tests/test_framework_stack.py:test_standalone_framework_stack_guard_uses_the_same_checks`](https://github.com/BrunodosSantosVaz/big-bang/blob/d31debea19ba2421e19b6999dd3acef49a62ed36/.bigbang/tests/test_framework_stack.py)

[Requisitos](Requisitos) · [Matriz de rastreabilidade](Rastreabilidade) · [Referência CLI](Referencia-CLI)


## Fontes rastreadas

- [`.bigbang/bb/pipeline_cli.py`](https://github.com/BrunodosSantosVaz/big-bang/blob/d31debea19ba2421e19b6999dd3acef49a62ed36/.bigbang/bb/pipeline_cli.py)
