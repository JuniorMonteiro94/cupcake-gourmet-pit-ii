Requisitos Funcionais do Sistema Cupcake Gourmet

1. Introdução

Este documento registra as funções que deverão estar disponíveis no sistema Cupcake Gourmet. Os requisitos foram definidos com base no escopo do projeto e estão separados de acordo com as ações do cliente e do administrador.

Cada requisito recebeu um identificador iniciado por RF, seguido de um número. Essa identificação será utilizada nos diagramas, nos testes e nas demais partes da documentação.

2. Resumo dos requisitos

ID  Requisito  Usuário  Prioridade

RF01  Consultar catálogo de produtos  Cliente  Alta

RF02  Visualizar detalhes do produto  Cliente  Média  

RF03  Cadastrar cliente  Cliente  Alta

RF04  Realizar login e logout  Cliente e administrador  Alta

RF05  Gerenciar carrinho de compras  Cliente  Alta

RF06  Informar endereço de entrega  Cliente  Alta

RF07  Finalizar pedido  Cliente  Alta

RF08  Registrar pagamento simulado  Cliente  Alta

RF09  Consultar histórico de pedidos  Cliente  Média

RF10  Acompanhar status do pedido  Cliente  Alta

RF11  Gerenciar produtos  Administrador  Alta

RF12  Consultar pedidos recebidos  Administrador  Alta

RF13  Atualizar status do pedido  Administrador  Alta

RF14  Consultar clientes cadastrados  Administrador  Média

3. Requisitos do cliente

RF01 — Consultar catálogo de produtos

Usuário: Cliente

Prioridade: Alta

O sistema deverá exibir os cupcakes disponíveis para compra. Cada produto apresentado no catálogo deverá mostrar, no mínimo, nome, imagem e preço.

RF02 — Visualizar detalhes do produto

Usuário: Cliente

Prioridade: Média

O sistema deverá permitir que o cliente abra um produto do catálogo para consultar suas informações. A página deverá apresentar nome, imagem, descrição, preço e disponibilidade.

RF03 — Cadastrar cliente

Usuário: Cliente

Prioridade: Alta

O sistema deverá permitir o cadastro de novos clientes. Para criar a conta, serão solicitados nome, e-mail e senha. O e-mail deverá identificar uma única conta no sistema.

RF04 — Realizar login e logout

Usuário: Cliente e administrador

Prioridade: Alta

O sistema deverá permitir que clientes e administradores entrem utilizando e-mail e senha. Também deverá existir uma opção para encerrar a sessão com segurança.

Depois do login, cada usuário deverá ser direcionado para a área correspondente ao seu tipo de acesso.

RF05 — Gerenciar carrinho de compras

Usuário: Cliente

Prioridade: Alta

O sistema deverá permitir que o cliente adicione produtos ao carrinho, altere quantidades e remova itens. O valor de cada item e o valor total da compra deverão ser atualizados sempre que o carrinho for modificado.

RF06 — Informar endereço de entrega

Usuário: Cliente

Prioridade: Alta

O sistema deverá permitir que o cliente informe o endereço onde o pedido será entregue. Os dados necessários serão vinculados ao cliente e utilizados na finalização da compra.

RF07 — Finalizar pedido

Usuário: Cliente

Prioridade: Alta

O sistema deverá permitir a confirmação da compra depois que o cliente conferir o carrinho, estiver identificado e informar o endereço de entrega.

Ao finalizar, o sistema deverá registrar o pedido, os produtos, as quantidades, os preços e o valor total. Também deverá gerar um número para identificação do pedido.

RF08 — Registrar pagamento simulado

Usuário: Cliente

Prioridade: Alta

O sistema deverá permitir que o cliente selecione uma forma de pagamento durante a finalização do pedido. O método escolhido e o resultado da simulação deverão ser registrados.

O processo terá apenas finalidade de demonstração e não realizará cobrança financeira.

RF09 — Consultar histórico de pedidos

Usuário: Cliente

Prioridade: Média

O sistema deverá permitir que o cliente consulte os pedidos feitos em sua conta. A listagem deverá apresentar o número do pedido, a data, o valor total e o status atual.

RF10 — Acompanhar status do pedido

Usuário: Cliente

Prioridade: Alta

O sistema deverá permitir que o cliente abra um pedido e acompanhe seu andamento. O status exibido deverá corresponder à última atualização realizada pelo administrador.

4. Requisitos do administrador

RF11 — Gerenciar produtos

Usuário: Administrador

Prioridade: Alta

O sistema deverá permitir que o administrador cadastre e edite produtos. Também deverá ser possível ativar ou desativar um produto sem apagar seu histórico.

O cadastro deverá conter nome, descrição, preço, imagem e situação do produto.

RF12 — Consultar pedidos recebidos

Usuário: Administrador

Prioridade: Alta

O sistema deverá apresentar ao administrador uma relação dos pedidos recebidos. A listagem deverá mostrar número, cliente, data, valor total e status.

O administrador também deverá conseguir abrir um pedido para consultar endereço, produtos, quantidades e forma de pagamento registrada.

RF13 — Atualizar status do pedido

Usuário: Administrador

Prioridade: Alta

O sistema deverá permitir que o administrador atualize o andamento do pedido. Os status disponíveis serão:

Pedido recebido.

Pagamento aprovado.

Em preparação.

Saiu para entrega.

Entregue.

Cancelado.

Depois da alteração, o novo status deverá aparecer na consulta do cliente.

RF14 — Consultar clientes cadastrados

Usuário: Administrador

Prioridade: Média

O sistema deverá permitir que o administrador consulte os clientes cadastrados. A listagem deverá apresentar somente os dados necessários para a identificação e o atendimento dos pedidos.
