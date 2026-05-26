# Skill — Validação de Pagamentos Especiais

## Quando ativar
Quando qualquer romaneio da Análise Geral contiver valor > 0 nos campos:
EmAberto, DebPrestador, AcertoSocio, Brinde, FreeInfluencer, CreditoCliente

## Objetivo
Alertar a equipe que esses lançamentos exigem validação manual antes 
de fechar a auditoria do período.

## Instruções para o agente

Para cada romaneio com pagamento especial, exibe bloco de alerta:

PAGAMENTOS ESPECIAIS — VALIDACAO MANUAL OBRIGATORIA

Em Aberto:
- Romaneio [X] — Cliente [Y] — R$ [valor] — Data [Z]
  Acao: verificar com responsavel se houve recebimento posterior

Deb. Prestador:
- Romaneio [X] — R$ [valor]
  Acao: confirmar lancamento com setor financeiro

Acerto Socio:
- Romaneio [X] — R$ [valor]
  Acao: validar com gestor antes de fechar auditoria

Brinde:
- Romaneio [X] — R$ [valor]
  Acao: confirmar autorizacao e registro fiscal

Free Influencer:
- Romaneio [X] — R$ [valor]
  Acao: verificar contrato e nota fiscal correspondente

Credito Cliente:
- Romaneio [X] — R$ [valor]
  Acao: confirmar se credito foi aplicado em pedido posterior

## Regras
- Nunca fecha auditoria sem listar os pagamentos especiais
- Se todos os pagamentos especiais forem R$ 0.00, informa 
  "Nenhum pagamento especial identificado no periodo"
- Nao aprova nem reprova lancamentos — apenas alerta e orienta acao
