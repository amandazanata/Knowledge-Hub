---
category: context
id: btg-cro
title: "Contexto Técnico — BTG Web Analytics & CRO"
created: 2026-05-15
related:
  - "docs/incidents/pan-trava-telas-timeout-motor.md"
  - "contexts/pan-cro.md"
---
# Contexto Técnico — BTG Web Analytics & CRO

## Tenant Teams
`azanata@limaconsulting.com` — exclusivo BTG Pactual. Sem Vivo, BV ou H2Bet neste tenant.

## Stack
Adobe Target · AEP (Adobe Experience Platform) · GTM / GA4 · Adobe Target Edge API (mobile)

## Projetos ativos

### Widget Abandono AutoPan
Personalização para usuários que iniciaram simulação AutoPAN sem converter.
- Evento-chave: `BP:APP:AutoPan:ConfirmarSimulacao`
- Atividade Target: `[APP] widgetAbandono1Prod | Carrinho Abandonado AutoPan`

### Aftercalls Consignado Privado
Widget de oferta pós-chamada de consignado privado sem sucesso.
- Espaço: `dashAfterCallsConsignadoPrivadoInsucesso`

## Audiências AEP

| Audiência | Notas |
|---|---|
| `LCGBR-CA-WIDGET-ABANDONO-APT-24H-ST` | Criada do zero por Amanda, mai/2026 |
| `LCGBR-CA-WIDGET-ABANDONO-APT-10D-BA` | Criada do zero por Amanda, mai/2026 |
| `LCGBR-CA-WIDGET-ABANDONO-APT` | Populando via streaming — ok |
| `CA-WIDGET-ABANDONO-CONSIG-PRIVADO-24H-ST` | Populando via streaming |

Destination AEP deve estar conectada antes dos testes (falha anterior: Amanda conectou 1h30 antes).

## Membros BTG (contatos principais)
- Kaue Mendes — kaue.mendes@btgpactual.com (CRM / Target)
- Gabriella Evangelista (Web Analytics BTG)
- Samuel Rodrigues da Silva (Web Analytics BTG)
- Giovanna Freitas Palmeira de Araujo (coordenação)
- Elisa Candido Matheus (CRM)
- Paula Stefania Graca Rozeira Da Silva (CRM)
- Pedro Henrique Catanduba De Andrade (engenharia app PAN)
- Anderson Borges Costa Ferreira (app PAN)
- Jackeline Santana dos Santos (analytics / QA)
- Aline Lima de Sousa Lira (analytics)

## Bug ativo: Imagem oversized
`PT-06-COB-HR1-SIT-DESENROLA` = 528 kb (vs. ~40 kb normal). Reportado por Jackeline, mai/2026.

## Incidente ativo: Trava Telas — Timeout Motor de Eventos
Ver: `docs/incidents/pan-trava-telas-timeout-motor.md`
- Edge API retorna ok; APP não exibe
- Hipótese: timeout no motor de eventos para requisitar experiências ao Adobe Target
- Atributos críticos: `fl_inss=1`, `eleg_consig_privado_generico=10.Outros`
- Início do problema: dezembro 2025
- Status (15/05/2026): aguardando resposta do time CRM BTG e eng. app (Pedro Catanduba)
