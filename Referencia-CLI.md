# Referência da CLI

Versão documentada 2.0.0; fonte revisada `89d2c98fbeaa721f4e2ed5acf2c0d65f8b3de9f9`. Os exemplos mostram a sintaxe instalada; uma operação de escrita continua sujeita aos portões e à autorização vigente.

```text
usage: bb [-h] [--raiz RAIZ] <comando> ...

Big Bang: ferramentas do framework.

positional arguments:
  <comando>
    alvos         lista alvos e formatos de deploy instalados (somente
                  leitura)
    config        lê o bigbang.toml
    gerar         gera a camada gerada a partir de .bigbang/ e do bigbang.toml
    init          Fundação F0: cria o bigbang.toml e liga o projeto ao GitHub
    verificar     confere framework, arquivos gerados e workflows
    testes        executa a suíte completa ou os testes afetados no Flash
    assumir       confirma a posse e abre uma pasta de trabalho própria
    liberar       libera a posse da sessão na pasta de trabalho atual
    status        resumo dos painéis, posses, flags e segurança (somente
                  leitura)
    aceite        testes de aceite do épico
    decisao       registra uma decisão do dono (frase + label)
    revisao       revisão de PR
    checklist     validação final
    esteira       regras da esteira para os scripts (uso interno)
    documentacao  documentação local privada ou Wiki pública versionada
    comunidade    padrões de Discussions, painéis e Social preview
    atualizar     atualiza o framework numa branch framework/vX.Y.Z (PR)
    pacote        empacota .bigbang/ para a release do framework (manutenção)
    checksums     confere ou grava .bigbang/CHECKSUMS (manutenção)

options:
  -h, --help      show this help message and exit
  --raiz RAIZ     raiz do projeto (padrão: a pasta acima de .bigbang/)
```

## bb alvos

```text
usage: bb alvos [-h]

options:
  -h, --help  show this help message and exit
```

## bb config

```text
usage: bb config [-h] <subcomando> ...

positional arguments:
  <subcomando>
    get         mostra o valor de uma chave (secao.chave)

options:
  -h, --help    show this help message and exit
```

## bb config get

```text
usage: bb config get [-h] chave

positional arguments:
  chave

options:
  -h, --help  show this help message and exit
```

## bb gerar

```text
usage: bb gerar [-h] [--simular] [--esteira]

options:
  -h, --help  show this help message and exit
  --simular   só mostra o que mudaria (diff), sem gravar
  --esteira   instala a esteira (.github/) pela primeira vez (Fundação F5)
```

## bb init

```text
usage: bb init [-h] --nome NOME [--slug SLUG] [--dono DONO]
               [--repositorio REPOSITORIO] [--visibilidade {privado,publico}]
               [--licenca LICENCA] [--modo {padrao,flash}] [--sem-github]
               [--simular]

options:
  -h, --help            show this help message and exit
  --nome NOME           nome do sistema
  --slug SLUG           identificador em minúsculas com hífen (padrão: a
                        partir do nome)
  --dono DONO           login do GitHub do dono (padrão: o do repositório ou
                        do gh)
  --repositorio REPOSITORIO
                        dono/nome (padrão: o remote origin)
  --visibilidade {privado,publico}
  --licenca LICENCA     identificador SPDX (obrigatório se público)
  --modo {padrao,flash}
                        modo de trabalho (pode mudar depois)
  --sem-github          não cria label nem issue no GitHub
  --simular             só mostra o plano
```

## bb verificar

```text
usage: bb verificar [-h]

options:
  -h, --help  show this help message and exit
```

## bb testes

```text
usage: bb testes [-h] [--base BASE] [--fase {tarefa,candidata,producao}]
                 [--versao VERSAO] [--completo] [--simular]

options:
  -h, --help            show this help message and exit
  --base BASE           referência Git de comparação; ausência força suíte
                        completa
  --fase {tarefa,candidata,producao}
  --versao VERSAO       versão de entrega X.Y.Z (major/minor exige suíte
                        completa)
  --completo            força suíte completa
  --simular             mostra a decisão sem executar testes
```

## bb assumir

