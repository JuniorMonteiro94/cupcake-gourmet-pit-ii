Regras de Negócio do Sistema Cupcake Gourmet

1. Introdução

As regras de negócio definem as condições que deverão ser respeitadas durante o uso do sistema Cupcake Gourmet. Elas complementam os requisitos funcionais e ajudam a evitar comportamentos incorretos, como finalizar um pedido sem produtos ou permitir que um cliente acesse informações de outra conta.

Cada regra recebeu um identificador iniciado por RB e está relacionada a um ou mais requisitos funcionais.

2. Resumo das regras

ID                    Regra                                                  Requisitos relacionados

RB01                  E-mail único por cliente                               RF03

RB02                  Identificação obrigatória do cliente                   RF04 e RF07

RB03                  Consulta somente dos próprios pedidos                  RF09 e RF10

RB04                  Exibição somente de produtos ativos                    RF01, RF02 e RF11

RB05                  Quantidade mínima no carrinho                          RF05

RB06                  Carrinho com pelo menos um item                        RF07

RB07                  Produto desativado mantido no histórico                RF11 e RF12

RB08                  Endereço obrigatório para entrega                      RF06 e RF07

RB09                  Cálculo do valor do pedido                             RF05 e RF07

RB10                  Registro do preço no momento da compra                 RF07 e RF11

RB11                  Pagamento identificado como simulação                  RF08

RB12                  Número e status inicial do pedido                      RF07 e RF10

RB13                  Alteração de status pelo administrador                 RF13

RB14                  Sequência dos status do pedido                         RF10 e RF13

RB15                  Pedido confirmado não pode ter itens alterados          RF07 e RF12

3. Cadastro e acesso

RB01 — E-mail único por cliente

O mesmo endereço de e-mail não poderá ser utilizado em mais de uma conta. Se o cliente tentar se cadastrar com um e-mail já existente, o sistema deverá informar que o endereço já está em uso.

Requisito relacionado: RF03

RB02 — Identificação obrigatória do cliente

O cliente deverá estar conectado ao sistema para finalizar uma compra, consultar seu histórico ou acompanhar um pedido. A consulta ao catálogo e aos produtos poderá ser feita sem login.

Requisitos relacionados: RF04 e RF07

RB03 — Consulta somente dos próprios pedidos

O cliente poderá visualizar apenas os pedidos vinculados à sua conta. Mesmo que tente acessar diretamente o endereço de outro pedido, o sistema deverá negar o acesso.

Requisitos relacionados: RF09 e RF10

4. Produtos e carrinho

RB04 — Exibição somente de produtos ativos

Somente produtos marcados como ativos poderão aparecer no catálogo e ser adicionados ao carrinho. O administrador poderá desativar um produto quando ele não estiver disponível para novas compras.

Requisitos relacionados: RF01, RF02 e RF11

RB05 — Quantidade mínima no carrinho

A quantidade de um produto no carrinho deverá ser um número inteiro igual ou maior que 1. Se o cliente quiser retirar o produto, deverá utilizar a opção de remoção.

Requisito relacionado: RF05

RB06 — Carrinho com pelo menos um item

Um pedido não poderá ser finalizado quando o carrinho estiver vazio. Antes de continuar, o cliente deverá adicionar pelo menos um produto disponível.

Requisito relacionado: RF07

RB07 — Produto desativado mantido no histórico

Quando um produto for desativado, seus registros anteriores não deverão ser apagados. O produto continuará aparecendo nos pedidos já realizados, mas não ficará disponível para novas compras.

Requisitos relacionados: RF11 e RF12

5. Endereço, valores e pagamento

RB08 — Endereço obrigatório para entrega

Todo pedido deverá possuir um endereço de entrega. O sistema não permitirá a confirmação enquanto os dados obrigatórios do endereço não estiverem preenchidos.

Requisitos relacionados: RF06 e RF07

RB09 — Cálculo do valor do pedido

O valor de cada item será calculado pela multiplicação do preço do produto pela quantidade escolhida. O total do pedido será a soma dos valores de todos os itens.

Sempre que uma quantidade for alterada ou um produto for removido, o sistema deverá calcular novamente os valores do carrinho.

Requisitos relacionados: RF05 e RF07

RB10 — Registro do preço no momento da compra

Ao confirmar um pedido, o preço de cada produto deverá ser copiado para o item do pedido. Dessa forma, uma alteração futura no preço do catálogo não modificará o valor das compras anteriores.

Requisitos relacionados: RF07 e RF11

RB11 — Pagamento identificado como simulação

O processo de pagamento deverá ser apresentado como uma simulação. O sistema registrará a forma escolhida e o resultado demonstrativo, sem realizar cobrança ou armazenar números reais de cartão.

Requisito relacionado: RF08

6. Pedidos e acompanhamento

RB12 — Número e status inicial do pedido

Todo pedido confirmado deverá receber um número único. O status inicial será Pedido recebido, permitindo que o cliente identifique e acompanhe a compra.

Requisitos relacionados: RF07 e RF10

RB13 — Alteração de status pelo administrador

Somente o administrador poderá atualizar o status de um pedido. O cliente poderá consultar o andamento, mas não terá permissão para alterá-lo.

Requisito relacionado: RF13

RB14 — Sequência dos status do pedido

O andamento normal do pedido seguirá esta sequência:

Pedido recebido.

Pagamento aprovado.

Em preparação.

Saiu para entrega.

Entregue.

Um pedido poderá ser cancelado enquanto ainda não tiver sido entregue. Os status Entregue e Cancelado serão considerados finais e não poderão ser alterados para outra situação.

Requisitos relacionados: RF10 e RF13

RB15 — Pedido confirmado não pode ter itens alterados

Depois da confirmação, os produtos, quantidades e valores do pedido não poderão ser editados. Caso a compra não possa continuar, o pedido deverá ser cancelado por meio de seu status.

Requisitos relacionados: RF07 e RF12
