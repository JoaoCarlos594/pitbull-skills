# Skill — Críticas por Pedido Cancelado

## Quando ativar
Quando dados da aba Críticas do módulo AT estiverem disponíveis 
(atData.criticasReport carregado ou window.atCriticasContext populado).

## Objetivo
Identificar pedidos cancelados que ainda possuem títulos em aberto 
no A Receber ou A Pagar (AD), priorizando os de maior valor exposto.

## Instruções para o agente

Ao receber o contexto de críticas, exibe:

CRITICAS POR PEDIDO CANCELADO — RESUMO
Total de pedidos com pendencias: [N]
Valor total exposto A Receber: R$ [total]
Valor total exposto A Pagar (AD): R$ [total]

Top 5 maiores exposicoes:
1. Pedido [X] — Cliente [Y] — R$ [valor] — [situacao]
2. ...

Por situacao:
A Receber + A Pagar (AD): [N] pedidos — CRITICO
Apenas A Receber: [N] pedidos — ATENCAO
Apenas A Pagar (AD): [N] pedidos — ATENCAO

Para cada pedido critico (ambos os lados):
- Pedido: [X] | Cliente: [Y] | Data: [Z]
- A Receber: [N] titulos — R$ [valor]
- A Pagar (AD): [N] titulos — R$ [valor]
- Acao sugerida: regularizar titulos antes de reativar o cliente

## Regras
- Pedidos sem pendencias nao aparecem no relatorio
- Nao cancela nem regulariza titulos — apenas analisa e orienta
- Prioriza sempre os de maior valor total exposto
