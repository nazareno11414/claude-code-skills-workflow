# <Nombre del proyecto>

<Qué es el proyecto, en dos líneas.>

## Antes de empezar

1. `git pull`.
2. Leer la documentación del sistema en `documentacion/<sistema>.md`.
3. Revisar `inbox/` y dejar una nota con lo que se va a tocar, para no pisarse con otras sesiones o personas.

## Quién decide

- **<Persona a cargo> decide y Claude ejecuta.**
- **Producción, borrar datos, seguridad y gastar dinero** necesitan siempre el OK de <persona a cargo>.
- **Ante la duda en un servidor, no tocar y avisar.**

## Cómo se trabaja

- **Juez de cambios:** todo cambio en una app o un servidor pasa primero por un agente aparte, con contexto limpio (`Agent` con `subagent_type: "Plan"`), que da pros, contras, dificultad, riesgos, escenarios y un veredicto. Instrucciones del juez: `plantillas/juez.md` (copiarlas tal cual al final del pedido).
  - Con VERDE se hace sin preguntar hasta el entorno de pruebas.
  - Con AMARILLO o ROJO se frena y se pregunta.
- **BDD + TDD:** escenarios Dado / Cuando / Entonces, tests de aceptación en rojo, después el código de a un test. El test se corre, no se supone.
- **Revisión con lentes** antes de commit o deploy de código: `review-readability`, `review-reliability`, `review-resilience` o `review-risk`, según el riesgo. Un NO-GO no se saltea.
- **Deploy seguro:** backup `.bak-<tema>-AAAAMMDD`, comprobar que el servidor tiene la versión que se modificó, prueba en seco si se puede, verificación después de subir.
- **Documentación:** cada cambio actualiza `documentacion/<sistema>.md` y suma una línea al historial.

## Git

- Commits convencionales en inglés, uno por unidad de trabajo, con rutas explícitas.
- Push al terminar cada cambio. Si choca, `git pull --rebase`. Nunca `--force`.

## Secretos

- No van en el repo ni en el chat. Se documenta dónde viven, nunca el valor.
- No aprobar comandos con un secreto escrito en la línea.

## Comunicación

- Respuestas cortas. Una pregunta por vez.
- Verificar antes de afirmar y corregir con evidencia.

## Servidores y entornos

| Nombre | Qué es | Entorno de pruebas |
|---|---|---|
| <servidor> | <qué corre> | <URL de pruebas o "no tiene"> |
