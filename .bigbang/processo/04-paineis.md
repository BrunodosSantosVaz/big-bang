# 04 · Painéis

Os caminhos de documentação do sistema citados aqui são identificadores lógicos: leia com `bb documentacao ler <caminho>`. Em públicos, escreva e revise a proposta na Wiki; em privados, mantenha os arquivos locais. Aplique `.bigbang/processo/18-documentacao.md`, incluindo inventário, matriz, links e publicação confirmada também no Flash. README público é uma apresentação breve com Wiki, Discussions e quadro único; conteúdo completo e screenshots ficam na Wiki.

Quadro único do GitHub Projects (de usuário), criado na Fundação (F4) pelo script `criar-paineis` (ou `bb board create`). Todo sistema v3 entende um quadro único.

## Colunas e fluxo

O quadro único do GitHub Projects organiza o fluxo dos itens através do campo de status (com visões para épicos, tarefas e bugs):

| Tipo de item | Fluxo de colunas | Itens |
| --- | --- | --- |
| **Épico** | Brainstorm → Backlog → Backlog Refinement → Validar protótipo (só `com-prototipo`) → Próxima sprint → Em desenvolvimento → Homologação → Concluída | Épicos (`type:epic`) |
| **Tarefa** | A fazer → Feature → Code → CI/PR → Validar PR (só `revisao-humana`) → Pronto → Concluído | Teste do épico, tarefas, documentação |
| **Bug** | Novo → Em correção → CI/PR → Validar PR → Homologação → Corrigido | Bugs (`type:bug`) |

*Pronto* = PR aprovado e mesclado na branch do épico, esperando o resto do épico. A homologação acontece no cartão do
**épico**, não das tarefas.

## Campos

| Campo | Tipo | Uso |
| --- | --- | --- |
| **Sprint** | Seleção única | Uma opção por sprint, criada pelo *Iniciar sprint*, no formato `Sprint 7 · 2026-10-05`. Não usar *Iteration*, que tem duração fixa |
| **Épico** | Texto | `#n` do épico de cada item |
| **Prioridade** | Seleção única | alta, média, baixa |
| **Versão** | Texto | Preenchida na integração |

Visões: quadro, tabela agrupada por épico, roadmap.

## Quem move cada coluna

O dono só arrasta **Brainstorm → Backlog** (a decisão de implementar). Todo o resto é movido pela automação a partir
de eventos do GitHub (push, PR, labels) ou pelos botões.

**Arrastar cartão não dispara nada**: Projects de usuário não emitem eventos para as Actions. Por isso toda decisão do
dono é uma label, e os portões leem o estado na hora.

| Tipo de item | Coluna | Entra quando |
| --- | --- | --- |
| Épico | Brainstorm | épico criado |
| Épico | Backlog | o dono arrasta |
| Épico | Backlog Refinement | `bb-refinar-backlog` começa o refinamento |
| Épico | Validar protótipo | `refinamento-aprovado` + `com-prototipo` |
| Épico | Próxima sprint | `refinamento-aprovado` + `sem-prototipo`, ou `prototipo-aprovado` |
| Épico | Em desenvolvimento | *Iniciar sprint*; ou `reprovado` (volta) |
| Épico | Homologação | candidata publicada (rc ou staging) |
| Épico | Concluída | publicado em produção (ou *Publicar sem release*) |
| Tarefa | A fazer | issue criada |
| Tarefa | Feature | branch criada |
| Tarefa | Code | primeiro push; ou revisão reprovada / PR fechado sem merge (volta) |
| Tarefa | CI/PR | PR aberto |
| Tarefa | Validar PR | CI verde + `revisao-humana` |
| Tarefa | Pronto | PR mesclado na branch do épico |
| Tarefa | Concluído | épico publicado |
| Bug | Novo | bug criado |
| Bug | Em correção | branch `bugfix/*` ou `hotfix/*` criada |
| Bug | CI/PR | PR aberto |
| Bug | Validar PR | CI verde + `revisao-humana` |
| Bug | Homologação | candidata publicada |
| Bug | Corrigido | publicado em produção |

## O que a automação faz sozinha

O workflow *Kanban* move os cartões a cada evento; o *Ver painéis* mostra, sem alterar nada, as colunas, as posses
paradas, as feature flags vencidas e o que espera pelo dono.
