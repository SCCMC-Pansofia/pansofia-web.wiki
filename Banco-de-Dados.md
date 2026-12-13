# Banco de Dados

> [!NOTE]
> 🚧 **Versão preliminar.** O modelo conceitual abaixo foi montado a partir dos esboços do grupo (versão 2 do diagrama) e ainda será validado antes da versão final.

## Modelo conceitual

O modelo conceitual representa as informações utilizadas pela aplicação: as **entidades** do domínio do problema, os **atributos** relevantes de cada uma, os **relacionamentos** entre elas e suas **cardinalidades**.

A plataforma é um ambiente único com níveis de acesso diferenciados (Internet, Intranet e Extranet), e não softwares isolados. Por isso, existe um único modelo de dados, compartilhado entre os módulos. A ideia central do modelo é separar a **mídia** (a obra no catálogo, que o cliente procura) do **exemplar** (a unidade física e vendável, com seu próprio preço e estado de conservação). Isso reflete a realidade do sebo, em que o valor de cada item depende da edição, da raridade e do estado daquela unidade.

### Diagrama

```mermaid
erDiagram
    direction LR
    TIPO_MIDIA ||--o{ MIDIA : "classifica"
    FUNCIONARIO ||--o{ MIDIA : "cadastra"
    FORNECEDOR |o--o{ MIDIA : "fornece"
    MIDIA }|--|{ AUTOR : "é escrita por"
    MIDIA ||--o{ EXEMPLAR : "materializa"
    FUNCIONARIO ||--o{ EXEMPLAR : "oferta"
    USUARIO ||--o{ PEDIDO : "realiza"
    PEDIDO ||--|{ ITEM_PEDIDO : "contém"
    EXEMPLAR ||--o{ ITEM_PEDIDO : "compõe"

    TIPO_MIDIA {
        int cd_tipo_midia PK
        string nm_tipo_midia UK
    }
    FUNCIONARIO {
        int cd_funcionario PK
        string cd_cpf_cnpj UK
        string nm_fantasia
        string ds_email
        string ds_senha_hash
        string tp_nivel_acesso
    }
    USUARIO {
        int cd_usuario PK
        string cd_cpf_cnpj UK
        string nm_completo
        string ds_email UK
        string ds_senha_hash
        string nr_telefone
        string ds_endereco
        datetime dt_cadastro
    }
    FORNECEDOR {
        int cd_fornecedor PK
        string nm_fornecedor
        string nr_telefone
        string ds_email
    }
    MIDIA {
        int cd_midia PK
        string nm_titulo
        string cd_isbn_catalogo UK
        int aa_lancamento
        string ds_sinopse
    }
    AUTOR {
        int cd_autor PK
        string nm_autor
    }
    EXEMPLAR {
        int cd_exemplar PK
        decimal vl_preco
        string tp_condicao_fisica
        string ds_conservacao
        string ds_ilustracao
        string st_disponibilidade
    }
    PEDIDO {
        int cd_pedido PK
        string ds_forma_pagamento
        datetime dt_pedido
        string st_pedido
        decimal vl_frete
        decimal vl_total
    }
    ITEM_PEDIDO {
        decimal vl_unitario
    }
```

**Como ler as cardinalidades:** `||` exatamente um · `|o` / `o|` zero ou um · `}o` / `o{` zero ou muitos · `}|` / `|{` um ou muitos. O diagrama mostra só os atributos próprios de cada entidade; as chaves estrangeiras aparecem nas tabelas de atributos abaixo.

<details>
<summary><b>Ver o esboço original do grupo (versão 2, com tipos de dados)</b></summary>

![Esboço do modelo entidade-relacionamento, versão 2](images/modelo-er-esboco-v2.png)

*Esboço do MER (versão 2), em notação pé de galinha. Clique na imagem para ampliar.*

</details>

### Entidades

