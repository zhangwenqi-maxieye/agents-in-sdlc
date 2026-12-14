---
title: "Lección 2 - Añadir valoraciones con estrellas: una victoria rápida"
description: "Usa Copilot CLI para hacer un cambio pequeño en las tarjetas de juegos, revísalo en un navegador reenviado y fusiónalo como tu primera pull request."
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

Ahora que has instalado Copilot CLI y has probado una conversación, es hora de hacer tu primer cambio en el proyecto. Será pequeño: los juegos ya tienen una valoración con estrellas en sus datos, pero las tarjetas de la página de inicio todavía no la muestran. Le pedirás al agente que la muestre, revisarás el cambio y lo fusionarás como tu primera pull request.

En esta lección vas a:

- iniciar una conversación de Copilot centrada en una rama de funcionalidad.
- pedirle al agente que haga un cambio pequeño en el proyecto.
- revisar el cambio con `/diff`.
- ejecutar la aplicación para confirmar el cambio en un navegador reenviado.
- abrir y fusionar tu primera pull request.

## Escenario

Cada juego de Tailspin Toys puede tener una valoración con estrellas, y ya aparece en la página de detalles del juego. Sin embargo, las tarjetas de la página de inicio solo muestran el título, la categoría, la editorial y la descripción. Como calentamiento, harás que el agente muestre la valoración existente en cada tarjeta: un cambio diminuto y autocontenido, perfecto para tu primera sesión.

## Anatomía de una conversación

Una **conversación** es el espacio donde trabajas con Copilot CLI en una tarea. A diferencia de la aplicación Copilot, una conversación normal de la CLI usa el repositorio y la rama de Git que tienes actualmente en el terminal, en lugar de crear un worktree dedicado. Las conversaciones guardadas te permiten retomar la misma discusión más adelante, mientras que los archivos y la rama siguen siendo estado normal de Git en disco.

Dentro de una conversación verás tres cosas: tus prompts y las respuestas del agente, la actividad de herramientas del agente mientras explora y edita archivos, y los cambios que puedes inspeccionar con `/diff`.

## Iniciar una conversación y solicitar el cambio

Vamos a iniciar una conversación nueva para empezar a implementar la funcionalidad.

1. Vuelve a tu Codespace.
2. Si el terminal no está abierto de antes, pulsa <kbd>Control</kbd>+<kbd>\`</kbd> (Mac) o <kbd>Ctrl</kbd>+<kbd>\`</kbd> (Windows/Linux).
3. Si Copilot no está abierto, inícialo con el comando siguiente:

   ```bash
   copilot --yolo
   ```

4. Para asegurarte de que se inicia una sesión nueva, usa el comando de barra `/new` y pulsa <kbd>Enter</kbd>.
5. Usa el siguiente prompt para solicitar el cambio:

   ```plaintext
   Show each game's starRating out of 5 in the game cards on the list page. If the rating is null, show "No rating yet". Keep the card layout as it is, add tests, and run the relevant checks.
   ```

Copilot explora el proyecto, localiza los archivos que se usan para mostrar los detalles de los juegos y crea el código necesario. ¡Ya has añadido una funcionalidad nueva con Copilot CLI!

## Revisar el diff

Todos los cambios generados por IA merecen una revisión antes de fusionarse, incluso los pequeños. Vamos a explorar los cambios aquí mismo, en Copilot CLI.

1. Escribe `/diff` e inspecciona cada archivo modificado.
2. Confirma que la tarjeta del juego muestra la valoración numérica cuando existe y `No rating yet` cuando `starRating` es `null`.
3. Confirma que las pruebas cubren ambos estados.
4. Revisa los resultados de las comprobaciones que ha ejecutado Copilot y pídele que corrija cualquier fallo.
5. Cuando termines la revisión, pulsa <kbd>Esc</kbd> para salir de la pantalla del diff.

> [!NOTE]
> Como Copilot, igual que cualquier herramienta de IA generativa, es probabilístico y no determinista, tu código puede ser distinto. Revisa el comportamiento en lugar de esperar una implementación exacta.

## Comprobar los cambios

Por supuesto, no basta con leer el código y dar por hecho que funciona. Vamos a pedirle a Copilot que inicie nuestro sitio web para que podamos examinar la interfaz de usuario (UI) actualizada en el navegador reenviado por Codespaces.

1. Pídele a Copilot que inicie la aplicación:

   ```plaintext
   Start the app so I can inspect the star-rating change in my browser. Tell me the URL and leave the server running.
   ```

2. Cuando Codespaces indique que el puerto `4321` está disponible, selecciona **Open in Browser**.
3. Confirma que las tarjetas de los juegos muestran sus valoraciones sobre cinco.
4. Vuelve a Copilot y pídele que detenga el servidor que ha iniciado:

   ```plaintext
   Stop the development server you started.
   ```

## Abrir y fusionar tu primera pull request

¡Ya has creado la funcionalidad! Es hora de crear una pull request (PR) para fusionar el código nuevo en el proyecto.

1. Pídele al agente predeterminado que confirme el cambio:

   ```plaintext
   Commit the reviewed star-rating changes with an appropriate commit message.
   ```

2. Escribe `/pr create`. Copilot CLI envía la confirmación existente cuando crea la PR y muestra la URL de la PR.
3. Abre la PR manteniendo pulsada la tecla <kbd>Command</kbd> (Mac) o <kbd>Ctrl</kbd> (Windows/Linux) mientras seleccionas la URL que muestra Copilot CLI.
4. Revisa los archivos modificados y las comprobaciones.
5. Cuando esté lista, selecciona **Merge pull request** y confirma la fusión.
6. Vuelve a tu Codespace y sal de Copilot CLI con `/exit`.
7. Actualiza tu rama `main` local:

   ```bash
   git checkout main
   git pull
   ```

## Resumen y siguientes pasos

¡Enhorabuena! ¡Has entregado tu primer cambio con GitHub Copilot CLI! En concreto:

- iniciaste una conversación de Copilot centrada en una rama de funcionalidad.
- indicaste al agente que hiciera un cambio pequeño en las tarjetas de los juegos.
- revisaste el cambio con `/diff`.
- ejecutaste la aplicación para confirmar la valoración con estrellas en un navegador reenviado.
- abriste y fusionaste tu primera pull request.

A continuación, [partirás de la incidencia de filtrado y usarás los modos Plan y Autopilot][next-lesson] para construir una funcionalidad más grande.

## Recursos

- [Acerca de GitHub Copilot CLI][about-copilot-cli]
- [Referencia de comandos de Copilot CLI][cli-reference]

[previous-lesson]: ../1-install-copilot-cli/
[next-lesson]: ../3-agent-modes/
[about-copilot-cli]: https://docs.github.com/copilot/concepts/agents/about-copilot-cli
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
