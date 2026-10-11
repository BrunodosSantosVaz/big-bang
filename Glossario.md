# Glossário do Big Bang v3

Este glossário define os termos, conceitos e artefatos introduzidos ou consolidados no **Big Bang v3** (ADR-0022 a ADR-0026).

---

### Candidata (`release candidate`)
Versão imutável identificada pela tag `vX.Y.Z-rc.N`, cortada a partir de uma branch de estabilização `release/x.y.z`. É o artefato submetido aos testes de homologação (QA) e que, se aprovado, é promovido diretamente para produção sem recompilação.

### Check único `gate`
Status check obrigatório consolidado do GitHub Actions exigido pelas regras de proteção de branch (`rulesets`). Ele unifica compilação, lint, tipagem, suíte de testes e scanners de segurança, reprovando automaticamente se qualquer etapa for ignorada ou falhar.

### Épico agrupador (`grouping epic`)
Modelo de trabalho em que o épico não possui uma branch Git própria nem gera PRs diretos. Ele funciona como uma entidade lógica organizadora que agrupa sub-issues nativas (teste de aceite, tarefas de código e documentação). As tarefas são desenvolvidas em branches próprias e mescladas individualmente na branch `develop`.

### Feature flag
Mecanismo de controle configurado em `flags.toml` que permite manter código recém-integrado inativo por padrão. Épicos que alteram comportamento funcional de artefatos devem nascer protegidos por flags, podendo ser ativados seletivamente por ambiente (`bb flag on|off`).

### Lápide (`tombstone`)
Registro histórico permanente mantido em uma referência Git de trava (`refs/bigbang/locks/issue-N`) após a liberação da posse. Garante auditoria forense sobre quem assumiu, renovou e liberou uma tarefa.

### No escuro (`in the dark`)
Condição em que um épico é promovido e publicado em produção sem ter passado por homologação de interface/artefato, sob a garantia estrita de que todas as suas feature flags estão desligadas no ambiente `production`.

### Portão (`gate`)
Ponto de controle formal entre estados do fluxo do Project que impede o avanço de um cartão sem a existência comprovada de uma decisão ou evidência válida (ex: portão de backlog, refinamento, protótipo, seleção, QA ou publicação).

### Posse (`claim`)
Concessão temporária de exclusividade sobre uma issue para um agente (`agent:<nome>`) ou pessoa (`person:<login>`), garantida por uma trava atômica. Impede que dois executores trabalhem simultaneamente na mesma tarefa.

### QA delegado (`delegated QA`)
Homologação automatizada ou conduzida por um agente independente declarado na configuração (`agents.names`), sob a condição estrita de que o agente avaliador não tenha participado de nenhuma implementação ou revisão no épico e em suas sub-issues.

### Quadro único (`single board`)
Projeto centralizado no GitHub Projects v2 com 15 estados estritos que consolida todo o fluxo de trabalho (ideias, épicos, tarefas, testes e bugs), substituindo os três painéis legados da v2.

### Recibo (`receipt`)
Comentário estruturado no formato `<!-- bb:receipt {...} -->` assinado pela conta confiável do projeto (`project.owner`). Constitui a única fonte oficial e inviolável de verdade sobre o estado e as transições de qualquer cartão.

### Reconciliação (`reconciliation`)
Operação executada periodicamente pelo controlador (`bb-controller.yml` ou `bb board reconcile`) que inspeciona o Project e restaura os cartões aos estados atestados pelos recibos oficiais, corrigindo movimentações indevidas realizadas manualmente na interface web.

### Revisão em contexto limpo (`clean context review`)
Revisão independente de código ou processo conduzida por uma IA ou sessão que não compartilha memória, ferramentas de escrita ou contexto com o agente autor do código, assegurando imparcialidade e rigor técnico hostil.

### Trava atômica (`atomic lock`)
Mecanismo de concorrência distribuída implementado sobre referências Git (`refs/bigbang/locks/issue-N`). Garante que a atribuição de posse de uma tarefa seja atômica e imune a condições de corrida entre agentes concorrentes.

---

Consulte também o [Quadro único](Quadro-unico), os [Workflows e botões](Workflows-e-botoes) e os [Modos](Modos).
