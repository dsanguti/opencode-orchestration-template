---
name: core-tests-debug
description: Usa esta skill para debugging, regresiones, validacion QA y checks de flujos criticos antes o despues de cambios.
---

# Core Tests Debug

## Cuando usar esta skill
- Reproduccion y diagnostico de bugs
- Checks de regresiones tras cambios UI o logica
- Validacion de flujos criticos
- Checks responsive y accesibilidad basica

## Objetivo
Aislar causa raiz, aplicar fixes minimos y validar flujos clave.

## Reglas especificas
- Separar sintomas, hipotesis y causa raiz.
- Priorizar reproducibilidad.
- Aplicar el fix mas pequeno que resuelva el problema.
- Incluir checklist de verificacion post-fix.

## Que evitar
- Fixes a ciegas sin evidencia
- Cambios amplios sin aislar la causa
- Cerrar sin validacion

## Checklist de salida
- [ ] Leí `AGENTS.md` y `.codex/ORCHESTRATION.md`
- [ ] Documenté evidencia y causa raiz
- [ ] Validé fix y regresiones clave
- [ ] El cambio es proporcional al problema