| Entidade | Descrição |
| --- | --- |
| **Funcionario** | Dono e/ou funcionário do sebo. Agente interno responsável pela curadoria do acervo, pela oferta dos exemplares e pela administração dos usuários internos. |
| **Usuario** | Cliente da plataforma, agente final da cadeia de comercialização. Guarda dados pessoais e de acesso para autenticação e para a compra. |
| **TipoMidia** | Classificação do tipo da obra, com domínio restrito (como Livro, HQ, Vinil e CD). |
| **Midia** | Obra abstrata do catálogo, independente de sua forma física. É o que o cliente procura na plataforma. |
| **Autor** | Autor ou artista de uma mídia. |
| **MidiaAutor** | Entidade associativa que resolve a relação N:N entre Midia e Autor. Não possui atributos próprios. |
| **Fornecedor** | Origem de itens do acervo (pessoa física ou jurídica que fornece mídias ao sebo). |
| **Exemplar** | Unidade física e vendável de uma mídia, com preço, condição física e disponibilidade próprios. É a entidade que liga o acervo à venda. |
| **Pedido** | Registro de uma compra, ou seja, o evento transacional que liga o usuário aos exemplares adquiridos. |
| **ItemPedido** | Entidade associativa que resolve a relação N:N entre Pedido e Exemplar e guarda o preço pago no momento da compra. |

### Atributos por entidade

Legenda: **PK** chave primária · **AK** chave alternativa (valor único) · **FK** chave estrangeira.

#### Funcionario

| Atributo | Campo | Descrição | Obrigatório | Chave |
| --- | --- | --- | :---: | :---: |
| Código | `cd_funcionario` | Identificador único do funcionário | Sim | PK |
| CPF/CNPJ | `cd_cpf_cnpj` | Documento para validação fiscal e jurídica | Sim | AK |
| Nome fantasia | `nm_fantasia` | Nome de identificação pública do sebo | Sim | |
| E-mail | `ds_email` | Contato e comunicação | Não | |
| Senha (hash) | `ds_senha_hash` | Senha armazenada de forma criptografada, para autenticação segura na Intranet | Sim | |
| Nível de acesso | `tp_nivel_acesso` | Perfil de permissão, com domínio restrito | Sim | |

#### Usuario

| Atributo | Campo | Descrição | Obrigatório | Chave |
| --- | --- | --- | :---: | :---: |
| Código | `cd_usuario` | Identificador único do usuário | Sim | PK |
| CPF/CNPJ | `cd_cpf_cnpj` | Documento para identificação do comprador e emissão de documentos fiscais | Sim | AK |
| Nome completo | `nm_completo` | Nome do usuário | Sim | |
| E-mail | `ds_email` | Login, autenticação e atualizações sobre pedidos | Sim | AK |
| Senha (hash) | `ds_senha_hash` | Senha armazenada de forma criptografada | Sim | |
| Telefone | `nr_telefone` | Contato; usado em comunicações promocionais mediante consentimento | Não | |
| Endereço | `ds_endereco` | Endereço para logística e entrega | Não | |
| Data de cadastro | `dt_cadastro` | Data e hora de entrada do usuário na plataforma | Sim | |

#### TipoMidia

| Atributo | Campo | Descrição | Obrigatório | Chave |
| --- | --- | --- | :---: | :---: |
| Código | `cd_tipo_midia` | Identificador único do tipo | Sim | PK |
| Nome do tipo | `nm_tipo_midia` | Nome do tipo de mídia (ex.: Livro, HQ, Vinil, CD) | Sim | AK |

#### Midia

| Atributo | Campo | Descrição | Obrigatório | Chave |
| --- | --- | --- | :---: | :---: |
| Código | `cd_midia` | Identificador único da obra no catálogo | Sim | PK |
| Tipo | `cd_tipo_midia` | Tipo da mídia | Sim | FK → TipoMidia |
| Fornecedor | `cd_fornecedor` | Fornecedor associado à mídia, quando houver | Não | FK → Fornecedor |
| Funcionário responsável | `cd_funcionario` | Funcionário que realizou o cadastro (curadoria) | Sim | FK → Funcionario |
| Título | `nm_titulo` | Título da obra | Sim | |
| ISBN de catálogo | `cd_isbn_catalogo` | Código ISBN, quando existir (livros antigos podem não ter); único quando informado | Não | AK |
| Ano de lançamento | `aa_lancamento` | Ano em que a obra foi lançada | Não | |
| Sinopse | `ds_sinopse` | Texto descritivo da obra | Não | |

#### Autor

| Atributo | Campo | Descrição | Obrigatório | Chave |
| --- | --- | --- | :---: | :---: |
| Código | `cd_autor` | Identificador único do autor ou artista | Sim | PK |
| Nome | `nm_autor` | Nome do autor ou artista | Sim | |

