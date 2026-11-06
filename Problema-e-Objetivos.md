# Problema e Objetivos

## Problema identificado

Durante a entrevista e a visita ao local, foram identificadas dificuldades relacionadas à organização, ao registro e ao acesso às informações do acervo do sebo.

- **Gestão manual e dependente de memória.** A manutenção do inventário e a recuperação da informação baseiam-se predominantemente em processos manuais e no conhecimento tácito do proprietário, o que dificulta localizar rapidamente os exemplares e manter um controle detalhado do acervo.
- **Acervo grande e descentralizado.** O acervo possui uma quantidade significativa de itens, distribuídos em diferentes áreas e locais de armazenamento, o que aumenta a necessidade de organização e de um registro estruturado das informações.
- **Livros antigos sem ISBN.** Livros mais antigos não possuem ISBN (*International Standard Book Number*) ou outros identificadores padronizados, o que dificulta o uso de ferramentas automáticas de catalogação e exige maior esforço manual no registro.
- **Estado de conservação sem registro.** Os títulos não possuem registro do estado de conservação, o que gera possíveis problemas de comunicação nas vendas online. Como parte dessas avaliações é subjetiva, podem surgir divergências entre vendedor e comprador, especialmente em vendas realizadas por plataformas externas. Por isso, guardar dados sobre a integridade das obras é necessário.
- **Baixa visibilidade e dependência de marketplaces.** Há dificuldades relacionadas à visibilidade do acervo nas mídias online e à dependência de grandes *marketplaces* para a venda de livros, o que reduz a autonomia do sebo e limita seu alcance a novos públicos. O proprietário também citou o layout defasado das plataformas de venda atuais.
<!-- REVISAR: a versão da 4ª entrega afirmava que livros produzidos "antes dos anos 1965" não possuem ISBN. Como o ISBN foi criado na segunda metade da década de 1960 e padronizado em 1970, a data foi omitida aqui; confirmar a fonte antes de citar um ano. -->

## Objetivo geral

Desenvolver uma plataforma unificada de administração do acervo de um sebo específico, pertencente à comunidade externa, e de seu sistema de venda e compra, considerando também a administração dos usuários, como clientes e funcionários. Para isso, será elaborada a camada de apresentação web e sua estrutura de dados, aplicando os conceitos de modelagem relacional e as boas práticas de segurança e codificação. O projeto prioriza ações de responsabilidade social, cidadania, cultura, ciência, tecnologia e inovação, promovendo a cooperação e a troca de saberes com diversos segmentos da sociedade.

## Objetivos específicos

O objetivo central é criar uma plataforma tecnológica robusta para a catalogação, busca e comercialização de mídias culturais físicas (livros, vinis e CDs), com foco na precisão técnica e na confiança entre as partes.

- **Padronização da catalogação especializada:** estabelecer um critério técnico rigoroso para o cadastro de itens usados, permitindo que funcionários detalhem características específicas (como estado da lombada e tipo de papel), garantindo que o colecionador saiba exatamente o que está adquirindo.
- **Integração de vendas e reservas:** permitir que clientes realizem compras online do acervo e reservas (mediante políticas da empresa).
- **Garantia de integridade física via evidência digital:** eliminar subjetividades e disputas sobre o estado de conservação dos produtos por meio de vídeos opcionais padronizados no ato do cadastro, que servem como prova documental para ambas as partes.
- **Otimização da recuperação de informação:** oferecer uma experiência de busca avançada com múltiplas camadas de filtros (gênero, localização, estado), permitindo encontrar itens específicos com tempo de resposta ágil e interface adaptável a qualquer dispositivo.
- **Gestão operacional e de permissões:** prover aos administradores uma ferramenta de controle total sobre sua equipe, com gestão de níveis de acesso e interação direta com o feedback dos clientes para melhoria contínua do serviço.
- **Segurança de dados e acessibilidade:** assegurar que a operação esteja em conformidade com as normas de proteção de dados (criptografia e LGPD) e que a interface seja inclusiva, permitindo o uso por pessoas com diferentes necessidades de navegação.

### Objetivos por camada

O objetivo é desenvolver uma plataforma web que reduza a dificuldade de catalogação dos itens do acervo e amplie a visibilidade online, categorizada em três camadas:

- **Intranet:** plataforma de catálogo ligada a um banco de dados abrangente, com grande capacidade de armazenamento; visualização resumida de remunerações; chat privado com funcionários internos; relatório resumido e abrangente de avaliações sobre produtos e filiais; manutenção do acervo; e criação e edição de logins privados.
- **Extranet:** fração extensionista da Intranet, ligada à conexão de fornecedores pessoas físicas e jurídicas, com áreas voltadas à comunicação facilitada e privada e a alternativas de contato direto com funcionários e fornecedores. Inclui ainda meios práticos de acessar avaliações importantes sobre a metodologia da empresa quanto ao seu negócio e aos seus clientes.
- **Internet:** superfície da plataforma voltada a todos os clientes. Acesso ao acervo em forma de lista ou quadro, com informações de quantidade de obras, qualidade física da mídia e preço; contato com a empresa (avaliações, comentários, suporte); carrinho de compras para alocar e remover mídias desejadas; e possibilidade de realizar reservas, com limites claros, de mídias físicas para retirada local ou pedidos fretados.

## Proposta da solução

Para suprir a falta de visibilidade do sebo e, principalmente, resolver a dor relacionada à catalogação dos títulos, será desenvolvida uma plataforma online de catalogação, com acesso direto do público-alvo por meio de um site de acesso ordenado, porém com limitações de gerência, ao acervo da empresa.

Esse site terá capacidades similares às de lojas online, para facilitar as compras sem necessidade de serviços de terceiros, além de modos de comunicação direta com o dono e/ou funcionários da empresa.