```text
usage: bb assumir [-h] [--forcar] [--frase FRASE] [--pasta PASTA] issue nome

positional arguments:
  issue
  nome

options:
  -h, --help     show this help message and exit
  --forcar       retoma uma posse parada por ordem do dono
  --frase FRASE  ordem do dono (obrigatória com --forcar)
  --pasta PASTA  pasta própria do worktree (padrão: ../repo-nome)
```

## bb liberar

```text
usage: bb liberar [-h] issue

positional arguments:
  issue

options:
  -h, --help  show this help message and exit
```

## bb status

```text
usage: bb status [-h]

options:
  -h, --help  show this help message and exit
```

## bb aceite

```text
usage: bb aceite [-h] <subcomando> ...

positional arguments:
  <subcomando>
    liberar     retira as marcas de pendente da sua tarefa

options:
  -h, --help    show this help message and exit
```

## bb aceite liberar

```text
usage: bb aceite liberar [-h] tarefa

positional arguments:
  tarefa

options:
  -h, --help  show this help message and exit
```

## bb decisao

```text
usage: bb decisao [-h] --frase FRASE [--ia IA]
                  {refinamento-aprovado,prototipo-aprovado,testes-aprovados,teste-alterado-aprovado,homologado,reprovado,dono:revisao-ia,pr-aprovado}
                  numero

positional arguments:
  {refinamento-aprovado,prototipo-aprovado,testes-aprovados,teste-alterado-aprovado,homologado,reprovado,dono:revisao-ia,pr-aprovado}
  numero                issue ou PR

options:
  -h, --help            show this help message and exit
  --frase FRASE         as palavras do dono, como ele disse
  --ia IA               nome da IA (padrão: BB_IA ou 'ia')
```

## bb revisao

```text
usage: bb revisao [-h] <subcomando> ...

positional arguments:
  <subcomando>
    aprovar     põe pr-aprovado depois do bb-revisor-pr

options:
  -h, --help    show this help message and exit
```

## bb revisao aprovar

```text
usage: bb revisao aprovar [-h] [--ia IA] [--relatorio RELATORIO] pr

positional arguments:
  pr

options:
  -h, --help            show this help message and exit
  --ia IA
  --relatorio RELATORIO
                        arquivo com o relatório do revisor
```

## bb checklist

```text
usage: bb checklist [-h] <subcomando> ...

positional arguments:
  <subcomando>
    producao    checklist de produção (seção 8.2)

options:
  -h, --help    show this help message and exit
```

## bb checklist producao

```text
usage: bb checklist producao [-h] [--dados DADOS] [--sem-github]

options:
  -h, --help     show this help message and exit
  --dados DADOS  pasta com o conteúdo a conferir (padrão: a raiz)
  --sem-github   não confere os achados de segurança
```

## bb esteira

```text
usage: bb esteira [-h] <subcomando> ...

positional arguments:
  <subcomando>
    formulario       labels do formulário do épico (corpo na entrada padrão):
                     +label/-label
    pronto           Definition of Ready do épico (corpo na entrada padrão)
    severidade       label de severidade do formulário de bug (corpo na
                     entrada padrão)
    tarefas          tarefas previstas: <índice>\t<título>\t<dependências>
    dependencias     épicos dos quais este depende (um número por linha)
    branch           nome da branch de uma issue
    regra-branch     confere origem e destino de um PR
    titulo           confere o título do PR (Conventional Commits)
    versao           próxima versão a partir dos títulos dos PRs (entrada
                     padrão)
    changelog        grava a seção da versão no CHANGELOG.md (itens:
                     número\ttítulo\tlabels)
    artefato         dos caminhos na entrada padrão, imprime os do artefato
    sensivel         dos caminhos na entrada padrão, imprime os de zona
                     sensível
    documentacao     Markdown válido, links relativos (DOC-14), README do
                     sistema (DOC-15), arquivos de comunidade (DOC-16) e ícone
                     global (DOC-17)
    comunidade       cria os arquivos de comunidade que faltam (DOC-16) a
                     partir dos modelos
    so-liberacao     o diff (entrada padrão) em tests/aceite/ só retira marcas
                     da issue?
    nome-candidata   nome do binário na candidata (slug, versão, rc, sistema,
                     arquivo)
    nome-producao    nome do binário em produção (tira o -rc.N)
    trava-aceite     trava de tests/aceite/ (diff na entrada padrão)
    pendentes        marcas de pendente em tests/aceite/: <issue>
                     <arquivo:linha>
    rastreabilidade  RN vigente sem teste, teste sem RN, RN apagada
    guarda-stack     dependências diretas de execução fora do STACK.md
    osv-avaliar      relatório JSON do OSV-Scanner (entrada padrão): reprova
                     alta e crítica
    rls              tabelas sem RLS nas migrações (quando banco_no_navegador
                     = true)
    gravar-versao    grava a versão no arquivo de versão da stack
                     (entrega.arquivo_versao)
    resumo-posses    possessões, flags e segurança (somente leitura)
    marcar-paradas   marca posses sem push há mais que ias.trava_expira_horas
    liberar-posse    liberação automática depois do merge (uso interno da
                     esteira)
    registrar-push   registra push na posse pelo horário do GitHub (uso
                     interno)

options:
  -h, --help         show this help message and exit
```

