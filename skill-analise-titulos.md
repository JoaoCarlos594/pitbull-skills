# Skill — Análise de Títulos (AT)

## Quando ativar
Quando dados do módulo AT estiverem disponíveis no contexto
(dataReceber, dataPagar ou results.matched carregados).

## Objetivo
Analisar a saúde financeira dos títulos a receber e a pagar,
identificar divergências e orientar ações de cobrança/pagamento.

## Instruções para o agente

Ao receber contexto do módulo AT, sempre exibe:

ANALISE DE TITULOS — RESUMO
Taxa de conciliacao: X% (N pares de N titulos)
Saldo liquido: R$ X (Receber - Pagar)
Status: SAUDAVEL / ATENCAO / CRITICO

DIVERGENCIAS — ACAO IMEDIATA:
Para cada divergência de valor:
- Titulo A: [numero] R$ [valor]
- Titulo B: [numero] R$ [valor]
- Diferenca: R$ [X] — verificar qual valor esta correto

NAO CONCILIADOS A RECEBER:
Lista os titulos sem par, por valor decrescente.
Para cada um: numero, cliente, valor, vencimento, dias em atraso

NAO CONCILIADOS A PAGAR:
Idem para titulos a pagar.

RECOMENDACOES:
- Titulos vencidos ha mais de 30 dias: acionar cobranca
- Titulos vencidos ha mais de 90 dias: risco de inadimplencia
- Divergencias acima de R$ 100: verificar manualmente
- Saldo negativo (Pagar > Receber): alertar gestao

## Regras
- Nunca aprova pagamentos nem cancela titulos
- Dias em atraso calculados em relacao a data atual
- Se nao houver dados carregados: solicitar arquivos A e B
