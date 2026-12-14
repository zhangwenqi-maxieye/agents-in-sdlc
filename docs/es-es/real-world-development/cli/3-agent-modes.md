---
title: "Lección 3 - Modos de agente: Plan y Autopilot"
description: "Usa Plan para acordar un enfoque, Autopilot para construir el filtrado a partir de una incidencia y el modo Interactive para revisar el resultado."
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

Empezamos añadiendo una funcionalidad pequeña al proyecto. Pero los cambios más grandes requieren un proceso más robusto. Por suerte, GitHub Copilot CLI está pensado para integrarse con el flujo de trabajo existente de una organización, de modo que construyamos lo correcto y de la forma correcta. Esta es la primera de varias lecciones en las que seguirás un proceso típico de desarrollo con agentes: partirás de una incidencia para generar una funcionalidad nueva, te asegurarás de que el código es válido y de que la funcionalidad se comporta como se espera y, finalmente, la fusionarás en el proyecto.

> [!NOTE]
> Usarás la misma conversación y la misma rama a medida que avances por el flujo de la funcionalidad. Normalmente tendrías ramas o PR distintas para los diferentes tipos de archivo con los que trabajes, pero tomaremos un atajo para centrarnos en los conceptos principales.

Para empezar, en esta lección vas a:

- iniciar una conversación nueva de Copilot a partir de una incidencia de GitHub.
- definir los requisitos en modo Plan.
- implementar la funcionalidad nueva con el modo Autopilot.
- revisar el código.
- validar la funcionalidad manualmente en un navegador reenviado.

A medida que avances con esta funcionalidad, actualizarás las instrucciones del repositorio, personalizarás la habilidad `quality-checks` existente, añadirás validación con MCP, crearás un agente de control de calidad y abrirás la PR de la funcionalidad.

## Escenario

El catálogo de Tailspin Toys crece y los visitantes necesitan acotar los juegos por categoría y editorial. La incidencia del backlog describe la funcionalidad, pero detalles como la combinación de categorías requieren acuerdo antes de programar. Usarás el modo Plan para resolver esas decisiones y, después, autorizarás una implementación acotada con Autopilot.

## Contexto

Incorporar agentes de programación con IA a tu flujo de desarrollo no cambia los fundamentos. ¡Si acaso, los hace aún más importantes! La mayoría de los desarrolladores siguen un flujo parecido a este:

1. Partir de una incidencia registrada que describe lo que hay que hacer.
2. Crear un plan de lo que se debe construir.
3. Construir y revisar el código.
4. Ejecutar las pruebas para validar el código.
5. Validar manualmente la funcionalidad nueva.
6. Crear una pull request (PR).
7. Una vez revisado el código y superado el proceso de integración continua, fusionar el código.

> [!NOTE]
> Los detalles exactos variarán según tu equipo y tu organización, pero la mayoría serán una variación del esquema anterior.

Si te ciñes a este enfoque estándar, te aseguras de que el código generado por IA cumple los requisitos establecidos y pasa por el mismo proceso de verificación que el código escrito a mano.

## Modos de conversación

El **modo de conversación** controla cuánta autonomía tiene el agente. Pulsa <kbd>Shift</kbd>+<kbd>Tab</kbd> para alternar entre los modos:

- **Interactive**: tú y el agente trabajáis juntos. El agente sugiere cambios y espera tu respuesta antes de continuar.
- **Plan**: el agente crea primero un plan y no puede editar los archivos del proyecto.
- **Autopilot**: el agente trabaja de forma autónoma: escribe código, ejecuta pruebas e itera hasta completar la tarea.

Empieza en modo Plan, revisa el plan y, después, usa Autopilot para implementarlo.

## Partir de la incidencia

Antes de empezar con el filtrado, vuelve a tu Codespace y asegúrate de que el repositorio y el terminal están listos.

1. Vuelve a tu Codespace. Si está detenido, reinícialo antes de continuar.
2. Confirma que la PR de las valoraciones con estrellas está fusionada.
3. Si el terminal no está abierto, pulsa <kbd>Control</kbd>+<kbd>\`</kbd> (Mac) o <kbd>Ctrl</kbd>+<kbd>\`</kbd> (Windows/Linux).
4. Actualiza `main` y crea una rama para el trabajo de filtrado:

   ```bash
   git checkout main
   git pull --ff-only
   git checkout -b game-filters-cli
   ```

5. Inicia Copilot CLI:

   ```bash
   copilot --yolo
   ```

6. Pulsa <kbd>Tab</kbd> dos veces para abrir la pestaña **Issues**.
7. Pulsa <kbd>A</kbd> para mostrar todas las incidencias.
8. Usa las teclas de flecha para resaltar la incidencia titulada **Allow users to filter games by category and publisher**.
9. Pulsa <kbd>C</kbd> para añadir la incidencia al prompt y volver a la pestaña **Session**.

Fíjate en que el prompt empieza ahora con `#7` (o un número similar). El carácter `#` permite incorporar al contexto una incidencia o una pull request (PR) de GitHub.

