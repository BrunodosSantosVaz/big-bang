# Esteira própria do framework

Funcionalidade `BB-F-056` · requisito `RF-BB-056` · versão documentada **2.0.1** · código `d31debea19ba2421e19b6999dd3acef49a62ed36`.

## Finalidade

Gerenciar o próprio framework pelo fluxo agrupador da v3, sem fundar o template nem instalar a esteira dos sistemas antes da F5.

## Atores

O dono dispara os botões de release; as IAs implementam tarefas; o controlador acompanha o quadro; o GitHub Actions verifica e publica candidatas.

## Pré-condições

O repositório deve ser BrunodosSantosVaz/big-bang. A configuração exclusiva `.bigbang-framework.toml` usa schema em inglês, perfil compiled, sistema universal, fluxo grouping e modo flash. O quadro único e os controles GitHub exigem bootstrap explícito do dono; o número zero indica configuração pendente.

## Fluxo principal

`bb generate --framework` compõe os workflows v3 com prefixo bb-framework- e guarda de repositório em cada job. As skills e instruções iniciais continuam disponíveis no template. Antes da primeira escrita, o preparo exige manifesto documental válido, inventário completo de fontes rastreadas e não rastreadas e hashes atuais; manifesto ausente/inválido ou fonte sem cobertura recusa o corte. O corte grava a versão e `bb framework prepare` atualiza VERSION, o modelo, snapshots de clientes, workflows e CHECKSUMS. A candidata publica pacote reprodutível, arquivo .sha256, SBOM e atestação. A publicação passa pelo portão do fluxo agrupador e promove os mesmos bytes.

## Validações

Actions permanecem fixadas por SHA, runners por versão e permissões são declaradas. Gate agrega os testes do framework, Docker real, shellcheck, gitleaks e regras de PR; a documentação e comunidade remota são verificadas. O pacote é reconstruído e comparado na candidata. A promoção confere SHA-256 antes de criar a release.

O framework não passa pela Fundação de um sistema. Quando seu manifesto público não declara STACK.md, a guarda lista todas as dependências diretas de execução: nenhuma dependência é aceita sem tabela aprovada, e ecossistema não suportado continua bloqueante. Se STACK.md está declarado, sua página e tabela continuam obrigatórias. A política vem da configuração confiável da base; o conteúdo do PR não a escolhe.

## Alternativas e erros

Templates sem identidade Git permanecem não fundados. Fora da origem, verify recusa a configuração exclusiva. Init remove essa configuração; F5 remove todos os workflows bb-framework-. Uma candidata adulterada não é promovida. Os workflows atuais continuam ao lado da esteira nova durante a transição.

## Permissões

Nenhum comando local muda ambientes, secrets, rulesets ou configurações do quadro. Os botões usam o PROJECT_TOKEN já configurado; publicação exige decisão registrada e aprovação do ambiente production. A simulação continua padrão nos botões.

## Resultados

O lançador continua template → init → generate --pipeline → verify. Assets publicados mantêm bigbang-vX.Y.Z.tar.gz e bigbang-vX.Y.Z.tar.gz.sha256, sem renomear para rc ou universal. Os clientes seguem baixando os mesmos nomes pelo bb update.

A implantação é dividida: primeiro o bootstrap coloca o suporte e os templates na develop confiável, sem a configuração exclusiva na raiz nem workflows novos ativos; comandos que exigem configuração leem o fixture interno revisado apenas na origem. Leituras opcionais e geração explícita mantêm a exigência do arquivo exclusivo. O PR seguinte ativa a configuração e os 13 workflows. O gate conserva os checks e executa regras usando código da base. Preparar a versão confere os hashes documentais atuais antes de alterar qualquer arquivo e atualiza somente os hashes derivados dessa mudança de versão; alterações funcionais sem documentação são recusadas.

## Referência da implementação

Os símbolos abaixo compõem o inventário real do módulo, incluindo auxiliares internos; não representam APIs públicas independentes.

### framework.py

