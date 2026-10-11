# Histórico, pesquisas e decisões

## Versões e mudanças

[Changelog](Changelog) conserva o histórico do sistema. O contrato operacional de atualização permanece em `.bigbang/MIGRACAO.md`, porque o atualizador o lê antes de instalar cada pacote. [Releases oficiais](https://github.com/BrunodosSantosVaz/big-bang/releases) comprovam distribuição, não a existência de uma página.

## Decisões técnicas

[Índice de ADRs](Decisoes) reúne as justificativas do núcleo, entrega, segurança, Flash e manutenção. O novo ADR-0021 registra documentação pública, comunidade e sua migração como mudança do contrato na versão 2.0.0.

## Relatório atual

[Entrega e testes 2.0.1](Relatorio-de-testes-2-0-1) inclui a CI completa, o ensaio externo VPS/Docker e a cobertura dos três projetos.

## Relatórios e pesquisas preservados

- [README](Historico-bigbang-docs-README)
- [deploy-tsuru](Historico-bigbang-docs-deploy-tsuru)
- [piloto-screenfakecam](Historico-bigbang-docs-piloto-screenfakecam)
- [release-1.5.0](Historico-bigbang-docs-release-1-5-0)
- [2026-10-07-entrega-flash-tsuru](Historico-docs-relatorios-2026-10-07-entrega-flash-tsuru)

## Correção pendente de distribuição — #292

A [migração guiada](Funcionalidade-migracao-v3) remove agora todas as linhas da citação herdada do framework em AGENTS.md, preservando as seções do projeto. A regressão foi encontrada no piloto snake-3310 e corrigida em PR para develop, com teste antes do código. A versão continua 3.0.0; publicação de 3.0.1 e retomada do piloto dependem do dono.
