# Geração por composição

Funcionalidade `BB-F-013` · requisito `RF-BB-013` · versão documentada **2.0.1** · código `a3975bf316d2fc5775dd86ae44ffae199a37447b`.

## Finalidade

Gerar instruções e Actions a partir da configuração, preservando a camada do projeto e removendo saídas obsoletas.

## Atores

Pessoa responsável pelo projeto, IA com posse confirmada e automações explicitamente autorizadas.

## Pré-condições

Repositório e raiz corretos, versão instalada e configuração compatível. Para operações de escrita, exige-se autorização vigente, branch adequada e acesso ao recurso envolvido; consultas não conferem permissão adicional.

## Fluxo principal

Compor sempre, núcleo, perfil e alvo; calcular campos derivados; planejar diffs; escrever somente o plano autorizado. Com `workflow.model = grouping`, o gerador usa a árvore da v3 (`pipeline/core` e `pipeline/profiles/<perfil>`, ver [BB-F-053](Funcionalidade-esteira-v3)) no lugar da esteira legada e o bloco de `pipeline/AGENTS.base.md` no AGENTS.md.

## Validações

Arquivos gerados recebem aviso; público não recria STACK.md local; adaptações permanentes vêm de bigbang.toml e dos contratos instalados.

## Alternativas e erros

Marcador desconhecido, alvo incompatível ou configuração inválida bloqueia o plano; simulação mostra o diff sem escrever.

## Permissões

Leitura usa permissões mínimas do repositório. Operações locais respeitam a posse e worktree; escrita no GitHub exige acesso explícito. Esta funcionalidade não concede novas permissões a visitantes nem substitui decisões exigidas pelo fluxo.

## Resultados

Resultado esperado: Gerar instruções e Actions a partir da configuração, preservando a camada do projeto e removendo saídas obsoletas. O retorno e os arquivos afetados são conferidos pelos cenários rastreados abaixo; falha impede considerar a operação concluída.

## Referência da implementação

Os símbolos abaixo compõem o inventário real do módulo, incluindo auxiliares internos; não representam APIs públicas independentes.

### generator.py

