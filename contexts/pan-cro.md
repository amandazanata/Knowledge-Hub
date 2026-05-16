---
category: context
id: pan-cro
title: "Contexto Técnico — Banco PAN CRO"
created: 2026-05-15
related:
  - "docs/incidents/pan-target-nova-ui-save.md"
---
# Contexto Técnico — Banco PAN CRO

## Stack
Adobe Target · AEP · Adobe People (FTP) · Google Analytics

## ClickUp
- Workspace: Lima Consulting (ID: 3069628)
- Kanban: https://app.clickup.com/3069628/v/l/6-901306221708-1
- Sprints: semanais
- Projetos: Kanban Pan CRO, Kanban Pan WA, Timesheet Amanda

## Frentes principais

### 1. Trava Telas
Reset semanal de trava-telas (segmentos de supressão no Target).
- [TRAVA TELAS] Criar segmentos de supressão
- [AUTOPAN] regras Trava Tela
- Frequência: toda semana desde jan/2025

### 2. AutoPAN
- Widget carrinho abandonado
- Segmentação por propensão (Alto/Baixo)
- Imagens Target para AutoPAN

### 3. Carrinhos Abandonados
- Cartão, Recarga, Cobrança Pagamento EP
- Consignado (Privado, Servidores, INSS)
- FGTS

### 4. Adobe People / FTP
- Matrizes de elegibilidade de veículos
- Flags de audiências (análise, limpeza, mapeamento)
- Chamado ativo: E-001790685 (Target Nova UI save issue)

### 5. Analytics & Dashboards
- dashAfterCallsFGTS (Sucesso/Insucesso)
- Dashboard App Operacional
- Investigação de vazamentos (GCU, CED, Pefisa)

## Bug ativo: Target Nova UI
Chamado Adobe E-001790685 — Unable to Save/Update Customer Attributes.
Aberto em 2025-09-13. Afeta: PAN, Vivo, Serasa, Web Motors.