## Planificar la funcionalidad de filtrado

Planificar te da la oportunidad de definir el enfoque para implementar una funcionalidad o realizar tareas antes de pasárselas a Copilot. Siempre es buena idea dedicar un poco de tiempo a planificar cualquier tarea compleja. Vamos a cambiar al modo Plan y a pedirle a Copilot que cree el plan.

1. Pulsa <kbd>Shift</kbd>+<kbd>Tab</kbd> para cambiar al modo Plan. Confirma que el indicador de modo situado bajo el prompt muestra **Plan**.
2. Después de la referencia a la incidencia añadida en el paso anterior, escribe el siguiente prompt:

   ```plaintext
   Create a plan for implementing this feature.
   ```

¡Copilot se pone manos a la obra con el plan! Empezará explorando el proyecto y luego determinará el mejor enfoque.

3. Por el camino, Copilot puede hacerte preguntas sobre cómo deberían funcionar las capacidades de filtrado. Respóndelas según tus preferencias. Aquí no hay respuestas incorrectas.
4. Cuando el plan esté completo, pulsa <kbd>Control</kbd>+<kbd>E</kbd> (Mac) o <kbd>Ctrl</kbd>+<kbd>E</kbd> (Windows/Linux) para expandirlo.
5. Desplázate hacia arriba y hacia abajo para revisar el plan.
6. Pídele a Copilot que revise cualquier parte del plan que no coincida con tus decisiones.

## Aprobar Autopilot

Con el plan escrito y revisado, ¡es hora de implementarlo! Dejemos que Copilot haga su trabajo con Autopilot.

Autopilot permite que Copilot itere sobre el problema hasta que considere que está resuelto.

1. Selecciona **Accept plan and build on autopilot (recommended)** o la opción con etiqueta similar de la versión que tengas instalada.
2. Confirma que el indicador de modo situado bajo el prompt muestra **Autopilot**.
3. Observa cómo Copilot recorre el plan establecido, genera código y ejecuta pruebas.

> [!NOTE]
> La aprobación puede iniciar la implementación de inmediato, así que revisa antes el plan. Si Copilot informa de dependencias que faltan o de un conflicto de puertos, resuelve el problema de configuración antes de dar por completadas las comprobaciones.

## Revisar y verificar la implementación

Una vez generado el código, hay que revisarlo antes de fusionarlo, como cualquier otro código. Vamos a revisar el código y a ejecutar el sitio para asegurarnos de que todo es correcto.

1. Pulsa <kbd>Shift</kbd>+<kbd>Tab</kbd> para entrar en el modo Interactive. Confirma que el indicador de modo ya no muestra **Plan** ni **Autopilot**.
2. Escribe `/diff` e inspecciona la implementación del filtrado y las pruebas.
3. Compara el resultado con la incidencia y con las decisiones que tomaste durante la planificación.
4. Una vez revisado el código, pulsa <kbd>Esc</kbd> para salir de la vista del diff.
5. Revisa el resultado de las comprobaciones del proyecto y pídele a Copilot que resuelva cualquier fallo.

## Explorar la funcionalidad nueva

Bien, el código parece correcto, pero ¿se ejecuta? Vamos a iniciar la aplicación como hicimos antes y a abrir el sitio a través del puerto reenviado de Codespaces.

1. Pídele a Copilot que inicie la aplicación:

   ```plaintext
   Start the app so I can try the filtering feature in my browser. Tell me the URL and leave the server running.
   ```

2. Cuando Codespaces indique que el puerto `4321` está disponible, selecciona **Open in Browser**.
3. Prueba el filtrado por categoría, el filtrado por editorial y las combinaciones que acordaste en el plan.
4. Confirma que el restablecimiento y el comportamiento sin resultados coinciden con la incidencia y con tus decisiones.
5. Vuelve a tu Codespace y pídele a Copilot que detenga el servidor de desarrollo que ha iniciado.

## Resumen y siguientes pasos

Has usado distintos modos de conversación para construir y revisar una funcionalidad. En esta lección:

- iniciaste una conversación nueva de Copilot a partir de una incidencia de GitHub.
- definiste los requisitos en modo Plan.
- implementaste la funcionalidad nueva con el modo Autopilot.
- revisaste el código.
- validaste la funcionalidad manualmente en un navegador reenviado.

A continuación, vamos a profundizar un poco más en cómo se genera el código y a asegurarnos de que sigue las prácticas documentadas, [usando instrucciones personalizadas][next-lesson].

## Recursos

- [Autopilot en GitHub Copilot CLI][autopilot]
- [Referencia de comandos de Copilot CLI][cli-reference]

[autopilot]: https://docs.github.com/copilot/concepts/agents/copilot-cli/autopilot
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
[previous-lesson]: ../2-add-star-rating/
[next-lesson]: ../4-custom-instructions/
