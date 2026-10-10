# Decisões do framework (ADRs)

Decisões de arquitetura do próprio Big Bang, no formato [MADR](https://adr.github.io/madr/). As decisões de cada
sistema ficam em `docs/decisoes/` do sistema, não aqui.

| ADR | Decisão | Situação |
| --- | --- | --- |
| [0001](ADR-0001-python-biblioteca-padrao) | Ferramentas do framework em Python só com a biblioteca padrão | aceita |
| [0002](ADR-0002-configuracao-em-toml) | Configuração do projeto em `bigbang.toml` | aceita |
| [0003](ADR-0003-branch-de-epico) | Branch de épico (`epico/*`) | aceita (legado na v3; ver 0022) |
| [0004](ADR-0004-release-por-epico-a-partir-da-main) | Release por épico a partir da `main` | aceita (legado na v3; ver 0022) |
| [0005](ADR-0005-skills-em-agents-e-claude) | Skills em `.agents/skills/`, com cópia em `.claude/skills/` | aceita |
| [0006](ADR-0006-ci-do-framework) | CI do próprio Big Bang | aceita |
| [0007](ADR-0007-gerador-e-verificador) | Como o gerador e o verificador funcionam | aceita |
| [0008](ADR-0008-esteira-bash-e-bb) | Esteira: Bash orquestra, o `bb` decide | aceita (complementado por 0026 na v3) |
| [0009](ADR-0009-perfil-compilado) | Perfil compilado: candidata, promoção e correção | aceita |
| [0010](ADR-0010-portoes-de-teste-revisao-e-seguranca) | Portões de testes, revisão e segurança | aceita |
| [0011](ADR-0011-posses-e-concorrencia) | Posse de tarefas, isolamento e inatividade das IAs | aceita (substituído em parte por 0023: protocolo de posse) |
| [0012](ADR-0012-skills-hooks-e-fundacao) | Skills, hooks e a montagem do GitHub na Fundação | aceita |
| [0013](ADR-0013-perfil-deploy) | Perfil deploy e alvo vps-docker | aceita |
| [0014](ADR-0014-pacote-e-atualizacao) | Pacote do framework e `bb atualizar` | aceita |
| [0015](ADR-0015-release-por-sprint) | Release por sprint ou por épico | aceita (complementado por 0022) |
| [0016](ADR-0016-deploy-multiplataforma) | Deploy multiplataforma por contratos instalados | aceita (refinamento #174) |
| [0017](ADR-0017-modo-flash) | Modo Flash: teste antes, execução seletiva após código pronto | aceita (substituído em parte por 0025) |
| [0018](ADR-0018-alvo-tsuru) | Deploy no Tsuru existente com migração comprovada | aceita |
| [0019](ADR-0019-tsuru-migracao-na-inicializacao) | Migração na inicialização com arquivo SQLite persistente | aceita |
| [0020](ADR-0020-faxina-automatica) | Faxina automática com preservação de branches e encerramento estrito | aceita |
| [0021](ADR-0021-documentacao-publica-wiki) | Wiki e comunidade | aceita |
| [0022](ADR-0022-esteira-propria-e-modelo-agrupador) | Esteira no próprio framework e épico como agrupador (v3) | aceita |
| [0023](ADR-0023-quadro-unico-e-estado) | Quadro único, quinze estados, estado na issue e travas atômicas (v3) | aceita |
| [0024](ADR-0024-identificadores-em-ingles) | Identificadores e CLI em inglês com aliases da v2 (v3) | aceita |
| [0025](ADR-0025-modos-e-autonomia) | Modos normal, flash e autonomous com contrato (v3) | aceita |
| [0026](ADR-0026-orquestracao-em-python) | Orquestração da esteira v3 em Python com cliente GitHub injetável | aceita |

