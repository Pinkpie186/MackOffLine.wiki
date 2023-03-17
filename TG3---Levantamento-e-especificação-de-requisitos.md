# Levantamento de requisitos:

### 1. Utilize os artefatos produzidos até agora para realizar o levantamento dos principais requisitos do sistema proposto;
Para realizar o levantamento dos principais requisitos do sistema proposto, analisamos os documentos de visão feitos, onde continham informações gerais, Diagramas de Casos de Uso, Diagramas de Sequência e os Protótipos de Interface de Usuário. Além de fazer reuniões com o grupo, como Brainstorms.

***


### 2. Vocês podem realizar uma coleta colaborativa entre os componentes do grupo. Experimente fazer uma rodada sozinhos, levem seus requisitos para a reunião e definam os requisitos de forma colaborativa.

# Especificação de requisitos:
### 1. Os requisitos do sistema devem ser formalizados em uma especificação de requisitos; 
[Requisitos_Funcionais_e_Nao_Funcionais_-_MACK_OFF-LINE_-_TG3.pdf](https://github.com/Pinkpie186/MackOffLine/files/10996801/Requisitos_Funcionais_e_Nao_Funcionais_-_MACK_OFF-LINE_-_TG3.pdf)

***


### 2. O template das especificações suplementares pode ser utilizado para construir a especificação;
**Especificação Suplementar**

_Histórico de Revisões_
<html>
<body>
<!--StartFragment--><b style="font-weight:normal;" id="docs-internal-guid-85e333b2-7fff-a250-86c1-de4540d32c05"><p dir="ltr" style="line-height:1.7999999999999998;text-align: justify;background-color:#ffffff;margin-top:0pt;margin-bottom:12pt;"></p><div dir="ltr" style="margin-left:0pt;" align="left">

Versão | Data | Descrição | Autor(es)
-- | -- | -- | --
Minuta da concepção | 16/03/2023 | Primeira minuta. A ser refinada, principalmente durante a elaboração. | Beatriz, Emily, Giovana, Giulia, Sofia

</div></b><!--EndFragment-->
</body>
</html>

**Introdução**

Este documento é o repositório de todos os requisitos do Mack Off-Line não documentados nos casos de uso.

**Segurança**
* O usuário deve ser capaz de acessar o sistema por meio de login e senha e, por medidas de segurança, deve realizar novamente o login para acessar o app.
* O sistema deve gerar a cada dia uma lista de erros para manutenção.
* O sistema deve possuir autenticação de 2 etapas, para segurança de identificação do usuário e administrador.
* O sistema deve corrigir erros e bugs.
* O usuário e estabelecimento podem reportar erros e bugs do sistema.
* O adm pode definir os termos de privacidade e uso.
* O adm tem acesso a todo o sistema.
* Toda utilização requer autenticação do usuário.
* Mensalmente os usuários devem realizar a alteração da senha de acesso ao sistema.


**Usabilidade**

_Fatores Humanos_

* O cliente será capaz de ver o que está escrito em destaque na tela do smartphone utilizado por ele. Dessa forma:
* O texto deve ser facilmente visível a uma distância proporcional ao tamanho da tela que o usuário está utilizando.
Velocidade, facilidade e processamento isento de erros são de importância primordial no processamento de vendas dos pedidos, pois o usuário necessita de um sistema fluido, que não trave ou apresente bugs durante o uso, senão ele perceberá, de forma menos positiva, a má manutenção do sistema.
Os funcionários da lanchonete frequentemente estão trabalhando para confeccionar os pedidos e atender pessoas que estiverem de maneira presencial no local, e não para o monitor de vídeo do computador. Portanto, sinais e alertas devem ser informados por sons sobre novos pedidos e status, em vez de somente por meios visuais.

**Confiabilidade**

_Facilidade de recuperação_

Ao ocorrer uma falha no uso de campos externos (autorização de pagamentos, sistema de contabilidade, etc.) o sistema deve sugerir outros tipos de métodos de pagamento disponíveis e prosseguir, assim continuando o processo de realização do pedido. 

**Desempenho**

Durante o processo de efetuação do pedido e a realização do pagamento, é essencial a rapidez no processo de autorização de cada etapa, principalmente no setor bancário em menos de um minuto, em 95% das vezes.


***

### 3. Crie uma seção para descrever os requisitos funcionais. Esses requisitos podem ser descritos utilizando casos de uso. 

Incluído no item 1

***

### 4. Crie seções para descrever os requisitos não funcionais;

Incluído no item 1


***

### 5. Crie uma seção para descrever regras de negócio.
<html>
<body>
<!--StartFragment--><b style="font-weight:normal;" id="docs-internal-guid-0611fbd8-7fff-5a48-0812-ca4badf2ba92"><p dir="ltr" style="line-height:1.7999999999999998;text-align: justify;background-color:#ffffff;margin-top:0pt;margin-bottom:0pt;"></p><div dir="ltr" style="margin-left:0pt;" align="left">

ID | Regra | Mutabilidade | Fonte
-- | -- | -- | --
1 | Todos os produtos vendidos devem ser fabricados em conformidade com as normas técnicas e de segurança sanitárias. | Alta. Esta regra pode ser alterada caso as normas técnicas e de segurança aplicáveis sejam atualizadas ou alteradas por órgãos competentes. | Anvisa
2 | Todos os clientes devem receber um atendimento cortês, eficiente e respeitoso. | Média. Esta regra pode ser alterada caso a empresa decida adotar outro modelo de atendimento ou caso haja alterações nas expectativas dos clientes. | Lei do Consumidor
3 | Todos os processos e procedimentos da empresa devem ser documentados e atualizados regularmente. | Alta. Esta regra pode ser alterada caso a empresa decida adotar outro método de documentação ou caso os processos e procedimentos sejam modificados. | Legislação Empresarial
4 | Regras de desconto para compradores:Funcionário - 20%Cliente Preferencial - 7%Professor - 10% | Alta. Cada varejista usa regrasdiferentes. | Políticade varejo.
5 | Todos os funcionários devem preencher corretamente o registro de ponto eletrônico no início e no final de cada turno de trabalho. | Alta. Esta regra pode ser alterada caso a empresa opte por utilizar outro método de controle de horas trabalhadas, desde que seja devidamente comunicado e treinado aos funcionários. | Leis trabalhistas brasileiras

</div></b><!--EndFragment-->
</body>
</html>

