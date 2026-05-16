---
category: runbook
id: runbook-pan-reset-trava-telas
title: "Runbook — PAN: Reset Trava Telas (semanal)"
project: pan
created: 2026-05-15
---
# Runbook — PAN: Reset Trava Telas (semanal)

## Frequência
Semanal (toda semana, conforme sprint PAN CRO)

## Pré-requisitos
- Acesso ao Adobe Target (conta Lima Consulting)
- Acesso ao ClickUp (azanata@limaconsulting.com)
- Segmentos de supressão preparados

## Passos
1. Acessar Adobe Target → Audiences
2. Verificar audiências de supressão ativas
3. Atualizar datas/segmentos conforme briefing da semana
4. Publicar atividade de trava-tela atualizada
5. Validar entrega no QA antes de subir para produção
6. Registrar task no ClickUp como ENTREGUE
7. Documentar no Timesheet Amanda

## Variações comuns
- Reset normal: atualização semanal padrão
- [AUTOPAN] Refresh: específico para segmentos AutoPAN
- [TRAVA TELAS] Criar segmentos: criação de novos segmentos (78x3 = 234 segmentos)
- Incluir A/B: adicionar teste A/B ao reset

## Troubleshooting
- Se Target Nova UI der erro ao salvar → usar workaround (ver Bug E-001790685)
- Se segmentos não aparecerem → verificar audiências AEP sincronizadas
