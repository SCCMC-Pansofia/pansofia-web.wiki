# Protótipos de Baixa Fidelidade

A prototipagem de baixa fidelidade é a representação simples e inicial do sistema.

🎨 **Protótipo no Figma:** [Wireframe Pansofia](https://www.figma.com/site/hR2ychY2P7IqeQ2tr6U21q/Wireframe-Pansofia)

Os protótipos abaixo cobrem a área pública (Internet) e o painel administrativo (Intranet). As telas da Extranet ainda não constam no protótipo.

**Nesta página:** [Home](#homelanding-page) · [Cadastro e login](#cadastrologin) · [Catálogo](#catálogo-de-coleções) · [Produto](#página-de-produto) · [Livrista](#recomendações-do-livrista) · [Sobre](#sobre) · [Cadastro de produto](#cadastro-de-produto-painel-administrativo) · [Estoque](#controle-de-estoque) · [Avaliações](#gerenciamento-de-avaliações) · [Equipe](#gestão-de-equipe)

---

## Home/Landing Page

A *Homepage* do Sebo Pansofia funciona como a porta de entrada da experiência. Ela apresenta o acervo de forma editorial, combinando impacto visual com navegabilidade clara.

A seção inicial (Imagem 13) foi desenvolvida para comunicar imediatamente a proposta de valor do sebo, com uma *headline* em destaque. Também são disponibilizados botões de ação para explorar o catálogo e acessar as recomendações. A página possui ícones de acessibilidade e de Libras que ficam presentes em todas as páginas (Imagem 14).

![Imagem 13: Página Web — Homepage, parte superior](images/fig13-proto-home-topo.png)

*Imagem 13: Página Web — Homepage, parte superior.*

![Imagem 14: Botões de acessibilidade](images/fig14-proto-acessibilidade.png)

*Imagem 14: Botões de acessibilidade.*

A seção **"Navegue por Categoria"** (Imagem 15) foi projetada para facilitar a exploração do acervo de forma visual e intuitiva, apresentando uma grade com as principais categorias da plataforma (livros, quadrinhos, vinil e CDs). Cada categoria é acompanhada por uma imagem representativa, o que contribui para a identificação rápida dos conteúdos e torna a navegação mais atrativa.

![Imagem 15: Página Web — Homepage, navegação por categorias](images/fig15-proto-home-categorias.png)

*Imagem 15: Página Web — Homepage, navegação por categorias.*

A seção **"Os Mais Vendidos"** (Imagem 16) apresenta uma seleção editorial de produtos em destaque por meio de um carrossel horizontal, permitindo visualizar diferentes itens de forma dinâmica e organizada. Os produtos exibem informações relevantes, como identificação visual por *badges* e preços em reais, facilitando a navegação e incentivando a descoberta dos itens mais populares.

![Imagem 16: Página Web — Homepage, itens mais vendidos](images/fig16-proto-home-mais-vendidos.png)

*Imagem 16: Página Web — Homepage, itens mais vendidos.*

A seção de ***Newsletter*** foi construída para captar o e-mail dos usuários interessados em acompanhar novidades, lançamentos e recomendações do Sebo Pansofia (Imagem 17).

![Imagem 17: Página Web — Homepage, Newsletter](images/fig17-proto-home-newsletter.png)

*Imagem 17: Página Web — Homepage, Newsletter.*

O **rodapé** (Imagem 18) foi desenvolvido para estar presente na maior parte das telas do sistema, funcionando como um componente de navegação complementar. Apresenta informações institucionais, links de navegação organizados por categorias e páginas da empresa, além de dados de contato e elementos visuais alinhados à identidade editorial da plataforma. Por ser um componente reutilizado em diversas páginas, sua descrição aparece apenas nesta seção.

![Imagem 18: Página Web — Rodapé](images/fig18-proto-rodape.png)

*Imagem 18: Página Web — Rodapé.*

---

## Cadastro/Login

Esta seção abrange o fluxo de autenticação e gerenciamento de acessos da plataforma. Contempla o registro de novos usuários (Imagem 19.B), que permite a criação de contas de forma segura, e o login (Imagem 19.A), que valida as credenciais para garantir o acesso personalizado e protegido ao sistema.

| A. Login | B. Criação de novo usuário |
| :---: | :---: |
| ![Imagem 19.A: Página Web — Login](images/fig19-proto-login-cadastro-a.png) | ![Imagem 19.B: Página Web — Criação de novo usuário](images/fig19-proto-login-cadastro-b.png) |

*Imagem 19: A. Página Web — Login (esquerda); B. Criação de novo usuário (direita).*

Também há a versão de login para controle de acessos administrativos (Imagem 20), com telas específicas para funcionários e administradores, que garantem a validação de credenciais e o controle de permissões de acordo com o nível de acesso de cada colaborador. A partir dela, é possível acessar o registro e a atualização das informações essenciais do sebo (biografia, endereço e dados de contato), além do gerenciamento de estoque, pessoas e avaliações.

![Imagem 20: Página Web — Login de administrador ou funcionário](images/fig20-proto-login-admin.png)

*Imagem 20: Página Web — Login de administrador ou funcionário.*

---

## Catálogo de coleções

O catálogo (Imagem 21) oferece uma experiência de busca refinada, com filtros laterais e navegação por abas de tipo de mídia logo abaixo do *header*, agilizando o acesso ao acervo completo.

![Imagem 21: Página Web — Catálogo de coleções, pesquisa e filtros](images/fig21-proto-catalogo.png)

*Imagem 21: Página Web — Catálogo de coleções, pesquisa e filtros.*

A página foi desenvolvida para facilitar a navegação e a exploração do acervo, com abas superiores organizadas por tipo de mídia (Livros, Quadrinhos, Vinil e CDs), mantendo consistência com a navegação principal do site. A interface inclui uma *sidebar* de filtros com opções de formato, gênero, faixa de preço e condição dos itens, além de um destaque para adesão ao clube de membros da plataforma.

A área principal apresenta os produtos em uma grade de três colunas, com *badges* contextuais que destacam características como raridade ou edição limitada. Complementando a navegação, a tela conta com *breadcrumb* de localização, contador de resultados, ordenação dos produtos, paginação e um campo de busca para pesquisa direta no acervo.

---

## Página de produto

A página de produto (Imagem 22) apresenta cada exemplar com riqueza de informações e recursos exclusivos, como a prévia em vídeo, criando confiança antes da compra.

![Imagem 22: Página Web — Compra de um produto](images/fig22-proto-produto.png)

*Imagem 22: Página Web — Compra de um produto.*

A página apresenta as informações do item de forma detalhada e editorial, proporcionando uma experiência de navegação semelhante à de uma curadoria especializada. A interface inclui *breadcrumb* de navegação, identificação da edição e do ano do exemplar, além de título, autor e descrição editorial completa. A seção principal também traz a imagem da capa em destaque, botão para prévia em vídeo, a função de favoritar o item e informações técnicas, como ISBN e formato físico da obra. Complementando a experiência de compra, a página evidencia o preço promocional, o botão de compra em destaque e as informações de frete, além de acordeões informativos com detalhes sobre condição, procedência, envio e devoluções.

Logo abaixo da tela de compra, a seção **"Tesouros Semelhantes"** (Imagem 23) incentiva a descoberta de novos itens relacionados à curadoria do Sebo Pansofia, com recomendações rápidas de produtos semelhantes ao exemplar visualizado. Uma grade de produtos relacionados amplia a navegação pelo acervo e estimula a continuidade da exploração dentro da plataforma.

![Imagem 23: Página Web — "Tesouros semelhantes", itens relacionados](images/fig23-proto-tesouros-semelhantes.png)

*Imagem 23: Página Web — "Tesouros semelhantes", itens relacionados.*

---

## Recomendações do Livrista

Esta funcionalidade introduz um componente de curadoria humana e personalizada à plataforma, na seção "Recomendações do Livrista" (Imagem 24 e Imagem 25). O objetivo é destacar seleções exclusivas de títulos feitas por especialistas do sebo, agregando valor cultural à experiência de navegação. Ao combinar a expertise da equipe com as preferências do leitor, a tela estimula a descoberta de obras raras, clássicos ou achados do acervo, fortalecendo o vínculo com a comunidade e impulsionando o engajamento literário.

![Imagem 24: Página Web — Recomendações do Livrista, chamada e autores populares](images/fig24-proto-livrista-1.png)

*Imagem 24: Página Web — Recomendações do Livrista, chamada e autores populares.*

![Imagem 25: Página Web — Recomendações do Livrista, aclamados pela crítica e texto expositivo](images/fig25-proto-livrista-2.png)

*Imagem 25: Página Web — Recomendações do Livrista, aclamados pela crítica e texto expositivo.*

---

## Sobre

Esta interface corresponde à seção institucional ("Sobre", Imagem 26) da plataforma, projetada para consolidar o *branding* e estreitar o relacionamento com o usuário. Na área superior, a tela destaca a essência e o propósito do negócio por meio de um manifesto e de um breve histórico que contextualizam sua atuação cultural em Santos e região.

Na metade inferior, a interface prioriza a acessibilidade e o suporte ao cliente, com uma seção de localização integrada a um mapa interativo, informações diretas dos canais de atendimento (telefone e e-mail) e um formulário funcional para envio de mensagens, otimizando o canal de comunicação entre o público e a administração do sebo.

![Imagem 26: Página Web — Sobre, texto expositivo, localização e contato](images/fig26-proto-sobre.png)

*Imagem 26: Página Web — Sobre, texto expositivo, localização e contato.*

---

## Cadastro de produto (painel administrativo)

O painel de administrador segue um tema escuro com acentos em vermelho escuro, diferenciando visualmente a área restrita da interface pública e oferecendo uma experiência focada para os curadores.

![Imagem 27: Página Web — Cadastro de Produto, campos iniciais e upload de capa](images/fig27-proto-cadastro-produto-1.png)

*Imagem 27: Página Web — Cadastro de Produto, campos iniciais e upload de capa.*

![Imagem 28: Página Web — Cadastro de Produto, campos de preenchimento, pesquisa por ISBN e upload de vídeo](images/fig28-proto-cadastro-produto-2.png)

*Imagem 28: Página Web — Cadastro de Produto, campos de preenchimento, pesquisa por ISBN e upload de vídeo.*

O painel de cadastros (Imagem 27 e Imagem 28) centraliza o cadastro e a gestão do acervo. A estrutura conta com uma *sidebar* de navegação com as seções "Visão Geral", "Cadastrar", "Editar", "Equipe", "Estoque" e "Avaliações".
<!-- REVISAR: o relatório original dizia que apenas a tela de cadastro estava representada no protótipo, mas as telas de Estoque, Avaliações e Equipe aparecem logo abaixo. Atualizar o texto conforme o estado atual do Figma. -->

A área de cadastro permite o preenchimento de informações editoriais e técnicas dos itens, incluindo título, autor, ISBN, gênero, idioma e condição do produto, além do upload da capa e, principalmente, do vídeo do exemplar, que é o diferencial da plataforma. O painel também apresenta funcionalidades de precificação, busca rápida na base de dados, salvamento de rascunhos, publicação de itens e indicadores de status do sistema.

---

## Controle de estoque

A interface de Controle de Estoque (Imagem 29) é responsável pela governança de armazenamento e pela saúde financeira do negócio, centralizando o controle de estoque da plataforma. Permite monitorar a entrada e a saída de mercadorias, a possível atualização automatizada de quantidades e a emissão de alertas para níveis mínimos de produtos. Essa funcionalidade assegura a precisão no atendimento aos pedidos e evita rupturas ou excessos no inventário do sebo.

![Imagem 29: Página Web — Controle de Estoque, contagem e lista de itens, informativos sobre reservas e valores](images/fig29-proto-estoque.png)

*Imagem 29: Página Web — Controle de Estoque, contagem e lista de itens, informativos sobre reservas e valores.*

---

## Gerenciamento de avaliações

O gerenciamento de avaliações (Imagem 30) é voltado para a gestão de reputação e o relacionamento com o cliente. Permite monitorar, analisar e moderar os comentários e notas atribuídos pelos usuários aos produtos e serviços. A funcionalidade é essencial para coletar *feedbacks* valiosos para o negócio, promover a transparência e aplicar a prova social como estratégia de engajamento e conversão na plataforma.

![Imagem 30: Página Web — Gerenciamento de Avaliações, notas e feedback](images/fig30-proto-avaliacoes.png)

*Imagem 30: Página Web — Gerenciamento de Avaliações, notas e feedback.*

---

## Gestão de equipe

A interface de Gestão de Equipe (Imagem 31) é voltada para o controle operacional e a segurança da informação. Nela, é possível cadastrar e organizar os perfis dos membros da equipe e gerenciar detalhadamente as permissões de cada colaborador, definindo quais funcionalidades, dados e relatórios do sistema cada usuário tem autorização para visualizar ou modificar.

![Imagem 31: Página Web — Gestão de Equipe, lista e registro de novos funcionários](images/fig31-proto-equipe.png)

*Imagem 31: Página Web — Gestão de Equipe, lista e registro de novos funcionários.*
