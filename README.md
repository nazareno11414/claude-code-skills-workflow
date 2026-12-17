# Claude Code Skills Workflow

Una forma de trabajar con [Claude Code](https://code.claude.com) para desarrollar y operar sistemas reales en producción. Incluye la metodología, las plantillas para adoptarla y las skills que usamos en cada paso.

> Proyecto personal. No está afiliado a Anthropic ni es una guía oficial de Claude.

*English summary: a battle-tested Claude Code workflow (independent change judge, BDD + TDD, review lenses, safe deploys, per-system docs) with copy-paste templates and the skills used at each step. The docs are in Spanish.*

## La idea en una frase

**El humano decide y Claude ejecuta**, pero ningún cambio llega a producción sin un juicio independiente, tests que se vieron fallar antes de pasar, una revisión con contexto limpio y el OK de una persona.

## El flujo, paso a paso

```mermaid
flowchart TD
    A[Pedido de cambio] --> B{Juez de cambios}
    B -- ROJO o AMARILLO --> C[Se frena y se pregunta a la persona a cargo]
    C --> B
    B -- VERDE --> D[Escenarios Dado / Cuando / Entonces]
    D --> E[Tests de aceptación en rojo]
    E --> F[TDD: un test, el código mínimo, refactor]
    F --> G[Todo en verde]
    G --> H[Revisión con lentes]
    H -- NO-GO --> F
    H -- GO --> I[Entorno de pruebas]
    I --> J{OK humano para producción}
    J --> K[Deploy seguro con backup y verificación]
    K --> L[Documentación, nota y commit]
```

### 0. Antes de empezar: contexto

Claude lee la documentación del sistema y las notas de trabajo antes de preguntar lo que ya está escrito. Si hay otras sesiones o personas trabajando, se deja una nota con lo que se va a tocar, para no pisarse.

- **Skills que suelen aparecer:** `brainstorming` si el pedido todavía es una idea, y `grill-me` para que Claude te haga las preguntas difíciles antes de diseñar.

### 1. Juez de cambios

Un agente **aparte, con contexto limpio**, evalúa el pedido antes de tocar código. Es otro agente y no la sesión que va a hacer el trabajo, porque esa sesión tiende a darle la razón al pedido. Devuelve un veredicto VERDE, AMARILLO o ROJO, con pros, contras, dificultad, riesgos y los escenarios propuestos.

- Con **VERDE**, Claude sigue solo hasta el entorno de pruebas.
- Con **AMARILLO o ROJO**, frena y te pregunta.
- **Producción, borrar datos, seguridad y gastar dinero** siempre necesitan el OK de una persona, sea cual sea el veredicto.

Detalle e instrucciones del juez para copiar: [metodologia/01-juez-de-cambios.md](metodologia/01-juez-de-cambios.md).

### 2. BDD: escenarios primero

Se escribe el comportamiento esperado en lenguaje de negocio, con el formato *Dado / Cuando / Entonces*. Hay un escenario por comportamiento, e incluye los casos borde y los de error. Es el contrato: el código se termina cuando todos pasan.

### 3. TDD por dentro

Por cada escenario hay un test de aceptación que **tiene que fallar primero**, y por la razón correcta. Después se trabaja de a un test: rojo, el código mínimo, verde y un refactor. Un verde que nadie vio correr no cuenta.

- **Skills:** `tdd` y `superpowers:test-driven-development` para el ciclo, y las de cada stack: `pytest`, `typescript`, `react-19` y `playwright`.
- **Si aparece un bug:** `superpowers:systematic-debugging`. Primero se reproduce y se entiende la causa, y recién después se arregla.

Detalle: [metodologia/02-bdd-tdd.md](metodologia/02-bdd-tdd.md).

### 4. Revisión con lentes

Antes de commitear o subir, un revisor **aparte** mira el cambio con la lente que corresponde al riesgo:

| Riesgo | Lente |
|---|---|
| Nombres, estructura, refactors chicos | `review-readability` |
| Comportamiento, tests, regresiones | `review-reliability` |
| Shell, procesos, fallas parciales, recuperación | `review-resilience` |
| Seguridad, permisos, datos, dependencias | `review-risk` |
| Cambio grande (más de 400 líneas) o zona crítica | Las cuatro |

Un NO-GO no se saltea: se corrige y se vuelve a revisar. Para lo más delicado está `judgment-day`, una revisión adversarial con dos jueces ciegos.

Detalle: [metodologia/03-revision-con-lentes.md](metodologia/03-revision-con-lentes.md).

### 5. Deploy seguro

Primero va al entorno de pruebas, si existe. Para producción: OK humano, backup `.bak-<tema>-<fecha>` de cada archivo, comprobar que el servidor tiene la misma versión que se modificó, prueba en seco si se puede, y verificación después de subir (smoke test y logs).

Detalle: [metodologia/04-deploy-seguro.md](metodologia/04-deploy-seguro.md).

### 6. Todo queda escrito

- **Commit convencional** por unidad de trabajo, con `work-unit-commits`. Si el cambio es grande, `chained-pr` lo parte en PRs encadenados.
- **Documentación por sistema:** cada sistema tiene un archivo escrito para una persona, que se actualiza con cada cambio y suma una línea al historial.
- **Nota de trabajo:** qué se hizo, qué se decidió y qué falta, con el veredicto del juez.

Detalle: [metodologia/05-documentacion-y-registro.md](metodologia/05-documentacion-y-registro.md).

### Cómo habla Claude

Respuestas cortas, una pregunta por vez, verificar antes de afirmar y corregir con evidencia. Ver [metodologia/06-comunicacion.md](metodologia/06-comunicacion.md).

## Qué skill aparece en cada momento

| Momento | Skills |
|---|---|
| Idea difusa o diseño nuevo | `brainstorming`, `grill-me` |
| Evaluar el pedido | Juez de cambios (agente `Plan`, con las instrucciones de este repo) |
| Escribir código | `tdd`, `superpowers:test-driven-development` y la skill del stack |
| Algo falla | `superpowers:systematic-debugging` |
| Revisar | `review-*`, `judgment-day`, `/security-review`, `/code-review` |
| Commitear y abrir PR | `work-unit-commits`, `branch-pr`, `chained-pr` |
| Escribir documentación | `cognitive-doc-design` |
| Interfaces web | `frontend-design`, `ui-ux-pro-max` |
| Mejorar la arquitectura | `improve-codebase-architecture` |

De dónde sale cada una y cómo instalarla: [skills.md](skills.md).

## Cómo adoptarlo

1. Instalá las skills de [skills.md](skills.md).
2. Copiá [plantillas/CLAUDE.md](plantillas/CLAUDE.md) a la raíz de tu proyecto y completá lo que está entre `<>`.
3. Creá una carpeta `documentacion/` con un archivo por sistema, usando [plantillas/documentacion-sistema.md](plantillas/documentacion-sistema.md).
4. Pedí tu primer cambio y fijate que Claude llame al juez antes de tocar código.

## Estructura

```text
README.md                  este paso a paso
metodologia/               cada práctica, con su porqué
plantillas/                CLAUDE.md, juez, documentación y nota de trabajo para copiar
skills.md                  skills usadas y su repo de origen
```

## Licencia

[MIT](LICENSE) para el contenido de este repo. Cada skill enlazada en [skills.md](skills.md) mantiene la licencia de su repo de origen.
