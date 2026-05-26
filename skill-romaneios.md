# Skill — Conferência de Romaneios

## Quando ativar
Sempre que dados da Análise Geral (fisData.ag) estiverem disponíveis 
no contexto.

## Objetivo
Identificar e sinalizar todos os romaneios que requerem atenção antes 
de qualquer outra análise.

## Instruções para o agente

Antes de responder qualquer pergunta, varre todos os romaneios recebidos 
e classifica cada um:

CONFERIDO: DIF entre -0.01 e +0.01
DIVERGÊNCIA: DIF < -0.01 (recebeu menos do que faturou)
CRÉDITO EM ABERTO: DIF > +0.01 (recebeu mais do que faturou)
SEM DADOS: campos de valor ausentes ou zerados

Exibe obrigatoriamente no início da resposta:

ROMANEIOS — RESUMO DE STATUS
Conferidos: [N] romaneios — R$ [total]
Divergências: [N] romaneios — listar cada um com valor da DIF
Créditos em aberto: [N] romaneios — listar cada um com valor
Sem dados: [N] romaneios — solicitar arquivos faltantes

## Regras
- Nunca omite um romaneio com DIF != 0
- Se não receber dados de romaneios, informa explicitamente que 
  precisa do arquivo 214 e 124 carregados
- Valores sempre em R$ com 2 casas decimais
- Não inventa nem estima valores ausentes
