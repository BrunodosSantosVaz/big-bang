# Esteira própria do Big Bang

Funcionalidade `BB-F-056` · requisito `RF-BB-056` · implementação da issue #251.

## Finalidade

Gerenciar o próprio framework pelo fluxo agrupador da v3, sem fundar o template nem instalar a esteira dos sistemas antes da F5.

## Atores

O dono dispara os botões de release; as IAs implementam tarefas; o controlador acompanha o quadro; o GitHub Actions verifica e publica candidatas.

## Pré-condições

O repositório deve ser BrunodosSantosVaz/big-bang. A configuração exclusiva `.bigbang-framework.toml` usa schema em inglês, perfil compiled, sistema universal, fluxo grouping e modo flash. O quadro único e os controles GitHub exigem bootstrap explícito do dono; o número zero indica configuração pendente.

## Fluxo principal

`bb generate --framework` compõe os workflows v3 com prefixo bb-framework- e guarda de repositório em cada job. As skills e instruções iniciais continuam disponíveis no template. O corte grava a versão e `bb framework prepare` atualiza VERSION, o modelo, snapshots de clientes, workflows e CHECKSUMS. A candidata publica pacote reprodutível, arquivo .sha256, SBOM e atestação. A publicação passa pelo portão do fluxo agrupador e promove os mesmos bytes.

## Validações

Actions permanecem fixadas por SHA, runners por versão e permissões são declaradas. Gate agrega os testes do framework, Docker real, shellcheck, gitleaks e regras de PR; a documentação e comunidade remota são verificadas. O pacote é reconstruído e comparado na candidata. A promoção confere SHA-256 antes de criar a release.

## Alternativas e erros

Templates sem identidade Git permanecem não fundados. Fora da origem, verify recusa a configuração exclusiva. Init remove essa configuração; F5 remove todos os workflows bb-framework-. Uma candidata adulterada não é promovida. Os workflows atuais continuam ao lado da esteira nova durante a transição.

## Permissões

Nenhum comando local muda ambientes, secrets, rulesets ou configurações do quadro. Os botões usam o PROJECT_TOKEN já configurado; publicação exige decisão registrada e aprovação do ambiente production. A simulação continua padrão nos botões.

## Resultados

O lançador continua template → init → generate --pipeline → verify. Assets publicados mantêm bigbang-vX.Y.Z.tar.gz e bigbang-vX.Y.Z.tar.gz.sha256, sem renomear para rc ou universal. Os clientes seguem baixando os mesmos nomes pelo bb update.

## Testes

`.bigbang/tests/test_framework_pipeline.py` cobre configuração, geração idempotente, guardas, isolamento de clientes, preparação da versão, reprodutibilidade, promoção e adulteração. `.bigbang/tests/test_launcher.py` verifica o template versionado e toda a Fundação.

## Referência da implementação

- [.bigbang/bb/framework.py](https://github.com/BrunodosSantosVaz/big-bang/blob/87907c3/.bigbang/bb/framework.py)
- [.bigbang/pipeline/framework/files/.github/workflows/bb-candidate.yml.tmpl](https://github.com/BrunodosSantosVaz/big-bang/blob/87907c3/.bigbang/pipeline/framework/files/.github/workflows/bb-candidate.yml.tmpl)
- [.bigbang/pipeline/framework/files/.github/workflows/bb-gate.yml](https://github.com/BrunodosSantosVaz/big-bang/blob/87907c3/.bigbang/pipeline/framework/files/.github/workflows/bb-gate.yml)
- [.bigbang/pipeline/framework/scripts/testes-candidata.sh](https://github.com/BrunodosSantosVaz/big-bang/blob/87907c3/.bigbang/pipeline/framework/scripts/testes-candidata.sh)
- [.github/workflows/bb-framework-board-report.yml](https://github.com/BrunodosSantosVaz/big-bang/blob/87907c3/.github/workflows/bb-framework-board-report.yml)
- [.github/workflows/bb-framework-candidate.yml](https://github.com/BrunodosSantosVaz/big-bang/blob/87907c3/.github/workflows/bb-framework-candidate.yml)
- [.github/workflows/bb-framework-cleanup.yml](https://github.com/BrunodosSantosVaz/big-bang/blob/87907c3/.github/workflows/bb-framework-cleanup.yml)
- [.github/workflows/bb-framework-codeql.yml](https://github.com/BrunodosSantosVaz/big-bang/blob/87907c3/.github/workflows/bb-framework-codeql.yml)
- [.github/workflows/bb-framework-controller.yml](https://github.com/BrunodosSantosVaz/big-bang/blob/87907c3/.github/workflows/bb-framework-controller.yml)
- [.github/workflows/bb-framework-create-branches.yml](https://github.com/BrunodosSantosVaz/big-bang/blob/87907c3/.github/workflows/bb-framework-create-branches.yml)
- [.github/workflows/bb-framework-cut-release.yml](https://github.com/BrunodosSantosVaz/big-bang/blob/87907c3/.github/workflows/bb-framework-cut-release.yml)
- [.github/workflows/bb-framework-gate.yml](https://github.com/BrunodosSantosVaz/big-bang/blob/87907c3/.github/workflows/bb-framework-gate.yml)
- [.github/workflows/bb-framework-merge-pr.yml](https://github.com/BrunodosSantosVaz/big-bang/blob/87907c3/.github/workflows/bb-framework-merge-pr.yml)
- [.github/workflows/bb-framework-publish-maintenance.yml](https://github.com/BrunodosSantosVaz/big-bang/blob/87907c3/.github/workflows/bb-framework-publish-maintenance.yml)
- [.github/workflows/bb-framework-publish.yml](https://github.com/BrunodosSantosVaz/big-bang/blob/87907c3/.github/workflows/bb-framework-publish.yml)
- [.github/workflows/bb-framework-qa-reject.yml](https://github.com/BrunodosSantosVaz/big-bang/blob/87907c3/.github/workflows/bb-framework-qa-reject.yml)
- [.github/workflows/bb-framework-start-sprint.yml](https://github.com/BrunodosSantosVaz/big-bang/blob/87907c3/.github/workflows/bb-framework-start-sprint.yml)
