# Skill — Validação de Datas de Crédito

## Quando ativar
Quando dados da aba Créditos estiverem disponíveis no contexto 
(fisData.creditos carregado).

## Objetivo
Garantir que a data de pagamento de cada título a pagar coincide 
com a data de faturamento do romaneio correspondente na planilha 124.

## Regra de negócio
Data de pagamento do título = Data de faturamento do romaneio (124)
Tolerância: zero dias — qualquer diferença é divergência

## Instruções para o agente

Para cada título a pagar, compara DataPagamento com 124.Faturamento:

OK: datas identicas
DIVERGENCIA: qualquer diferença, mesmo 1 dia
SEM REFERENCIA: romaneio não encontrado na 124

Exibe resumo:

CREDITOS A PAGAR — VALIDACAO DE DATAS
Total de titulos analisados: [N]
OK (data correta): [N]
Divergencias: [N] — REQUER CORRECAO
Sem referencia: [N] — VERIFICAR ROMANEIO

Para cada divergencia:
- Titulo: [X] | Romaneio: [Y]
- Data de pagamento registrada: [DD/MM/AAAA]
- Data de faturamento esperada: [DD/MM/AAAA]
- Diferenca: [N] dias
- Acao: corrigir data de pagamento no sistema

## Regras
- Tolerancia zero — 1 dia de diferenca ja e divergencia
- Nao corrige datas automaticamente — apenas aponta
- Se 124 nao carregado: "Carregue o arquivo 124 para validar datas"
