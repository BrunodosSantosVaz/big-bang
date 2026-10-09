# Produto e planejamento

## Objetivo e público

Reduzir a coordenação manual de projetos construídos por uma pessoa e múltiplas sessões de IA, mantendo decisões rastreáveis, isolamento de trabalho, revisão independente e gates de entrega. Atende quem mantém sistemas no GitHub e pode autorizar configurações, revisões e publicações.

## Escopo entregue e limites

O framework fornece CLI Python, Fundação F0–F5, três painéis, issues tipadas, modelos, skills, hooks e Actions. Entrega binários ou imagens OCI; o catálogo diferencia destinos implementados (VPS Docker e Tsuru) de entradas reservadas (AWS/PaaS). Não é um serviço hospedado nem provisiona um servidor de aplicação automaticamente.

O modo Flash altera agendamento e seleção dos testes; não elimina testes escritos antes, segurança, decisões de produto, revisão independente nem documentação obrigatória. Cada projeto escolhe o modo no início ou em atualização posterior registrada.

## Planejamento, etapas e limitações

[Especificação completa](Especificacao) conserva o roteiro original e seus critérios, incluindo itens planejados. Estado real é dado pelas issues e releases; itens previstos não são presumidos implementados. A [lista de funcionalidades](Funcionalidades) contém o inventário reconstruído das fontes atuais. O histórico registra as decisões e pilotos sem transformar pesquisa em funcionalidade entregue.

O próprio framework usa Flash com autorização registrada no ADR-0017 e segue seu fluxo de PRs, CI estrutural e release oficial. Sistemas consumidores usam sua própria configuração e a esteira gerada.
