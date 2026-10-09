# Geração por composição

Funcionalidade `BB-F-013` · requisito `RF-BB-013` · versão documentada **2.0.0** · código `89d2c98fbeaa721f4e2ed5acf2c0d65f8b3de9f9`.

## Finalidade

Gerar instruções e Actions a partir da configuração, preservando a camada do projeto e removendo saídas obsoletas.

## Atores

Pessoa responsável pelo projeto, IA com posse confirmada e automações explicitamente autorizadas.

## Pré-condições

Repositório e raiz corretos, versão instalada e configuração compatível. Para operações de escrita, exige-se autorização vigente, branch adequada e acesso ao recurso envolvido; consultas não conferem permissão adicional.

## Fluxo principal

Compor sempre, núcleo, perfil e alvo; calcular campos derivados; planejar diffs; escrever somente o plano autorizado.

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

[Implementação revisada](https://github.com/BrunodosSantosVaz/big-bang/blob/89d2c98fbeaa721f4e2ed5acf2c0d65f8b3de9f9/.bigbang/bb/generator.py).

| Símbolo | Linha |
| --- | --- |
| `Plan` | 34 |
| `pipeline_installed` | 48 |
| `initial_context` | 56 |
| `dependabot_entries` | 64 |
| `with_computed` | 81 |
| `build_plan` | 111 |
| `_layers` | 135 |
| `_walk` | 147 |
| `_add_tree` | 155 |
| `_add_skills` | 167 |
| `agents_block` | 179 |
| `_add_agents_md` | 186 |
| `stack_block` | 201 |
| `_add_stack_md` | 215 |
| `_generated_candidates` | 229 |
| `_text_has_notice` | 258 |
| `changes` | 265 |
| `diff` | 278 |
| `apply` | 285 |
| `_remove_empty_parents` | 297 |
| `__init__` | 37 |
| `add` | 43 |


## Cenários e rastreabilidade

- [`.bigbang/tests/test_bb_gerar.py:test_antes_da_fundacao`](https://github.com/BrunodosSantosVaz/big-bang/blob/89d2c98fbeaa721f4e2ed5acf2c0d65f8b3de9f9/.bigbang/tests/test_bb_gerar.py)
- [`.bigbang/tests/test_bb_gerar.py:test_esteira_exige_fundacao`](https://github.com/BrunodosSantosVaz/big-bang/blob/89d2c98fbeaa721f4e2ed5acf2c0d65f8b3de9f9/.bigbang/tests/test_bb_gerar.py)
- [`.bigbang/tests/test_bb_gerar.py:test_skills_em_duas_copias_iguais_com_aviso_depois_do_cabecalho`](https://github.com/BrunodosSantosVaz/big-bang/blob/89d2c98fbeaa721f4e2ed5acf2c0d65f8b3de9f9/.bigbang/tests/test_bb_gerar.py)
- [`.bigbang/tests/test_bb_gerar.py:test_composicao_deploy_vps_docker`](https://github.com/BrunodosSantosVaz/big-bang/blob/89d2c98fbeaa721f4e2ed5acf2c0d65f8b3de9f9/.bigbang/tests/test_bb_gerar.py)
- [`.bigbang/tests/test_bb_gerar.py:test_composicao_compilado_sem_alvo`](https://github.com/BrunodosSantosVaz/big-bang/blob/89d2c98fbeaa721f4e2ed5acf2c0d65f8b3de9f9/.bigbang/tests/test_bb_gerar.py)
- [`.bigbang/tests/test_bb_gerar.py:test_troca_de_alvo_remove_e_cria`](https://github.com/BrunodosSantosVaz/big-bang/blob/89d2c98fbeaa721f4e2ed5acf2c0d65f8b3de9f9/.bigbang/tests/test_bb_gerar.py)
- [`.bigbang/tests/test_bb_gerar.py:test_segunda_geracao_nao_muda_nada`](https://github.com/BrunodosSantosVaz/big-bang/blob/89d2c98fbeaa721f4e2ed5acf2c0d65f8b3de9f9/.bigbang/tests/test_bb_gerar.py)
- [`.bigbang/tests/test_bb_gerar.py:test_remove_ci_do_framework_ao_instalar_a_esteira`](https://github.com/BrunodosSantosVaz/big-bang/blob/89d2c98fbeaa721f4e2ed5acf2c0d65f8b3de9f9/.bigbang/tests/test_bb_gerar.py)
- [`.bigbang/tests/test_bb_gerar.py:test_nao_toca_arquivos_do_projeto`](https://github.com/BrunodosSantosVaz/big-bang/blob/89d2c98fbeaa721f4e2ed5acf2c0d65f8b3de9f9/.bigbang/tests/test_bb_gerar.py)
- [`.bigbang/tests/test_bb_gerar.py:test_bloco_inserido_em_agents_md_existente`](https://github.com/BrunodosSantosVaz/big-bang/blob/89d2c98fbeaa721f4e2ed5acf2c0d65f8b3de9f9/.bigbang/tests/test_bb_gerar.py)
- [`.bigbang/tests/test_bb_gerar.py:test_dois_blocos_no_agents_md`](https://github.com/BrunodosSantosVaz/big-bang/blob/89d2c98fbeaa721f4e2ed5acf2c0d65f8b3de9f9/.bigbang/tests/test_bb_gerar.py)
- [`.bigbang/tests/test_bb_gerar.py:test_bloco_do_stack_md`](https://github.com/BrunodosSantosVaz/big-bang/blob/89d2c98fbeaa721f4e2ed5acf2c0d65f8b3de9f9/.bigbang/tests/test_bb_gerar.py)
- [`.bigbang/tests/test_bb_gerar.py:test_camada_sempre_nao_escreve_em_github`](https://github.com/BrunodosSantosVaz/big-bang/blob/89d2c98fbeaa721f4e2ed5acf2c0d65f8b3de9f9/.bigbang/tests/test_bb_gerar.py)
- [`.bigbang/tests/test_bb_gerar.py:test_skill_sem_prefixo_bb`](https://github.com/BrunodosSantosVaz/big-bang/blob/89d2c98fbeaa721f4e2ed5acf2c0d65f8b3de9f9/.bigbang/tests/test_bb_gerar.py)
- [`.bigbang/tests/test_bb_gerar.py:test_simular_nao_grava`](https://github.com/BrunodosSantosVaz/big-bang/blob/89d2c98fbeaa721f4e2ed5acf2c0d65f8b3de9f9/.bigbang/tests/test_bb_gerar.py)
- [`.bigbang/tests/test_bb_gerar.py:test_marcadores`](https://github.com/BrunodosSantosVaz/big-bang/blob/89d2c98fbeaa721f4e2ed5acf2c0d65f8b3de9f9/.bigbang/tests/test_bb_gerar.py)
- [`.bigbang/tests/test_bb_gerar.py:test_expressao_do_github_actions_nao_e_marcador`](https://github.com/BrunodosSantosVaz/big-bang/blob/89d2c98fbeaa721f4e2ed5acf2c0d65f8b3de9f9/.bigbang/tests/test_bb_gerar.py)
- [`.bigbang/tests/test_bb_gerar.py:test_marcador_sem_valor`](https://github.com/BrunodosSantosVaz/big-bang/blob/89d2c98fbeaa721f4e2ed5acf2c0d65f8b3de9f9/.bigbang/tests/test_bb_gerar.py)
- [`.bigbang/tests/test_bb_gerar.py:test_aviso_por_tipo`](https://github.com/BrunodosSantosVaz/big-bang/blob/89d2c98fbeaa721f4e2ed5acf2c0d65f8b3de9f9/.bigbang/tests/test_bb_gerar.py)
- [`.bigbang/tests/test_bb_gerar.py:test_reconhece_aviso`](https://github.com/BrunodosSantosVaz/big-bang/blob/89d2c98fbeaa721f4e2ed5acf2c0d65f8b3de9f9/.bigbang/tests/test_bb_gerar.py)
- [`.bigbang/tests/test_bb_gerar.py:test_template_em_dia`](https://github.com/BrunodosSantosVaz/big-bang/blob/89d2c98fbeaa721f4e2ed5acf2c0d65f8b3de9f9/.bigbang/tests/test_bb_gerar.py)

[Requisitos](Requisitos) · [Matriz de rastreabilidade](Rastreabilidade) · [Referência CLI](Referencia-CLI)

## Fontes rastreadas

- [`.bigbang/bb/generator.py`](https://github.com/BrunodosSantosVaz/big-bang/blob/89d2c98fbeaa721f4e2ed5acf2c0d65f8b3de9f9/.bigbang/bb/generator.py)
