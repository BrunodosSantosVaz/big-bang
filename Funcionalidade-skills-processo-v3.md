# Skills e processo da v3

Funcionalidade `BB-F-055` · requisito `RF-BB-055` · versão documentada **2.0.1** · código `5d6593b65706f21413a3f604648c701ae8ac1e9e`.

## Finalidade

Dar às IAs instruções coerentes com o quadro único, o épico agrupador e a entrega por release cortada da develop: as skills que mudam de comportamento ganham uma versão v3 e o processo da v3 fica documentado em .bigbang/pipeline/process/.

## Atores

O gerador (bb generate), as IAs que leem as skills em .agents/skills e .claude/skills e o dono, que conduz as conversas.

## Pré-condições

Projeto com workflow.model = grouping; skills legadas em .bigbang/skills/ e versões v3 em .bigbang/pipeline/skills/.

## Fluxo principal

O gerador junta .bigbang/skills/ e, nos projetos v3, .bigbang/pipeline/skills/ (uma pasta v3 substitui a legada de mesmo nome) e escreve o resultado em .agents/skills/ e .claude/skills/; o AGENTS.md v3 aponta para .bigbang/pipeline/process/ e o texto do modo de trabalho cita os documentos v3.

## Validações

Toda skill v3 sobrepõe uma skill legada ou é exclusiva da v3 (bb-reject); nenhuma skill v3 cita o fluxo legado (branch de épico, Iniciar sprint, bb assumir, Integrar release); toda referência a um processo v3 existe.

## Alternativas e erros

Projetos com workflow.model = epic-branch continuam recebendo exatamente as skills e os processos atuais; trocar de modelo é a migração guiada, conduzida pela skill bb-migrate.

## Permissões

As skills não ampliam permissões: decisões do dono continuam registradas com bb decision, a publicação continua atrás do ambiente production e o modo autonomous continua preso ao contrato.

## Resultados

IAs que seguem o fluxo v3 sem instruções contraditórias, com o mesmo conjunto de funcionalidades da versão anterior.

## Referência da implementação

Os símbolos abaixo compõem o inventário real do módulo, incluindo auxiliares internos; não representam APIs públicas independentes.

### README.md