## bb esteira formulario

```text
usage: bb esteira formulario [-h] [--antes ANTES]

options:
  -h, --help     show this help message and exit
  --antes ANTES  arquivo com o corpo anterior (evento edited): só aplica
                 respostas que mudaram
```

## bb esteira pronto

```text
usage: bb esteira pronto [-h] [--labels LABELS]

options:
  -h, --help       show this help message and exit
  --labels LABELS  labels do épico, separadas por vírgula
```

## bb esteira severidade

```text
usage: bb esteira severidade [-h]

options:
  -h, --help  show this help message and exit
```

## bb esteira tarefas

```text
usage: bb esteira tarefas [-h]

options:
  -h, --help  show this help message and exit
```

## bb esteira dependencias

```text
usage: bb esteira dependencias [-h]

options:
  -h, --help  show this help message and exit
```

## bb esteira branch

```text
usage: bb esteira branch [-h] tipo numero titulo

positional arguments:
  tipo
  numero
  titulo

options:
  -h, --help  show this help message and exit
```

## bb esteira regra-branch

```text
usage: bb esteira regra-branch [-h] head base

positional arguments:
  head
  base

options:
  -h, --help  show this help message and exit
```

## bb esteira titulo

```text
usage: bb esteira titulo [-h] titulo

positional arguments:
  titulo

options:
  -h, --help  show this help message and exit
```

## bb esteira versao

```text
usage: bb esteira versao [-h] --atual ATUAL

options:
  -h, --help     show this help message and exit
  --atual ATUAL
```

## bb esteira changelog

```text
usage: bb esteira changelog [-h] --versao VERSAO [--data DATA]
                            [--arquivo ARQUIVO]

options:
  -h, --help         show this help message and exit
  --versao VERSAO
  --data DATA
  --arquivo ARQUIVO
```

## bb esteira artefato

```text
usage: bb esteira artefato [-h]

options:
  -h, --help  show this help message and exit
```

## bb esteira sensivel

```text
usage: bb esteira sensivel [-h] [--pr-de-teste]

options:
  -h, --help     show this help message and exit
  --pr-de-teste  PR de teste do épico: tests/aceite/ liberado
```

## bb esteira documentacao

```text
usage: bb esteira documentacao [-h] [--dados DADOS] [--publicada]
                               [--comunidade] [--visibilidade-remota]

options:
  -h, --help            show this help message and exit
  --dados DADOS         pasta com o conteúdo revisado a conferir
  --publicada
  --comunidade
  --visibilidade-remota
```

## bb esteira comunidade

```text
usage: bb esteira comunidade [-h]

options:
  -h, --help  show this help message and exit
```

## bb esteira so-liberacao

```text
usage: bb esteira so-liberacao [-h] issue

positional arguments:
  issue

options:
  -h, --help  show this help message and exit
```

## bb esteira nome-candidata

```text
usage: bb esteira nome-candidata [-h] versao rc sistema arquivo

positional arguments:
  versao
  rc
  sistema
  arquivo

options:
  -h, --help  show this help message and exit
```

## bb esteira nome-producao

