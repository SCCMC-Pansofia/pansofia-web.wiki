# Desenvolvimento Front-End

O front-end da plataforma é construído com três tecnologias, cada uma com responsabilidades bem definidas.

## HTML

Responsável pela estrutura básica das páginas:

- cabeçalho;
- menus;
- formulários;
- catálogo;
- produtos;
- rodapé.

## CSS

Responsável pela parte visual das páginas e por sua adaptabilidade:

- identidade visual;
- responsividade;
- layout;
- tipografia;
- acessibilidade;
- adaptação para celular/desktop.

## JavaScript

Responsável pelos comportamentos dinâmicos das páginas:

- filtros;
- pesquisa;
- carrinho;
- validação de formulários;
- interação com menus;
- atualizações dinâmicas.

## Stack atual

O protótipo navegável está no [repositório do código](https://github.com/SCCMC-Pansofia/pansofia-web), na branch `SCCMC_Pansofia.-Alpha`, e pode ser acessado em [sccmc-pansofia.github.io/pansofia-web](https://sccmc-pansofia.github.io/pansofia-web/).

- **JavaScript puro (módulos ES) com Vite**, sem framework. As páginas são funções que devolvem HTML, organizadas em `src/pages/` (Internet, Intranet e Extranet).
- **Roteamento por hash** (`#/catalogo`, `#/intranet`, `#/extranet`), o que funciona bem no GitHub Pages.
- **Dados fictícios** em `src/data.js`, sem back-end nem banco de dados nesta etapa.
- **Publicação automática** no GitHub Pages por GitHub Actions a cada push na branch.

A branch `main` ainda contém o projeto base em Vue 3 + Vite, que não é o usado no protótipo.

> [!NOTE]
> 🚧 A documentação da implementação (estrutura de pastas, componentes, bibliotecas e decisões técnicas) ainda será adicionada.

As telas que servem de base para o front-end estão em [Protótipos](Prototipos). Os requisitos de responsividade e acessibilidade (RNF01 e RNF05) estão em [Requisitos](Requisitos).