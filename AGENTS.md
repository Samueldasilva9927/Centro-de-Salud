# AGENTS.md — mi-primer-repositorio

Todas las operaciones de Git se hacen **siempre sobre el repositorio de esta
carpeta** (`C:\IAGenerativa\mi-primer-repositorio`). Ejecutar los comandos con
esta carpeta como directorio de trabajo (o con `git -C C:\IAGenerativa\mi-primer-repositorio ...`).

## Frases disparadoras

| Pedido del usuario | Acción |
|---|---|
| «subí los cambios» | Hacer `git add` de los cambios correspondientes y `git commit` con un mensaje que explique **qué cambió** (no mensajes genéricos como "update"); después `git push`. |
| «bajá los cambios» | Ejecutar `git pull`. |
| «guardá una versión» | Hacer solo `git add` + `git commit` con mensaje descriptivo. **No** hacer `push`. |

## Notas

- El mensaje de commit debe describir el cambio concreto, en español, por
  ejemplo: `Agrega instrucciones de Git en AGENTS.md`.
- Antes de commitear, revisar `git status` para saber qué archivos entran.
- Si no hay cambios para commitear, avisar en lugar de inventar un commit.
- Al terminar cada tarea, registrar qué pedimos / qué hicimos / qué falta en
  `HISTORIAL_REPO.md`, que es el historial de tareas del repositorio.
  (`HISTORIAL.md` es el historial del sitio web.)
