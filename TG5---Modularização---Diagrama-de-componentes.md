# Uso do diagrama de componentes para representar módulos/componentes do sistema.
##  Elabore uma visão de alto nível do sistema do projeto, utilizando o diagrama de componentes. 
![ComponentDiagram1 (1)](https://github.com/Pinkpie186/MackOffLine/assets/99188779/819b68a4-7931-4f08-b4fc-679848d727da)


##  Descreva o motivo de um componente estar conectado a outro.

Interface PROVEDORA: outros componentes e classes interagem com o componente. As interfaces provedoras descrevem os serviços providos por um componente.

Interface REQUERIDA: depende de outros componentes para exercer e realizar suas funções. Descrevem o que certo componente precisa para executar suas tarefas.


**1. SGBD (provedora)**

* GerenciadorLogins: armazena dados de todos os usuários cadastrados.

* GeradorRelatorios: armazena todos os dados referentes às entradas e saídas dentro de um período programado.

* GerenciadorEstoque: armazena todos os dados dos produtos.

* Autenticador: armazena todos os dados confidenciais do sistema.

**2. GerenciadorEstoque (provedora)**

* GerenciamentoVenda: acesso aos dados dos produtos disponíveis.

**3. GerenciadorLogins (provedora)**

* ConsoleCliente: armazena todos os dados dos cadastros dos clientes.

* ConsoleEstabelecimento: armazena todos os dados cadastrais dos estabelecimentos.

**4. GerenciamentoVenda (provedora)**

* Token: organização e notifica o usuário sobre o status do pedido.

**5. ValidadorPagamento (provedora)**

* GerenciamentoVenda: Acesso aos dados do pagamento, é necessário saber a descrição do pedido e o total a ser quitado.

* Firewall: proteger todo o processo de pagamento.

**6. Firewall (provedora)**

* Pagamento: recebe proteção do Firewall durante todo o processo de pagamento.

**7. ConsoleCliente (provedora)**

* ClienteMobile: ter acesso a interface própria do cliente.

**8. ConsoleEstabelecimento (provedora)**

* EstabelecimentoDesktop: ter acesso a interface própria do estabelecimento.

