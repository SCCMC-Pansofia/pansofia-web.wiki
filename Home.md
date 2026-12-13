# Sebo Pansofia · Sistema de Cadastro e Catalogação de Mídias Culturais (S.C.C.M.C.)

Bem-vindo(a) à wiki do projeto! Aqui está reunida toda a documentação do **S.C.C.M.C.**, uma plataforma web de catalogação, busca e venda de mídias culturais físicas (livros, HQs, mangás, vinis e CDs), desenvolvida para o **Sebo Pansofia**, em Santos/SP.

## Ficha do projeto

| | |
| --- | --- |
| **Projeto** | Sistema de Cadastro e Catalogação de Mídias Culturais (S.C.C.M.C.) |
| **Empresa parceira** | Sebo Pansofia (centro de Santos/SP) |
| **Instituição** | FATEC Santos – Rubens Lara |
| **Curso** | ADS – Análise e Desenvolvimento de Sistemas |
| **Disciplinas** | Projeto Integrador I (ADS I) e Projeto Integrador II (ADS II) |
| **Protótipo (Figma)** | [Wireframe Pansofia](https://www.figma.com/site/hR2ychY2P7IqeQ2tr6U21q/Wireframe-Pansofia) |
| **Repositório do código** | [SCCMC-Pansofia/pansofia-web](https://github.com/SCCMC-Pansofia/pansofia-web) |

## O que o sistema se propõe a resolver

- **Catalogação padronizada** do acervo, que hoje depende da memória e do conhecimento tácito do proprietário.
- **Transparência sobre o estado de conservação** dos itens, por meio de vídeos padronizados enviados no cadastro, reduzindo disputas e devoluções indevidas.
- **Busca avançada** com filtros por gênero, preço, estado e localização.
- **Venda online e reservas** com regras claras, dando autonomia ao sebo e reduzindo a dependência de marketplaces de terceiros.
- **Gestão de equipe e permissões**, além de interação com o feedback dos clientes.
- **Segurança de dados e acessibilidade**, em conformidade com a LGPD.

## Como a plataforma está organizada

| Camada | Para quem | Foco |
| --- | --- | --- |
| **Internet** | Clientes e público geral | Consulta ao acervo, carrinho, compras, reservas e contato |
| **Intranet** | Proprietário e funcionários | Gestão de acervo, estoque, avaliações, funcionários e permissões |
| **Extranet** | Fornecedores, vendedores e parceiros autorizados | Propostas de fornecimento, negociações, eventos e chat privado |

Detalhes em [Arquitetura: Internet, Intranet e Extranet](Arquitetura-Internet-Intranet-Extranet).

## Mapa da documentação

Legenda: ✅ completo · 🚧 em andamento · 📝 a fazer

| Página | Conteúdo | Status |
| --- | --- | :---: |
| [Introdução](Introducao) | Contexto, organização parceira, público-alvo e diagnóstico | ✅ |
| [Levantamento de Informações](Levantamento-de-Informacoes) | Entrevista, observação *in loco* e respostas | ✅ |
| [Problema e Objetivos](Problema-e-Objetivos) | Problema identificado, objetivos e proposta de solução | ✅ |
| [Arquitetura: Internet, Intranet e Extranet](Arquitetura-Internet-Intranet-Extranet) | Módulos, matrizes de acesso e mapa do site | ✅ |
| [Requisitos](Requisitos) | Requisitos funcionais, de negócio e não funcionais | ✅ |
| [Documentação Funcional](Documentacao-Funcional) | Funcionalidades por módulo | ✅ |
| [Modelagem Lógica](Modelagem-Logica) | Fluxogramas das principais funcionalidades | ✅ |
| [Protótipos](Prototipos) | Protótipo de baixa fidelidade (telas públicas e painel administrativo) | ✅ |
| [Front-End](Front-End) | Responsabilidades de HTML, CSS e JavaScript | 🚧 |
| [Banco de Dados](Banco-de-Dados) | Modelo conceitual (entidades, atributos, relacionamentos e cardinalidades); dicionário de dados, modelo físico e DDL a fazer | 🚧 |
| [Segurança e LGPD](Seguranca-e-LGPD) | Plano de segurança e proteção de dados | 🚧 |
| [Resultados e Considerações Finais](Resultados-e-Consideracoes-Finais) | Testes, feedback, melhorias e conclusões | 🚧 |
| [Referências e Apêndices](Referencias-e-Apendices) | Bibliografia e anexos | 🚧 |
| [Equipe](Equipe) | Integrantes, frentes de trabalho e entregas | ✅ |

## Histórico dos documentos

Esta wiki consolida o conteúdo de dois relatórios do grupo:

1. **Relatório Final do Projeto Integrador I** (ADS I), entregue em 01/06/2026, com foco no levantamento de requisitos, modelagem lógica e protótipo de baixa fidelidade.
2. **4ª Entrega do Projeto Integrador ADS II**, ainda em elaboração, com foco na plataforma web (Internet, Intranet e Extranet), front-end, banco de dados, segurança e LGPD.
