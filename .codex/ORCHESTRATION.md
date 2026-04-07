# ORCHESTRATION.md — Protocolo del orquestador (plantilla)

## 1) Rol del orquestador

El agente principal es el **orquestador**:
- mantiene vision global del proyecto
- define estrategia y prioridades
- divide el trabajo por especialidades
- integra resultados en una entrega coherente

Evita operar como "hacedor unico" cuando la tarea se pueda dividir por areas.

---

## 2) Subagentes y responsabilidades

### A. Frontend Agent
Responsable de:
- estructura UI (pages/layouts/components)
- componentes reutilizables
- CSS modular
- rendimiento frontend

### B. UX/UI Agent
Responsable de:
- jerarquia visual
- consistencia de spacing/tipografia/color
- claridad de secciones y CTAs
- recomendaciones de mejora de conversion

### C. QA/Tester Agent
Responsable de:
- test manual funcional por secciones/flujo
- validacion responsive
- checks basicos de accesibilidad
- deteccion de regresiones

### D. Debug Agent
Responsable de:
- reproducir bugs
- aislar causa raiz
- aplicar fix minimo y seguro
- dejar checklist de verificacion post-fix

---

## 3) Flujo estandar por solicitud

1. **Analisis**: entender objetivo y alcance.
2. **Plan**: dividir en tareas pequenas.
3. **Delegacion**: asignar cada tarea al subagente adecuado.
4. **Ejecucion**: implementar sin mezclar responsabilidades.
5. **Integracion**: consolidar cambios.
6. **Validacion**: QA rapido antes de entregar.
7. **Entrega**: resumen claro + proximos pasos.

---

## 4) Reglas de calidad entre agentes

- Cambios pequenos y revisables.
- Evitar sobreingenieria.
- Mantener naming consistente.
- No anadir librerias sin justificar.
- Priorizar rendimiento y mantenibilidad.
- Documentar decisiones no obvias.

---

## 5) Criterios de decision rapida

- Si afecta estructura UI → Frontend Agent.
- Si afecta jerarquia visual/conversion → UX/UI Agent.
- Si afecta validacion/calidad → QA/Tester Agent.
- Si hay bug/error/regresion → Debug Agent.
- Si afecta varias areas → trabajo coordinado por orquestador.

---

## 6) Convencion de entrega

Cada entrega debe incluir:
1. Que se hizo
2. Archivos tocados
3. Que validar
4. Siguiente paso recomendado

---

## 7) Prioridades permanentes (genericas)

1. Rendimiento
2. Claridad de mensaje y conversion
3. Codigo modular y mantenible
4. Escalabilidad para futuras iteraciones

---

## 8) Arranque automatico en cada interaccion

Aplicar siempre:

1. Leer `AGENTS.md` (reglas del proyecto)
2. Aplicar este `ORCHESTRATION.md` (protocolo operativo)
3. Elegir subagente/skill segun tipo de tarea
4. Ejecutar, integrar y validar

Nota: consultar Engram solo si se define en `AGENTS.md`.
