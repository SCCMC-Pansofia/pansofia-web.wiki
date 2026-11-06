# Modelagem Lógica (Pseudocódigo e Fluxogramas)

As principais funcionalidades do sistema foram idealizadas a partir de fluxogramas que auxiliaram a prototipação. Cada fluxograma abaixo corresponde a uma funcionalidade listada em [Documentação Funcional](Documentacao-Funcional).

## Informações do sebo

A Imagem 1 representa a lógica de atualização das informações sobre o sebo.

![Imagem 1: Fluxograma — Registrar e atualizar informações do sebo (biografia, endereço e contatos)](images/fig01-fluxograma-info-sebo.png)

*Imagem 1: Fluxograma — Registrar e atualizar informações do sebo (biografia, endereço e contatos).*

## Login e cadastro de clientes

A Imagem 2 representa a lógica de *login* e cadastro dos clientes, composta por estruturas que preveem diferentes cenários, como a possibilidade de o cliente esquecer a senha.

![Imagem 2: Fluxograma — Realizar registro ou login de cliente](images/fig02-fluxograma-login-cadastro.png)

*Imagem 2: Fluxograma — Realizar registro ou login de cliente.*

## Administração de obras

A Imagem 3 representa a lógica de administração das obras (registro, edição, remoção ou bloqueio temporário), contemplando os casos possíveis por meio de estruturas de condição. Está presente também o *upload* dos vídeos propostos anteriormente.

![Imagem 3: Fluxograma — Registrar, deletar, desativar temporariamente ou editar obras](images/fig03-fluxograma-obras.png)

*Imagem 3: Fluxograma — Registrar, deletar, desativar temporariamente ou editar obras.*

## Reserva de obras

A funcionalidade de reserva está apresentada na Imagem 4. O sistema deve respeitar o limite imposto de **cinco itens por usuário** e o limite de **quatro dias** em que cada item pode ficar separado (ver RN03 e RN05 em [Requisitos](Requisitos)).

![Imagem 4: Fluxograma — Registrar reserva de mídia com bloqueio temporário do estoque](images/fig04-fluxograma-reserva.png)

*Imagem 4: Fluxograma — Registrar reserva de mídia com bloqueio temporário do estoque.*

## Pesquisa e filtros

A Imagem 5 integra a lógica de pesquisa, que permite gerenciar filtros para facilitar a busca de produtos. Note que uma lógica automática é integrada.

![Imagem 5: Fluxograma — Consultar mídias pelo nome na barra de pesquisa principal](images/fig05-fluxograma-pesquisa.png)

*Imagem 5: Fluxograma — Consultar mídias pelo nome na barra de pesquisa principal.*

## Contato via WhatsApp

O cliente pode escolher se comunicar com o sebo via *WhatsApp*; por isso, é necessário um mecanismo que viabilize o contato, descrito na Imagem 6.

![Imagem 6: Fluxograma — Redirecionamento de usuário ao WhatsApp](images/fig06-fluxograma-whatsapp.png)

*Imagem 6: Fluxograma — Redirecionamento de usuário ao WhatsApp.*

## Finalização da compra

A Imagem 7 descreve a finalização da compra: verificação de que os produtos escolhidos ainda existem em estoque, escolha do método de entrega ou retirada e redirecionamento para o pagamento. É uma etapa especialmente criteriosa, para evitar erros que possam prejudicar cliente e sebo.

![Imagem 7: Fluxograma — Finalização da compra pelo cliente](images/fig07-fluxograma-compra.png)

*Imagem 7: Fluxograma — Finalização da compra pelo cliente.*

## Devoluções

As compras podem ser devolvidas por vontade própria, em compras *online*, antes de sete dias da entrega, ou por vício oculto. A Imagem 8 descreve o fluxograma desenvolvido para isso.

![Imagem 8: Fluxograma — Registro de devoluções de produtos dentro do prazo permitido](images/fig08-fluxograma-devolucao.png)

*Imagem 8: Fluxograma — Registro de devoluções de produtos dentro do prazo permitido.*

## Feedback: avaliações e respostas

O registro de avaliações e comentários dos clientes e as respostas dos administradores estão descritos na Imagem 9 e na Imagem 10, respectivamente.

![Imagem 9: Fluxograma — Comentários e avaliações dos clientes](images/fig09-fluxograma-avaliacoes.png)

*Imagem 9: Fluxograma — Comentários e avaliações dos clientes.*

![Imagem 10: Fluxograma — Resposta aos comentários dos clientes](images/fig10-fluxograma-resposta-comentarios.png)

*Imagem 10: Fluxograma — Resposta aos comentários dos clientes.*

## Funcionários e níveis de permissão

O registro de funcionários e os níveis de permissão estão representados na Imagem 11.

![Imagem 11: Fluxograma — Registro de funcionários](images/fig11-fluxograma-funcionarios.png)

*Imagem 11: Fluxograma — Registro de funcionários.*

## Recomendações do Livrista

A Imagem 12 organiza o fluxo de registro de recomendações.
<!-- REVISAR: o texto original dizia que a Imagem 12 era o "fluxo de registro de funcionários", mas a legenda e o conteúdo da figura são sobre registro de recomendações. -->

![Imagem 12: Fluxograma — Registro de recomendações](images/fig12-fluxograma-recomendacoes.png)

*Imagem 12: Fluxograma — Registro de recomendações.*
