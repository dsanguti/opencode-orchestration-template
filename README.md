# OpenCode Orchestration Template

Framework minimo y reutilizable para el flujo **orquestador + subagentes** en cualquier proyecto.

## Que incluye

- `AGENTS.md`: reglas por proyecto (stack, estructura, restricciones, Engram).
- `.codex/ORCHESTRATION.md`: protocolo generico de orquestacion.
- `.codex/skills/`: set minimo de skills reutilizables.

### Skills (set minimo)

- `core-frontend-ui`
- `core-ux-conversion`
- `core-tests-debug`

## Como usar en un proyecto nuevo

1) Copia `AGENTS.md` y `.codex/` en la raiz del proyecto.
2) Edita `AGENTS.md` con el stack y la estructura del proyecto.
3) Mantén `.codex/ORCHESTRATION.md` sin cambios salvo que necesites ajustar el flujo global.
4) (Opcional) Sincroniza las skills a tu carpeta global de OpenCode: `~/.codex/skills`.

## Bootstrap rapido

```sh
# desde el repo destino
cp -R /ruta/al/opencode-orchestration-template/.codex .
cp /ruta/al/opencode-orchestration-template/AGENTS.md .
# luego edita AGENTS.md con tu stack
```

## Que editar por proyecto

- Solo `AGENTS.md`.

## Sincronizacion global (opcional)

Si quieres que OpenCode cargue las skills de forma global, copia la carpeta:

```sh
cp -R .codex/skills ~/.codex/
```

## Notas

- El protocolo de orquestacion asume que el orquestador lee primero `AGENTS.md`.
- Engram (memoria persistente) se define por proyecto dentro de `AGENTS.md`.
