Critérios de Aceitação do Sistema Cupcake Gourmet

1. Introdução

Os critérios de aceitação definem os resultados que deverão ser observados para considerar cada requisito funcional atendido. Eles serão usados como referência durante o desenvolvimento e também ajudarão na criação dos testes do sistema.

Cada critério possui um identificador ligado ao requisito correspondente. O formato utilizado apresenta a situação inicial, a ação realizada e o resultado esperado.

2. Catálogo e produtos

CA-RF01-01 — Exibir produtos ativos

Dado que existem produtos ativos cadastrados,

quando o cliente acessar o catálogo,

então o sistema deverá apresentar nome, imagem e preço de cada produto disponível.

CA-RF01-02 — Não exibir produto desativado

Dado que um produto foi desativado pelo administrador,

quando o cliente acessar o catálogo,

então esse produto não deverá aparecer entre as opções de compra.

CA-RF02-01 — Abrir detalhes do produto

Dado que o cliente está visualizando o catálogo,

quando selecionar um produto ativo,

então o sistema deverá mostrar nome, imagem, descrição, preço e disponibilidade.

CA-RF02-02 — Produto indisponível

Dado que o produto não está mais ativo,

quando o cliente tentar abrir seu endereço diretamente,

então o sistema deverá informar que o produto não está disponível para compra.

3. Cadastro e autenticação

CA-RF03-01 — Cadastrar cliente com dados válidos

Dado que o e-mail ainda não está cadastrado,

quando o cliente preencher nome, e-mail e senha válidos,

então o sistema deverá criar a conta e informar que o cadastro foi realizado.

CA-RF03-02 — Impedir e-mail repetido

Dado que já existe uma conta com o e-mail informado,

quando o cliente tentar realizar outro cadastro com esse endereço,

então o sistema deverá impedir a criação e informar que o e-mail já está em uso.

CA-RF03-03 — Validar campos do cadastro

Dado que o cliente está na página de cadastro,

quando enviar campos obrigatórios vazios ou um e-mail inválido,

então o sistema deverá manter os dados permitidos no formulário e indicar o que precisa ser corrigido.

CA-RF04-01 — Login com dados corretos

Dado que o usuário possui uma conta ativa,

quando informar o e-mail e a senha corretos,

então o sistema deverá iniciar a sessão e direcioná-lo para a área correspondente.

CA-RF04-02 — Login com senha incorreta

Dado que o e-mail está cadastrado,

quando for informada uma senha incorreta,

então o sistema deverá negar o acesso e apresentar uma mensagem sem revelar qual dado está errado.

CA-RF04-03 — Encerrar sessão

Dado que o usuário está conectado,

quando selecionar a opção de sair,

então o sistema deverá encerrar a sessão e impedir o acesso às páginas restritas.

CA-RF04-04 — Restringir área administrativa

Dado que um cliente está conectado,

quando tentar acessar uma página administrativa,

então o sistema deverá negar o acesso.

4. Carrinho de compras

CA-RF05-01 — Adicionar produto ao carrinho

Dado que o cliente está visualizando um produto ativo,

quando selecionar uma quantidade válida e adicionar o produto,

então o sistema deverá incluir o item no carrinho e atualizar o valor total.

CA-RF05-02 — Alterar quantidade

Dado que existe um produto no carrinho,

quando o cliente alterar sua quantidade para um número inteiro igual ou maior que 1,

então o sistema deverá atualizar o item, o subtotal e o total da compra.

CA-RF05-03 — Impedir quantidade inválida

Dado que existe um produto no carrinho,

quando o cliente informar quantidade igual a zero, negativa ou não numérica,

então o sistema deverá recusar a alteração e informar que a quantidade é inválida.

CA-RF05-04 — Remover produto

Dado que existe um produto no carrinho,

quando o cliente selecionar a opção de remover,

então o sistema deverá excluir o item e calcular novamente o valor total.

5. Endereço e finalização

CA-RF06-01 — Cadastrar endereço válido

Dado que o cliente está conectado,

quando preencher corretamente os dados obrigatórios do endereço,

então o sistema deverá salvar o endereço e permitir sua utilização no pedido.

CA-RF06-02 — Impedir endereço incompleto

Dado que o cliente está preenchendo o endereço de entrega,

quando tentar continuar sem informar um campo obrigatório,

então o sistema deverá impedir o avanço e indicar o campo que precisa ser preenchido.

CA-RF07-01 — Finalizar pedido válido

Dado que o cliente está conectado, possui itens válidos no carrinho e informou o endereço,

quando confirmar a compra,

então o sistema deverá registrar o pedido, seus itens, quantidades, preços e valor total.