```text
usage: bb esteira nome-producao [-h] arquivo

positional arguments:
  arquivo

options:
  -h, --help  show this help message and exit
```

## bb esteira trava-aceite

```text
usage: bb esteira trava-aceite [-h] [--aprovado] tipo [issue]

positional arguments:
  tipo        tipo da branch: teste, feature, docs, bugfix, hotfix…
  issue

options:
  -h, --help  show this help message and exit
  --aprovado  o PR tem teste-alterado-aprovado
```

## bb esteira pendentes

```text
usage: bb esteira pendentes [-h] [--dados DADOS]

options:
  -h, --help     show this help message and exit
  --dados DADOS  pasta com o conteúdo a examinar (padrão: a raiz)
```

## bb esteira rastreabilidade

```text
usage: bb esteira rastreabilidade [-h] [--dados DADOS] [--mudados MUDADOS]
                                  [--padrao-dos-dados]

options:
  -h, --help          show this help message and exit
  --dados DADOS       pasta com o conteúdo a examinar (padrão: a raiz)
  --mudados MUDADOS   arquivo com os caminhos mudados no PR (um por linha)
  --padrao-dos-dados  usa testes.padrao_teste do bigbang.toml de --dados (PR
                      release/*: conteúdo já revisado)
```

## bb esteira guarda-stack

```text
usage: bb esteira guarda-stack [-h] [--dados DADOS]

options:
  -h, --help     show this help message and exit
  --dados DADOS  pasta com o conteúdo a examinar (padrão: a raiz)
```

## bb esteira osv-avaliar

```text
usage: bb esteira osv-avaliar [-h]

options:
  -h, --help  show this help message and exit
```

## bb esteira rls

```text
usage: bb esteira rls [-h] [--pasta PASTA]

options:
  -h, --help     show this help message and exit
  --pasta PASTA
```

## bb esteira gravar-versao

```text
usage: bb esteira gravar-versao [-h] versao

positional arguments:
  versao

options:
  -h, --help  show this help message and exit
```

## bb esteira resumo-posses

```text
usage: bb esteira resumo-posses [-h]

options:
  -h, --help  show this help message and exit
```

## bb esteira marcar-paradas

```text
usage: bb esteira marcar-paradas [-h] [--aplicar]

options:
  -h, --help  show this help message and exit
  --aplicar   grava a label parada; padrão: simulação
```

## bb esteira liberar-posse

```text
usage: bb esteira liberar-posse [-h] issue

positional arguments:
  issue

options:
  -h, --help  show this help message and exit
```

## bb esteira registrar-push

```text
usage: bb esteira registrar-push [-h] issue

positional arguments:
  issue

options:
  -h, --help  show this help message and exit
```

## bb documentacao

```text
usage: bb documentacao [-h]
                       {ler,destino,preparar,gravar,propor,validar,publicar,inventario} ...

positional arguments:
  {ler,destino,preparar,gravar,propor,validar,publicar,inventario}
    ler                 resolve um documento lógico sem duplicar documentação
    destino             resolve um documento lógico sem duplicar documentação
    preparar            confere HEAD/acesso e clona a Wiki nos metadados Git
    gravar              grava uma proposta documental; não publica na Wiki
                        oficial
    propor              envia commit da Wiki para revisão junto ao PR de
                        código
    validar             bloqueia cobertura incompleta, links ruins e
                        documentação desatualizada
    publicar            publica a proposta revisada com proteção contra
                        alterações concorrentes
    inventario          lista fontes reais e hashes para a matriz de
                        rastreabilidade

options:
  -h, --help            show this help message and exit
```

## bb documentacao ler

```text
usage: bb documentacao ler [-h] documento

positional arguments:
  documento

options:
  -h, --help  show this help message and exit
```

## bb documentacao destino

```text
usage: bb documentacao destino [-h] documento

positional arguments:
  documento

options:
  -h, --help  show this help message and exit
```

## bb documentacao preparar

```text
usage: bb documentacao preparar [-h] [--repositorio REPOSITORIO]

options:
  -h, --help            show this help message and exit
  --repositorio REPOSITORIO
```

## bb documentacao gravar

```text
usage: bb documentacao gravar [-h] --arquivo ARQUIVO documento

positional arguments:
  documento

options:
  -h, --help         show this help message and exit
  --arquivo ARQUIVO
```

