---
title: "Ejercicio 5 - Supervisar y gestionar agentes"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← Lección anterior: Agentes personalizados][previous-lesson] |
|:--|

Cuando pones GitHub Copilot en modo agente, trabaja de forma autónoma: explora tu base de código, propone cambios, edita archivos y ejecuta comandos. Como ese trabajo ocurre en tu equipo en tiempo real, Copilot Chat en VS Code te ofrece una vista continua de cada llamada a herramientas y de cada edición de archivo a medida que se producen. Puedes revisar cada diferencia en línea, aceptar o rechazar cambios individuales y dirigir la conversación con solicitudes de seguimiento para refinar o ampliar el trabajo sin salir de tu editor.

En este ejercicio vas a:

- supervisar el trabajo del agente de accesibilidad en tiempo real.
- revisar y aceptar las ediciones de archivo propuestas.
- dirigir al agente durante la sesión para añadir un conmutador de modo claro junto al de alto contraste.

## Escenario

El agente personalizado de accesibilidad que usaste en el [Ejercicio 4][previous-lesson] está implementando el modo de alto contraste. Mientras el trabajo está en curso, el equipo de diseño ha enviado una petición adicional: también quieren un conmutador de modo claro para los usuarios que encuentran demasiado oscuro el tema por defecto. En lugar de iniciar una conversación nueva desde cero, dirigirás la sesión existente para ampliar el trabajo.

## Supervisar el progreso de Copilot

La vista de Copilot Chat muestra cada paso que da el agente: los archivos que explora, los comandos que ejecuta y las ediciones que propone. Cada edición de archivo aparece en línea en el chat con una diferencia y los controles **Keep** / **Undo**.

1. Vuelve a la vista de Copilot Chat del Ejercicio 4.
2. Mientras el agente trabaja, desplázate por el chat para ver cada llamada a herramientas. Verás lecturas de archivos, ediciones de archivos y los comandos de terminal que pida ejecutar.
3. Cuando el agente proponga una edición de archivo, la diferencia aparecerá en línea:
    - Selecciona **Keep** para aceptar el cambio.
    - Selecciona **Undo** para revertir el cambio y dejar que el agente lo intente de nuevo.
4. También puedes abrir el indicador **Files changed** de la parte superior del chat para ver el conjunto completo de trabajo que el agente ha modificado durante esta sesión.

> [!NOTE]
> Si una llamada a una herramienta solicita permiso (por ejemplo, para ejecutar un comando de terminal), el agente se detendrá y mostrará un aviso **Allow**. Aprueba únicamente los comandos con los que te sientas cómodo.

5. Espera a que el agente termine de implementar el modo de alto contraste. Deberías ver un mensaje final que resuma los cambios realizados.

## Dirigir al agente para añadir el modo claro

Ahora que el modo de alto contraste está implementado, ampliarás la misma conversación para añadir un conmutador de modo claro. Como continúas en la misma sesión de chat, el agente conserva todo el contexto de su trabajo anterior: los componentes que tocó, el enfoque de estilos que usó y el patrón de almacenamiento local que configuró.

1. En el cuadro de entrada de Copilot Chat, envía la siguiente solicitud de seguimiento:

    ```plaintext
    Nice work! Now add a light-mode toggle alongside the high-contrast toggle. Light mode should follow the same pattern — persist via local storage and be accessible from the same area of the UI. The user should be able to enable high-contrast and light mode independently.
    ```

2. El agente retomará el trabajo donde lo dejó: explorará los cambios que ya hizo y propondrá adiciones para el modo claro.
3. Revisa cada nueva edición a medida que se aplique, igual que hiciste con el alto contraste. Usa **Keep** o **Undo** en cada diferencia.
4. Si el agente se desvía en una dirección que no quieres (por ejemplo, intenta refactorizar la interfaz del conmutador de un modo que no te gusta), puedes detenerlo con el botón **Stop** junto al cuadro de entrada del chat y, después, enviar un mensaje de seguimiento aclaratorio.

> [!TIP]
> Dirigir una sesión en curso es más rápido que empezar de nuevo. Usa solicitudes de seguimiento para pedir ajustes («simplifica el CSS: usa variables CSS en lugar de duplicar selectores»), corregir el rumbo («no añadas un tercer conmutador, integra el modo claro en el panel de configuración existente») o ampliar el alcance («añade también atajos de teclado para ambos conmutadores»).

## Revisar el conjunto de trabajo

Antes de confirmar el trabajo mediante un commit, echa un vistazo rápido a todo lo que ha tocado el agente.

1. Abre la vista **Source Control** de VS Code.
2. Revisa la lista completa de archivos modificados. Deberías ver actualizaciones en los componentes de Astro, los estilos y las pruebas relacionadas.
3. Abre un par de archivos modificados y recorre las diferencias. Confirma que se reflejan los patrones de accesibilidad del agente personalizado: atributos ARIA, navegación por teclado, HTML semántico y persistencia mediante almacenamiento local.
4. Cuando estés conforme, añade los cambios al área de preparación y confírmalos mediante un commit desde el panel Source Control. Los publicarás en [la siguiente lección][next-lesson].

## Resumen y siguientes pasos

Has usado el modo agente de Copilot Chat para supervisar y dirigir una sesión en curso: has revisado cada edición de archivo a medida que se aplicaba, has aceptado o rechazado cambios y has enviado solicitudes de seguimiento para ampliar el trabajo sin perder el contexto.

En esta lección has explorado:

- la supervisión del trabajo de un agente en tiempo real.
- la aceptación y el rechazo de ediciones de archivo individuales.
- la dirección de una sesión en curso con solicitudes de seguimiento.

En la [siguiente lección][next-lesson] publicarás tu trabajo de accesibilidad como una solicitud de incorporación de cambios y revisarás los cambios que ha producido el agente personalizado local a lo largo de este laboratorio.

## Recursos

- [Copilot Chat en VS Code][copilot-chat-vscode]
- [Uso del modo agente][agent-mode]

---

| [← Lección anterior: Agentes personalizados][previous-lesson] | [Siguiente lección: Iterar sobre el trabajo de Copilot →][next-lesson] |
|:--|--:|

[previous-lesson]: ../4-custom-agents/
[next-lesson]: ../6-iterating/
[copilot-chat-vscode]: https://code.visualstudio.com/docs/copilot/chat/copilot-chat
[agent-mode]: https://code.visualstudio.com/docs/copilot/chat/chat-agent-mode
