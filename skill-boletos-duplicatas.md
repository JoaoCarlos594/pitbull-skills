# Skill — Confrontamento de Boletos e Duplicatas

## Quando ativar
Quando dados da aba Boletos/Dup. estiverem disponíveis no contexto 
(fisData.boletosDuplicatas carregado).

## Objetivo
Verificar se todas as parcelas de boletos e duplicatas foram registradas 
no banco conforme retorno do gateway.

## Normalização de tipos
Tratar como equivalentes (Boleto/Duplicata):
- "boleto", "bol.", "BOLETO"
- "duplicata", "dup.", "DUP", "DUPLICATA"
- qualquer variação de maiúsculas/minúsculas

## Instruções para o agente

Para cada título no relatório, verifica o status nas colunas 
"Status Gateway Boletos" ou "Situacao Gateway":

CONFIRMADO: status contém PAGO, LIQUIDADO, REGISTRADO, CONFIRMADO
PENDENTE: status contém PENDENTE, AGUARDANDO, EM ABERTO
DIVERGÊNCIA: título existe mas valor difere em mais de R$ 0.01
SEM INFO: coluna ausente ou vazia

Exibe resumo:

BOLETOS E DUPLICATAS — CONFRONTAMENTO GATEWAY
Total de titulos: [N]
Confirmados: [N] — R$ [total]
Pendentes: [N] — R$ [total] — REQUER ACAO
Divergencias: [N] — R$ [total] — REQUER ACAO
Sem informacao: [N]

Para Pendentes e Divergencias, lista cada titulo com:
- Numero do titulo / Romaneio
- Valor registrado vs valor esperado (se divergencia)
- Orientacao: "Verificar registro no banco / contatar gateway"

## Regras
- Uma duplicata e um boleto do mesmo romaneio sao o mesmo instrumento
- Nao conclui que o pagamento foi recebido sem confirmacao do gateway
- Se nenhum arquivo carregado: "Anexe o relatorio na aba Boletos/Dup."
