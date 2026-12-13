# Segurança e LGPD

## Plano de Segurança da Informação

> [!NOTE]
> 🚧 Seção ainda não elaborada.

Os requisitos de segurança já definidos estão em [Requisitos](Requisitos): criptografia de dados sensíveis (RNF02), autenticação segura com controle de sessão e expiração por inatividade (RNF09), e controle de acesso por níveis de permissão (RF08 e RN01).

## Proteção de Dados e LGPD

A LGPD (Lei Geral de Proteção de Dados, Lei nº 13.709/2018) tem como objetivo regulamentar o uso de dados pessoais por empresas e órgãos públicos, reforçando os direitos fundamentais dos cidadãos. A plataforma visa garantir a privacidade, a segurança e o uso adequado dos dados pessoais dos usuários. O **Quadro 5** indica quais dados são coletados e a finalidade de cada coleta.

### Mapeamento de dados (*Data Mapping*)

| Dado coletado | Armazenado em | Finalidade da coleta | Base legal (Art. 7º da LGPD) |
| --- | --- | --- | --- |
| Nome e CPF | Banco de dados (tabela `Usuario`) | Emissão de documentos fiscais, quando exigida, e identificação do comprador | Execução de contrato |
| E-mail | Banco de dados (tabela `Usuario`) | Autenticação da conta e envio de atualizações relacionadas ao pedido | Execução de contrato, quando necessária à finalidade |
| Endereço | Banco de dados (tabela `Usuario`) | Logística e entrega física dos livros do sebo | Execução de contrato |
| Telefone | Banco de dados (tabela `Usuario`) | Envio de comunicações promocionais, mediante hipótese legal aplicável | Consentimento por interação direta (*opt-in*) |

*Quadro 5: Data Mapping — dados coletados dos usuários do sistema. Fonte: elaborado pelos autores.*
<!-- REVISAR: a tabela `users` do relatório passou a se chamar `Usuario` no modelo (ver Banco de Dados). No relatório original, as colunas "Banco de dados" e "Finalidade" estavam com texto duplicado ("Banco de dados (users) Emissão de documentos..."). Aqui foram normalizadas. -->

### Papéis previstos na LGPD

O sistema deverá seguir os papéis descritos pela LGPD:

- **Controlador:** empresa responsável pela plataforma e por definir as regras, as finalidades e os riscos jurídicos do projeto.
- **Operador:** pessoa natural ou jurídica que realiza o tratamento de dados pessoais em nome do controlador.
- **Titular:** pessoa natural a quem os dados pessoais se referem, como os usuários e compradores da plataforma, que possuem os direitos previstos na LGPD. Portanto, a plataforma irá disponibilizar os meios para o exercício desses direitos.
<!-- REVISAR: no relatório original, a definição de "Operador" repetia a de "Titular" ("pessoa natural a quem os dados pessoais se referem"). Foi substituída pela definição da LGPD (Art. 5º, VII). Definir quem será o operador no projeto (ex.: serviço de hospedagem, gateway de pagamento). -->

### Princípios adotados

- **Minimização:** apenas dados pessoais necessários para a execução das funcionalidades disponibilizadas serão coletados. No cadastro de usuários, poderão ser solicitadas as informações do Quadro 5, utilizadas para identificação, autenticação e gerenciamento da conta. As vendas, serviço principal do sistema, poderão solicitar os dados necessários para a execução dessas operações, conforme a finalidade e os requisitos aplicáveis.
- **Retenção:** os dados pessoais serão armazenados somente pelo período necessário ao cumprimento das finalidades estabelecidas ou das obrigações legais aplicáveis.
- **Dados do acervo:** informações dos livros, como título, autor, editora, gênero, ano de publicação e quantidade disponível, são usadas para a organização e consulta do catálogo e não constituem, necessariamente, dados pessoais.
- **Medidas de proteção:** o sistema adotará medidas técnicas e administrativas para proteger os dados pessoais contra acessos não autorizados, alterações indevidas, perda e divulgação inadequada. Entre elas estão o controle de acesso às funcionalidades administrativas, o armazenamento seguro de senhas e a restrição do acesso aos dados conforme o nível de permissão do usuário.
- **Transparência:** a implementação do sistema estará vinculada ao compromisso de atualizar termos e documentos sempre que houver alterações relevantes na coleta, no armazenamento, no compartilhamento ou no tratamento de dados pessoais.
