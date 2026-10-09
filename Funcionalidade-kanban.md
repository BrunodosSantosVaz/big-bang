# Movimentação de cards

Funcionalidade `BB-F-032` · requisito `RF-BB-032` · versão documentada **2.0.1** · código `40dbac7236dafdc0453a8c427fff5666a7f55da4`.

## Finalidade

Manter os cards coerentes com issues, labels, branches, PRs e CI sem transformar arrastar coluna em decisão do dono.

## Atores

Pessoa responsável pelo projeto, IA com posse confirmada e automações explicitamente autorizadas.

## Pré-condições

Repositório e raiz corretos, versão instalada e configuração compatível. Para operações de escrita, exige-se autorização vigente, branch adequada e acesso ao recurso envolvido; consultas não conferem permissão adicional.

## Fluxo principal

Interpretar eventos e respostas do formulário, consultar painéis, mover status e registrar Sprint, Épico e Versão; apresentar quadro completo em Ver painéis.

## Validações

Campos e IDs vêm do GitHub; a edição de um campo não restaura decisões antigas de outros campos; erro externo não é mascarado.

## Alternativas e erros

Evento desconhecido não gera entrega fictícia; cartão ausente é incluído quando aplicável; falha de consulta interrompe a operação.

## Permissões

Leitura usa permissões mínimas do repositório. Operações locais respeitam a posse e worktree; escrita no GitHub exige acesso explícito. Esta funcionalidade não concede novas permissões a visitantes nem substitui decisões exigidas pelo fluxo.

## Resultados

Resultado esperado: Manter os cards coerentes com issues, labels, branches, PRs e CI sem transformar arrastar coluna em decisão do dono. O retorno e os arquivos afetados são conferidos pelos cenários rastreados abaixo; falha impede considerar a operação concluída.

## Referência da implementação

Os símbolos abaixo compõem o inventário real do módulo, incluindo auxiliares internos; não representam APIs públicas independentes.

### kanban.sh