[Implementação revisada](https://github.com/BrunodosSantosVaz/big-bang/blob/d31debea19ba2421e19b6999dd3acef49a62ed36/.bigbang/bb/framework.py).

| Símbolo | Linha |
| --- | --- |
| `repository` | 17 |
| `load` | 28 |
| `problems` | 60 |
| `stack_problems` | 76 |
| `prepare` | 88 |
| `candidate` | 141 |
| `promote` | 148 |
| `register` | 185 |
| `_prepare` | 196 |
| `_candidate` | 201 |

### config.toml

[Implementação revisada](https://github.com/BrunodosSantosVaz/big-bang/blob/d31debea19ba2421e19b6999dd3acef49a62ed36/.bigbang/pipeline/framework/config.toml).

### bb-candidate.yml.tmpl

[Implementação revisada](https://github.com/BrunodosSantosVaz/big-bang/blob/d31debea19ba2421e19b6999dd3acef49a62ed36/.bigbang/pipeline/framework/files/.github/workflows/bb-candidate.yml.tmpl).

### bb-gate.yml

[Implementação revisada](https://github.com/BrunodosSantosVaz/big-bang/blob/d31debea19ba2421e19b6999dd3acef49a62ed36/.bigbang/pipeline/framework/files/.github/workflows/bb-gate.yml).

### testes-candidata.sh

[Implementação revisada](https://github.com/BrunodosSantosVaz/big-bang/blob/d31debea19ba2421e19b6999dd3acef49a62ed36/.bigbang/pipeline/framework/scripts/testes-candidata.sh).


## Cenários e rastreabilidade

- [`.bigbang/tests/test_framework_stack.py:test_public_framework_without_runtime_packages_passes_the_content_gate`](https://github.com/BrunodosSantosVaz/big-bang/blob/d31debea19ba2421e19b6999dd3acef49a62ed36/.bigbang/tests/test_framework_stack.py)
- [`.bigbang/tests/test_framework_stack.py:test_framework_runtime_package_without_an_approved_table_is_refused`](https://github.com/BrunodosSantosVaz/big-bang/blob/d31debea19ba2421e19b6999dd3acef49a62ed36/.bigbang/tests/test_framework_stack.py)
- [`.bigbang/tests/test_framework_stack.py:test_framework_unreadable_dependency_ecosystem_is_still_refused`](https://github.com/BrunodosSantosVaz/big-bang/blob/d31debea19ba2421e19b6999dd3acef49a62ed36/.bigbang/tests/test_framework_stack.py)
- [`.bigbang/tests/test_framework_stack.py:test_pr_content_cannot_select_the_framework_policy_for_a_system_base`](https://github.com/BrunodosSantosVaz/big-bang/blob/d31debea19ba2421e19b6999dd3acef49a62ed36/.bigbang/tests/test_framework_stack.py)
- [`.bigbang/tests/test_framework_stack.py:test_a_declared_stack_page_is_required_even_for_the_framework`](https://github.com/BrunodosSantosVaz/big-bang/blob/d31debea19ba2421e19b6999dd3acef49a62ed36/.bigbang/tests/test_framework_stack.py)
- [`.bigbang/tests/test_framework_stack.py:test_a_declared_stack_keeps_the_normal_approved_package_table`](https://github.com/BrunodosSantosVaz/big-bang/blob/d31debea19ba2421e19b6999dd3acef49a62ed36/.bigbang/tests/test_framework_stack.py)
- [`.bigbang/tests/test_framework_stack.py:test_standalone_framework_stack_guard_uses_the_same_checks`](https://github.com/BrunodosSantosVaz/big-bang/blob/d31debea19ba2421e19b6999dd3acef49a62ed36/.bigbang/tests/test_framework_stack.py)

[Requisitos](Requisitos) · [Matriz de rastreabilidade](Rastreabilidade) · [Referência CLI](Referencia-CLI)


## Fontes rastreadas

- [`.bigbang/bb/framework.py`](https://github.com/BrunodosSantosVaz/big-bang/blob/d31debea19ba2421e19b6999dd3acef49a62ed36/.bigbang/bb/framework.py)
- [`.bigbang/pipeline/framework/config.toml`](https://github.com/BrunodosSantosVaz/big-bang/blob/d31debea19ba2421e19b6999dd3acef49a62ed36/.bigbang/pipeline/framework/config.toml)
- [`.bigbang/pipeline/framework/files/.github/workflows/bb-candidate.yml.tmpl`](https://github.com/BrunodosSantosVaz/big-bang/blob/d31debea19ba2421e19b6999dd3acef49a62ed36/.bigbang/pipeline/framework/files/.github/workflows/bb-candidate.yml.tmpl)
- [`.bigbang/pipeline/framework/files/.github/workflows/bb-gate.yml`](https://github.com/BrunodosSantosVaz/big-bang/blob/d31debea19ba2421e19b6999dd3acef49a62ed36/.bigbang/pipeline/framework/files/.github/workflows/bb-gate.yml)
- [`.bigbang/pipeline/framework/scripts/testes-candidata.sh`](https://github.com/BrunodosSantosVaz/big-bang/blob/d31debea19ba2421e19b6999dd3acef49a62ed36/.bigbang/pipeline/framework/scripts/testes-candidata.sh)
