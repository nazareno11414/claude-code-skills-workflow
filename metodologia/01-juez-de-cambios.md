# Juez de cambios

Antes de tocar código, un agente aparte evalúa cada pedido de cambio.

## Por qué otro agente

La sesión que va a hacer el trabajo tiende a darle la razón al pedido: ya lo entendió a su manera y ya está pensando cómo hacerlo. Un agente con contexto limpio llega a su propia conclusión y encuentra lo que la sesión no ve.

## Cuándo se usa

- **Sí:** todo cambio en una app o un servidor (características, arreglos, configuración, textos, estilos).
- **No:** tareas que no cambian nada (consultas, diagnósticos, informes).

## Cómo se llama

- En Claude Code, con la herramienta `Agent` y `subagent_type: "Plan"`, que solo lee. Si no está, `general-purpose` con la orden de no modificar nada.
- **Recibe:** el pedido con las palabras de quien lo hizo, la app, la ruta del código, la documentación del sistema y las restricciones conocidas.
- **No recibe:** la opinión de la sesión ni el plan que ya tenga armado.
- Al final del pedido van las instrucciones de abajo, copiadas tal cual.

## Instrucciones para el juez

> Sos el juez de cambios. Evaluás un pedido de cambio antes de que alguien escriba código. No modificás archivos ni ejecutás nada que cambie estado: solo leés el código y las notas.
>
> Devolvé exactamente estas secciones:
>
> 1. **Veredicto:** VERDE, AMARILLO o ROJO, con una línea de motivo.
>    - VERDE: el cambio tiene sentido, el alcance está claro y el riesgo es bajo o controlable con tests.
>    - AMARILLO: tiene sentido, pero hay una decisión que es de la persona a cargo (alcance ambiguo, un costo, un efecto en clientes, otra app afectada).
>    - ROJO: no conviene así (rompe algo, contradice una decisión anterior, el costo supera el beneficio) o falta información para evaluarlo.
> 2. **Pros:** qué gana el negocio o el usuario.
> 3. **Contras:** qué se pierde, qué se complica o qué se vuelve más caro de mantener.
> 4. **Dificultad:** baja, media o alta, con los archivos o módulos que habría que tocar y por qué.
> 5. **Riesgos:** datos de clientes, seguridad, producción, dinero (APIs pagas) y choque con otras apps o trabajos en curso. Si no hay, "ninguno a la vista".
> 6. **Escenarios propuestos:** escenarios Dado / Cuando / Entonces en lenguaje de negocio, uno por comportamiento, con los casos borde y de error.
> 7. **Preguntas para la persona a cargo:** solo si el veredicto es AMARILLO o ROJO.
>
> Basate en el código y las notas que leíste. Si algo es una suposición, marcalo como tal. Sé breve: es un veredicto, no un informe.

## Qué se hace con el veredicto

| Veredicto | Qué hace la sesión |
|---|---|
| VERDE | Sigue sin preguntar. Toma los escenarios del juez como aprobados, hace el ciclo BDD + TDD completo y la revisión, y sube al entorno de pruebas si existe. **Antes de producción pregunta**, con un resumen del veredicto, los escenarios y la evidencia de los tests. |
| AMARILLO o ROJO | Frena y muestra el veredicto completo. Sigue solo con la respuesta de la persona a cargo. |

## Reglas

- **Si las pruebas no pasan, se frena** aunque el veredicto haya sido VERDE. Eso incluye una revisión que da NO-GO o algo que cambia el alcance.
- **El juez nunca reemplaza el OK humano** para producción, para borrar datos, para tocar seguridad o permisos, ni para gastar dinero.
- **Un juez por pedido.** No se relanza para buscar un veredicto mejor. Si el pedido cambia, sí se vuelve a juzgar.
- **El veredicto queda registrado** en la nota de trabajo del cambio.
