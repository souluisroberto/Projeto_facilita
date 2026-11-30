# Projeto facilita

Página inicial minimalista com estética *liquid glass* sobre fundo cinza, desenvolvida por **Luis Roberto Dos Anjos Braga** para centralizar o acesso rápido a painéis e ferramentas em uma grade de 2 linhas expansível horizontalmente.

## Projetos Padrão

- **Painel Blitz** — `https://souluisroberto.github.io/painel_blitz/`
- **Painel Termo** — `https://souluisroberto.github.io/painel_termo/`
- **Painel P_Zona** — `https://souluisroberto.github.io/painel_pzona/`
- **Coletor Estoque** — `https://souluisroberto.github.io/coletor_estoque`

## Funcionalidades

- **Visual Liquid Glass:** Cartões e assinatura com transparência, desfoque de fundo (`backdrop-filter`), bordas iluminadas e brilho sutil sobre fundo cinza.
- **Grade 2xN com Rolagem Lateral:** Mantém duas linhas e expande para o lado conforme novos atalhos são adicionados, com rolagem suave, inércia (*momentum*), retorno elástico nas bordas e deslocamento/inclinação dinâmica do vidro durante o movimento.
- **Animação de Expansão ao Clicar:** Ao clicar em um cartão, ele expande suavemente na tela antes de abrir o link em uma nova aba.
- **Persistência Local:** Os atalhos cadastrados, editados ou reordenados ficam salvos no `localStorage` do navegador (chave `projeto_facilita_shortcuts_v3`), com opção de restaurar os padrões.

## Como Executar

1. Salve o código da página como `index.html`.
2. Abra o arquivo `index.html` diretamente em qualquer navegador moderno (ou publique via GitHub Pages).