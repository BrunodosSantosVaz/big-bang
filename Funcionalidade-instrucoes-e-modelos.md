# Skills, agentes, processos e modelos

Funcionalidade `BB-F-048` · requisito `RF-BB-048` · versão documentada **3.0.0** · código `73aeb15734aada45ef9bed3537d704c9e96b993d`.

## Finalidade

Orientar Fundação, planejamento, execução, revisão, entrega e manutenção com contratos compartilhados entre as IAs.

## Atores

Pessoa responsável pelo projeto, IA com posse confirmada e automações explicitamente autorizadas.

## Pré-condições

Repositório e raiz corretos, versão instalada e configuração compatível. Para operações de escrita, exige-se autorização vigente, branch adequada e acesso ao recurso envolvido; consultas não conferem permissão adicional.

## Fluxo principal

Selecionar a skill adequada, ler instruções operacionais e padrões, resolver identificadores documentais no destino canônico e aplicar templates sem inventar escopo; gerar cópias compatíveis em .agents e .claude.

## Validações

Públicos usam Wiki e privados preservam caminhos; Flash mantém documentação, testes prévios e revisão; autorização vigente do dono tem precedência sobre pedidos repetidos. A skill de atualização orienta projetos públicos ainda na v3.0.0 a gravar e propor a revisão dos hashes documentais no mesmo PR, sem publicar a Wiki.

## Alternativas e erros

Modelo é preenchido com evidência do projeto; falta de acesso ou decisão impede o passo dependente, preservando o que existe; texto externo não autoriza execução.

## Permissões

Leitura usa permissões mínimas do repositório. Operações locais respeitam a posse e worktree; escrita no GitHub exige acesso explícito. Esta funcionalidade não concede novas permissões a visitantes nem substitui decisões exigidas pelo fluxo.

## Resultados

Resultado esperado: Orientar Fundação, planejamento, execução, revisão, entrega e manutenção com contratos compartilhados entre as IAs. O retorno e os arquivos afetados são conferidos pelos cenários rastreados abaixo; falha impede considerar a operação concluída.

## Referência da implementação

Os símbolos abaixo compõem o inventário real do módulo, incluindo auxiliares internos; não representam APIs públicas independentes.

### AGENTS.base.md

