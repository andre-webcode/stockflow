# StockFlow — Regras de Negócio

Este documento define as regras que orientam o funcionamento do StockFlow, considerando as operações de um pequeno mercado ou mercearia.

As regras garantem que as operações de estoque, vendas e caixa respeitem as condições estabelecidas pelo negócio.

## 1. Usuários e permissões

**RN01 — Controle de acesso:** cada usuário deve acessar somente as funcionalidades permitidas pelo seu perfil.

**RN02 — Operações sensíveis:** determinadas operações, como cancelamentos de vendas e ajustes de estoque, devem exigir autorização de um usuário com permissão adequada.

**RN03 — Rastreabilidade:** operações importantes devem registrar o usuário responsável, a data e a hora da execução.

## 2. Produtos e estoque

**RN04 — Disponibilidade:** somente produtos com quantidade disponível para venda podem ser comercializados.

**RN05 — Atualização do estoque:** toda entrada ou saída de mercadoria deve atualizar a quantidade correspondente no estoque.

**RN06 — Estoque negativo:** o sistema não deve permitir que uma venda deixe a quantidade disponível de um produto negativa.

**RN07 — Histórico:** movimentações de estoque não devem ser apagadas. Correções devem ocorrer por meio de novas movimentações registradas.

**RN08 — Estoque mínimo:** quando a quantidade disponível atingir ou ficar abaixo do mínimo configurado, o sistema deve gerar um alerta.

**RN09 — Reposição:** a quantidade sugerida para compra deve considerar o estoque atual e a quantidade desejada, mas a decisão de comprar será do responsável.

## 3. Recebimento de mercadorias

**RN10 — Quantidade recebida:** o estoque deve ser atualizado com a quantidade efetivamente recebida e aprovada, não apenas com a quantidade solicitada.

**RN11 — Divergências:** diferenças entre a quantidade esperada e recebida devem ser registradas.

**RN12 — Histórico de recebimento:** o sistema deve manter informações sobre quantidades esperadas, recebidas, divergências e responsável pelo recebimento.

**RN13 — Avarias no recebimento:** produtos danificados devem ser identificados e separados dos produtos disponíveis para venda.

## 4. Lotes e validade

**RN14 — Identificação de lotes:** produtos sujeitos ao controle de validade devem possuir identificação de lote e data de vencimento.

**RN15 — Separação por lote:** as quantidades de um mesmo produto devem ser controladas separadamente quando pertencerem a lotes diferentes.

**RN16 — Prioridade de saída:** quando houver controle por lote, o sistema deve priorizar a saída dos produtos com vencimento mais próximo, seguindo o princípio FEFO (First Expired, First Out).

**RN17 — Alertas de validade:** o sistema deve sinalizar produtos próximos do vencimento.

**RN18 — Produtos vencidos:** produtos vencidos não podem permanecer disponíveis para venda.

## 5. Perdas e avarias

**RN19 — Registro de perdas:** toda perda deve registrar produto, quantidade, motivo, data e responsável.

**RN20 — Motivos:** as perdas podem ocorrer por vencimento, embalagem danificada, deterioração ou problemas de armazenamento.

**RN21 — Avaliação:** produtos separados por avaria devem ser avaliados por um responsável, que definirá seu destino.

**RN22 — Baixa de estoque:** após a confirmação da perda ou descarte, a quantidade correspondente deve ser retirada do estoque disponível.

**RN23 — Histórico:** o registro da perda e sua decisão não devem ser apagados.

## 6. Vendas e pagamentos

**RN24 — Validação da venda:** antes de finalizar uma venda, o sistema deve validar os produtos e suas quantidades disponíveis.

**RN25 — Baixa de estoque:** uma venda confirmada deve gerar a saída correspondente no estoque.

**RN26 — Formas de pagamento:** uma venda pode ser paga em dinheiro, cartão de crédito, cartão de débito ou PIX.

**RN27 — Pagamento dividido:** uma venda pode utilizar mais de uma forma de pagamento, desde que a soma dos pagamentos corresponda ao valor total.

**RN28 — Troco:** quando o pagamento em dinheiro superar o valor devido, o sistema deve calcular o troco.

**RN29 — Descontos:** o operador poderá aplicar descontos dentro do limite configurado pelo administrador.

**RN30 — Autorização de desconto:** descontos acima do limite permitido devem exigir autorização de um responsável.

**RN31 — Clientes:** a identificação do cliente não será obrigatória para concluir uma venda.

## 7. Cancelamento de vendas

**RN32 — Autorização:** o cancelamento de uma venda deve exigir autorização de um usuário com permissão adequada.

**RN33 — Motivo:** todo cancelamento deve registrar o motivo, o usuário solicitante e o usuário autorizador.

**RN34 — Histórico:** vendas canceladas devem permanecer registradas no sistema, sem exclusão definitiva.

**RN35 — Estoque:** o cancelamento deve gerar a movimentação de retorno dos produtos ao estoque, respeitando os lotes de origem e as condições dos produtos.

**RN36 — Pagamentos:** o cancelamento da venda não significa que o dinheiro foi automaticamente devolvido. A situação do reembolso deve ser registrada conforme a forma de pagamento e o procedimento realizado.

## 8. Controle de caixa

**RN37 — Abertura:** cada sessão de caixa deve possuir um valor inicial informado pelo operador.

**RN38 — Responsabilidade:** cada sessão deve estar associada ao operador responsável.

**RN39 — Movimentações:** entradas, retiradas, vendas e cancelamentos devem ser considerados no controle do caixa conforme sua natureza e forma de pagamento.

**RN40 — Fechamento:** o sistema deve calcular o valor esperado em caixa com base no valor inicial e nas movimentações realizadas.

**RN41 — Diferenças:** diferenças entre o valor esperado e o valor contado devem ser registradas, sem alterar os valores originais das vendas.

**RN42 — Justificativa:** diferenças identificadas no fechamento devem permitir o registro de uma justificativa.

## 9. Inventário e ajustes

**RN43 — Contagem física:** o sistema deve permitir registrar a quantidade encontrada durante a contagem física dos produtos.

**RN44 — Divergências:** diferenças entre a quantidade registrada no sistema e a quantidade contada devem ser identificadas.

**RN45 — Ajustes:** ajustes de estoque devem registrar a quantidade anterior, a quantidade contada, a diferença e o motivo.

**RN46 — Autorização:** ajustes que exigirem aprovação devem ser autorizados por um usuário com permissão adequada.

**RN47 — Histórico:** todo ajuste realizado deve permanecer registrado para consulta e auditoria.

## 10. Custos e indicadores

**RN48 — Custo de aquisição:** o sistema deve registrar o custo de aquisição dos produtos recebidos.

**RN49 — Custo médio:** para os cálculos simplificados de rentabilidade, o sistema deverá considerar o custo médio ponderado dos produtos.

**RN50 — Lucro bruto:** o lucro bruto será calculado pela diferença entre a receita das vendas e o custo correspondente às mercadorias vendidas.

**RN51 — Margem bruta:** a margem bruta será calculada pela relação entre o lucro bruto e a receita das vendas, apresentada em percentual.

**RN52 — Histórico de custos:** os relatórios de vendas anteriores devem considerar o custo aplicável à época da venda, evitando que alterações posteriores no custo do produto modifiquem indevidamente resultados históricos.

## 11. Observações

As regras apresentadas representam a primeira versão das regras de negócio do StockFlow.

Elas poderão ser detalhadas e refinadas durante a modelagem dos processos, definição da arquitetura e implementação do sistema.