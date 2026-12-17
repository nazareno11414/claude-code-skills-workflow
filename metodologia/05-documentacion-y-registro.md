# Documentación y registro

Todo lo que se hace queda escrito en tres lugares: git, la documentación del sistema y una nota de trabajo.

## Git

- **Commits convencionales** (`feat:`, `fix:`, `docs:`...), en inglés, uno por unidad de trabajo. Skill: `work-unit-commits`.
- **Commit y push al terminar cada cambio,** sin acumular. Si el push choca, `git pull --rebase` y reintentar. Nunca `--force`.
- **Commitear con rutas explícitas,** nunca `git commit -a`, para no arrastrar cambios de otros.
- **PRs grandes, partidos:** `chained-pr` para más de 400 líneas, `branch-pr` para abrirlos.

## Documentación por sistema

Cada sistema que está corriendo tiene un archivo en `documentacion/<sistema>.md`, escrito para que lo lea una persona cuando necesite algo.

- **Tiene un dueño:** la sesión o persona que trabaja en ese sistema lo escribe y lo mantiene.
- **Se actualiza con cada cambio,** antes de darlo por terminado, con una línea nueva en el historial.
- **Primero lo que hace el sistema;** el detalle técnico, después.
- **Sin secretos:** se dice dónde están, nunca su valor.
- **Lo que corre manda:** se verifica contra el servidor o el código real. Lo que no se pudo verificar se marca como "sin verificar".

Plantilla: [../plantillas/documentacion-sistema.md](../plantillas/documentacion-sistema.md). Skill para escribir: `cognitive-doc-design`.

## Nota de trabajo

Una nota por tema en `inbox/AAAA-MM-DD-tema.md`: qué se va a tocar, qué se hizo, qué se decidió, qué falta y el veredicto del juez.

- **Antes de empezar,** se deja la nota con lo que se va a tocar y se pushea. Si varias sesiones o personas trabajan en paralelo, así no se pisan.
- **Si otra nota reclama la misma app o servidor,** no se empieza: se consulta.

Plantilla: [../plantillas/nota-de-trabajo.md](../plantillas/nota-de-trabajo.md).

## Memoria entre sesiones

Las decisiones, los arreglos y los hallazgos no obvios se guardan sin que nadie lo pida, para que la próxima sesión no arranque de cero. Puede ser con un sistema de memoria persistente (por ejemplo [Engram](https://github.com/Gentleman-Programming/engram)) o con notas en el repo.
