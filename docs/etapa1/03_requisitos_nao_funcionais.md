Requisitos Não Funcionais do Sistema Cupcake Gourmet

1. Introdução

Os requisitos não funcionais descrevem as características de qualidade do sistema Cupcake Gourmet. Eles não representam uma função específica, mas definem como a aplicação deverá se comportar em relação à usabilidade, segurança, desempenho, organização e funcionamento em diferentes dispositivos.

Cada requisito recebeu um identificador iniciado por RNF para facilitar sua localização na documentação e nos testes.

2. Resumo dos requisitos

ID  Requisito  Categoria  Prioridade

RNF01  Interface simples e consistente  Usabilidade  Alta

RNF02  Layout responsivo  Responsividade  Alta

RNF03  Acessibilidade básica  Usabilidade  Média

RNF04  Proteção das senhas  Segurança  Alta

RNF05  Controle de acesso  Segurança  Alta

RNF06  Uso responsável dos dados  Segurança  Alta

RNF07  Validação dos dados  Confiabilidade  Alta

RNF08  Integridade do banco de dados  Dados  Alta

RNF09  Tratamento de erros  Confiabilidade  Alta

RNF10  Tempo de resposta  Desempenho  Média

RNF11  Compatibilidade com navegadores  Compatibilidade  Média

RNF12  Organização do código  Manutenção  Média

RNF13  Versionamento do projeto  Organização  Média

3. Usabilidade e responsividade

RNF01 — Interface simples e consistente

Categoria: Usabilidade

Prioridade: Alta

A interface deverá utilizar textos claros, botões identificáveis e uma organização parecida entre as páginas. Mensagens de sucesso, aviso e erro deverão seguir o mesmo padrão visual em todo o sistema.

O usuário deverá conseguir identificar facilmente como voltar, continuar uma compra, acessar o carrinho e consultar seus pedidos.

RNF02 — Layout responsivo

Categoria: Responsividade

Prioridade: Alta

As páginas deverão se adaptar a celulares, tablets e computadores. O conteúdo não poderá ficar cortado, sobreposto ou exigir rolagem horizontal nas telas principais.

O catálogo, os formulários, o carrinho e a área administrativa deverão ser testados em diferentes larguras de tela.

RNF03 — Acessibilidade básica

Categoria: Usabilidade

Prioridade: Média

Os campos dos formulários deverão possuir identificação visível. As cores utilizadas deverão manter contraste suficiente para leitura, e as imagens dos produtos deverão conter uma descrição alternativa.

Sempre que possível, as ações principais deverão poder ser acessadas pelo teclado.

4. Segurança

RNF04 — Proteção das senhas

Categoria: Segurança

Prioridade: Alta

As senhas não poderão ser armazenadas em texto simples. Antes de serem gravadas no banco, deverão passar por um processo seguro de geração de hash.

A senha informada durante o login deverá ser comparada com o hash armazenado, sem recuperar seu conteúdo original.

RNF05 — Controle de acesso

Categoria: Segurança

Prioridade: Alta

As páginas administrativas deverão ser acessadas somente por usuários identificados como administradores. Um cliente não poderá consultar informações de outros clientes nem alterar produtos ou pedidos.

O sistema deverá verificar a permissão no back-end, mesmo que o endereço da página seja digitado diretamente no navegador.

RNF06 — Uso responsável dos dados

Categoria: Segurança

Prioridade: Alta

O sistema deverá solicitar apenas os dados necessários para cadastro, entrega e realização dos pedidos. Informações sensíveis não deverão aparecer em mensagens de erro, registros de execução ou arquivos enviados ao GitHub.

Os dados utilizados durante a demonstração e os testes deverão ser fictícios.

5. Dados e confiabilidade

RNF07 — Validação dos dados

Categoria: Confiabilidade

Prioridade: Alta

Os dados informados nos formulários deverão ser verificados antes de serem gravados. Campos obrigatórios não poderão ser enviados vazios, o e-mail deverá seguir um formato válido e os valores de quantidade e preço deverão aceitar somente dados adequados.

As validações importantes deverão ocorrer no servidor, mesmo quando também existirem no navegador.

RNF08 — Integridade do banco de dados

Categoria: Dados

Prioridade: Alta

O banco deverá utilizar chaves primárias e estrangeiras para manter os relacionamentos entre usuários, endereços, produtos, pedidos, itens e pagamentos.

O pedido e seus itens deverão ser gravados de forma consistente. Caso ocorra uma falha durante esse processo, o sistema não deverá deixar registros incompletos.

RNF09 — Tratamento de erros

Categoria: Confiabilidade

Prioridade: Alta

O sistema deverá apresentar mensagens compreensíveis quando uma ação não puder ser concluída. Detalhes técnicos, comandos, senhas e informações internas não deverão ser exibidos ao usuário.

Também deverão existir páginas próprias para situações como acesso negado, página não encontrada e erro interno.

6. Desempenho e compatibilidade

RNF10 — Tempo de resposta

Categoria: Desempenho

Prioridade: Média

Em condições normais de teste, as páginas e operações comuns deverão responder em até três segundos. Essa verificação será feita com uma quantidade de dados compatível com a demonstração acadêmica.

Imagens deverão ser utilizadas em tamanhos adequados para evitar carregamento desnecessário.

RNF11 — Compatibilidade com navegadores

Categoria: Compatibilidade

Prioridade: Média

O sistema deverá funcionar nas versões recentes dos navegadores Google Chrome, Microsoft Edge e Mozilla Firefox.

Os fluxos principais de cadastro, login, carrinho, pedido e administração deverão ser conferidos nesses navegadores sempre que possível.

7. Manutenção e organização

RNF12 — Organização do código

Categoria: Manutenção

Prioridade: Média

O código deverá seguir a organização MVC adotada no projeto. Models, views e controllers deverão ficar separados de acordo com suas responsabilidades.

Os nomes de arquivos, classes, funções e variáveis deverão ser compreensíveis. Trechos mais difíceis poderão receber comentários curtos quando isso ajudar no entendimento.

RNF13 — Versionamento do projeto

Categoria: Organização

Prioridade: Média

O código e a documentação deverão ser mantidos no GitHub. As alterações serão registradas em commits com mensagens que expliquem de forma curta o trabalho realizado.

Senhas, chaves e arquivos de configuração com dados privados não poderão ser enviados ao repositório.
