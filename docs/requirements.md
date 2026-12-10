# StockFlow — Requisitos do Sistema

## 1. Introdução

Este documento descreve os requisitos funcionais e não funcionais do StockFlow, um sistema de gestão voltado inicialmente para pequenos mercados e mercearias.

O objetivo é definir as funcionalidades que o sistema deverá oferecer e as condições necessárias para garantir segurança, confiabilidade e eficiência nas operações de estoque, vendas e caixa.

O escopo inicial considera um estabelecimento com uma única unidade comercial.

## 2. Requisitos Funcionais

### 2.1. Usuários e permissões

- **RF01:** O sistema deve permitir o cadastro e gerenciamento de usuários.
- **RF02:** O sistema deve permitir autenticação por credenciais de acesso.
- **RF03:** O sistema deve controlar as permissões conforme o perfil do usuário.
- **RF04:** O sistema deve exigir autorização de um usuário com permissão adequada para operações sensíveis.

### 2.2. Gestão de produtos

- **RF05:** O sistema deve permitir cadastrar, editar, consultar e desativar produtos.
- **RF06:** O sistema deve permitir registrar informações como nome, descrição, código de barras, categoria e unidade de medida.
- **RF07:** O sistema deve permitir registrar preço de venda, custo de aquisição e quantidade mínima de estoque.
- **RF08:** O sistema deve permitir consultar a quantidade disponível de cada produto.

### 2.3. Gestão de estoque

- **RF09:** O sistema deve registrar entradas de mercadorias.
- **RF10:** O sistema deve permitir registrar o recebimento e a conferência das quantidades entregues.
- **RF11:** O sistema deve registrar divergências entre as quantidades esperadas e recebidas.
- **RF12:** O sistema deve controlar lotes e datas de validade quando aplicável.
- **RF13:** O sistema deve registrar perdas e avarias, identificando produto, quantidade, motivo e responsável.
- **RF14:** O sistema deve permitir registrar inventários e ajustes de estoque.
- **RF15:** O sistema deve manter o histórico das movimentações de estoque.
- **RF16:** O sistema deve permitir configurar estoque mínimo e quantidade desejada para reposição.
- **RF17:** O sistema deve apresentar alertas de estoque baixo e produtos próximos do vencimento.

### 2.4. Ponto de venda (PDV)

- **RF18:** O sistema deve permitir localizar produtos por código de barras ou descrição.
- **RF19:** O sistema deve permitir adicionar, remover e alterar quantidades de produtos no carrinho.
- **RF20:** O sistema deve calcular automaticamente o subtotal e o valor total da venda.
- **RF21:** O sistema deve permitir aplicar descontos conforme as permissões configuradas.
- **RF22:** O sistema deve exigir autorização quando o desconto ultrapassar o limite permitido ao operador.
- **RF23:** O sistema deve permitir registrar pagamentos em dinheiro, crédito, débito e PIX.
- **RF24:** O sistema deve permitir dividir o pagamento entre diferentes formas de pagamento.
- **RF25:** O sistema deve calcular o troco quando houver pagamento em dinheiro.
- **RF26:** O sistema deve validar a disponibilidade do estoque antes de confirmar uma venda.
- **RF27:** O sistema deve atualizar o estoque após a confirmação da venda.
- **RF28:** O sistema deve permitir cancelar vendas mediante autorização, registrando o motivo e os responsáveis.
- **RF29:** O sistema deve manter o histórico das vendas e seus respectivos pagamentos.

### 2.5. Controle de caixa

- **RF30:** O sistema deve permitir abrir um caixa informando o valor inicial.
- **RF31:** O sistema deve registrar as movimentações financeiras do caixa.
- **RF32:** O sistema deve permitir registrar retiradas e entradas de dinheiro.
- **RF33:** O sistema deve permitir fechar o caixa informando o valor contado.
- **RF34:** O sistema deve calcular a diferença entre o valor esperado e o valor contado.
- **RF35:** O sistema deve manter o histórico das aberturas e fechamentos de caixa.

### 2.6. Clientes

- **RF36:** O sistema deve permitir cadastrar e consultar clientes.
- **RF37:** O sistema deve permitir associar um cliente a uma venda, sem tornar obrigatório seu cadastro para concluir uma compra.
- **RF38:** O sistema deve permitir consultar o histórico de compras de um cliente.

### 2.7. Dashboard e relatórios

- **RF39:** O sistema deve apresentar um dashboard com indicadores das operações.
- **RF40:** O sistema deve apresentar o total de vendas e a quantidade de vendas por período.
- **RF41:** O sistema deve apresentar os produtos mais vendidos.
- **RF42:** O sistema deve apresentar produtos com estoque baixo e próximos do vencimento.
- **RF43:** O sistema deve permitir consultar relatórios de movimentações de estoque e perdas.
- **RF44:** O sistema deve apresentar informações simplificadas de faturamento, lucro bruto e margem bruta.

## 3. Requisitos Não Funcionais

### 3.1. Segurança

- **RNF01:** O sistema deve proteger o acesso às funcionalidades por meio de autenticação e autorização.
- **RNF02:** As senhas dos usuários devem ser armazenadas utilizando técnicas seguras de hash.
- **RNF03:** As operações sensíveis devem ser protegidas por controle de permissões.
- **RNF04:** O sistema deve validar os dados recebidos tanto no frontend quanto no backend.

### 3.2. Integridade e confiabilidade

- **RNF05:** As operações de venda e estoque devem preservar a consistência dos dados.
- **RNF06:** As movimentações importantes devem manter histórico para auditoria.
- **RNF07:** Operações que envolvam múltiplas alterações relacionadas devem garantir atomicidade quando necessário.

### 3.3. Usabilidade

- **RNF08:** A interface deve priorizar facilidade de uso e eficiência nas operações diárias.
- **RNF09:** A interface deve ser adequada para computadores com teclado, mouse e leitor de código de barras.
- **RNF10:** O sistema deve apresentar mensagens claras de sucesso, erro e validação.

### 3.4. Manutenibilidade

- **RNF11:** O código deve ser organizado em módulos com responsabilidades bem definidas.
- **RNF12:** A arquitetura deve facilitar a manutenção e evolução do sistema.
- **RNF13:** O projeto deve possuir testes automatizados para as regras e funcionalidades importantes.

### 3.5. Desempenho e disponibilidade

- **RNF14:** As operações comuns devem apresentar tempo de resposta adequado ao uso diário.
- **RNF15:** O sistema deve possuir mecanismos de backup e recuperação dos dados.
- **RNF16:** O sistema deve tratar falhas de comunicação e erros sem comprometer a integridade das informações.

## 4. Restrições e Premissas

- **RP01:** A primeira versão atenderá apenas uma unidade comercial.
- **RP02:** O sistema será desenvolvido inicialmente para uso em computadores.
- **RP03:** O leitor de código de barras será utilizado como dispositivo de entrada de dados.
- **RP04:** Os pagamentos serão registrados no sistema, sem integração inicial com adquirentes, bancos ou instituições financeiras.
- **RP05:** O controle de estoque deverá considerar lotes e validade para produtos que exigem esse acompanhamento.
- **RP06:** A primeira versão será desenvolvida priorizando ferramentas e serviços gratuitos.
- **RP07:** Funcionalidades de múltiplas unidades, transferências entre lojas e integrações externas ficam fora do escopo inicial.

## 5. Observações

Os requisitos apresentados representam a primeira versão do escopo funcional e técnico do StockFlow.

Eles poderão ser refinados durante o detalhamento das regras de negócio, modelagem dos processos, arquitetura e desenvolvimento do produto.