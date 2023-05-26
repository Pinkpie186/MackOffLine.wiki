## Utilizar o diagrama de pacotes para representar a arquitetura do sistema do projeto.



## Utilizar como base uma das arquiteturas apresentadas (camadas, limpa, microsserviços, etc).
### Arquitetura escolhida: Padrão de Arquitetura em Camadas

**APRESENTAÇÃO**

(interface)
* ClienteMobile
* ConsoleCliente
* EstabelecimentoDescktop
* EstabelecimentoConsole

**APLICAÇÃO**

(controlador do aplicativo)
* GerenciadorRelatorios
* GerenciadorEstoque
* GerenciadorLogins
* GerenciadorVendas
* ValidadorPagamento

**DOMÍNIOS**

(regras de negócio)
* Pagamento
* Token

**INFRA-ESTRUTURA DO NEGÓCIO**

(conversor)
* Firewall

**SERVIÇOS TÉCNICOS**
(persistência, segurança)
* Autenticador

**BASE**

(banco de dados)
* SGBD

