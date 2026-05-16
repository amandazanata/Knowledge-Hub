---
category: context
id: vivo-target-aep
title: "Contexto Técnico — Vivo Target & AEP"
created: 2026-05-15
related:
  - "docs/incidents/vivo-21-bugs-catalog.md"
---
# Contexto Técnico — Vivo Target & AEP

## Portais
Vivo Store Web · Vivo App (NBX) · MVE B2B · Vivo Fibra · Vivo Recarga · Vivo Portal B2B

## AEP — Namespaces
- vivocustomerid
- vivocustomermsisdn (MSISDN)
- ECID (Experience Cloud ID)

## AEP → Target
- 86 audiências exportadas do AEP para Adobe Target
- Destination configurado em AEP
- Janela de sync McEv ID/ECID: ~1 hora (crítico para FTP)

## Adobe Launch
- Regras e Data Elements para Target
- Double Page Delivery na rule /carrinho (Bug #12) — resolvido com action data-only

## Recommendations
- Feed XML: endpoint sem prefixo g:
- 21 bugs catalogados (ver Obsidian vault)
- CSP do SAP Commerce Cloud v2211.43 bloqueava Recs (Bug #02)

## Chats Teams relevantes
Tech Target · Daily Target - Vivo & Lima · Interno Vivo AEP
Weekly Recommendation/Adobe Target · Melhorias Recomm App

## Notion
- Hub Vivo: https://www.notion.so/32fe8e4a1c3a815d9122ea4aefd8a7f6
- Troubleshooting: https://www.notion.so/32fe8e4a1c3a81aea70dff50e1e2d048
