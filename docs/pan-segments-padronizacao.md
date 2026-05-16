# PAN — Segment Standardization: Abandoned Cart

Standardization of Adobe Analytics Abandoned Cart segments for Banco PAN.

## Problem
Existing segments used `Page` dimension with internal Date Ranges → caused hash collisions + inconsistent scope.

## Solution
- Changed dimension: `Page` → `PageName (v1)`
- Changed trigger: page views → **events**
- Date Range position: external to variable containers

## Impact
~18% drop in visitor count (expected, due to):
1. Date range shortened by 1 day
2. Event-based approach reduces hash collisions → more accurate, not fewer users

## New segment names (standardized)
All follow pattern: `[APP] {PRODUCT}: Carrinho Abandonado (event)`

Products: EP CLEAN, INVESTIMENTO, AUTOPAN, CONSIG, EP CONSIGNADO, RECARGA, TVT EP FGTS, EP CLEAN PRESTAMISTA, AUTOPAN Fluxo 2, EP FGTS, FGTS

## Reference
Notion: https://www.notion.so/lima-consulting/Padroniza-o-de-Segmentos-de-Carrinho-Abandonado-a7785434e5394e1c811138eaf8c08535