## bb documentacao propor

```text
usage: bb documentacao propor [-h] --wiki WIKI --branch BRANCH

options:
  -h, --help       show this help message and exit
  --wiki WIKI      pasta Git com a proposta documental
  --branch BRANCH  bigbang/proposta-ISSUE-slug
```

## bb documentacao validar

```text
usage: bb documentacao validar [-h] [--wiki WIKI] [--publicada] [--comunidade]

options:
  -h, --help    show this help message and exit
  --wiki WIKI   snapshot local (padrão: SHA do manifesto)
  --publicada   exige publicação confirmada no HEAD oficial da Wiki
  --comunidade  confere Discussions e visibilidade dos três painéis
```

## bb documentacao publicar

```text
usage: bb documentacao publicar [-h] [--simular]

options:
  -h, --help  show this help message and exit
  --simular
```

## bb documentacao inventario

```text
usage: bb documentacao inventario [-h]

options:
  -h, --help  show this help message and exit
```

## bb comunidade

```text
usage: bb comunidade [-h] {primeiro-post,painel,social-preview} ...

positional arguments:
  {primeiro-post,painel,social-preview}
    primeiro-post       publica as boas-vindas da IA uma única vez por
                        repositório
    painel              audita, verifica ou publica um painel sem alterar
                        permissões de edição
    social-preview      mostra se a imagem personalizada foi instalada no
                        GitHub

options:
  -h, --help            show this help message and exit
```

## bb comunidade primeiro-post

```text
usage: bb comunidade primeiro-post [-h] [--repositorio REPOSITORIO]
                                   [--nome NOME] [--texto TEXTO] [--simular]

options:
  -h, --help            show this help message and exit
  --repositorio REPOSITORIO
  --nome NOME
  --texto TEXTO         arquivo com conteúdo factual revisado em português
  --simular
```

## bb comunidade painel

```text
usage: bb comunidade painel [-h] --repositorio REPOSITORIO --owner OWNER
                            [--auditoria AUDITORIA]
                            [--titulo-criado TITULO_CRIADO]
                            {auditar,auditar-criacao,validar,publicar} numero

positional arguments:
  {auditar,auditar-criacao,validar,publicar}
  numero

options:
  -h, --help            show this help message and exit
  --repositorio REPOSITORIO
  --owner OWNER
  --auditoria AUDITORIA
                        recibo da revisão do conteúdo atual antes de mudar a
                        visibilidade
  --titulo-criado TITULO_CRIADO
                        título escolhido na criação, para auditar apenas
                        conteúdo padrão vazio
```

## bb comunidade social-preview

```text
usage: bb comunidade social-preview [-h] --repositorio REPOSITORIO

options:
  -h, --help            show this help message and exit
  --repositorio REPOSITORIO
```

## bb atualizar

```text
usage: bb atualizar [-h] [--simular] [--confirmo-migracao] [--sem-atestacao]
                    [versao]

positional arguments:
  versao               versão alvo X.Y.Z (padrão: a última da origem)

options:
  -h, --help           show this help message and exit
  --simular            baixa, confere e mostra a migração; não grava
  --confirmo-migracao  o dono confirmou os passos manuais do MIGRACAO.md
  --sem-atestacao      só para origem sem atestação (fork privado); confere
                       apenas o SHA-256
```

## bb pacote

```text
usage: bb pacote [-h] [--saida SAIDA] [--notas NOTAS]

options:
  -h, --help     show this help message and exit
  --saida SAIDA
  --notas NOTAS  grava as notas da versão (MIGRACAO.md) neste arquivo
```

## bb checksums

```text
usage: bb checksums [-h] [--escrever]

options:
  -h, --help  show this help message and exit
  --escrever  grava o CHECKSUMS com o estado atual
```

## Códigos de saída

| Código | Significado |
| --- | --- |
| 0 | Sucesso |
| 1 | Falha inesperada |
| 2 | Uso inválido |
| 3 | Configuração inválida |
| 4 | Chave desconhecida |
| 5 | Verificação reprovada |
| 6 | Comando externo falhou |
| 7 | Estado inválido |