[Implementação revisada](https://github.com/BrunodosSantosVaz/big-bang/blob/40dbac7236dafdc0453a8c427fff5666a7f55da4/.bigbang/esteira/nucleo/scripts/kanban.sh).

### projeto.sh

[Implementação revisada](https://github.com/BrunodosSantosVaz/big-bang/blob/40dbac7236dafdc0453a8c427fff5666a7f55da4/.bigbang/esteira/nucleo/scripts/projeto.sh).

### ver-paineis.sh

[Implementação revisada](https://github.com/BrunodosSantosVaz/big-bang/blob/40dbac7236dafdc0453a8c427fff5666a7f55da4/.bigbang/esteira/nucleo/scripts/ver-paineis.sh).


## Cenários e rastreabilidade

- [`.bigbang/tests/test_kanban_mesclar.py:test_epico_novo_vai_para_brainstorm_com_labels_do_formulario`](https://github.com/BrunodosSantosVaz/big-bang/blob/40dbac7236dafdc0453a8c427fff5666a7f55da4/.bigbang/tests/test_kanban_mesclar.py)
- [`.bigbang/tests/test_kanban_mesclar.py:test_edicao_so_muda_o_que_mudou`](https://github.com/BrunodosSantosVaz/big-bang/blob/40dbac7236dafdc0453a8c427fff5666a7f55da4/.bigbang/tests/test_kanban_mesclar.py)
- [`.bigbang/tests/test_kanban_mesclar.py:test_edicao_sem_mudanca_no_formulario_nao_falha`](https://github.com/BrunodosSantosVaz/big-bang/blob/40dbac7236dafdc0453a8c427fff5666a7f55da4/.bigbang/tests/test_kanban_mesclar.py)
- [`.bigbang/tests/test_kanban_mesclar.py:test_decisoes_do_dono_movem_o_epico`](https://github.com/BrunodosSantosVaz/big-bang/blob/40dbac7236dafdc0453a8c427fff5666a7f55da4/.bigbang/tests/test_kanban_mesclar.py)
- [`.bigbang/tests/test_kanban_mesclar.py:test_sem_prototipo_vai_direto_para_proxima_sprint`](https://github.com/BrunodosSantosVaz/big-bang/blob/40dbac7236dafdc0453a8c427fff5666a7f55da4/.bigbang/tests/test_kanban_mesclar.py)
- [`.bigbang/tests/test_kanban_mesclar.py:test_bug_com_severidade`](https://github.com/BrunodosSantosVaz/big-bang/blob/40dbac7236dafdc0453a8c427fff5666a7f55da4/.bigbang/tests/test_kanban_mesclar.py)
- [`.bigbang/tests/test_kanban_mesclar.py:test_ciclo_de_uma_tarefa`](https://github.com/BrunodosSantosVaz/big-bang/blob/40dbac7236dafdc0453a8c427fff5666a7f55da4/.bigbang/tests/test_kanban_mesclar.py)
- [`.bigbang/tests/test_kanban_mesclar.py:test_ci_verde_com_revisao_humana_vai_para_validar_pr`](https://github.com/BrunodosSantosVaz/big-bang/blob/40dbac7236dafdc0453a8c427fff5666a7f55da4/.bigbang/tests/test_kanban_mesclar.py)
- [`.bigbang/tests/test_kanban_mesclar.py:test_ci_verde_com_revisao_ia_fica`](https://github.com/BrunodosSantosVaz/big-bang/blob/40dbac7236dafdc0453a8c427fff5666a7f55da4/.bigbang/tests/test_kanban_mesclar.py)
- [`.bigbang/tests/test_kanban_mesclar.py:test_workflow_fornece_variaveis_publicas_dos_paineis`](https://github.com/BrunodosSantosVaz/big-bang/blob/40dbac7236dafdc0453a8c427fff5666a7f55da4/.bigbang/tests/test_kanban_mesclar.py)
- [`.bigbang/tests/test_kanban_mesclar.py:test_merge_de_testes_cria_proxima_tarefa_com_env_real_do_workflow`](https://github.com/BrunodosSantosVaz/big-bang/blob/40dbac7236dafdc0453a8c427fff5666a7f55da4/.bigbang/tests/test_kanban_mesclar.py)
- [`.bigbang/tests/test_kanban_mesclar.py:test_merge_final_integra_com_env_real_do_workflow`](https://github.com/BrunodosSantosVaz/big-bang/blob/40dbac7236dafdc0453a8c427fff5666a7f55da4/.bigbang/tests/test_kanban_mesclar.py)
- [`.bigbang/tests/test_kanban_mesclar.py:test_aprovado_e_verde_mescla`](https://github.com/BrunodosSantosVaz/big-bang/blob/40dbac7236dafdc0453a8c427fff5666a7f55da4/.bigbang/tests/test_kanban_mesclar.py)
- [`.bigbang/tests/test_kanban_mesclar.py:test_espera_sem_aprovacao_ou_checks`](https://github.com/BrunodosSantosVaz/big-bang/blob/40dbac7236dafdc0453a8c427fff5666a7f55da4/.bigbang/tests/test_kanban_mesclar.py)
- [`.bigbang/tests/test_kanban_mesclar.py:test_so_a_execucao_mais_recente_do_check_conta`](https://github.com/BrunodosSantosVaz/big-bang/blob/40dbac7236dafdc0453a8c427fff5666a7f55da4/.bigbang/tests/test_kanban_mesclar.py)
- [`.bigbang/tests/test_kanban_mesclar.py:test_nunca_na_main`](https://github.com/BrunodosSantosVaz/big-bang/blob/40dbac7236dafdc0453a8c427fff5666a7f55da4/.bigbang/tests/test_kanban_mesclar.py)
- [`.bigbang/tests/test_kanban_mesclar.py:test_develop_so_recebe_fundacao_framework_e_actions`](https://github.com/BrunodosSantosVaz/big-bang/blob/40dbac7236dafdc0453a8c427fff5666a7f55da4/.bigbang/tests/test_kanban_mesclar.py)
- [`.bigbang/tests/test_kanban_mesclar.py:test_teste_com_revisao_humana_exige_testes_aprovados`](https://github.com/BrunodosSantosVaz/big-bang/blob/40dbac7236dafdc0453a8c427fff5666a7f55da4/.bigbang/tests/test_kanban_mesclar.py)
- [`.bigbang/tests/test_kanban_mesclar.py:test_ultimo_merge_dispara_integrar_release`](https://github.com/BrunodosSantosVaz/big-bang/blob/40dbac7236dafdc0453a8c427fff5666a7f55da4/.bigbang/tests/test_kanban_mesclar.py)
- [`.bigbang/tests/test_kanban_mesclar.py:test_simular`](https://github.com/BrunodosSantosVaz/big-bang/blob/40dbac7236dafdc0453a8c427fff5666a7f55da4/.bigbang/tests/test_kanban_mesclar.py)

[Requisitos](Requisitos) · [Matriz de rastreabilidade](Rastreabilidade) · [Referência CLI](Referencia-CLI)

## Fontes rastreadas

- [`.bigbang/esteira/nucleo/scripts/kanban.sh`](https://github.com/BrunodosSantosVaz/big-bang/blob/40dbac7236dafdc0453a8c427fff5666a7f55da4/.bigbang/esteira/nucleo/scripts/kanban.sh)
- [`.bigbang/esteira/nucleo/scripts/projeto.sh`](https://github.com/BrunodosSantosVaz/big-bang/blob/40dbac7236dafdc0453a8c427fff5666a7f55da4/.bigbang/esteira/nucleo/scripts/projeto.sh)
- [`.bigbang/esteira/nucleo/scripts/ver-paineis.sh`](https://github.com/BrunodosSantosVaz/big-bang/blob/40dbac7236dafdc0453a8c427fff5666a7f55da4/.bigbang/esteira/nucleo/scripts/ver-paineis.sh)
