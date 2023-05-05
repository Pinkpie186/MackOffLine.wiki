### 1. Crie um diagrama de sequência de projeto, considerando o caso de uso principal do sistema:
![SequenceDiagram2_grasp](https://user-images.githubusercontent.com/99188779/236575148-41fb0a1e-eb36-445e-a74f-f7f16349097e.jpg)


### 2. Descreva como os padrões foram aplicados e o motivo de sua utilização:

1. **Criador**:

* controlePedido cria Registradora
* controlePedido cria Token
* Venda cria Pagamento

**Motivo**: Criamos estas novas instâncias para implementar um método que satisfaça as responsabilidades de determinada classe. Também para gerar menor dependência para facilitar a manutenção, além de garantir acoplamento baixo.

2. **Especialista na Informação:**

* Registradora: Sabe quando pedido foi finalizado
* Pagamento: Sabe as formas de pagamento, subtotal, total, confirmação do pagamento
* Lanchonete: Sabe os pedidos prontos, os status dos pedidos e pedidos em espera. 

**Motivo**: baixo acoplamento e Coesão Alta permitem o encapsulamento das informações e a diminuição das requisições de serviços externos.

3. **Acoplamento Baixo:**

* finalizarPedido
* realizarPagamento
* efetuarPagamento

**Motivo**: elementos são independentes e com isso, não sofrem com alterações em outros componentes e podem ser reutilizados e de fácil compreensão. 

4. **Controlador:**

* controlePedido
		
**Motivo**: aumenta as possibilidades de reutilização e de interfaces plugáveis, assim, gerando melhor visualização das atividades e operações do sistema.

5. **Coesão Alta:**

* Registradora
* Venda
* Pagamento

**Motivo**: facilidade de compreensão, capacidade de ser reutilizar e fácil manutenção de forma simplificada.



