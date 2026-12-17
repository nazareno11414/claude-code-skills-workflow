# BDD + TDD

Toda característica nueva y todo arreglo de bug se hace con BDD por fuera y TDD por dentro. Quedan afuera los cambios sin lógica: configuración, textos, documentación y estilos.

## Flujo

0. **Juez primero.** Ver [01-juez-de-cambios.md](01-juez-de-cambios.md).
1. **Escenarios (BDD).** Antes de tocar código se escriben los escenarios en lenguaje de negocio:
   - formato *Dado / Cuando / Entonces*;
   - uno por comportamiento, con los casos borde y los de error;
   - son el contrato: con veredicto VERDE los propone el juez; si no, los aprueba la persona a cargo.

   Para un bug, el escenario describe el comportamiento correcto que hoy falla.
2. **Un test de aceptación por escenario, en rojo.** Con el runner que ya usa la app. Tiene que fallar por la razón esperada, no por un error de sintaxis o de configuración.
3. **TDD por dentro, de a un paso:**
   1. un test chico en rojo;
   2. el código mínimo para ponerlo en verde;
   3. un refactor con todo en verde.

   Un test por vez, nunca un lote escrito de antemano.
4. **Escenarios en verde.** Cuando pasan los tests de aceptación y la suite completa, la característica está terminada.
5. **Revisión y deploy.** Ver [03-revision-con-lentes.md](03-revision-con-lentes.md) y [04-deploy-seguro.md](04-deploy-seguro.md).

## Ejemplo

```gherkin
Escenario: un servidor sin conexión se muestra en rojo
  Dado que el monitor no pudo conectarse al servidor
  Cuando abro el widget
  Entonces veo "Sin conexión" en rojo
```

```js
test('unreachable server shows Sin conexión in red', () => {
  const v = describeWidget(data, 'server2', NOW);
  assert.strictEqual(v.color, 'red');
  assert.strictEqual(v.headline, 'Sin conexión');
});
```

## Reglas

- **Probar comportamiento por la interfaz pública** (endpoint, función exportada, pantalla), no detalles internos, para que los tests sobrevivan a un refactor.
- **Los escenarios quedan en el repo de la app,** junto a los tests. El nombre de cada test de aceptación es el texto del escenario.
- **Sin framework nuevo sin acuerdo.** Si la app no tiene tests, se arma el runner estándar de su stack (`node:test`, Vitest, pytest) y se avisa. Cucumber y otras herramientas de Gherkin no se suman por defecto.
- **Datos de prueba falsos o anonimizados.** Nunca datos ni credenciales reales en fixtures.
- **Evidencia al cerrar:** qué escenarios se cubrieron, que cada uno se vio en rojo antes del verde, cuántos tests corrieron y con qué comando.
- **El test se corre, no se supone.** Un verde que nadie vio correr no cuenta.

## Skills

- `tdd` y `superpowers:test-driven-development`: el ciclo rojo, verde y refactor.
- `superpowers:systematic-debugging`: para bugs, primero reproducir y encontrar la causa.
- Por stack: `pytest`, `typescript`, `react-19`, `playwright`.
