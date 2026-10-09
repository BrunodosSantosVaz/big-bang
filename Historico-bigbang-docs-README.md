# Documentação do próprio Big Bang

- [`especificacao.md`](Especificacao): a especificação completa do framework (fonte única; não alterar sem
  decisão do dono).
- [`decisoes/`](https://github.com/BrunodosSantosVaz/big-bang/blob/89d2c98fbeaa721f4e2ed5acf2c0d65f8b3de9f9/.bigbang/docs/decisoes): ADRs do framework, no formato MADR.

## Manutenção do framework

- Toda mudança em `.bigbang/` precisa vir com o `.bigbang/CHECKSUMS` regravado:
  `python .bigbang/bin/bb.py checksums --escrever`. A CI roda `bb verificar` e reprova se ele estiver desatualizado.
- Depois de mudar um modelo, uma skill ou a versão, rode `python .bigbang/bin/bb.py gerar` para atualizar a camada
  gerada do próprio template (o `AGENTS.md` e as cópias das skills).
- Testes: `python -m unittest discover -s .bigbang/tests`.

## Imagens e plataformas

A candidata de deploy verifica cada combinação de serviço e plataforma configurada, conservando os digests
do índice. O [runbook Tsuru](Historico-bigbang-docs-deploy-tsuru#pesquisa-e-validação) descreve o SBOM por arquitetura e o primário
compatível; os passos de atualização estão em [MIGRACAO.md](https://github.com/BrunodosSantosVaz/big-bang/blob/89d2c98fbeaa721f4e2ed5acf2c0d65f8b3de9f9/.bigbang/MIGRACAO.md).