[Implementação revisada](https://github.com/BrunodosSantosVaz/big-bang/blob/5d6593b65706f21413a3f604648c701ae8ac1e9e/.bigbang/pipeline/process/README.md).

### board.md

[Implementação revisada](https://github.com/BrunodosSantosVaz/big-bang/blob/5d6593b65706f21413a3f604648c701ae8ac1e9e/.bigbang/pipeline/process/board.md).

### bugs.md

[Implementação revisada](https://github.com/BrunodosSantosVaz/big-bang/blob/5d6593b65706f21413a3f604648c701ae8ac1e9e/.bigbang/pipeline/process/bugs.md).

### delivery.md

[Implementação revisada](https://github.com/BrunodosSantosVaz/big-bang/blob/5d6593b65706f21413a3f604648c701ae8ac1e9e/.bigbang/pipeline/process/delivery.md).

### execution.md

[Implementação revisada](https://github.com/BrunodosSantosVaz/big-bang/blob/5d6593b65706f21413a3f604648c701ae8ac1e9e/.bigbang/pipeline/process/execution.md).

### modes.md

[Implementação revisada](https://github.com/BrunodosSantosVaz/big-bang/blob/5d6593b65706f21413a3f604648c701ae8ac1e9e/.bigbang/pipeline/process/modes.md).

### planning.md

[Implementação revisada](https://github.com/BrunodosSantosVaz/big-bang/blob/5d6593b65706f21413a3f604648c701ae8ac1e9e/.bigbang/pipeline/process/planning.md).

### sprint.md

[Implementação revisada](https://github.com/BrunodosSantosVaz/big-bang/blob/5d6593b65706f21413a3f604648c701ae8ac1e9e/.bigbang/pipeline/process/sprint.md).

### SKILL.md

[Implementação revisada](https://github.com/BrunodosSantosVaz/big-bang/blob/5d6593b65706f21413a3f604648c701ae8ac1e9e/.bigbang/pipeline/skills/bb-atualizar/SKILL.md).

### SKILL.md

[Implementação revisada](https://github.com/BrunodosSantosVaz/big-bang/blob/5d6593b65706f21413a3f604648c701ae8ac1e9e/.bigbang/pipeline/skills/bb-codar-tarefa/SKILL.md).

### SKILL.md

[Implementação revisada](https://github.com/BrunodosSantosVaz/big-bang/blob/5d6593b65706f21413a3f604648c701ae8ac1e9e/.bigbang/pipeline/skills/bb-corrigir-bug/SKILL.md).

### SKILL.md

[Implementação revisada](https://github.com/BrunodosSantosVaz/big-bang/blob/5d6593b65706f21413a3f604648c701ae8ac1e9e/.bigbang/pipeline/skills/bb-documentar-epico/SKILL.md).

### SKILL.md

[Implementação revisada](https://github.com/BrunodosSantosVaz/big-bang/blob/5d6593b65706f21413a3f604648c701ae8ac1e9e/.bigbang/pipeline/skills/bb-entregar-epico/SKILL.md).

### SKILL.md

[Implementação revisada](https://github.com/BrunodosSantosVaz/big-bang/blob/5d6593b65706f21413a3f604648c701ae8ac1e9e/.bigbang/pipeline/skills/bb-escrever-testes-aceite/SKILL.md).

### SKILL.md

[Implementação revisada](https://github.com/BrunodosSantosVaz/big-bang/blob/5d6593b65706f21413a3f604648c701ae8ac1e9e/.bigbang/pipeline/skills/bb-montar-github/SKILL.md).

### SKILL.md

[Implementação revisada](https://github.com/BrunodosSantosVaz/big-bang/blob/5d6593b65706f21413a3f604648c701ae8ac1e9e/.bigbang/pipeline/skills/bb-refinar-backlog/SKILL.md).

### SKILL.md

[Implementação revisada](https://github.com/BrunodosSantosVaz/big-bang/blob/5d6593b65706f21413a3f604648c701ae8ac1e9e/.bigbang/pipeline/skills/bb-reject/SKILL.md).

### SKILL.md

[Implementação revisada](https://github.com/BrunodosSantosVaz/big-bang/blob/5d6593b65706f21413a3f604648c701ae8ac1e9e/.bigbang/pipeline/skills/bb-rodar-sprint/SKILL.md).

### SKILL.md

[Implementação revisada](https://github.com/BrunodosSantosVaz/big-bang/blob/5d6593b65706f21413a3f604648c701ae8ac1e9e/.bigbang/pipeline/skills/bb-status/SKILL.md).

### SKILL.md

[Implementação revisada](https://github.com/BrunodosSantosVaz/big-bang/blob/5d6593b65706f21413a3f604648c701ae8ac1e9e/.bigbang/pipeline/skills/bb-triar-issue/SKILL.md).

### SKILL.md

[Implementação revisada](https://github.com/BrunodosSantosVaz/big-bang/blob/5d6593b65706f21413a3f604648c701ae8ac1e9e/.bigbang/pipeline/skills/bb-iniciar-projeto/SKILL.md).

### SKILL.md

[Implementação revisada](https://github.com/BrunodosSantosVaz/big-bang/blob/5d6593b65706f21413a3f604648c701ae8ac1e9e/.bigbang/pipeline/skills/bb-prototipar/SKILL.md).


## Cenários e rastreabilidade

- [`.bigbang/tests/test_skills_v3.py:test_every_override_has_a_legacy_skill_or_is_v3_only`](https://github.com/BrunodosSantosVaz/big-bang/blob/5d6593b65706f21413a3f604648c701ae8ac1e9e/.bigbang/tests/test_skills_v3.py)
- [`.bigbang/tests/test_skills_v3.py:test_v3_project_gets_the_v3_skills`](https://github.com/BrunodosSantosVaz/big-bang/blob/5d6593b65706f21413a3f604648c701ae8ac1e9e/.bigbang/tests/test_skills_v3.py)
- [`.bigbang/tests/test_skills_v3.py:test_legacy_project_keeps_the_current_skills`](https://github.com/BrunodosSantosVaz/big-bang/blob/5d6593b65706f21413a3f604648c701ae8ac1e9e/.bigbang/tests/test_skills_v3.py)
- [`.bigbang/tests/test_skills_v3.py:test_every_process_reference_of_the_v3_layer_exists`](https://github.com/BrunodosSantosVaz/big-bang/blob/5d6593b65706f21413a3f604648c701ae8ac1e9e/.bigbang/tests/test_skills_v3.py)
- [`.bigbang/tests/test_skills_v3.py:test_v3_agents_md_points_to_the_v3_process`](https://github.com/BrunodosSantosVaz/big-bang/blob/5d6593b65706f21413a3f604648c701ae8ac1e9e/.bigbang/tests/test_skills_v3.py)
- [`.bigbang/tests/test_skills_v3.py:test_a_bug_fix_pull_request_goes_to_develop_or_a_release_never_to_main`](https://github.com/BrunodosSantosVaz/big-bang/blob/5d6593b65706f21413a3f604648c701ae8ac1e9e/.bigbang/tests/test_skills_v3.py)
- [`.bigbang/tests/test_skills_v3.py:test_installed_foundation_instructions_agree_with_v3_branch_policy`](https://github.com/BrunodosSantosVaz/big-bang/blob/5d6593b65706f21413a3f604648c701ae8ac1e9e/.bigbang/tests/test_skills_v3.py)
- [`.bigbang/tests/test_skills_v3.py:test_installed_prototype_instructions_follow_v3_states_and_decisions`](https://github.com/BrunodosSantosVaz/big-bang/blob/5d6593b65706f21413a3f604648c701ae8ac1e9e/.bigbang/tests/test_skills_v3.py)
- [`.bigbang/tests/test_skills_v3.py:test_every_bb_command_in_the_v3_text_exists_in_the_cli`](https://github.com/BrunodosSantosVaz/big-bang/blob/5d6593b65706f21413a3f604648c701ae8ac1e9e/.bigbang/tests/test_skills_v3.py)

[Requisitos](Requisitos) · [Matriz de rastreabilidade](Rastreabilidade) · [Referência CLI](Referencia-CLI)


## Fontes rastreadas

- [`.bigbang/pipeline/process/README.md`](https://github.com/BrunodosSantosVaz/big-bang/blob/5d6593b65706f21413a3f604648c701ae8ac1e9e/.bigbang/pipeline/process/README.md)
- [`.bigbang/pipeline/process/board.md`](https://github.com/BrunodosSantosVaz/big-bang/blob/5d6593b65706f21413a3f604648c701ae8ac1e9e/.bigbang/pipeline/process/board.md)
- [`.bigbang/pipeline/process/bugs.md`](https://github.com/BrunodosSantosVaz/big-bang/blob/5d6593b65706f21413a3f604648c701ae8ac1e9e/.bigbang/pipeline/process/bugs.md)
- [`.bigbang/pipeline/process/delivery.md`](https://github.com/BrunodosSantosVaz/big-bang/blob/5d6593b65706f21413a3f604648c701ae8ac1e9e/.bigbang/pipeline/process/delivery.md)
- [`.bigbang/pipeline/process/execution.md`](https://github.com/BrunodosSantosVaz/big-bang/blob/5d6593b65706f21413a3f604648c701ae8ac1e9e/.bigbang/pipeline/process/execution.md)
- [`.bigbang/pipeline/process/modes.md`](https://github.com/BrunodosSantosVaz/big-bang/blob/5d6593b65706f21413a3f604648c701ae8ac1e9e/.bigbang/pipeline/process/modes.md)
- [`.bigbang/pipeline/process/planning.md`](https://github.com/BrunodosSantosVaz/big-bang/blob/5d6593b65706f21413a3f604648c701ae8ac1e9e/.bigbang/pipeline/process/planning.md)
- [`.bigbang/pipeline/process/sprint.md`](https://github.com/BrunodosSantosVaz/big-bang/blob/5d6593b65706f21413a3f604648c701ae8ac1e9e/.bigbang/pipeline/process/sprint.md)
- [`.bigbang/pipeline/skills/bb-atualizar/SKILL.md`](https://github.com/BrunodosSantosVaz/big-bang/blob/5d6593b65706f21413a3f604648c701ae8ac1e9e/.bigbang/pipeline/skills/bb-atualizar/SKILL.md)
- [`.bigbang/pipeline/skills/bb-codar-tarefa/SKILL.md`](https://github.com/BrunodosSantosVaz/big-bang/blob/5d6593b65706f21413a3f604648c701ae8ac1e9e/.bigbang/pipeline/skills/bb-codar-tarefa/SKILL.md)
- [`.bigbang/pipeline/skills/bb-corrigir-bug/SKILL.md`](https://github.com/BrunodosSantosVaz/big-bang/blob/5d6593b65706f21413a3f604648c701ae8ac1e9e/.bigbang/pipeline/skills/bb-corrigir-bug/SKILL.md)
- [`.bigbang/pipeline/skills/bb-documentar-epico/SKILL.md`](https://github.com/BrunodosSantosVaz/big-bang/blob/5d6593b65706f21413a3f604648c701ae8ac1e9e/.bigbang/pipeline/skills/bb-documentar-epico/SKILL.md)
- [`.bigbang/pipeline/skills/bb-entregar-epico/SKILL.md`](https://github.com/BrunodosSantosVaz/big-bang/blob/5d6593b65706f21413a3f604648c701ae8ac1e9e/.bigbang/pipeline/skills/bb-entregar-epico/SKILL.md)
- [`.bigbang/pipeline/skills/bb-escrever-testes-aceite/SKILL.md`](https://github.com/BrunodosSantosVaz/big-bang/blob/5d6593b65706f21413a3f604648c701ae8ac1e9e/.bigbang/pipeline/skills/bb-escrever-testes-aceite/SKILL.md)
- [`.bigbang/pipeline/skills/bb-montar-github/SKILL.md`](https://github.com/BrunodosSantosVaz/big-bang/blob/5d6593b65706f21413a3f604648c701ae8ac1e9e/.bigbang/pipeline/skills/bb-montar-github/SKILL.md)
- [`.bigbang/pipeline/skills/bb-refinar-backlog/SKILL.md`](https://github.com/BrunodosSantosVaz/big-bang/blob/5d6593b65706f21413a3f604648c701ae8ac1e9e/.bigbang/pipeline/skills/bb-refinar-backlog/SKILL.md)
- [`.bigbang/pipeline/skills/bb-reject/SKILL.md`](https://github.com/BrunodosSantosVaz/big-bang/blob/5d6593b65706f21413a3f604648c701ae8ac1e9e/.bigbang/pipeline/skills/bb-reject/SKILL.md)
- [`.bigbang/pipeline/skills/bb-rodar-sprint/SKILL.md`](https://github.com/BrunodosSantosVaz/big-bang/blob/5d6593b65706f21413a3f604648c701ae8ac1e9e/.bigbang/pipeline/skills/bb-rodar-sprint/SKILL.md)
- [`.bigbang/pipeline/skills/bb-status/SKILL.md`](https://github.com/BrunodosSantosVaz/big-bang/blob/5d6593b65706f21413a3f604648c701ae8ac1e9e/.bigbang/pipeline/skills/bb-status/SKILL.md)
- [`.bigbang/pipeline/skills/bb-triar-issue/SKILL.md`](https://github.com/BrunodosSantosVaz/big-bang/blob/5d6593b65706f21413a3f604648c701ae8ac1e9e/.bigbang/pipeline/skills/bb-triar-issue/SKILL.md)
- [`.bigbang/pipeline/skills/bb-iniciar-projeto/SKILL.md`](https://github.com/BrunodosSantosVaz/big-bang/blob/5d6593b65706f21413a3f604648c701ae8ac1e9e/.bigbang/pipeline/skills/bb-iniciar-projeto/SKILL.md)
- [`.bigbang/pipeline/skills/bb-prototipar/SKILL.md`](https://github.com/BrunodosSantosVaz/big-bang/blob/5d6593b65706f21413a3f604648c701ae8ac1e9e/.bigbang/pipeline/skills/bb-prototipar/SKILL.md)

## Fundação e protótipo instalados na v3

As sobreposições incluem iniciar projeto e prototipar: a Fundação usa type:foundation e foundation/<n>-<slug> para develop, compatíveis com a política real de branches. Instalação em main segue um PR maintenance separado, sem mudança do artefato. O protótipo exige prototype:required e approved:refinement; após a decisão explícita de protótipo e os critérios, volta a Ready para seleção. Projetos epic-branch recebem as skills legadas completas.
