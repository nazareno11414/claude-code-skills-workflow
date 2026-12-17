# Skills

Las skills que usamos en este flujo, agrupadas por momento, con el repo donde se publican. Este repo no las copia: se instalan desde su origen, que es donde se mantienen y donde está su licencia.

## Orígenes

| Repo | Qué trae | Cómo se instala |
|---|---|---|
| [Gentleman-Programming/gentle-ai](https://github.com/Gentleman-Programming/gentle-ai) | Lentes de revisión (`review-*`), `judgment-day`, flujo SDD (`sdd-*`), `work-unit-commits`, `branch-pr`, `chained-pr`, `cognitive-doc-design`, `comment-writer` | Ver su README |
| [Gentleman-Programming/Gentleman-Skills](https://github.com/Gentleman-Programming/Gentleman-Skills) | Skills por stack: `pytest`, `typescript`, `react-19`, `playwright` y más | Ver su README |
| [Gentleman-Programming/engram](https://github.com/Gentleman-Programming/engram) | Memoria persistente entre sesiones | Ver su README |
| [obra/superpowers](https://github.com/obra/superpowers) | `test-driven-development`, `systematic-debugging`, `brainstorming`, `writing-plans`, `verification-before-completion` | Plugin de Claude Code (ver su README) |
| [mattpocock/skills](https://github.com/mattpocock/skills) | `tdd`, `grill-me`, `improve-codebase-architecture` | Ver su README |
| [anthropics/skills](https://github.com/anthropics/skills) | `frontend-design`, `skill-creator` y otras oficiales | Ver su README |
| [nextlevelbuilder/ui-ux-pro-max-skill](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill) | `ui-ux-pro-max`: guías de UI/UX | Ver su README |
| Claude Code | `/code-review`, `/security-review`, agentes `Plan` y `Explore` | Vienen incluidos |

## Por momento del flujo

| Momento | Skill | Para qué |
|---|---|---|
| Idea difusa | `brainstorming` | Convertir una idea en un diseño, con preguntas y alternativas |
| Antes de diseñar | `grill-me` | Que Claude te haga las preguntas difíciles sobre el plan |
| Evaluar el pedido | Agente `Plan` con `plantillas/juez.md` | Juez de cambios con contexto limpio |
| Escribir código | `tdd`, `superpowers:test-driven-development` | Ciclo rojo, verde y refactor |
| Escribir código | `pytest`, `typescript`, `react-19`, `playwright` | Patrones de cada stack |
| Algo falla | `superpowers:systematic-debugging` | Reproducir y encontrar la causa antes de arreglar |
| Revisar | `review-readability`, `review-reliability`, `review-resilience`, `review-risk` | Lentes de revisión independientes |
| Revisar lo crítico | `judgment-day` | Dos jueces ciegos y corrección de lo confirmado |
| Revisar el diff | `/code-review`, `/security-review` | Revisión rápida desde Claude Code |
| Cambios grandes | Flujo SDD (`sdd-*`) | Propuesta, especificación, diseño, tareas, aplicación y verificación |
| Commitear | `work-unit-commits` | Commits por unidad de trabajo |
| Abrir PRs | `branch-pr`, `chained-pr` | PRs con contexto y partidos si superan 400 líneas |
| Documentar | `cognitive-doc-design` | Documentos que se leen rápido |
| Interfaces web | `frontend-design`, `ui-ux-pro-max` | Calidad de diseño consistente |
| Mejorar la arquitectura | `improve-codebase-architecture` | Encontrar dónde el código se volvió difícil de cambiar |

## Cuidados

- **Antes de instalar en bloque, compará nombres.** Copiar carpetas de skills por encima puede pisar otras con el mismo nombre.
- **La maquinaria pesada, con criterio.** Subagentes, lentes y `judgment-day` son para lo riesgoso o grande, no para un cambio trivial.
