---
title: "Lección 8 - Crear y fusionar la PR de la funcionalidad"
description: "Revisa juntos el filtrado, las instrucciones, la actualización de la habilidad, el perfil de control de calidad y las pruebas; después, crea una PR y usa Agent Merge."
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

Tu implementación de filtrado, las actualizaciones de instrucciones, la actualización de la habilidad, el perfil de control de calidad (QA) y las pruebas están guardados en una misma rama. Es hora de revisarlos juntos y abrir una pull request. La pull request (PR) de las valoraciones con estrellas la fusionaste tú mismo; esta vez dejarás que **Agent Merge** gestione el proceso.

> [!NOTE]
> Normalmente dividiríamos la funcionalidad, las actualizaciones de instrucciones, la actualización de la habilidad y el agente de control de calidad en varias PR independientes. Para agilizar el taller, has mantenido todo el flujo de filtrado y calidad en una sola conversación y una sola rama, y todo ese trabajo irá en esta PR.

En esta lección vas a:

- aprender qué es Agent Merge y cómo automatiza el ciclo de vida de la fusión.
- inspeccionar el cambio completo de la funcionalidad y las pruebas de verificación.
- crear la PR de filtrado.
- habilitar Agent Merge solo después de la revisión y confirmar que la PR se ha fusionado.

## Escenario

A lo largo del flujo de filtrado has usado Copilot para planificar, implementar y verificar una funcionalidad. Ahora Tailspin Toys quiere automatizar el trabajo restante de la PR sin que el desarrollador pierda el control de la autorización de la fusión.

## Presentación de Agent Merge

**Agent Merge** automatiza el trabajo restante necesario para incorporar una pull request. Cuando lo habilitas, Copilot resuelve lo que bloquea la PR (corrige las comprobaciones de integración continua (CI) que fallan, responde a los comentarios de revisión y rebasa cuando es necesario) y, después, habilita la fusión automática de GitHub cuando el repositorio lo permite.

Hasta ahora has seleccionado **Merge pull request** tú mismo. Agent Merge puede asumir esa responsabilidad. Revisa el trabajo y decide que está listo antes de habilitar Agent Merge.

## Usar Agent Merge para gestionar la PR

Con todo el código creado, vamos a revisarlo en conjunto, crear la PR y dejar que Agent Merge gestione el resto del proceso.

1. Vuelve a tu Codespace.
2. Abre el cuadro de diálogo de agentes escribiendo `/agent`.
3. Selecciona **Default** en la lista de opciones y pulsa <kbd>Enter</kbd>.
4. Crea una PR nueva con el comando `/pr create`.
5. Activa Agent Merge con `/pr agentmerge`.
6. Copilot supervisará el proceso de integración continua de la PR. Cuando todo se supere, realizará la fusión.
7. Comprueba que ves un mensaje de Copilot similar a "PR #14 was squash-merged successfully."

> [!IMPORTANT]
> Agent Merge no omite las aprobaciones requeridas, la protección de ramas, las colas de fusión, la configuración del repositorio ni los permisos que falten. Si se bloquea, lee el motivo indicado y completa la fusión revisada manualmente cuando tu repositorio lo permita.

## Resumen y siguientes pasos

Has automatizado varias partes del proceso de desarrollo, como la generación de código, las pruebas y validación del código y, ahora, el proceso de la pull request. Has hecho lo siguiente:

- aprendiste qué es Agent Merge y cómo automatiza el ciclo de vida de la fusión.
- inspeccionaste el cambio completo de la funcionalidad y las pruebas de verificación.
- creaste la PR de filtrado.
- habilitaste Agent Merge solo después de la revisión y confirmaste que la PR se había fusionado.

A continuación, [explorarás más comandos de barra útiles de Copilot CLI][next-lesson] para el contexto, los modelos, el uso compartido y la delegación opcional en la nube.

## Recursos

- [Gestionar pull requests con Copilot CLI][manage-prs]
- [Referencia de comandos de Copilot CLI][cli-reference]

[previous-lesson]: ../7-qa-agent/
[next-lesson]: ../9-cli-power-tools/
[manage-prs]: https://docs.github.com/copilot/how-tos/copilot-cli/use-copilot-cli/manage-pull-requests
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
