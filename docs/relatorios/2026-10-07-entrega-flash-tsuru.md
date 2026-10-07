# Entrega Flash/Tsuru e testes do Big Bang — 07/10/2026

## Distribuição publicada

[Big Bang v1.5.1](https://github.com/BrunodosSantosVaz/big-bang/releases/tag/v1.5.1), tag imutável no commit
`54aa27cc09b43c61456af6508a572d7115646a05`. A [publicação oficial](https://github.com/BrunodosSantosVaz/big-bang/actions/runs/37578337320)
terminou com sucesso e inclui pacote, SHA-256 e atestação GitHub. O SHA-256 conferido do arquivo
`bigbang-v1.5.1.tar.gz` é `82edf847c49453fa63ab135fe8011dfd038fa507679c27da3128136a42fd9aec`.

A atualização real do Snake pelo PR #45 conferiu hash e atestação antes de instalar a distribuição. O PR #46
sincronizou a versão no épico de entrega preservando Flash, Tsuru e a aplicação. As tags anteriores não foram alteradas.

## Resultado da suíte completa

A [CI da tag](https://github.com/BrunodosSantosVaz/big-bang/actions/runs/37578123047) terminou com todos os cinco jobs
verdes no SHA exato da versão publicada. A [CI da revisão independente do PR #192](https://github.com/BrunodosSantosVaz/big-bang/actions/runs/37577652960)
também passou antes do merge; a [sincronização main→develop](https://github.com/BrunodosSantosVaz/big-bang/actions/runs/37578447833)
passou no mesmo conteúdo.

| Verificação | Resultado |
| --- | --- |
| Python 3.11 | 489 testes contabilizados: 488 passaram e um ciclo Docker reservado ao job dedicado |
| Python 3.13 | 489 testes contabilizados: 488 passaram e o mesmo ciclo reservado ao job dedicado |
| Alvo VPS/Docker | 15 testes passaram: 14 de protocolo com SSH simulado e um ciclo Docker/SSH real de publicação, migração, saúde e retorno |
| Shellcheck | Todos os scripts Bash rastreados aprovados, severidade style |
| Gitleaks | Histórico completo aprovado |
| `bb verificar` | CHECKSUMS, camada gerada e workflows aprovados nas duas versões Python |
| Distribuição | Hash e atestação conferidos na atualização oficial do consumidor |

O skip das suítes Python não deixou o ciclo Docker sem executar: `BB_TESTE_DOCKER=1` o habilitou no job específico.
Nesse ciclo, o servidor e o SSH são reais, mas a obtenção do `imagem.txt` de uma Release pelo `gh` é simulada.
Ele comprova o ciclo automatizado em contêiner; não substitui o ensaio completo num VPS externo exigido por #99.
A correção #191 teve regressões escritas antes do código. Falhas intermediárias de versão dos exemplos e formato
MIGRACAO foram corrigidas antes da CI final; nenhum check foi enfraquecido. A execução Flash reutilizou evidência
adequada do SHA exato, sem repetir suítes locais completas por hábito.

## Alcance e trabalhos posteriores

Flash é persistido em `projeto.modo` e pode ser escolhido na Fundação ou adotado depois por PR/ADR.
Testes continuam anteriores ao código; execução afetada ocorre ao concluir a implementação. Estrutura, produção
e versões major/minor exigem suíte completa, e as revisões independentes e verificações de segurança permanecem.

Os alvos implementados são Tsuru, VPS/Docker e entrega compilada. O catálogo pode crescer; AWS, deploy por pacotes
e alvo personalizado continuam no épico #174. A prova VPS num servidor externo do dono (#99) é um critério de campo
pendente, distinto do ciclo Docker real já aprovado na CI. Não foi apresentada como teste executado.

## Recibos dos consumidores

Esta seção será concluída após os portões de publicação dos consumidores. A preparação do Tsuru e os backups
ensaiados não comprovam por si só uma aplicação publicada ou um snapshot real. A auditoria ScreenFakeCam distinguiu
as provas em emulador Android 15 das referências históricas a aparelho físico; nenhuma homologação física foi
inventada nesta entrega.