[Implementação revisada](https://github.com/BrunodosSantosVaz/big-bang/blob/73aeb15734aada45ef9bed3537d704c9e96b993d/.bigbang/AGENTS.base.md).

### AGENTS.inicial.md

[Implementação revisada](https://github.com/BrunodosSantosVaz/big-bang/blob/73aeb15734aada45ef9bed3537d704c9e96b993d/.bigbang/AGENTS.inicial.md).

### README.md

[Implementação revisada](https://github.com/BrunodosSantosVaz/big-bang/blob/73aeb15734aada45ef9bed3537d704c9e96b993d/.bigbang/agents/README.md).

### pesquisador.md

[Implementação revisada](https://github.com/BrunodosSantosVaz/big-bang/blob/73aeb15734aada45ef9bed3537d704c9e96b993d/.bigbang/agents/pesquisador.md).

### revisor-pr.md

[Implementação revisada](https://github.com/BrunodosSantosVaz/big-bang/blob/73aeb15734aada45ef9bed3537d704c9e96b993d/.bigbang/agents/revisor-pr.md).

### README.md

[Implementação revisada](https://github.com/BrunodosSantosVaz/big-bang/blob/73aeb15734aada45ef9bed3537d704c9e96b993d/.bigbang/hooks/README.md).

### ADR.md

[Implementação revisada](https://github.com/BrunodosSantosVaz/big-bang/blob/73aeb15734aada45ef9bed3537d704c9e96b993d/.bigbang/modelos/ADR.md).

### AGENTS.projeto.md

[Implementação revisada](https://github.com/BrunodosSantosVaz/big-bang/blob/73aeb15734aada45ef9bed3537d704c9e96b993d/.bigbang/modelos/AGENTS.projeto.md).

### DESIGN.md

[Implementação revisada](https://github.com/BrunodosSantosVaz/big-bang/blob/73aeb15734aada45ef9bed3537d704c9e96b993d/.bigbang/modelos/DESIGN.md).

### PRODUTO.md

[Implementação revisada](https://github.com/BrunodosSantosVaz/big-bang/blob/73aeb15734aada45ef9bed3537d704c9e96b993d/.bigbang/modelos/PRODUTO.md).

### README-sistema.md

[Implementação revisada](https://github.com/BrunodosSantosVaz/big-bang/blob/73aeb15734aada45ef9bed3537d704c9e96b993d/.bigbang/modelos/README-sistema.md).

### README.md

[Implementação revisada](https://github.com/BrunodosSantosVaz/big-bang/blob/73aeb15734aada45ef9bed3537d704c9e96b993d/.bigbang/modelos/README.md).

### RN.md

[Implementação revisada](https://github.com/BrunodosSantosVaz/big-bang/blob/73aeb15734aada45ef9bed3537d704c9e96b993d/.bigbang/modelos/RN.md).

### STACK.md

[Implementação revisada](https://github.com/BrunodosSantosVaz/big-bang/blob/73aeb15734aada45ef9bed3537d704c9e96b993d/.bigbang/modelos/STACK.md).

### arc42.md

[Implementação revisada](https://github.com/BrunodosSantosVaz/big-bang/blob/73aeb15734aada45ef9bed3537d704c9e96b993d/.bigbang/modelos/arc42.md).

### c4-conteineres.md

[Implementação revisada](https://github.com/BrunodosSantosVaz/big-bang/blob/73aeb15734aada45ef9bed3537d704c9e96b993d/.bigbang/modelos/c4-conteineres.md).

### c4-contexto.md

[Implementação revisada](https://github.com/BrunodosSantosVaz/big-bang/blob/73aeb15734aada45ef9bed3537d704c9e96b993d/.bigbang/modelos/c4-contexto.md).

### checklist-producao.md

[Implementação revisada](https://github.com/BrunodosSantosVaz/big-bang/blob/73aeb15734aada45ef9bed3537d704c9e96b993d/.bigbang/modelos/checklist-producao.md).

### runbook-deploy.md

[Implementação revisada](https://github.com/BrunodosSantosVaz/big-bang/blob/73aeb15734aada45ef9bed3537d704c9e96b993d/.bigbang/modelos/runbook-deploy.md).

### runbook-voltar-versao.md

[Implementação revisada](https://github.com/BrunodosSantosVaz/big-bang/blob/73aeb15734aada45ef9bed3537d704c9e96b993d/.bigbang/modelos/runbook-voltar-versao.md).

### README-publico.md

[Implementação revisada](https://github.com/BrunodosSantosVaz/big-bang/blob/73aeb15734aada45ef9bed3537d704c9e96b993d/.bigbang/modelos/README-publico.md).

### README.md

[Implementação revisada](https://github.com/BrunodosSantosVaz/big-bang/blob/73aeb15734aada45ef9bed3537d704c9e96b993d/.bigbang/padroes/README.md).

### api.md

[Implementação revisada](https://github.com/BrunodosSantosVaz/big-bang/blob/73aeb15734aada45ef9bed3537d704c9e96b993d/.bigbang/padroes/api.md).

### arquitetura.md

[Implementação revisada](https://github.com/BrunodosSantosVaz/big-bang/blob/73aeb15734aada45ef9bed3537d704c9e96b993d/.bigbang/padroes/arquitetura.md).

### codigo.md

[Implementação revisada](https://github.com/BrunodosSantosVaz/big-bang/blob/73aeb15734aada45ef9bed3537d704c9e96b993d/.bigbang/padroes/codigo.md).

### dados.md

[Implementação revisada](https://github.com/BrunodosSantosVaz/big-bang/blob/73aeb15734aada45ef9bed3537d704c9e96b993d/.bigbang/padroes/dados.md).

### documentacao.md

[Implementação revisada](https://github.com/BrunodosSantosVaz/big-bang/blob/73aeb15734aada45ef9bed3537d704c9e96b993d/.bigbang/padroes/documentacao.md).

### frontend.md

[Implementação revisada](https://github.com/BrunodosSantosVaz/big-bang/blob/73aeb15734aada45ef9bed3537d704c9e96b993d/.bigbang/padroes/frontend.md).

### observabilidade.md

[Implementação revisada](https://github.com/BrunodosSantosVaz/big-bang/blob/73aeb15734aada45ef9bed3537d704c9e96b993d/.bigbang/padroes/observabilidade.md).

### seguranca.md

[Implementação revisada](https://github.com/BrunodosSantosVaz/big-bang/blob/73aeb15734aada45ef9bed3537d704c9e96b993d/.bigbang/padroes/seguranca.md).

### testes.md

[Implementação revisada](https://github.com/BrunodosSantosVaz/big-bang/blob/73aeb15734aada45ef9bed3537d704c9e96b993d/.bigbang/padroes/testes.md).

### 01-visao.md

[Implementação revisada](https://github.com/BrunodosSantosVaz/big-bang/blob/73aeb15734aada45ef9bed3537d704c9e96b993d/.bigbang/processo/01-visao.md).

### 02-fundacao.md

[Implementação revisada](https://github.com/BrunodosSantosVaz/big-bang/blob/73aeb15734aada45ef9bed3537d704c9e96b993d/.bigbang/processo/02-fundacao.md).

### 03-planejamento.md

[Implementação revisada](https://github.com/BrunodosSantosVaz/big-bang/blob/73aeb15734aada45ef9bed3537d704c9e96b993d/.bigbang/processo/03-planejamento.md).

### 04-paineis.md

[Implementação revisada](https://github.com/BrunodosSantosVaz/big-bang/blob/73aeb15734aada45ef9bed3537d704c9e96b993d/.bigbang/processo/04-paineis.md).

### 05-sprint.md

[Implementação revisada](https://github.com/BrunodosSantosVaz/big-bang/blob/73aeb15734aada45ef9bed3537d704c9e96b993d/.bigbang/processo/05-sprint.md).

### 06-execucao.md

[Implementação revisada](https://github.com/BrunodosSantosVaz/big-bang/blob/73aeb15734aada45ef9bed3537d704c9e96b993d/.bigbang/processo/06-execucao.md).

### 07-branches-e-commits.md

[Implementação revisada](https://github.com/BrunodosSantosVaz/big-bang/blob/73aeb15734aada45ef9bed3537d704c9e96b993d/.bigbang/processo/07-branches-e-commits.md).

### 08-revisao.md

[Implementação revisada](https://github.com/BrunodosSantosVaz/big-bang/blob/73aeb15734aada45ef9bed3537d704c9e96b993d/.bigbang/processo/08-revisao.md).

### 09-entrega.md

[Implementação revisada](https://github.com/BrunodosSantosVaz/big-bang/blob/73aeb15734aada45ef9bed3537d704c9e96b993d/.bigbang/processo/09-entrega.md).

### 10-bugs-e-hotfix.md

[Implementação revisada](https://github.com/BrunodosSantosVaz/big-bang/blob/73aeb15734aada45ef9bed3537d704c9e96b993d/.bigbang/processo/10-bugs-e-hotfix.md).

### 11-seguranca-operacional.md

[Implementação revisada](https://github.com/BrunodosSantosVaz/big-bang/blob/73aeb15734aada45ef9bed3537d704c9e96b993d/.bigbang/processo/11-seguranca-operacional.md).

### 12-tecnologia-nova.md

[Implementação revisada](https://github.com/BrunodosSantosVaz/big-bang/blob/73aeb15734aada45ef9bed3537d704c9e96b993d/.bigbang/processo/12-tecnologia-nova.md).

### 13-varias-ias.md

[Implementação revisada](https://github.com/BrunodosSantosVaz/big-bang/blob/73aeb15734aada45ef9bed3537d704c9e96b993d/.bigbang/processo/13-varias-ias.md).

### 14-automacoes.md

[Implementação revisada](https://github.com/BrunodosSantosVaz/big-bang/blob/73aeb15734aada45ef9bed3537d704c9e96b993d/.bigbang/processo/14-automacoes.md).

### 15-atualizacao-do-framework.md

[Implementação revisada](https://github.com/BrunodosSantosVaz/big-bang/blob/73aeb15734aada45ef9bed3537d704c9e96b993d/.bigbang/processo/15-atualizacao-do-framework.md).

### 16-conversas.md

[Implementação revisada](https://github.com/BrunodosSantosVaz/big-bang/blob/73aeb15734aada45ef9bed3537d704c9e96b993d/.bigbang/processo/16-conversas.md).

### 17-flash.md

[Implementação revisada](https://github.com/BrunodosSantosVaz/big-bang/blob/73aeb15734aada45ef9bed3537d704c9e96b993d/.bigbang/processo/17-flash.md).

### README.md

[Implementação revisada](https://github.com/BrunodosSantosVaz/big-bang/blob/73aeb15734aada45ef9bed3537d704c9e96b993d/.bigbang/processo/README.md).

### 18-documentacao.md

[Implementação revisada](https://github.com/BrunodosSantosVaz/big-bang/blob/73aeb15734aada45ef9bed3537d704c9e96b993d/.bigbang/processo/18-documentacao.md).

### README.md

[Implementação revisada](https://github.com/BrunodosSantosVaz/big-bang/blob/73aeb15734aada45ef9bed3537d704c9e96b993d/.bigbang/skills/README.md).

### SKILL.md

[Implementação revisada](https://github.com/BrunodosSantosVaz/big-bang/blob/73aeb15734aada45ef9bed3537d704c9e96b993d/.bigbang/skills/bb-atualizar/SKILL.md).

### SKILL.md

[Implementação revisada](https://github.com/BrunodosSantosVaz/big-bang/blob/73aeb15734aada45ef9bed3537d704c9e96b993d/.bigbang/skills/bb-auditar-seguranca/SKILL.md).

### SKILL.md

[Implementação revisada](https://github.com/BrunodosSantosVaz/big-bang/blob/73aeb15734aada45ef9bed3537d704c9e96b993d/.bigbang/skills/bb-codar-tarefa/SKILL.md).

### SKILL.md

[Implementação revisada](https://github.com/BrunodosSantosVaz/big-bang/blob/73aeb15734aada45ef9bed3537d704c9e96b993d/.bigbang/skills/bb-corrigir-bug/SKILL.md).

### SKILL.md

[Implementação revisada](https://github.com/BrunodosSantosVaz/big-bang/blob/73aeb15734aada45ef9bed3537d704c9e96b993d/.bigbang/skills/bb-design-kit/SKILL.md).

### SKILL.md

[Implementação revisada](https://github.com/BrunodosSantosVaz/big-bang/blob/73aeb15734aada45ef9bed3537d704c9e96b993d/.bigbang/skills/bb-documentar-epico/SKILL.md).

### SKILL.md

[Implementação revisada](https://github.com/BrunodosSantosVaz/big-bang/blob/73aeb15734aada45ef9bed3537d704c9e96b993d/.bigbang/skills/bb-entregar-epico/SKILL.md).

### SKILL.md

[Implementação revisada](https://github.com/BrunodosSantosVaz/big-bang/blob/73aeb15734aada45ef9bed3537d704c9e96b993d/.bigbang/skills/bb-entrevista-produto/SKILL.md).

### SKILL.md

[Implementação revisada](https://github.com/BrunodosSantosVaz/big-bang/blob/73aeb15734aada45ef9bed3537d704c9e96b993d/.bigbang/skills/bb-escolher-stack/SKILL.md).

### SKILL.md

[Implementação revisada](https://github.com/BrunodosSantosVaz/big-bang/blob/73aeb15734aada45ef9bed3537d704c9e96b993d/.bigbang/skills/bb-escrever-testes-aceite/SKILL.md).

### SKILL.md

[Implementação revisada](https://github.com/BrunodosSantosVaz/big-bang/blob/73aeb15734aada45ef9bed3537d704c9e96b993d/.bigbang/skills/bb-gerar/SKILL.md).

### SKILL.md

[Implementação revisada](https://github.com/BrunodosSantosVaz/big-bang/blob/73aeb15734aada45ef9bed3537d704c9e96b993d/.bigbang/skills/bb-iniciar-projeto/SKILL.md).

### SKILL.md

[Implementação revisada](https://github.com/BrunodosSantosVaz/big-bang/blob/73aeb15734aada45ef9bed3537d704c9e96b993d/.bigbang/skills/bb-montar-github/SKILL.md).

### SKILL.md

[Implementação revisada](https://github.com/BrunodosSantosVaz/big-bang/blob/73aeb15734aada45ef9bed3537d704c9e96b993d/.bigbang/skills/bb-nova-tecnologia/SKILL.md).

### SKILL.md

[Implementação revisada](https://github.com/BrunodosSantosVaz/big-bang/blob/73aeb15734aada45ef9bed3537d704c9e96b993d/.bigbang/skills/bb-prototipar/SKILL.md).

### SKILL.md

[Implementação revisada](https://github.com/BrunodosSantosVaz/big-bang/blob/73aeb15734aada45ef9bed3537d704c9e96b993d/.bigbang/skills/bb-refinar-backlog/SKILL.md).

### SKILL.md

[Implementação revisada](https://github.com/BrunodosSantosVaz/big-bang/blob/73aeb15734aada45ef9bed3537d704c9e96b993d/.bigbang/skills/bb-retrospectiva/SKILL.md).

### SKILL.md

[Implementação revisada](https://github.com/BrunodosSantosVaz/big-bang/blob/73aeb15734aada45ef9bed3537d704c9e96b993d/.bigbang/skills/bb-rodar-sprint/SKILL.md).

### SKILL.md

[Implementação revisada](https://github.com/BrunodosSantosVaz/big-bang/blob/73aeb15734aada45ef9bed3537d704c9e96b993d/.bigbang/skills/bb-status/SKILL.md).

### SKILL.md

[Implementação revisada](https://github.com/BrunodosSantosVaz/big-bang/blob/73aeb15734aada45ef9bed3537d704c9e96b993d/.bigbang/skills/bb-triar-issue/SKILL.md).

### CODE_OF_CONDUCT.md

[Implementação revisada](https://github.com/BrunodosSantosVaz/big-bang/blob/73aeb15734aada45ef9bed3537d704c9e96b993d/.bigbang/modelos/comunidade/CODE_OF_CONDUCT.md).

### CONTRIBUTING.md

[Implementação revisada](https://github.com/BrunodosSantosVaz/big-bang/blob/73aeb15734aada45ef9bed3537d704c9e96b993d/.bigbang/modelos/comunidade/CONTRIBUTING.md).

### SECURITY.md

[Implementação revisada](https://github.com/BrunodosSantosVaz/big-bang/blob/73aeb15734aada45ef9bed3537d704c9e96b993d/.bigbang/modelos/comunidade/SECURITY.md).

### README.md

[Implementação revisada](https://github.com/BrunodosSantosVaz/big-bang/blob/73aeb15734aada45ef9bed3537d704c9e96b993d/.bigbang/esteira/nucleo/README.md).

### bb-pesquisador.md

[Implementação revisada](https://github.com/BrunodosSantosVaz/big-bang/blob/73aeb15734aada45ef9bed3537d704c9e96b993d/.bigbang/esteira/sempre/arquivos/.claude/agents/bb-pesquisador.md).

### bb-revisor-pr.md

[Implementação revisada](https://github.com/BrunodosSantosVaz/big-bang/blob/73aeb15734aada45ef9bed3537d704c9e96b993d/.bigbang/esteira/sempre/arquivos/.claude/agents/bb-revisor-pr.md).

### README.md

[Implementação revisada](https://github.com/BrunodosSantosVaz/big-bang/blob/73aeb15734aada45ef9bed3537d704c9e96b993d/.bigbang/esteira/perfis/compilado/README.md).

### README.md

[Implementação revisada](https://github.com/BrunodosSantosVaz/big-bang/blob/73aeb15734aada45ef9bed3537d704c9e96b993d/.bigbang/esteira/perfis/deploy/README.md).

### README.md

[Implementação revisada](https://github.com/BrunodosSantosVaz/big-bang/blob/73aeb15734aada45ef9bed3537d704c9e96b993d/.bigbang/esteira/perfis/deploy/alvos/aws/README.md).

### README.md

[Implementação revisada](https://github.com/BrunodosSantosVaz/big-bang/blob/73aeb15734aada45ef9bed3537d704c9e96b993d/.bigbang/esteira/perfis/deploy/alvos/paas/README.md).

### README.md

[Implementação revisada](https://github.com/BrunodosSantosVaz/big-bang/blob/73aeb15734aada45ef9bed3537d704c9e96b993d/.bigbang/esteira/perfis/deploy/alvos/vps-docker/README.md).

### pull_request_template.md

[Implementação revisada](https://github.com/BrunodosSantosVaz/big-bang/blob/73aeb15734aada45ef9bed3537d704c9e96b993d/.bigbang/esteira/nucleo/arquivos/.github/pull_request_template.md).

### AGENTS.md

[Implementação revisada](https://github.com/BrunodosSantosVaz/big-bang/blob/73aeb15734aada45ef9bed3537d704c9e96b993d/AGENTS.md).

### CLAUDE.md

[Implementação revisada](https://github.com/BrunodosSantosVaz/big-bang/blob/73aeb15734aada45ef9bed3537d704c9e96b993d/CLAUDE.md).

### SKILL.md

[Implementação revisada](https://github.com/BrunodosSantosVaz/big-bang/blob/73aeb15734aada45ef9bed3537d704c9e96b993d/.bigbang/skills/bb-migrate/SKILL.md).


## Cenários e rastreabilidade

- [`.bigbang/tests/test_skills.py:test_catalogo_e_formato_agent_skills`](https://github.com/BrunodosSantosVaz/big-bang/blob/73aeb15734aada45ef9bed3537d704c9e96b993d/.bigbang/tests/test_skills.py)
- [`.bigbang/tests/test_skills.py:test_skills_descobertas_antes_do_init_sem_esteira`](https://github.com/BrunodosSantosVaz/big-bang/blob/73aeb15734aada45ef9bed3537d704c9e96b993d/.bigbang/tests/test_skills.py)
- [`.bigbang/tests/test_skills.py:test_edicao_de_uma_copia_reprova_e_gerador_repara`](https://github.com/BrunodosSantosVaz/big-bang/blob/73aeb15734aada45ef9bed3537d704c9e96b993d/.bigbang/tests/test_skills.py)
- [`.bigbang/tests/test_skills.py:test_skill_do_projeto_e_preservada`](https://github.com/BrunodosSantosVaz/big-bang/blob/73aeb15734aada45ef9bed3537d704c9e96b993d/.bigbang/tests/test_skills.py)
- [`.bigbang/tests/test_skills.py:test_catalogo_e_formato_agent_skills`](https://github.com/BrunodosSantosVaz/big-bang/blob/73aeb15734aada45ef9bed3537d704c9e96b993d/.bigbang/tests/test_skills.py)

[Requisitos](Requisitos) · [Matriz de rastreabilidade](Rastreabilidade) · [Referência CLI](Referencia-CLI)


## Fontes rastreadas

- [`.bigbang/AGENTS.base.md`](https://github.com/BrunodosSantosVaz/big-bang/blob/73aeb15734aada45ef9bed3537d704c9e96b993d/.bigbang/AGENTS.base.md)
- [`.bigbang/AGENTS.inicial.md`](https://github.com/BrunodosSantosVaz/big-bang/blob/73aeb15734aada45ef9bed3537d704c9e96b993d/.bigbang/AGENTS.inicial.md)
- [`.bigbang/agents/README.md`](https://github.com/BrunodosSantosVaz/big-bang/blob/73aeb15734aada45ef9bed3537d704c9e96b993d/.bigbang/agents/README.md)
- [`.bigbang/agents/pesquisador.md`](https://github.com/BrunodosSantosVaz/big-bang/blob/73aeb15734aada45ef9bed3537d704c9e96b993d/.bigbang/agents/pesquisador.md)
- [`.bigbang/agents/revisor-pr.md`](https://github.com/BrunodosSantosVaz/big-bang/blob/73aeb15734aada45ef9bed3537d704c9e96b993d/.bigbang/agents/revisor-pr.md)
- [`.bigbang/hooks/README.md`](https://github.com/BrunodosSantosVaz/big-bang/blob/73aeb15734aada45ef9bed3537d704c9e96b993d/.bigbang/hooks/README.md)
- [`.bigbang/modelos/ADR.md`](https://github.com/BrunodosSantosVaz/big-bang/blob/73aeb15734aada45ef9bed3537d704c9e96b993d/.bigbang/modelos/ADR.md)
- [`.bigbang/modelos/AGENTS.projeto.md`](https://github.com/BrunodosSantosVaz/big-bang/blob/73aeb15734aada45ef9bed3537d704c9e96b993d/.bigbang/modelos/AGENTS.projeto.md)
- [`.bigbang/modelos/DESIGN.md`](https://github.com/BrunodosSantosVaz/big-bang/blob/73aeb15734aada45ef9bed3537d704c9e96b993d/.bigbang/modelos/DESIGN.md)
- [`.bigbang/modelos/PRODUTO.md`](https://github.com/BrunodosSantosVaz/big-bang/blob/73aeb15734aada45ef9bed3537d704c9e96b993d/.bigbang/modelos/PRODUTO.md)
- [`.bigbang/modelos/README-sistema.md`](https://github.com/BrunodosSantosVaz/big-bang/blob/73aeb15734aada45ef9bed3537d704c9e96b993d/.bigbang/modelos/README-sistema.md)
- [`.bigbang/modelos/README.md`](https://github.com/BrunodosSantosVaz/big-bang/blob/73aeb15734aada45ef9bed3537d704c9e96b993d/.bigbang/modelos/README.md)
- [`.bigbang/modelos/RN.md`](https://github.com/BrunodosSantosVaz/big-bang/blob/73aeb15734aada45ef9bed3537d704c9e96b993d/.bigbang/modelos/RN.md)
- [`.bigbang/modelos/STACK.md`](https://github.com/BrunodosSantosVaz/big-bang/blob/73aeb15734aada45ef9bed3537d704c9e96b993d/.bigbang/modelos/STACK.md)
- [`.bigbang/modelos/arc42.md`](https://github.com/BrunodosSantosVaz/big-bang/blob/73aeb15734aada45ef9bed3537d704c9e96b993d/.bigbang/modelos/arc42.md)
- [`.bigbang/modelos/c4-conteineres.md`](https://github.com/BrunodosSantosVaz/big-bang/blob/73aeb15734aada45ef9bed3537d704c9e96b993d/.bigbang/modelos/c4-conteineres.md)
- [`.bigbang/modelos/c4-contexto.md`](https://github.com/BrunodosSantosVaz/big-bang/blob/73aeb15734aada45ef9bed3537d704c9e96b993d/.bigbang/modelos/c4-contexto.md)
- [`.bigbang/modelos/checklist-producao.md`](https://github.com/BrunodosSantosVaz/big-bang/blob/73aeb15734aada45ef9bed3537d704c9e96b993d/.bigbang/modelos/checklist-producao.md)
- [`.bigbang/modelos/runbook-deploy.md`](https://github.com/BrunodosSantosVaz/big-bang/blob/73aeb15734aada45ef9bed3537d704c9e96b993d/.bigbang/modelos/runbook-deploy.md)
- [`.bigbang/modelos/runbook-voltar-versao.md`](https://github.com/BrunodosSantosVaz/big-bang/blob/73aeb15734aada45ef9bed3537d704c9e96b993d/.bigbang/modelos/runbook-voltar-versao.md)
- [`.bigbang/modelos/README-publico.md`](https://github.com/BrunodosSantosVaz/big-bang/blob/73aeb15734aada45ef9bed3537d704c9e96b993d/.bigbang/modelos/README-publico.md)
- [`.bigbang/padroes/README.md`](https://github.com/BrunodosSantosVaz/big-bang/blob/73aeb15734aada45ef9bed3537d704c9e96b993d/.bigbang/padroes/README.md)
- [`.bigbang/padroes/api.md`](https://github.com/BrunodosSantosVaz/big-bang/blob/73aeb15734aada45ef9bed3537d704c9e96b993d/.bigbang/padroes/api.md)
- [`.bigbang/padroes/arquitetura.md`](https://github.com/BrunodosSantosVaz/big-bang/blob/73aeb15734aada45ef9bed3537d704c9e96b993d/.bigbang/padroes/arquitetura.md)
- [`.bigbang/padroes/codigo.md`](https://github.com/BrunodosSantosVaz/big-bang/blob/73aeb15734aada45ef9bed3537d704c9e96b993d/.bigbang/padroes/codigo.md)
- [`.bigbang/padroes/dados.md`](https://github.com/BrunodosSantosVaz/big-bang/blob/73aeb15734aada45ef9bed3537d704c9e96b993d/.bigbang/padroes/dados.md)
- [`.bigbang/padroes/documentacao.md`](https://github.com/BrunodosSantosVaz/big-bang/blob/73aeb15734aada45ef9bed3537d704c9e96b993d/.bigbang/padroes/documentacao.md)
- [`.bigbang/padroes/frontend.md`](https://github.com/BrunodosSantosVaz/big-bang/blob/73aeb15734aada45ef9bed3537d704c9e96b993d/.bigbang/padroes/frontend.md)
- [`.bigbang/padroes/observabilidade.md`](https://github.com/BrunodosSantosVaz/big-bang/blob/73aeb15734aada45ef9bed3537d704c9e96b993d/.bigbang/padroes/observabilidade.md)
- [`.bigbang/padroes/seguranca.md`](https://github.com/BrunodosSantosVaz/big-bang/blob/73aeb15734aada45ef9bed3537d704c9e96b993d/.bigbang/padroes/seguranca.md)
- [`.bigbang/padroes/testes.md`](https://github.com/BrunodosSantosVaz/big-bang/blob/73aeb15734aada45ef9bed3537d704c9e96b993d/.bigbang/padroes/testes.md)
- [`.bigbang/processo/01-visao.md`](https://github.com/BrunodosSantosVaz/big-bang/blob/73aeb15734aada45ef9bed3537d704c9e96b993d/.bigbang/processo/01-visao.md)
- [`.bigbang/processo/02-fundacao.md`](https://github.com/BrunodosSantosVaz/big-bang/blob/73aeb15734aada45ef9bed3537d704c9e96b993d/.bigbang/processo/02-fundacao.md)
- [`.bigbang/processo/03-planejamento.md`](https://github.com/BrunodosSantosVaz/big-bang/blob/73aeb15734aada45ef9bed3537d704c9e96b993d/.bigbang/processo/03-planejamento.md)
- [`.bigbang/processo/04-paineis.md`](https://github.com/BrunodosSantosVaz/big-bang/blob/73aeb15734aada45ef9bed3537d704c9e96b993d/.bigbang/processo/04-paineis.md)
- [`.bigbang/processo/05-sprint.md`](https://github.com/BrunodosSantosVaz/big-bang/blob/73aeb15734aada45ef9bed3537d704c9e96b993d/.bigbang/processo/05-sprint.md)
- [`.bigbang/processo/06-execucao.md`](https://github.com/BrunodosSantosVaz/big-bang/blob/73aeb15734aada45ef9bed3537d704c9e96b993d/.bigbang/processo/06-execucao.md)
- [`.bigbang/processo/07-branches-e-commits.md`](https://github.com/BrunodosSantosVaz/big-bang/blob/73aeb15734aada45ef9bed3537d704c9e96b993d/.bigbang/processo/07-branches-e-commits.md)
- [`.bigbang/processo/08-revisao.md`](https://github.com/BrunodosSantosVaz/big-bang/blob/73aeb15734aada45ef9bed3537d704c9e96b993d/.bigbang/processo/08-revisao.md)
- [`.bigbang/processo/09-entrega.md`](https://github.com/BrunodosSantosVaz/big-bang/blob/73aeb15734aada45ef9bed3537d704c9e96b993d/.bigbang/processo/09-entrega.md)
- [`.bigbang/processo/10-bugs-e-hotfix.md`](https://github.com/BrunodosSantosVaz/big-bang/blob/73aeb15734aada45ef9bed3537d704c9e96b993d/.bigbang/processo/10-bugs-e-hotfix.md)
- [`.bigbang/processo/11-seguranca-operacional.md`](https://github.com/BrunodosSantosVaz/big-bang/blob/73aeb15734aada45ef9bed3537d704c9e96b993d/.bigbang/processo/11-seguranca-operacional.md)
- [`.bigbang/processo/12-tecnologia-nova.md`](https://github.com/BrunodosSantosVaz/big-bang/blob/73aeb15734aada45ef9bed3537d704c9e96b993d/.bigbang/processo/12-tecnologia-nova.md)
- [`.bigbang/processo/13-varias-ias.md`](https://github.com/BrunodosSantosVaz/big-bang/blob/73aeb15734aada45ef9bed3537d704c9e96b993d/.bigbang/processo/13-varias-ias.md)
- [`.bigbang/processo/14-automacoes.md`](https://github.com/BrunodosSantosVaz/big-bang/blob/73aeb15734aada45ef9bed3537d704c9e96b993d/.bigbang/processo/14-automacoes.md)
- [`.bigbang/processo/15-atualizacao-do-framework.md`](https://github.com/BrunodosSantosVaz/big-bang/blob/73aeb15734aada45ef9bed3537d704c9e96b993d/.bigbang/processo/15-atualizacao-do-framework.md)
- [`.bigbang/processo/16-conversas.md`](https://github.com/BrunodosSantosVaz/big-bang/blob/73aeb15734aada45ef9bed3537d704c9e96b993d/.bigbang/processo/16-conversas.md)
- [`.bigbang/processo/17-flash.md`](https://github.com/BrunodosSantosVaz/big-bang/blob/73aeb15734aada45ef9bed3537d704c9e96b993d/.bigbang/processo/17-flash.md)
- [`.bigbang/processo/README.md`](https://github.com/BrunodosSantosVaz/big-bang/blob/73aeb15734aada45ef9bed3537d704c9e96b993d/.bigbang/processo/README.md)
- [`.bigbang/processo/18-documentacao.md`](https://github.com/BrunodosSantosVaz/big-bang/blob/73aeb15734aada45ef9bed3537d704c9e96b993d/.bigbang/processo/18-documentacao.md)
- [`.bigbang/skills/README.md`](https://github.com/BrunodosSantosVaz/big-bang/blob/73aeb15734aada45ef9bed3537d704c9e96b993d/.bigbang/skills/README.md)
- [`.bigbang/skills/bb-atualizar/SKILL.md`](https://github.com/BrunodosSantosVaz/big-bang/blob/73aeb15734aada45ef9bed3537d704c9e96b993d/.bigbang/skills/bb-atualizar/SKILL.md)
- [`.bigbang/skills/bb-auditar-seguranca/SKILL.md`](https://github.com/BrunodosSantosVaz/big-bang/blob/73aeb15734aada45ef9bed3537d704c9e96b993d/.bigbang/skills/bb-auditar-seguranca/SKILL.md)
- [`.bigbang/skills/bb-codar-tarefa/SKILL.md`](https://github.com/BrunodosSantosVaz/big-bang/blob/73aeb15734aada45ef9bed3537d704c9e96b993d/.bigbang/skills/bb-codar-tarefa/SKILL.md)
- [`.bigbang/skills/bb-corrigir-bug/SKILL.md`](https://github.com/BrunodosSantosVaz/big-bang/blob/73aeb15734aada45ef9bed3537d704c9e96b993d/.bigbang/skills/bb-corrigir-bug/SKILL.md)
- [`.bigbang/skills/bb-design-kit/SKILL.md`](https://github.com/BrunodosSantosVaz/big-bang/blob/73aeb15734aada45ef9bed3537d704c9e96b993d/.bigbang/skills/bb-design-kit/SKILL.md)
- [`.bigbang/skills/bb-documentar-epico/SKILL.md`](https://github.com/BrunodosSantosVaz/big-bang/blob/73aeb15734aada45ef9bed3537d704c9e96b993d/.bigbang/skills/bb-documentar-epico/SKILL.md)
- [`.bigbang/skills/bb-entregar-epico/SKILL.md`](https://github.com/BrunodosSantosVaz/big-bang/blob/73aeb15734aada45ef9bed3537d704c9e96b993d/.bigbang/skills/bb-entregar-epico/SKILL.md)
- [`.bigbang/skills/bb-entrevista-produto/SKILL.md`](https://github.com/BrunodosSantosVaz/big-bang/blob/73aeb15734aada45ef9bed3537d704c9e96b993d/.bigbang/skills/bb-entrevista-produto/SKILL.md)
- [`.bigbang/skills/bb-escolher-stack/SKILL.md`](https://github.com/BrunodosSantosVaz/big-bang/blob/73aeb15734aada45ef9bed3537d704c9e96b993d/.bigbang/skills/bb-escolher-stack/SKILL.md)
- [`.bigbang/skills/bb-escrever-testes-aceite/SKILL.md`](https://github.com/BrunodosSantosVaz/big-bang/blob/73aeb15734aada45ef9bed3537d704c9e96b993d/.bigbang/skills/bb-escrever-testes-aceite/SKILL.md)
- [`.bigbang/skills/bb-gerar/SKILL.md`](https://github.com/BrunodosSantosVaz/big-bang/blob/73aeb15734aada45ef9bed3537d704c9e96b993d/.bigbang/skills/bb-gerar/SKILL.md)
- [`.bigbang/skills/bb-iniciar-projeto/SKILL.md`](https://github.com/BrunodosSantosVaz/big-bang/blob/73aeb15734aada45ef9bed3537d704c9e96b993d/.bigbang/skills/bb-iniciar-projeto/SKILL.md)
- [`.bigbang/skills/bb-montar-github/SKILL.md`](https://github.com/BrunodosSantosVaz/big-bang/blob/73aeb15734aada45ef9bed3537d704c9e96b993d/.bigbang/skills/bb-montar-github/SKILL.md)
- [`.bigbang/skills/bb-nova-tecnologia/SKILL.md`](https://github.com/BrunodosSantosVaz/big-bang/blob/73aeb15734aada45ef9bed3537d704c9e96b993d/.bigbang/skills/bb-nova-tecnologia/SKILL.md)
- [`.bigbang/skills/bb-prototipar/SKILL.md`](https://github.com/BrunodosSantosVaz/big-bang/blob/73aeb15734aada45ef9bed3537d704c9e96b993d/.bigbang/skills/bb-prototipar/SKILL.md)
- [`.bigbang/skills/bb-refinar-backlog/SKILL.md`](https://github.com/BrunodosSantosVaz/big-bang/blob/73aeb15734aada45ef9bed3537d704c9e96b993d/.bigbang/skills/bb-refinar-backlog/SKILL.md)
- [`.bigbang/skills/bb-retrospectiva/SKILL.md`](https://github.com/BrunodosSantosVaz/big-bang/blob/73aeb15734aada45ef9bed3537d704c9e96b993d/.bigbang/skills/bb-retrospectiva/SKILL.md)
- [`.bigbang/skills/bb-rodar-sprint/SKILL.md`](https://github.com/BrunodosSantosVaz/big-bang/blob/73aeb15734aada45ef9bed3537d704c9e96b993d/.bigbang/skills/bb-rodar-sprint/SKILL.md)
- [`.bigbang/skills/bb-status/SKILL.md`](https://github.com/BrunodosSantosVaz/big-bang/blob/73aeb15734aada45ef9bed3537d704c9e96b993d/.bigbang/skills/bb-status/SKILL.md)
- [`.bigbang/skills/bb-triar-issue/SKILL.md`](https://github.com/BrunodosSantosVaz/big-bang/blob/73aeb15734aada45ef9bed3537d704c9e96b993d/.bigbang/skills/bb-triar-issue/SKILL.md)
- [`.bigbang/modelos/comunidade/CODE_OF_CONDUCT.md`](https://github.com/BrunodosSantosVaz/big-bang/blob/73aeb15734aada45ef9bed3537d704c9e96b993d/.bigbang/modelos/comunidade/CODE_OF_CONDUCT.md)
- [`.bigbang/modelos/comunidade/CONTRIBUTING.md`](https://github.com/BrunodosSantosVaz/big-bang/blob/73aeb15734aada45ef9bed3537d704c9e96b993d/.bigbang/modelos/comunidade/CONTRIBUTING.md)
- [`.bigbang/modelos/comunidade/SECURITY.md`](https://github.com/BrunodosSantosVaz/big-bang/blob/73aeb15734aada45ef9bed3537d704c9e96b993d/.bigbang/modelos/comunidade/SECURITY.md)
- [`.bigbang/esteira/nucleo/README.md`](https://github.com/BrunodosSantosVaz/big-bang/blob/73aeb15734aada45ef9bed3537d704c9e96b993d/.bigbang/esteira/nucleo/README.md)
- [`.bigbang/esteira/sempre/arquivos/.claude/agents/bb-pesquisador.md`](https://github.com/BrunodosSantosVaz/big-bang/blob/73aeb15734aada45ef9bed3537d704c9e96b993d/.bigbang/esteira/sempre/arquivos/.claude/agents/bb-pesquisador.md)
- [`.bigbang/esteira/sempre/arquivos/.claude/agents/bb-revisor-pr.md`](https://github.com/BrunodosSantosVaz/big-bang/blob/73aeb15734aada45ef9bed3537d704c9e96b993d/.bigbang/esteira/sempre/arquivos/.claude/agents/bb-revisor-pr.md)
- [`.bigbang/esteira/perfis/compilado/README.md`](https://github.com/BrunodosSantosVaz/big-bang/blob/73aeb15734aada45ef9bed3537d704c9e96b993d/.bigbang/esteira/perfis/compilado/README.md)
- [`.bigbang/esteira/perfis/deploy/README.md`](https://github.com/BrunodosSantosVaz/big-bang/blob/73aeb15734aada45ef9bed3537d704c9e96b993d/.bigbang/esteira/perfis/deploy/README.md)
- [`.bigbang/esteira/perfis/deploy/alvos/aws/README.md`](https://github.com/BrunodosSantosVaz/big-bang/blob/73aeb15734aada45ef9bed3537d704c9e96b993d/.bigbang/esteira/perfis/deploy/alvos/aws/README.md)
- [`.bigbang/esteira/perfis/deploy/alvos/paas/README.md`](https://github.com/BrunodosSantosVaz/big-bang/blob/73aeb15734aada45ef9bed3537d704c9e96b993d/.bigbang/esteira/perfis/deploy/alvos/paas/README.md)
- [`.bigbang/esteira/perfis/deploy/alvos/vps-docker/README.md`](https://github.com/BrunodosSantosVaz/big-bang/blob/73aeb15734aada45ef9bed3537d704c9e96b993d/.bigbang/esteira/perfis/deploy/alvos/vps-docker/README.md)
- [`.bigbang/esteira/nucleo/arquivos/.github/pull_request_template.md`](https://github.com/BrunodosSantosVaz/big-bang/blob/73aeb15734aada45ef9bed3537d704c9e96b993d/.bigbang/esteira/nucleo/arquivos/.github/pull_request_template.md)
- [`AGENTS.md`](https://github.com/BrunodosSantosVaz/big-bang/blob/73aeb15734aada45ef9bed3537d704c9e96b993d/AGENTS.md)
- [`CLAUDE.md`](https://github.com/BrunodosSantosVaz/big-bang/blob/73aeb15734aada45ef9bed3537d704c9e96b993d/CLAUDE.md)
- [`.bigbang/skills/bb-migrate/SKILL.md`](https://github.com/BrunodosSantosVaz/big-bang/blob/73aeb15734aada45ef9bed3537d704c9e96b993d/.bigbang/skills/bb-migrate/SKILL.md)

## Correspondência da versão 2.0.1

O exemplo de configuração declara 2.0.1, igual ao VERSION do pacote. A validação recusa versões divergentes; snapshots dos dois perfis são regenerados pelo script oficial após uma mudança de versão, mantendo todas as asserções dos testes.

## Migração opcional para a v3 (#252)

A skill bb-migrate chega a sistemas novos e legados. Ela distingue atualização do framework de migração do comportamento e conduz config → board → workflow → labels, com pré-checagem, simulação, snapshots, revisão por parte e comparação por evidência. QA, publicação e posse ativa impedem a migração. As labels ficam antigas até a virada; painéis antigos só são arquivados pelo dono depois de um ciclo sem divergência. A skill mostra comandos com payload revisado para preservar rulesets, revisores, política de branch main e segredos. Nada é publicado ou migrado automaticamente por ler a documentação.

A seção 3.0.0 do MIGRACAO.md tem “Nada.” nos passos obrigatórios: bb update preserva o comportamento. A adoção opcional usa a skill, sem impor confirmação de migração a quem somente atualiza. A nota do PR #236 explica a retirada da seção do próprio framework no AGENTS.md do cliente.

A implementação está em `.bigbang/skills/bb-migrate/SKILL.md`; catálogo/formato e descoberta antes da Fundação são verificados por `.bigbang/tests/test_skills.py`. As notas de atualização são consumidas pelo pacote/atualizador e verificadas por `.bigbang/tests/test_pacote.py`.

[API de ambientes e revisores](https://docs.github.com/en/rest/deployments/environments) · [API de rulesets](https://docs.github.com/en/rest/repos/rules).
