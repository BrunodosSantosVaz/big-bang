# Entrega Flash/Tsuru e testes do Big Bang — 07/10/2026

## Distribuição publicada

[Big Bang v1.5.2](https://github.com/BrunodosSantosVaz/big-bang/releases/tag/v1.5.2), tag imutável no commit
`eb4a744443cb163403d11ff5f63aa2300bd34c1e`. A [publicação oficial](https://github.com/BrunodosSantosVaz/big-bang/actions/runs/37586947453)
terminou com sucesso e inclui pacote, SHA-256 e atestação GitHub. O SHA-256 conferido do arquivo
`bigbang-v1.5.2.tar.gz` é `66ed38083f9eca97699d37b9c7442a719fca25a209df0817d9a37e42253812ff`.

A atualização oficial do Snake pelo [PR #52](https://github.com/BrunodosSantosVaz/snake-3310/pull/52)
conferiu hash e atestação antes de instalar a distribuição. A atualização anterior, pelos PRs #45, #46 e #48,
instalou a versão 1.5.1 e preservou Flash, Tsuru e a aplicação nos épicos. As tags anteriores não foram alteradas.

## Resultado da suíte completa

A [CI da versão publicada](https://github.com/BrunodosSantosVaz/big-bang/actions/runs/37586291732) terminou com os cinco jobs
verdes no SHA exato da versão. A [CI da revisão independente do PR #196](https://github.com/BrunodosSantosVaz/big-bang/actions/runs/37585622299)
também passou antes do merge; a [sincronização main→develop](https://github.com/BrunodosSantosVaz/big-bang/actions/runs/37588215122)
passou no mesmo conteúdo.

| Verificação | Resultado |
| --- | --- |
| Python 3.11 | 495 testes contabilizados: 494 passaram e um ciclo Docker reservado ao job dedicado |
| Python 3.13 | 495 testes contabilizados: 494 passaram e o mesmo ciclo reservado ao job dedicado |
| Alvo VPS/Docker | 15 testes passaram: 14 de protocolo com SSH simulado e um ciclo Docker/SSH real de publicação, migração, saúde e retorno |
| Shellcheck | Todos os scripts Bash rastreados aprovados, severidade style |
| Gitleaks | Histórico completo aprovado |
| `bb verificar` | CHECKSUMS, camada gerada e workflows aprovados nas duas versões Python |
| Distribuição | Hash e atestação conferidos na atualização oficial do consumidor |
| SBOM ARM64 real | Trivy 0.75.0 em AMD64 leu a imagem ARM64 da cobrinha e gerou CycloneDX 1.7 com 101 componentes; HIGH/CRITICAL zero |

O skip das suítes Python não deixou o ciclo Docker sem executar: `BB_TESTE_DOCKER=1` o habilitou no job específico.
Nesse ciclo, o servidor e o SSH são reais, mas a obtenção do `imagem.txt` de uma Release pelo `gh` é simulada.
Ele comprova o ciclo automatizado em contêiner; não substitui o ensaio completo num VPS externo exigido por #99.
As correções #191 e #195 tiveram regressões escritas antes do código. A #195 acrescentou seis testes que falharam
antes da correção de arquitetura: SBOM e vulnerabilidades agora são verificados por serviço e plataforma,
preservando o digest do índice e o SBOM principal para compatibilidade. Falhas intermediárias foram corrigidas
antes da CI final; nenhum check foi enfraquecido. A execução Flash reutilizou evidência adequada do SHA exato,
sem repetir suítes locais completas por hábito.

## Alcance e trabalhos posteriores

Flash é persistido em `projeto.modo` e pode ser escolhido na Fundação ou adotado depois por PR/ADR.
Testes continuam anteriores ao código; execução afetada ocorre ao concluir a implementação. Estrutura, produção
e versões major/minor exigem suíte completa, e as revisões independentes e verificações de segurança permanecem.

Os alvos implementados são Tsuru, VPS/Docker e entrega compilada. O catálogo pode crescer; AWS, deploy por pacotes
e alvo personalizado continuam no épico #174. A prova VPS num servidor externo do dono (#99) é um critério de campo
pendente, distinto do ciclo Docker real já aprovado na CI. Não foi apresentada como teste executado.

## Recibos dos consumidores

### ScreenFakeCam

[ScreenFakeCam v0.3.2](https://github.com/BrunodosSantosVaz/screenfakecam/releases/tag/v0.3.2) foi publicada pelo
[portão oficial de produção](https://github.com/BrunodosSantosVaz/screenfakecam/actions/runs/37587716471).
O APK `screenfakecam-v0.3.2-android.apk` tem 1.235.989 bytes e SHA-256
`29d89a99d2839185138259dafc688ee85fbcb087a6a788a8ebc8612dd3a43fca`;
é idêntico, byte a byte, ao APK da candidata homologada. O SBOM promovido também é idêntico, SHA-256
`62100900817910c2f69080922f1eab47c7a680c25ce4063a0b37c0bc7bddaa32`, com 303 componentes, incluindo
101 Maven e todos os 100 módulos de execução dos locks Gradle. Hashes e atestação GitHub foram conferidos.

O certificado RSA-4096 é o mesmo das versões anteriores, SHA-256
`4edaf7eae89d5da175d0817739b5866f9e7180acdcb3f260bb84b7143742e20d`.
A homologação real, registrada nas issues #70, #72 e #81, usou emulador Android 15/API 35: atualização assinada
sobre 0.3.1 sem apagar dados, imagem 10001×2001, zoom e pan por teclado com foco correto, foto efetivamente salva
na galeria sem EXIF e leitura de QR com resultado exato. Não houve recompilação na promoção. Aparelho físico,
Android 8/9 e TalkBack não foram apresentados como provas desta entrega.

### Snake 3310 e Tsuru

Homologação inicial validada em `https://tsuru.frontzap.com.br/snake-3310-hom/`: importação pelo digest OCI,
jogo/modal/ranking no Chromium, persistência após reinício, volume SQLite privado e backup cifrado com restauração.
A primeira candidata interrompeu corretamente a publicação ao falhar na leitura ARM64 pelo scanner AMD64;
a correção oficial 1.5.2 resolveu a seleção de arquitetura sem relaxar o portão.
O recibo definitivo de produção será incorporado após a publicação oficial.