[Implementação revisada](https://github.com/BrunodosSantosVaz/big-bang/blob/a3975bf316d2fc5775dd86ae44ffae199a37447b/.bigbang/bb/generator.py).

| Símbolo | Linha |
| --- | --- |
| `Plan` | 34 |
| `pipeline_installed` | 48 |
| `initial_context` | 56 |
| `dependabot_entries` | 64 |
| `with_computed` | 81 |
| `build_plan` | 118 |
| `framework_plan` | 146 |
| `is_v3_pipeline` | 197 |
| `_layers` | 202 |
| `_walk` | 218 |
| `_add_tree` | 226 |
| `_add_skills` | 238 |
| `agents_block` | 250 |
| `_add_agents_md` | 258 |
| `stack_block` | 273 |
| `_add_stack_md` | 287 |
| `_generated_candidates` | 301 |
| `_text_has_notice` | 330 |
| `changes` | 337 |
| `diff` | 350 |
| `apply` | 357 |
| `_remove_empty_parents` | 369 |
| `__init__` | 37 |
| `add` | 43 |


## Cenários e rastreabilidade

- [`.bigbang/tests/test_bb_gerar.py:test_antes_da_fundacao`](https://github.com/BrunodosSantosVaz/big-bang/blob/a3975bf316d2fc5775dd86ae44ffae199a37447b/.bigbang/tests/test_bb_gerar.py)
- [`.bigbang/tests/test_bb_gerar.py:test_esteira_exige_fundacao`](https://github.com/BrunodosSantosVaz/big-bang/blob/a3975bf316d2fc5775dd86ae44ffae199a37447b/.bigbang/tests/test_bb_gerar.py)
- [`.bigbang/tests/test_bb_gerar.py:test_skills_em_duas_copias_iguais_com_aviso_depois_do_cabecalho`](https://github.com/BrunodosSantosVaz/big-bang/blob/a3975bf316d2fc5775dd86ae44ffae199a37447b/.bigbang/tests/test_bb_gerar.py)
- [`.bigbang/tests/test_bb_gerar.py:test_composicao_deploy_vps_docker`](https://github.com/BrunodosSantosVaz/big-bang/blob/a3975bf316d2fc5775dd86ae44ffae199a37447b/.bigbang/tests/test_bb_gerar.py)
- [`.bigbang/tests/test_bb_gerar.py:test_composicao_compilado_sem_alvo`](https://github.com/BrunodosSantosVaz/big-bang/blob/a3975bf316d2fc5775dd86ae44ffae199a37447b/.bigbang/tests/test_bb_gerar.py)
- [`.bigbang/tests/test_bb_gerar.py:test_troca_de_alvo_remove_e_cria`](https://github.com/BrunodosSantosVaz/big-bang/blob/a3975bf316d2fc5775dd86ae44ffae199a37447b/.bigbang/tests/test_bb_gerar.py)
- [`.bigbang/tests/test_bb_gerar.py:test_segunda_geracao_nao_muda_nada`](https://github.com/BrunodosSantosVaz/big-bang/blob/a3975bf316d2fc5775dd86ae44ffae199a37447b/.bigbang/tests/test_bb_gerar.py)
- [`.bigbang/tests/test_bb_gerar.py:test_remove_ci_do_framework_ao_instalar_a_esteira`](https://github.com/BrunodosSantosVaz/big-bang/blob/a3975bf316d2fc5775dd86ae44ffae199a37447b/.bigbang/tests/test_bb_gerar.py)
- [`.bigbang/tests/test_bb_gerar.py:test_nao_toca_arquivos_do_projeto`](https://github.com/BrunodosSantosVaz/big-bang/blob/a3975bf316d2fc5775dd86ae44ffae199a37447b/.bigbang/tests/test_bb_gerar.py)
- [`.bigbang/tests/test_bb_gerar.py:test_bloco_inserido_em_agents_md_existente`](https://github.com/BrunodosSantosVaz/big-bang/blob/a3975bf316d2fc5775dd86ae44ffae199a37447b/.bigbang/tests/test_bb_gerar.py)
- [`.bigbang/tests/test_bb_gerar.py:test_dois_blocos_no_agents_md`](https://github.com/BrunodosSantosVaz/big-bang/blob/a3975bf316d2fc5775dd86ae44ffae199a37447b/.bigbang/tests/test_bb_gerar.py)
- [`.bigbang/tests/test_bb_gerar.py:test_bloco_do_stack_md`](https://github.com/BrunodosSantosVaz/big-bang/blob/a3975bf316d2fc5775dd86ae44ffae199a37447b/.bigbang/tests/test_bb_gerar.py)
- [`.bigbang/tests/test_bb_gerar.py:test_camada_sempre_nao_escreve_em_github`](https://github.com/BrunodosSantosVaz/big-bang/blob/a3975bf316d2fc5775dd86ae44ffae199a37447b/.bigbang/tests/test_bb_gerar.py)
- [`.bigbang/tests/test_bb_gerar.py:test_skill_sem_prefixo_bb`](https://github.com/BrunodosSantosVaz/big-bang/blob/a3975bf316d2fc5775dd86ae44ffae199a37447b/.bigbang/tests/test_bb_gerar.py)
- [`.bigbang/tests/test_bb_gerar.py:test_simular_nao_grava`](https://github.com/BrunodosSantosVaz/big-bang/blob/a3975bf316d2fc5775dd86ae44ffae199a37447b/.bigbang/tests/test_bb_gerar.py)
- [`.bigbang/tests/test_bb_gerar.py:test_marcadores`](https://github.com/BrunodosSantosVaz/big-bang/blob/a3975bf316d2fc5775dd86ae44ffae199a37447b/.bigbang/tests/test_bb_gerar.py)
- [`.bigbang/tests/test_bb_gerar.py:test_expressao_do_github_actions_nao_e_marcador`](https://github.com/BrunodosSantosVaz/big-bang/blob/a3975bf316d2fc5775dd86ae44ffae199a37447b/.bigbang/tests/test_bb_gerar.py)
- [`.bigbang/tests/test_bb_gerar.py:test_marcador_sem_valor`](https://github.com/BrunodosSantosVaz/big-bang/blob/a3975bf316d2fc5775dd86ae44ffae199a37447b/.bigbang/tests/test_bb_gerar.py)
- [`.bigbang/tests/test_bb_gerar.py:test_aviso_por_tipo`](https://github.com/BrunodosSantosVaz/big-bang/blob/a3975bf316d2fc5775dd86ae44ffae199a37447b/.bigbang/tests/test_bb_gerar.py)
- [`.bigbang/tests/test_bb_gerar.py:test_reconhece_aviso`](https://github.com/BrunodosSantosVaz/big-bang/blob/a3975bf316d2fc5775dd86ae44ffae199a37447b/.bigbang/tests/test_bb_gerar.py)
- [`.bigbang/tests/test_bb_gerar.py:test_template_em_dia`](https://github.com/BrunodosSantosVaz/big-bang/blob/a3975bf316d2fc5775dd86ae44ffae199a37447b/.bigbang/tests/test_bb_gerar.py)
- [`.bigbang/tests/test_grouping_v3.py:test_v3_tree_is_generated_and_verified`](https://github.com/BrunodosSantosVaz/big-bang/blob/a3975bf316d2fc5775dd86ae44ffae199a37447b/.bigbang/tests/test_grouping_v3.py)

[Requisitos](Requisitos) · [Matriz de rastreabilidade](Rastreabilidade) · [Referência CLI](Referencia-CLI)


## Fontes rastreadas

- [`.bigbang/bb/generator.py`](https://github.com/BrunodosSantosVaz/big-bang/blob/a3975bf316d2fc5775dd86ae44ffae199a37447b/.bigbang/bb/generator.py)
