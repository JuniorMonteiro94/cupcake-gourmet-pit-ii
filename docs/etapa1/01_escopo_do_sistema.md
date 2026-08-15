Escopo do Sistema Cupcake Gourmet

1. Identificação do projeto

Projeto: Cupcake Gourmet

Disciplina: Projeto Integrador Transdisciplinar em Engenharia de Software II

Aluno: Claudiomiro Monteiro Junior

Tipo de sistema: Aplicação web responsiva

Arquitetura: MVC (Model-View-Controller)

2. Apresentação

O projeto Cupcake Gourmet tem como proposta criar um sistema de vendas para uma loja de cupcakes. A ideia é permitir que os clientes consultem os produtos disponíveis, montem um carrinho e façam seus pedidos pela internet.

Além da parte destinada aos clientes, o sistema terá uma área administrativa para cadastrar produtos e acompanhar os pedidos recebidos. O planejamento será feito com atenção aos requisitos para evitar problemas de entendimento durante o desenvolvimento.

3. Objetivo

Desenvolver um sistema web responsivo para uma loja de cupcakes gourmet. O sistema deverá permitir a realização de pedidos com pagamento simulado e o acompanhamento do andamento da entrega. Também deverá oferecer ao administrador os recursos necessários para cuidar dos produtos e dos pedidos.

4. Usuários do sistema

O sistema terá dois tipos de usuário: cliente e administrador.

O cliente utilizará a parte da loja para consultar os cupcakes, criar uma conta, montar o carrinho e realizar pedidos. Depois da compra, poderá acessar seu histórico e verificar o andamento de cada pedido.

O administrador terá acesso a uma área restrita. Nela será possível cadastrar e editar produtos, consultar clientes, visualizar pedidos e atualizar o status das entregas.

5. Funcionalidades do cliente

O cliente poderá:

Consultar o catálogo de cupcakes.

Ver nome, imagem, descrição e preço de cada produto.

Criar uma conta.

Entrar e sair do sistema.

Adicionar produtos ao carrinho.

Alterar a quantidade dos produtos.

Remover produtos do carrinho.

Informar um endereço de entrega.

Escolher uma forma de pagamento simulada.

Confirmar o pedido.

Consultar os pedidos realizados.

Acompanhar o status de cada pedido.

6. Funcionalidades do administrador

O administrador poderá:

Entrar na área administrativa.

Cadastrar produtos.

Editar produtos.

Ativar ou desativar produtos.

Consultar os clientes cadastrados.

Visualizar os pedidos recebidos.

Consultar os produtos e quantidades de cada pedido.

Atualizar o status dos pedidos.

7. Escopo do sistema

O sistema será composto por uma vitrine de produtos, cadastro de clientes, autenticação, carrinho de compras, endereço de entrega, pedido, pagamento simulado e acompanhamento da entrega.

Na área administrativa serão desenvolvidas as funções de manutenção dos produtos e controle dos pedidos. As telas deverão funcionar tanto em computadores quanto em dispositivos móveis.

As principais partes do sistema serão:

Catálogo de cupcakes.

Página com os detalhes do produto.

Cadastro e login de clientes.

Carrinho de compras.

Cadastro do endereço de entrega.

Finalização da compra.

Pagamento simulado.

Confirmação do pedido.

Histórico de pedidos.

Acompanhamento do pedido.

Cadastro e manutenção de produtos.

Controle dos pedidos pela administração.

8. Fluxo de compra

O processo de compra começará no catálogo. O cliente escolherá os cupcakes e adicionará os itens ao carrinho. Antes de confirmar a compra, poderá conferir os produtos, alterar quantidades e verificar o valor total.

Para concluir o pedido, o cliente deverá estar identificado no sistema e informar o endereço de entrega. Em seguida, escolherá uma forma de pagamento simulada. Depois da confirmação, o sistema gravará o pedido e apresentará seu número e status inicial.

O fluxo seguirá esta ordem:

Acessar o catálogo.

Escolher os produtos.

Adicionar os itens ao carrinho.

Conferir as quantidades e o valor total.

Entrar no sistema ou criar uma conta.

Informar o endereço de entrega.

Escolher a forma de pagamento.

Confirmar a compra.

Receber o número do pedido.

Acompanhar o andamento da entrega.

9. Pagamento

O pagamento será apenas uma simulação para demonstrar o funcionamento do processo de compra. Não será realizada nenhuma transação financeira real.

O cliente escolherá uma forma de pagamento e o sistema registrará essa informação junto ao pedido. Não serão solicitados nem armazenados números reais de cartão.

10. Acompanhamento do pedido

O acompanhamento será feito pelo status do pedido. O administrador atualizará o andamento e o cliente poderá consultar a informação em sua conta.

Serão utilizados os seguintes status:

Pedido recebido.

Pagamento aprovado.

Em preparação.

Saiu para entrega.

Entregue.

Cancelado.

11. Tecnologias utilizadas

Categoria

Tecnologia

Uso no projeto

Back-end

Python

Desenvolvimento das regras e do processamento do sistema

Framework

Flask

Criação das rotas, sessões e páginas da aplicação

Front-end

HTML5, CSS3 e JavaScript

Estrutura, aparência e interação das páginas

Interface

Bootstrap 5

Construção do layout responsivo

Templates

Jinja

Exibição dos dados do Python nas páginas HTML

Banco de dados

MySQL com InnoDB

Armazenamento dos dados do sistema

Acesso ao banco

SQLAlchemy

Comunicação entre o Python e o MySQL

Testes

Pytest

Testes automatizados da aplicação

Diagramas

Draw.io

Criação dos diagramas UML e do banco

Protótipo

Figma

Planejamento das telas do sistema

Organização

Trello

Controle das tarefas

Versionamento

Git e GitHub

Armazenamento do projeto e histórico das alterações

Avaliação

Google Forms

Registro da avaliação dos usuários

12. Organização em MVC

O código será organizado seguindo a arquitetura MVC. Essa divisão ajudará a separar as responsabilidades e facilitará a localização dos arquivos durante o desenvolvimento.

Model: ficará responsável pelos dados, relacionamentos e regras ligadas ao banco.

View: será formada pelas páginas exibidas ao usuário.

Controller: receberá as ações feitas nas páginas e fará a ligação entre as views e os models.
