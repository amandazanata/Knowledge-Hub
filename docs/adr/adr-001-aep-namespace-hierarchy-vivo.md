---
category: adr
id: adr-001
title: "ADR-001 — Hierarquia de Namespaces AEP (Vivo)"
status: active
project: vivo
created: 2026-05-15
---
# ADR-001 — Hierarquia de Namespaces AEP (Vivo)

## Contexto
Projeto Vivo usa múltiplos identificadores de cliente no AEP. Necessário definir hierarquia para resolução de identidade.

## Decisão
Hierarquia de namespaces para resolução de perfil:
1. `vivocustomerid` (ID primário do cliente)
2. `vivocustomermsisdn` (MSISDN — número de telefone)
3. ECID (fallback — browser/device)

## Consequências
- Perfil unificado resolve pelo vivocustomerid quando disponível
- Audiências exportadas para Target usam esta hierarquia
- Bug #11 identificado: Pai/Filho pode causar resolução incorreta

## Aplicação
- Regras de Merge Policy configuradas no AEP
- Destination Target usa namespace vivocustomerid como chave
