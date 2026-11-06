# Requisitos

<!-- TODO (comentário de Luis Phelipe no relatório PI1): "Refazer os requisitos focando principalmente na catalogação de livros". Avaliar se esta página precisa ser reestruturada. -->

Os requisitos do sistema estão organizados em **funcionais (RF)**, **de negócio (RN)** e **não funcionais (RNF)**.

## Requisitos funcionais (RF)

| ID | Descrição |
| --- | --- |
| RF01 | O sistema deve permitir que Administradores adicionem livros, vinis e CDs, com filtros de qualidade, edição e campos específicos. |
| RF02 | O sistema deve permitir que qualquer usuário pesquise o nome de mídias na barra de pesquisa principal. |
| RF03 | O sistema deve possibilitar o upload de um vídeo padronizado (frente, costas, lateral e interior) no cadastro de mídias culturais para servir de evidência em disputas de estado físico. |
| RF04 | O sistema deve permitir que usuários utilizem camadas de filtros (gênero, preço, estado, localização) com ou sem texto na barra de pesquisa. |
| RF05 | O sistema deve permitir que o Cliente escolha, no ato da compra, entre o delivery da mídia (envio) ou a retirada presencial no sebo em um período de tempo determinado. |
| RF06 | O cliente pode avaliar e comentar sobre suas compras no sebo. |
| RF07 | O sistema deve permitir que o Administrador e Funcionários (com permissão) respondam aos comentários e avaliações deixados pelos clientes. |
| RF08 | O sistema deve permitir que o Administrador adicione, remova e gerencie níveis de permissão específicos para cada Funcionário do seu sebo. |
| RF09 | O sistema deve permitir que o Administrador crie uma seção de "Recomendações do Livrista" e postagens na aba de publicações para engajamento com os clientes. |
| RF10 | O sistema deve permitir que o Administrador cadastre e altere informações institucionais do sebo, como biografia, endereço geolocalizado e meios de contato. |
| RF11 | O sistema deve oferecer uma função de "Reserva de Item", travando o estoque por um tempo determinado após a solicitação de retirada pelo cliente. |
| RF12 | O sistema deve disponibilizar uma vitrine dinâmica de "Produtos em Destaque" e "Promoções" na página inicial, baseada no estoque ativo de cada sebo. |
| RF13 | O sistema deve permitir que o usuário faça o cadastro no site. |
| RF14 | O sistema deve permitir que o Cliente solicite a devolução de um produto dentro do prazo permitido. |

*Fonte: elaborado pelos autores.*

## Requisitos de negócio (RN)

| ID | Descrição |
| --- | --- |
| RN01 | O sistema não deve permitir que usuários não identificados como Funcionários ou Administradores manipulem o catálogo da loja. |
| RN02 | O sistema não deve permitir o upload de vídeos de mídias culturais com tamanho acima de 50 MB e/ou 30 segundos de duração. |
| RN03 | O sistema não deve permitir que a reserva dos livros ultrapasse o tempo máximo de 4 dias. |
| RN04 | O sistema não deve permitir que mídias já reservadas e/ou vendidas sejam acessadas e confirmadas para compra por outros Clientes. |
| RN05 | O limite de reservas por dia deverá ser, para cada tipo de cliente, o máximo de 5 mídias reservadas. Caso não sejam retiradas dentro do prazo, o sistema não deve permitir novas reservas. |
| RN06 | O sistema deverá permitir o cadastro de mídias por meio de uma estrutura padronizada de informações. |
| RN07 | Em caso de reservas não retiradas a tempo, a conta deverá receber alertas. Caso receba 3 alertas consecutivos, a conta e os dados do Cliente deverão ser armazenados e a conta bloqueada. |
| RN08 | O sistema deverá exigir o preenchimento dos seguintes campos obrigatórios no cadastro de mídias: título da obra, autor(es) ou artista(s), gênero, idioma e condição do livro. |
| RN09 | O sistema deverá disponibilizar campos opcionais para o cadastro de mídias, incluindo ano de publicação, ISBN (quando aplicável) e estado de conservação. |
| RN10 | O cadastro deve ser efetuado registrando nome, sobrenome, e-mail, tipo de usuário (Cliente/Funcionário/Revendedor/Administrador) e senha. Ao selecionar Administrador, o sistema deve requisitar os campos de CNPJ e CPF do usuário. Ao selecionar Revendedor, deve requisitar o CPF do usuário. |
| RN11 | O sistema pode permitir solicitações de devolução após o prazo de 7 dias, até um limite máximo definido pelo sebo, desde que atendam às condições estabelecidas pela política interna. |

## Requisitos não funcionais (RNF)

| ID | Descrição |
| --- | --- |
| RNF01 | O sistema deve ser responsivo, garantindo usabilidade total em dispositivos móveis (Android/iOS) e desktops. |
| RNF02 | O sistema deve criptografar dados sensíveis (CPF, CNPJ e senhas) seguindo as diretrizes da LGPD (Lei Geral de Proteção de Dados). |
| RNF03 | O tempo de resposta das buscas no catálogo não deve ultrapassar 3 segundos para garantir uma boa experiência de usuário. |
| RNF04 | O sistema deve realizar a compressão automática dos vídeos de evidência para otimizar o armazenamento e o consumo de dados móveis dos usuários. |
| RNF05 | A interface do usuário deve seguir padrões de acessibilidade (contraste, leitura de tela) para garantir a inclusão de todos os perfis de clientes. |
| RNF06 | O sistema deve realizar requisições a uma API externa que mantém os registros dos livros por ISBN para posterior cadastro. |
| RNF07 | O sistema não deve permitir que filtros de mídia se misturem, mostrando apenas o que o usuário selecionar na barra de pesquisa. |
| RNF08 | O sistema deve interligar o sistema salvo no computador do usuário ao sistema na nuvem. |
| RNF09 | O sistema deve garantir autenticação segura, com controle de sessão e expiração automática após período de inatividade. |
| RNF10 | O sistema deve possuir disponibilidade mínima de 99% do tempo, garantindo acesso contínuo aos usuários. |

*Fonte: elaborado pelos autores.*