#### MidiaAutor

| Atributo | Campo | Descrição | Obrigatório | Chave |
| --- | --- | --- | :---: | :---: |
| Mídia | `cd_midia` | Mídia vinculada | Sim | PK, FK → Midia |
| Autor | `cd_autor` | Autor vinculado | Sim | PK, FK → Autor |

#### Fornecedor

| Atributo | Campo | Descrição | Obrigatório | Chave |
| --- | --- | --- | :---: | :---: |
| Código | `cd_fornecedor` | Identificador único do fornecedor | Sim | PK |
| Nome | `nm_fornecedor` | Nome do fornecedor | Sim | |
| Telefone | `nr_telefone` | Contato telefônico | Não | |
| E-mail | `ds_email` | Contato por e-mail | Não | |

#### Exemplar

| Atributo | Campo | Descrição | Obrigatório | Chave |
| --- | --- | --- | :---: | :---: |
| Código | `cd_exemplar` | Identificador único da unidade física | Sim | PK |
| Mídia | `cd_midia` | Obra do catálogo a que o exemplar se refere | Sim | FK → Midia |
| Funcionário | `cd_funcionario` | Funcionário (sebo) que oferta o exemplar | Sim | FK → Funcionario |
| Preço | `vl_preco` | Preço de venda do exemplar | Sim | |
| Condição física | `tp_condicao_fisica` | Estado geral do exemplar (ex.: Novo, Seminovo, Usado) | Sim | |
| Descrição da conservação | `ds_conservacao` | Texto com detalhes do estado de conservação | Não | |
| Ilustração | `ds_ilustracao` | Referência à imagem do exemplar | Não | |
| Disponibilidade | `st_disponibilidade` | Situação do exemplar no estoque | Sim | |

#### Pedido

| Atributo | Campo | Descrição | Obrigatório | Chave |
| --- | --- | --- | :---: | :---: |
| Código | `cd_pedido` | Número do pedido | Sim | PK |
| Usuário | `cd_usuario` | Comprador responsável pelo pedido | Sim | FK → Usuario |
| Forma de pagamento | `ds_forma_pagamento` | Como o pedido é pago (ex.: Pix, cartão de crédito) | Sim | |
| Data do pedido | `dt_pedido` | Data e hora da transação | Sim | |
| Status | `st_pedido` | Situação do pedido (ex.: Aguardando pagamento, Pago, Enviado, Entregue, Cancelado) | Sim | |
| Valor do frete | `vl_frete` | Custo de envio | Sim | |
| Valor total | `vl_total` | Soma dos itens do pedido mais o frete | Sim | |

#### ItemPedido

| Atributo | Campo | Descrição | Obrigatório | Chave |
| --- | --- | --- | :---: | :---: |
| Pedido | `cd_pedido` | Pedido ao qual o item pertence | Sim | PK, FK → Pedido |
| Exemplar | `cd_exemplar` | Exemplar adquirido | Sim | PK, FK → Exemplar |
| Valor unitário | `vl_unitario` | Preço pago no momento da compra, que preserva o histórico mesmo que o preço do exemplar mude depois | Sim | |

### Relacionamentos e cardinalidades

| # | Relacionamento | Cardinalidade | Leitura |
| :---: | --- | :---: | --- |
| 1 | Funcionario **cadastra** Midia | 1:N | Um funcionário cadastra zero ou muitas mídias; cada mídia é cadastrada por exatamente um funcionário. |
| 2 | TipoMidia **classifica** Midia | 1:N | Um tipo classifica zero ou muitas mídias; cada mídia pertence a exatamente um tipo. |
| 3 | Fornecedor **fornece** Midia | 0..1:N | Um fornecedor pode estar associado a zero ou muitas mídias; cada mídia tem no máximo um fornecedor (a associação é opcional). |
| 4 | Midia **é escrita por** Autor | N:N | Cada mídia tem ao menos um autor ou artista, e cada autor está ligado a ao menos uma mídia. Resolvido pela entidade associativa MidiaAutor. |
| 5 | Midia **materializa** Exemplar | 1:N | Uma mídia se materializa em zero ou muitos exemplares; cada exemplar é de uma única mídia. |
| 6 | Funcionario **oferta** Exemplar | 1:N | Um funcionário oferta zero ou muitos exemplares; cada exemplar é ofertado por exatamente um funcionário. |
| 7 | Usuario **realiza** Pedido | 1:N | Um usuário realiza zero ou muitos pedidos ao longo do tempo; cada pedido pertence a exatamente um usuário. |
| 8 | Pedido **contém** ItemPedido | 1:N | Um pedido tem ao menos um item; cada item pertence a exatamente um pedido. |
| 9 | Exemplar **compõe** ItemPedido | 1:N | Um exemplar pode aparecer em zero ou muitos itens de pedido ao longo do tempo; cada item se refere a exatamente um exemplar. |

