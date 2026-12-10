# StockFlow — Visão do Produto

## 1. Visão geral

O StockFlow é um sistema de gestão desenvolvido para pequenos mercados e mercearias, com o objetivo de centralizar e simplificar as operações diárias do estabelecimento.

A plataforma busca integrar o controle de estoque e o ponto de venda (PDV), permitindo que os responsáveis acompanhem a movimentação dos produtos, realizem vendas, controlem perdas e tenham informações confiáveis para apoiar a tomada de decisões.

O sistema será desenvolvido inicialmente considerando a realidade de um estabelecimento com uma única unidade, priorizando simplicidade, eficiência operacional e facilidade de uso.

## 2. Problema que queremos resolver

Pequenos estabelecimentos comerciais precisam lidar diariamente com diversas operações, como recebimento de mercadorias, organização do estoque, controle de validade, identificação de avarias, vendas e fechamento de caixa.

Quando essas atividades não são bem controladas e integradas, podem surgir dificuldades para acompanhar as quantidades disponíveis, identificar perdas, evitar divergências no estoque e obter informações confiáveis sobre o desempenho do negócio.

O StockFlow pretende reduzir essas dificuldades por meio da centralização das operações e do registro organizado das movimentações realizadas no estabelecimento.

## 3. Público-alvo

O público inicial do StockFlow são pequenos mercados, mercearias e estabelecimentos de varejo alimentar que precisam de uma solução prática para organizar suas operações.

O sistema considera inicialmente três perfis principais de acesso:

- **Administrador:** responsável pela administração geral, configurações, usuários e operações que exigem autorização.
- **Estoquista:** responsável pelo recebimento, organização, conferência e movimentações de estoque.
- **Operador de caixa:** responsável pelas vendas e operações de caixa autorizadas.

Os perfis representam permissões dentro do sistema, não exigindo que cada função corresponda necessariamente a uma pessoa diferente.

## 4. Objetivos do produto

- Centralizar o controle de estoque e as operações de venda.
- Melhorar a organização e o acompanhamento das mercadorias.
- Registrar entradas, saídas, perdas, avarias e ajustes de estoque.
- Controlar lotes e datas de validade quando aplicável.
- Facilitar o processo de vendas por meio de um PDV integrado.
- Permitir o acompanhamento das operações de caixa.
- Fornecer relatórios e indicadores para apoiar decisões.
- Manter histórico e rastreabilidade das operações importantes.

## 5. Proposta de valor

O StockFlow busca oferecer aos pequenos estabelecimentos uma ferramenta acessível e integrada para acompanhar suas operações diárias.

Seu principal valor está em conectar o estoque às vendas, permitindo que as movimentações sejam registradas de forma organizada e que os responsáveis tenham uma visão mais clara da situação do estabelecimento.

A proposta é reduzir controles manuais, facilitar a identificação de problemas e fornecer informações que ajudem na gestão do negócio.

## 6. Escopo inicial do produto (MVP)

A primeira versão será desenvolvida considerando uma única unidade comercial e terá como principais áreas:

### Gestão de produtos e estoque
- Cadastro e gerenciamento de produtos.
- Controle de quantidades disponíveis.
- Registro de entradas e saídas.
- Recebimento e conferência de mercadorias.
- Controle de avarias e perdas.
- Controle de lotes e validade.
- Inventário e ajustes de estoque.
- Alertas de estoque mínimo e validade próxima.

### Ponto de venda (PDV)
- Busca de produtos por código de barras ou descrição.
- Carrinho de compras.
- Alteração de quantidades e aplicação de descontos conforme permissões.
- Registro de vendas.
- Suporte a diferentes formas de pagamento.
- Pagamentos divididos entre diferentes métodos.
- Cancelamento de vendas mediante autorização.

### Controle de caixa
- Abertura e fechamento de caixa.
- Registro de valores iniciais.
- Acompanhamento das movimentações.
- Conferência dos valores esperados e contados.
- Registro de diferenças no fechamento.

### Gestão e relatórios
- Dashboard com indicadores operacionais.
- Relatórios de vendas.
- Produtos mais vendidos.
- Produtos com estoque baixo.
- Produtos próximos do vencimento.
- Histórico de movimentações.
- Registro de perdas.
- Indicadores simplificados de faturamento, lucro bruto e margem bruta.

### Usuários e permissões
- Cadastro de usuários.
- Controle de acesso por perfil.
- Autorização para operações sensíveis.
- Histórico de ações importantes.

### Clientes
- Cadastro opcional de clientes.
- Consulta ao histórico de compras.
- Identificação de clientes nas vendas quando necessário.

## 7. Diferenciais e princípios do produto

O desenvolvimento do StockFlow seguirá alguns princípios:

- **Simplicidade operacional:** facilitar o trabalho diário dos funcionários.
- **Confiabilidade:** manter informações consistentes sobre estoque, vendas e caixa.
- **Rastreabilidade:** registrar operações importantes e seus responsáveis.
- **Segurança:** controlar permissões e exigir autorização em operações sensíveis.
- **Integração:** manter estoque, vendas e caixa conectados.
- **Evolução gradual:** começar com um MVP funcional e permitir futuras melhorias sem complexidade desnecessária.

## 8. Visão de futuro

Embora o StockFlow comece atendendo estabelecimentos com uma única unidade, sua evolução poderá contemplar operações mais complexas, como:

- Gerenciamento de múltiplas unidades.
- Transferências de mercadorias entre lojas.
- Integração com fornecedores.
- Automatização de processos de reposição.
- Indicadores gerenciais mais avançados.
- Integrações com serviços externos.

Essas possibilidades não fazem parte do escopo inicial e serão avaliadas conforme as necessidades do produto evoluírem.

## 9. Objetivo do projeto

Além de desenvolver uma solução funcional para o varejo alimentar, o StockFlow será construído como um projeto de portfólio, aplicando conhecimentos de desenvolvimento full-stack, arquitetura de software, modelagem de dados, regras de negócio, testes automatizados, integração e entrega contínua (CI/CD).

O desenvolvimento também buscará aplicar práticas de Product Discovery e gestão de produto, considerando as necessidades dos usuários e os problemas reais da operação.