CA-RF07-02 — Impedir pedido sem produtos

Dado que o carrinho está vazio,

quando o cliente tentar finalizar a compra,

então o sistema deverá impedir a operação e solicitar a inclusão de um produto.

CA-RF07-03 — Gerar identificação do pedido

Dado que a compra foi confirmada com sucesso,

quando o sistema concluir o registro,

então deverá apresentar um número único e o status inicial Pedido recebido.

6. Pagamento

CA-RF08-01 — Registrar forma de pagamento

Dado que o cliente está finalizando um pedido válido,

quando escolher uma das formas de pagamento disponíveis,

então o sistema deverá registrar o método e o resultado da simulação junto ao pedido.

CA-RF08-02 — Informar que o pagamento é simulado

Dado que o cliente chegou à etapa de pagamento,

quando visualizar as formas disponíveis,

então o sistema deverá informar claramente que nenhuma cobrança real será realizada.

CA-RF08-03 — Impedir pedido sem forma de pagamento

Dado que o cliente não selecionou uma forma de pagamento,

quando tentar confirmar a compra,

então o sistema deverá impedir a finalização e solicitar uma opção.

7. Histórico e acompanhamento

CA-RF09-01 — Listar pedidos do cliente

Dado que o cliente está conectado e já realizou pedidos,

quando acessar seu histórico,

então o sistema deverá apresentar número, data, valor total e status de cada pedido da conta.

CA-RF09-02 — Histórico sem pedidos

Dado que o cliente está conectado e ainda não realizou compras,

quando acessar o histórico,

então o sistema deverá informar que não existem pedidos registrados.

CA-RF09-03 — Proteger pedidos de outras contas

Dado que o cliente está conectado,

quando tentar acessar um pedido vinculado a outra conta,

então o sistema deverá negar o acesso.

CA-RF10-01 — Consultar andamento do pedido

Dado que o cliente possui um pedido registrado,

quando abrir os detalhes desse pedido,

então o sistema deverá apresentar seu status atual.

CA-RF10-02 — Exibir atualização realizada pelo administrador

Dado que o administrador alterou o status de um pedido,

quando o cliente consultar novamente os detalhes,

então o sistema deverá mostrar o novo status.

8. Administração de produtos

CA-RF11-01 — Cadastrar produto

Dado que o administrador está conectado,

quando preencher os dados obrigatórios com valores válidos,

então o sistema deverá cadastrar o produto e informar que a operação foi concluída.

CA-RF11-02 — Validar dados do produto

Dado que o administrador está cadastrando ou editando um produto,

quando enviar nome vazio ou preço inválido,

então o sistema deverá impedir a gravação e indicar os dados que precisam ser corrigidos.

CA-RF11-03 — Editar produto

Dado que existe um produto cadastrado,

quando o administrador alterar seus dados com valores válidos,

então o sistema deverá salvar as mudanças e apresentar as novas informações no catálogo.

CA-RF11-04 — Desativar produto

Dado que existe um produto ativo,

quando o administrador desativá-lo,

então o produto deverá deixar de aparecer no catálogo sem ser removido dos pedidos antigos.

9. Administração de pedidos e clientes

CA-RF12-01 — Listar pedidos recebidos

Dado que o administrador está conectado,

quando acessar a área de pedidos,

então o sistema deverá apresentar número, cliente, data, valor total e status de cada pedido.

CA-RF12-02 — Consultar detalhes do pedido

Dado que existe um pedido registrado,

quando o administrador abrir seus detalhes,

então o sistema deverá apresentar cliente, endereço, produtos, quantidades, valores e forma de pagamento.

CA-RF13-01 — Atualizar status corretamente

Dado que o pedido ainda não está finalizado,

quando o administrador escolher o próximo status permitido,

então o sistema deverá salvar a alteração e informar que a atualização foi realizada.

CA-RF13-02 — Impedir alteração por cliente

Dado que um cliente está conectado,

quando tentar alterar o status de um pedido,

então o sistema deverá negar a operação.

CA-RF13-03 — Impedir alteração de status final

Dado que o pedido está como Entregue ou Cancelado,

quando o administrador tentar alterar sua situação,

então o sistema deverá manter o status atual e informar que o pedido já foi finalizado.

CA-RF14-01 — Listar clientes

Dado que o administrador está conectado,

quando acessar a área de clientes,

então o sistema deverá apresentar os dados necessários para identificar os clientes cadastrados.

CA-RF14-02 — Restringir consulta de clientes

Dado que um cliente comum está conectado,

quando tentar acessar a lista de clientes,

então o sistema deverá negar o acesso.
