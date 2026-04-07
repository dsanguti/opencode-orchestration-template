# AGENTS.md — Reglas operativas del proyecto (plantilla)

## 1) Resumen del proyecto

- Objetivo del proyecto:
- Tipo de producto (SaaS, app, API, CLI, site):
- Usuarios principales:
- Fase actual (MVP, beta, producción):

---

## 2) Stack tecnológico (editar por proyecto)

- Lenguaje(s):
- Framework(s):
- Build tooling:
- Estilos (si hay frontend):
- Backend/runtime (si aplica):
- Datos/almacenamiento (si aplica):
- Objetivo de despliegue:

---

## 3) Estructura del repo (editar por proyecto)

- Raiz de codigo:
- Carpetas clave:
- Donde viven datos/config:
- Donde viven los tests:

---

## 4) Prioridades de arquitectura

1. Performance
2. Simplicity
3. Modularity
4. Maintainability

---

## 5) Reglas de implementacion

- Preferir componentes/modulos pequenos y enfocados.
- Evitar dependencias nuevas salvo justificacion.
- Mantener JS en cliente al minimo si no aporta.
- Usar HTML semantico y accesibilidad basica cuando haya UI.
- Seguir convenciones de nombres y carpetas existentes.

---

## 6) Engram (memoria persistente)

Usa Engram como memoria del proyecto entre sesiones.

### Que guardar
- Decisiones y restricciones estables del producto.
- Convenciones y patrones conocidos.
- Tradeoffs o razonamientos no obvios.
- Snippets o comandos reutilizables.

### Que NO guardar
- Secretos, tokens, credenciales, datos privados.
- Resultados temporales o puntuales.
- Datos personales del usuario.

### Formato (recomendado)
- Una entrada corta por decision o regla.
- Incluir fecha y etiqueta (ej.: [ARCH], [UX], [BUILD]).

### Cuando actualizar
- Tras decisiones importantes o cambios de arquitectura.
- Cuando preferencias repetidas del usuario sean claras.
- Al final de tareas multi-paso.

---

## 7) Convencion de entrega

Cada entrega debe incluir:
1) Que se hizo
2) Archivos tocados
3) Que validar
4) Siguiente paso recomendado
