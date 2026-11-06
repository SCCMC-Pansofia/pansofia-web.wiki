# Arquitetura: Internet, Intranet e Extranet

A plataforma desenvolvida para o Sebo Pansofia é estruturada em três pilares: **Internet**, **Intranet** e **Extranet**. Essa divisão organiza as funcionalidades de acordo com os diferentes usuários e suas necessidades.

- A **Internet** é destinada aos clientes e ao público geral, concentrando as funcionalidades de consulta e compra dos produtos.
- A **Intranet** é destinada aos usuários internos, sendo responsável pelo gerenciamento do acervo, do estoque, dos usuários e demais funções administrativas.
- A **Extranet** é destinada a usuários externos autorizados, como fornecedores, vendedores e possíveis parceiros, facilitando a comunicação e o relacionamento comercial com a empresa.

## Internet

Área pública da plataforma, destinada aos clientes e potenciais clientes. O objetivo é ampliar a visibilidade do acervo e facilitar o acesso aos produtos. As funcionalidades abordadas são, de acordo com os requisitos da ementa da disciplina:

- Área para o público geral (*homepage*), com serviços recomendados, como seções de navegação por categorias e itens mais vendidos; realização de pedidos e reservas; pesquisa de títulos.
- Seções de produtos disponíveis para compra, com preços e informações como avaliações de clientes e estado dos títulos, além da administração do carrinho de compras.
- Área de contato e comunicação, como "fale conosco" e informações institucionais.
- Formulário de interesse em venda de produtos para compor o acervo da empresa.

## Intranet

Área totalmente privada da plataforma, disponível apenas para o administrador e para funcionários com permissão de administrador. O objetivo é auxiliar na administração de estoque e acervo. As funcionalidades abordadas são:

- Área para os colaboradores da organização, com cadastro e login de contas autenticadas e criptografadas, podendo conter comunicados internos.
- Administração do estoque do acervo: cadastro, remoção e acompanhamento do estoque de títulos.
- Acompanhamento das avaliações.
- Ligação a chats privados com colaboradores da Extranet.

## Extranet

Área destinada a pessoas externas, com foco em fornecedores, parceiros, associados, acionistas, voluntários e clientes *previamente autorizados*. Pode conter, por exemplo: acompanhamento de solicitações, consulta de documentos, pedidos, inscrições, histórico de atendimento e área de parceiros.

O módulo é destinado a usuários externos autorizados, como fornecedores, vendedores e parceiros comerciais, com o objetivo de facilitar a comunicação e o relacionamento desses usuários com a empresa. As funcionalidades abordadas são:

- Cadastro e gerenciamento de fornecedores ou parceiros associados.
- Envio de propostas de fornecimento (doações e vendas).
- Registro dos produtos oferecidos e acompanhamento das propostas.
- Consulta ao histórico de propostas e negociações.
- Participação em eventos.
- Solicitação de participação do Sebo em um evento cultural ou semelhante.
- Anúncio de lançamentos de livros.

## Matriz de acesso

O **Quadro 3** representa as atribuições de cada nível de acesso e visibilidade do site em relação aos usuários.

| Usuário | Internet | Intranet | Extranet |
| --- | --- | --- | --- |
| **Cliente** | Acesso às funções básicas de marketplace: comentários, conta, compra etc. | Sem acesso. | Sem acesso. |
| **Proprietário** | Acesso às funções básicas de marketplace: comentários, conta, compra etc. | Acesso total sobre as contas dos funcionários e sobre o catálogo do sistema. | Acesso total às funções de chat privado de linha direta com fornecedores; agenda privada; acesso ao chat dos funcionários com fornecedores; formulário de requisição de entrega. |
| **Funcionário** | Acesso às funções básicas de marketplace: comentários, conta, compra etc. | Acesso dependente das permissões dadas pelo dono, podendo ter potencialmente as mesmas permissões do dono, exceto a manipulação da conta do dono. | Acesso limitado às funções de chat privado e agenda privada. |

O **Quadro 4** mostra quais funcionalidades estão contidas em cada nível de acesso. Uma funcionalidade pode compor mais de um nível, o que significa que diferentes usuários podem utilizá-la.

| Funcionalidade | Requisitos | Internet | Intranet | Extranet |
| --- | --- | :---: | :---: | :---: |
| Consultar catálogo | RF01, RF09, RF10, RF12 | ✓ | ✓ | Limitado |
| Pesquisar produtos | | ✓ | ✓ | — |
| Comprar | | ✓ | — | — |
| Reservar produto | | ✓ | ✓ | — |
| Editar estoque | | — | ✓ | — |
| Gerenciar funcionários | | — | ✓ | — |
| Avaliar produto | | ❓ | ✓ | — |
| Responder avaliação | | — | ✓ | — |
| Cadastrar fornecedor | | — | ✓ | ✓ |
| Enviar proposta | | — | — | ✓ |
| Negociar fornecimento | | — | ✓ | ✓ |
| Gerenciar permissões | | — | ✓ | — |

❓ = célula em branco no relatório original, a confirmar pelo grupo (o RF06 prevê que o cliente avalie suas compras).
<!-- REVISAR: no Quadro 4 original, "Avaliar produto" estava sem marcação em Internet e marcado em Intranet, e "Gerenciar permissões" estava sem marcação em Extranet (aqui preenchido com "—"). -->

## Mapa do site

O mapa proposto da plataforma (Figura 1):

```text
Sebo Pansofia
├── Internet
│   ├── Home
│   ├── Catálogo
│   │   ├── Livros
│   │   ├── HQs
│   │   ├── Mangás
│   │   ├── Vinis
│   │   └── CDs
│   ├── Produto
│   ├── Carrinho
│   ├── Checkout
│   ├── Reservas
│   ├── Minha Conta
│   ├── Avaliações
│   ├── Recomendações
│   ├── Sobre
│   └── Contato
├── Intranet
│   ├── Dashboard
│   ├── Produtos
│   ├── Estoque
│   ├── Pedidos
│   ├── Avaliações
│   ├── Funcionários
│   ├── Permissões
│   └── Configurações
└── Extranet
    ├── Dashboard
    ├── Perfil
    ├── Propostas
    ├── Produtos oferecidos
    ├── Negociações
    ├── Histórico
    ├── Eventos
    └── Chat
```

*Figura 1: Mapa do site "Pansofia".*