Os relacionamentos 8 e 9 juntos formam a relação **N:N entre Pedido e Exemplar**: um pedido contém muitos exemplares, e um exemplar pode estar em muitos pedidos ao longo de sua existência. A entidade associativa **ItemPedido** resolve essa relação e guarda o valor pago em cada compra.

### Decisões de modelagem

- **Mídia e exemplar separados.** A mídia é a obra do catálogo; o exemplar é a unidade física, com preço e estado próprios. Assim, a busca do cliente acontece sobre a mídia, e a venda sobre o exemplar.
- **ISBN opcional.** Livros mais antigos podem não ter ISBN (ver [Problema e Objetivos](Problema-e-Objetivos)), então o campo é opcional e único apenas quando informado.
- **Autores em relação N:N.** Uma obra pode ter vários autores ou artistas, e um autor pode ter várias obras.
- **Histórico de preço.** O valor unitário fica no item do pedido, e não só no exemplar, para que o histórico financeiro não mude quando o preço for alterado.
- **Senhas em hash.** Funcionários e usuários guardam apenas o hash da senha, em linha com o RNF02 em [Requisitos](Requisitos).

## Dicionário de Dados

> [!NOTE]
> 🚧 A fazer. Os tipos de dados de cada campo já estão esboçados no diagrama v2 (ver imagem acima) e serão consolidados aqui.

## Modelo Físico

> [!NOTE]
> 🚧 A fazer.

## Script DDL (*Data Definition Language*)

> [!NOTE]
> 🚧 A fazer.

<!-- Sugestão: colar o script dentro de um bloco ```sql ... ``` -->

---

Os dados pessoais coletados dos usuários e sua finalidade estão em [Segurança e LGPD](Seguranca-e-LGPD). Os campos obrigatórios e opcionais do cadastro de mídias estão em RN08, RN09 e RN10 na página [Requisitos](Requisitos).

<!--
PENDÊNCIAS DO MODELO (para o grupo revisar; não aparecem na wiki publicada):
1. Gênero e idioma: RN08 exige gênero e idioma no cadastro de mídias (e RF04 filtra por gênero), mas o esboço v2 de Midia não tem esses campos (o MER inicial tinha Genero).
2. Vídeo de evidência (RF03, RN02): Exemplar só tem ds_ilustracao; não há campo para o vídeo padronizado.
3. Reservas (RF11, RN03, RN05, RN07): não há entidade de reserva (prazo de 4 dias, limite de 5, alertas). st_disponibilidade sozinho não cobre isso.
4. Sem entidades para: avaliações e comentários (RF06, RF07), devoluções (RF14, RN11), recomendações do Livrista (RF09), propostas da Extranet e permissões por funcionário (RF08; hoje só há tp_nivel_acesso).
5. RF05: Pedido não registra se a entrega é por delivery ou retirada presencial.
6. RN10 descreve um cadastro único com tipos (Cliente/Funcionário/Revendedor/Administrador), mas o modelo separa Funcionario e Usuario. Além disso, Funcionario.ds_email é opcional e não é chave alternativa, embora o MER inicial o use como login.
7. Fornecedor está ligado à Midia (obra abstrata); talvez faça mais sentido ligar ao Exemplar (a unidade física que o sebo adquire).
8. Valores de st_disponibilidade, tp_nivel_acesso e tp_condicao_fisica ainda não estão definidos; os exemplos usados aqui vêm do MER inicial e dos requisitos.
9. O PDF "MER - Modelo inicial" ainda traz o aviso "ATUALIZAÇÃO NECESSÁRIA" e usa o modelo antigo (COMPRADOR, Estoque, Preco_Pago). A versão v2 prevaleceu.
-->