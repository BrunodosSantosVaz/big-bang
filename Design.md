# Design e experiência

## Identidade e interfaces

A identidade é o ícone aprovado do Big Bang; o Social preview preparado mede 1280×640, PNG abaixo de 1 MB, com nome, finalidade e referência do repositório. [Imagem para upload](https://raw.githubusercontent.com/wiki/BrunodosSantosVaz/big-bang/assets/social-preview.png). O upload em Settings é separado da criação da imagem: a automação consulta se o GitHub usa imagem personalizada e não declara sucesso presumido.

O produto fornece CLI, formulários GitHub, comentários de decisão, painéis e Wiki; não possui telas de aplicativo web próprias. Protótipos de cada sistema são decisões da Fundação F3, não telas do framework. Contratos de design permanecem arquivos funcionais quando consumidos pelo código.

## Estados, navegação e acessibilidade

CLI comunica sucesso, bloqueio e falha em texto com códigos estáveis, sem depender apenas de cor. A Wiki usa títulos, índice lateral, tabelas com cabeçalhos, texto alternativo em imagens e caminhos separados de uso e referência. Formulários expõem contexto, critérios e decisões; cards refletem o estado de trabalho sem conferir poderes de edição ao público.

## Decisões

O framework não impõe biblioteca de interface aos consumidores. Fonte oficial de design público é a Wiki; os arquivos que o app precisa para identidade, tokens e contratos continuam no código. Veja [documentação pública](Documentacao-publica) e [guia inicial](Guia-de-inicio).
