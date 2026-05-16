---
category: incident
id: incident-pan-trava-telas-timeout-motor
title: "PAN — Trava Telas: Hipótese Timeout Motor de Eventos (maio/2026)"
status: em-investigacao
project: pan
tags: [trava-telas, timeout, motor-de-eventos, adobe-target, aep, btg, app-pan]
created: 2026-05-15
related:
  - "contexts/btg-cro.md"
  - "contexts/pan-cro.md"
---
# PAN — Trava Telas: Hipótese Timeout Motor de Eventos (maio/2026)

## Problema
Clientes elegíveis não recebem Trava Telas no APP PAN. Queda na entrega iniciada em **dezembro 2025**.

## Sintoma
- Edge API do Adobe Target retorna as experiências corretamente
- APP PAN não exibe a experiência (retorno vazio do lado do app)
- Confirmado por Pedro Henrique Fernandes (BTG): "Retorno Vazio = entrou no app e não apareceu nada"

## Hipótese principal
Timeout no motor de eventos do APP PAN ao requisitar experiências ao Adobe Target.
- Levantada por Amanda após testes com Otávio em 14/05/2026 (10 min sem exibição)
- Confirmada como plausível por Gabriella Evangelista (BTG/CRM): "parece que tem timeout sim"

## Atributos críticos dos testes
- `fl_inss=1` — flag INSS ativa
- `eleg_consig_privado_generico=10.Outros` — elegibilidade Consignado Privado

## Linha do tempo
- Dezembro 2025 — início da queda na entrega de Trava Telas
- 06/05/2026 — Reunião GT Dados Trava Telas
- 08/05/2026 — Reunião Testes APP; Samuel envia lista ~300 clientes sem TT
- 11/05/2026 — Jackeline integra Amanda à investigação com histórico
- 14/05/2026 — Testes Amanda + Otávio no APP; Edge API ok; APP não exibe
- 14/05/2026 — Amanda abre contato com Pedro Catanduba (eng. app PAN)
- 14–15/05/2026 — Giovanna aciona Gabriella (CRM BTG) sobre timeout
- 15/05/2026 — **Aguardando resposta CRM BTG e eng. app**

## Pessoas envolvidas
- Amanda Zanata (Lima Consulting) — investigação principal
- Giovanna Freitas Palmeira (BTG) — coordenação
- Gabriella Evangelista (BTG) — consultou CRM sobre timeout
- Samuel Rodrigues da Silva (BTG) — enviou lista 300 clientes afetados
- Anderson Borges Costa Ferreira (BTG) — rastreamento versão Android
- Pedro Henrique Catanduba (BTG) — engenharia app PAN; contato sobre motor de eventos
- Pedro Henrique Fernandes/PH (BTG) — confirmou "Retorno Vazio"
- Jackeline Santana dos Santos (BTG) — integrou Amanda à investigação

## Pendências
1. Confirmação do time CRM BTG sobre existência e duração do timeout
2. Resposta de Pedro Catanduba sobre regras no motor de eventos do APP
3. Correlação de horários nos vídeos WhatsApp com logs do backend

## Evidências
- Vídeos dos testes enviados via WhatsApp (horários registrados)
- Lista ~300 clientes (id_cliente + cpf_cnpj) sem sinal de TT
- Logs Edge API com retorno positivo das experiências
