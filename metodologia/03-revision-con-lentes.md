# Revisión con lentes

Antes de commitear, subir o abrir un PR con cambios de código, un revisor aparte mira el cambio. El valor está en el juicio independiente: por eso se lanza con contexto limpio y recibe el código, no la conclusión de la sesión.

## Qué lente usar

| Riesgo | Lente |
|---|---|
| Nombres, estructura, refactors chicos | `review-readability` |
| Comportamiento, estado, tests, regresiones | `review-reliability` |
| Shell, procesos, fallas parciales, recuperación | `review-resilience` |
| Seguridad, permisos, datos expuestos, dependencias | `review-risk` |
| PR grande, zona crítica o más de 400 líneas | Las cuatro, en paralelo |

Si coinciden varias filas, se corre el conjunto chico que cubre el riesgo. Por ejemplo, un script de shell que cambia estado en vivo pide `review-reliability` y `review-resilience`.

## Reglas

- **Un NO-GO no se saltea.** Se corrige y se vuelve a revisar. Nunca se despliega por encima de una revisión.
- **Las sugerencias baratas se corrigen igual,** aunque el veredicto sea GO. Cada hallazgo corregido tiene su test.
- **Texto o documentación trivial** no necesita revisión.
- **Después de un incidente** (directorio equivocado, cambio accidental en un repo, merge recuperado) se para y se audita antes de seguir.

## Otras herramientas

- `judgment-day`: dos jueces ciegos revisan en paralelo, se sintetizan los hallazgos y se corrigen solo los confirmados. Es costosa: se reserva para cambios de alto riesgo.
- `/security-review` y `/code-review`: comandos de Claude Code para revisar el diff actual.

## Delegar con criterio

| Caso | Qué hacer |
|---|---|
| Leer 1 a 3 archivos para decidir | Directo |
| Investigación amplia e independiente en muchos archivos | Delegar una exploración acotada |
| Trabajo grande divisible en partes independientes | Delegar, con un solo escritor por conjunto de archivos |
| Tests y builds del ciclo TDD | Directo: son parte del loop |
| Cambio trivial en un archivo | Directo |

Cada subagente sabe solo lo que dice su prompt: hay que pasarle las reglas que importan (idioma, tope de gasto, qué no tocar).
