# TG2 - Modelagem de negócio e prototipação

## Modelo de Domínio:


### 1. Realize a modelagem de domínio para o projeto. Vocês podem utilizar qualquer uma das 3 formas de realizar a modelagem, inclusive usar mais de uma forma;

![TG2_-_Modelagem_de_negocio_e_prototipacao](https://user-images.githubusercontent.com/99188779/224354257-b631f6f5-3385-42d0-aa0e-65607fae442f.jpg)

### 2. Descreva como a modelagem foi realizada. Por exemplo, quais partes foram definidas usando padrões de análise e quais modificações foram realizadas; quais partes foram descritas tendo como base os casos de uso, etc. As modificações feitas envolvem a criação da classe Estoque e descrição de algumas classes, além da classe interface da validação do pagamento. As Partes descritas com base nos casos de uso são:

**Pagamento:**
* **Contexto**: Clientes precisam realizar o pagamento dos itens escolhidos no carrinho.
* **Problema:** Os clientes após selecionarem os produtos que desejam comprar na lanchonete escolhida devem realizar o pagamento utilizando o método de melhor opção para o usuário, o pagamento requer um conjunto de passos que sejam de fácil visualização e entendimento.
* **Fatores:**
* * O cliente deve visualizar os produtos escolhidos;
* * O pedido é criado e o cliente visualiza o subtotal a ser pago;
* * As opções de pagamento devem aparecer na tela para a escolha do cliente;
* * Após a confirmação do pagamento escolhido o cliente escolhe o horário adequado para retirada e recebe o produto no horário indicado.
* **Solução:** O processo de comprar pode ser organizado como um carrinho de compras, contendo todas as informações que o cliente deve saber e o carrinho pode ser editado, quando finalizado é gerada uma fatura com diferentes métodos de pagamento e meios de retirada.

**Escolha do produto:**
* **Contexto:** Cliente precisa escolher produto que deseja comprar;
* **Problema:** O cliente deve logar ou fazer seu cadastro para poder acessar as lanchonetes disponíveis e escolher de acordo com o catálogo os produtos que deseja consumir.
* **Fatores:**
* * O cliente deve visualizar as opções de lanchonete ou restaurantes disponíveis;
* * Após a escolha da lanchonete será exibido o catálogo para a escolha do produto;
* * Após o acesso do catálogo o usuário indica quais produtos deseja consumir e quantidades específicas;
* * Ao prosseguir o cliente pode finalizar a compra e visualizar o carrinho.
* **Solução:** A classe CatalogoProdutos e Lanchonete indicam as possibilidades de escolha que o cliente pode ter, além dos preços, quantidades e descrições de cada produto indicado, junto a classe Estoque, o cliente confere se o produto de escolha está ainda disponível e após finalizar a escolha dos itens o cliente ainda pode editar o carrinho, excluir o pedido ou prosseguir para pagamento.


As modificações feitas envolvem a criação da classe Estoque e descrição de algumas classes, além da classe interface da validação do pagamento. As Partes descritas com base nos casos de uso são a classe Pagamento, Venda, Usuário e todas as classes herdadas por elas no diagrama.


## Prototipação:


### 1. Tendo em vista as interações que os usuários terão com o sistema proposto, elabore a prototipação das telas e navegabilidade. Façam essa atividade utilizando a ferramenta Figma.

[Link do Figma com os Frames](https://www.figma.com/file/eb6cZfxFFdlYPE01DE6dnD/Untitled?node-id=6%3A161&t=IkBy44YjjyILrBsi-0)

### 2.  Na Wiki do projeto apresentem imagens das telas e descrevam quais seus principais elementos e os seus objetivos. Vocês podem enviar o link interativo do protótipo.

* **Frame 1:** 
Frame destinado a criação do cadastro do usuário. O usuário deverá preencher com dados pessoais como nome, TIA, e-mail e senha.

![image (1)](https://user-images.githubusercontent.com/99188779/224350810-bd2fd821-5740-46a3-8c9a-62fe5fcd35c1.png)

* **Frame 2:**
Frame destinado a adicionar o método de pagamento e deixar o método de pagamento salvo no aplicativo. Nas opções abaixo, há a escolha de deixar salvo seu cartão de débito ou crédito e outros (como por ex vales- refeições).  

![image (2)](https://user-images.githubusercontent.com/99188779/224351468-edd49d84-0c55-4864-b62e-541b18ebce1a.png)


* **Frame 3:**
Frame destinado a escolha de pagamento. Com as informações do cartão salvas no aplicativo, o usuário tem as opções de pagamento facilitadas na hora da compra. 

![image (3)](https://user-images.githubusercontent.com/99188779/224351438-885b0cf4-7ee2-42be-99d9-cf89a17251f1.png)


* **Frame 4:**
Frame destinado a área de login do usuário. Para ter acesso, é necessário preencher os campos com o TIA  e a senha criada. 

![image (4)](https://user-images.githubusercontent.com/99188779/224351423-b6bc6478-03f8-4796-9aa3-c68528d6be40.png)


* **Frame 5:**
Este frame é destinado na escolha da lanchonete/restaurante do usuário, onde possui o registro de todas as lanchonetes cadastradas no aplicativo.

![image (5)](https://user-images.githubusercontent.com/99188779/224351398-e4f210c1-a260-41d3-a7e3-bcd890ac0975.png)


* **Frame 6:**
Este frame é destinado na confirmação do pedido feito pelo usuário, tendo a possibilidade de visualização dos produtos escolhidos, acrescentar e/ou retirar o produto. Com isso, quando o pedido estiver confirmado é só selecionar ir para pagamento.

![image (6)](https://user-images.githubusercontent.com/99188779/224351296-29fde64b-4983-4332-a8a6-f876124e1aa8.png)


* **Frame 7:**
Este frame é destinado na escolha do cardápio da lanchonete/restaurante feita pelo usuário, ou seja, após o usuário selecionar o restaurante desejado, ele será encaminhado para a página de cardápios possuídos por essa lanchonete, podendo escolher qualquer um deles.

![image (7)](https://user-images.githubusercontent.com/99188779/224351279-b0c2b413-b355-454e-816c-62c2d13c641a.png)


* **Frame 8:**
Este frame é destinado na escolha dos produtos, feita pelo usuário, ou seja, após o usuário selecionar o cardápio escolhido, será encaminhado para os produtos do cardápio, onde selecionará os produtos desejados. Por fim, com todos os produtos selecionados à sua escolha, o usuário seleciona Confirmar Escolhas.

![image (8)](https://user-images.githubusercontent.com/99188779/224351269-0e263633-5bde-4970-9bd3-a80ee889885b.png)


* **Frame 9:**
Este frame é destinado nos histórico de pedidos, na visualização do usuário, tendo acesso a data e seu número de Token.

![image (9)](https://user-images.githubusercontent.com/99188779/224351252-eda59e84-8a33-4831-b7bb-b602775fbf34.png)


### Visão do funcionário

* **Frame 10:** 
O funcionário/ gerente deverá cadastrar a lanchonete no aplicativo através dessa aba. As informações obrigatórias serão: nome da lanchonete, CNPJ da empresa e senha. 

![image (10)](https://user-images.githubusercontent.com/99188779/224351219-330311af-9d0b-4883-a1d5-620763daa8ba.png)


* **Frame 11**:
Frame destinado a visualização do pedido pelo funcionário. O funcionário abrirá o pedido do cliente pelo token gerado e terá acesso à visualização. Após a conclusão do pedido, o funcionário confirma a entrega do pedido. 

![image (11)](https://user-images.githubusercontent.com/99188779/224351202-158a987e-90c9-4950-b84c-b5a81fd5a969.png)


* **Frame 12:**
Este frame é destinado nos histórico de pedidos, na visualização do funcionário, tendo acesso a data e seu número de Token.

![image (12)](https://user-images.githubusercontent.com/99188779/224351170-ca56001f-dc84-4de5-a21e-5624bdfe0b84.png)
