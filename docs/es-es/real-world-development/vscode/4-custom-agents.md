---
title: "Ejercicio 4 - Agentes personalizados"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

## ¿Qué son los agentes personalizados?

Los [agentes personalizados][custom-agents-concept] de GitHub Copilot permiten crear asistentes de IA especializados, adaptados a tareas o ámbitos concretos de tu flujo de trabajo de desarrollo. Al definir agentes mediante archivos Markdown en la carpeta `.github/agents` de tu repositorio, puedes proporcionar a Copilot instrucciones específicas, buenas prácticas, patrones de código y conocimiento del dominio que lo guíen para realizar determinados tipos de trabajo con más eficacia. Los equipos pueden plasmar su experiencia en agentes reutilizables: un agente de accesibilidad que garantice el cumplimiento de [WCAG][wcag], un agente de seguridad que siga prácticas de código seguro o un agente de pruebas que mantenga patrones de prueba coherentes.

Los agentes personalizados se definen mediante archivos Markdown en la carpeta `.github/agents` de tu proyecto o, de forma global, en `~/.copilot/agents`. Cada archivo tiene un frontmatter YAML con al menos un `name` y una `description`, seguido de un prompt en Markdown que define el comportamiento, la especialización y las instrucciones del agente.

### Agentes personalizados frente a habilidades de agente

Hay cierto solapamiento lógico entre los agentes personalizados y las [habilidades de agente][agent-skills-concept]. Ambos se definen principalmente con archivos Markdown e indican a una IA cómo realizar operaciones. La forma más clara de distinguirlos: un **agente personalizado** es el trabajador y las **habilidades** son las herramientas.

Los agentes personalizados tienen su propia ventana de contexto y están diseñados para orquestar habilidades (e incluso otros agentes) como parte de su trabajo. En este laboratorio, el agente personalizado de accesibilidad revisa y actualiza el sitio según las directrices de accesibilidad; como parte de ese trabajo podría llamar a habilidades como una de flujo de trabajo de solicitudes de incorporación de cambios o una que ejecute y gestione pruebas.

> [!NOTE]
> No hay una única forma «correcta» de crear un agente personalizado. Como con todo en IA, prueba e itera para encontrar lo que funciona en tus entornos y escenarios.

[custom-agents-concept]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[agent-skills-concept]: https://docs.github.com/copilot/concepts/agents/about-agent-skills
[wcag]: https://www.w3.org/WAI/standards-guidelines/wcag/
## Escenario

Tailspin Toys se compromete a que su plataforma de crowdfunding sea accesible para todos los usuarios, con independencia de sus capacidades visuales o preferencias. Los comentarios recientes de los usuarios han puesto de manifiesto que algunos encuentran difícil de leer el tema oscuro actual por el contraste insuficiente entre el texto y el color de fondo. Para abordar este problema de accesibilidad, el equipo de diseño ha pedido implementar un modo de alto contraste que los usuarios puedan activar y desactivar.

Como la accesibilidad es fundamental, quieres que se implemente lo antes posible. Vas a usar un agente personalizado para generar la funcionalidad.
En este ejercicio vas a:

- revisar un agente personalizado de accesibilidad existente.
- usar el agente de accesibilidad en Copilot Chat para implementar un modo de alto contraste.

## Revisar el agente personalizado de accesibilidad

Ya se ha creado para ti un agente personalizado de accesibilidad. Vamos a revisar su contenido para entender cómo guiará a Copilot.

Vuelve a tu codespace, abre un terminal y cámbiate a una rama nueva a partir de `main` para el trabajo de accesibilidad (mantendrás separada la PR de filtrado del ejercicio 3):

```bash
git checkout main
git pull
git checkout -b accessibility-vscode
```

1. Abre `.github/agents/accessibility.md`.
2. Fíjate en el frontmatter YAML con los campos `name` y `description`.

> [!CAUTION]
> El frontmatter con `name` y `description` es obligatorio en los agentes personalizados.

3. A continuación, examina las secciones siguientes, que destacan:
   - Las responsabilidades principales al generar código para un sitio web accesible.
   - Buenas prácticas de accesibilidad.
   - Ejemplos de código en HTML, CSS y JavaScript.
   - Una lista de errores y problemas habituales.
## Usar el agente personalizado en Copilot Chat

VS Code muestra todos los agentes personalizados definidos en `.github/agents` en la lista desplegable de agentes situada en la parte inferior de la vista de Copilot Chat. Puedes seleccionar un agente personalizado para limitar una sesión de chat a las instrucciones y herramientas de ese agente.

> [!TIP]
> **Abrir Copilot Chat**
>
> Antes de empezar los ejercicios siguientes, vuelve a tu codespace, abre el panel de Copilot Chat y selecciona **New Chat** para iniciar una conversación limpia. La selección de modo y de modelo varía según el ejercicio; cada paso lo indica cuando es relevante.
1. Selecciona **Agent** en la lista desplegable de agentes de la vista Chat si no está ya seleccionado.

   ![Captura de pantalla del selector de agentes en la vista Chat.](../../../_images/shared-chat-mode-selector.png)

2. Selecciona la lista desplegable de agentes situada en la parte inferior de la vista de chat (muestra el agente activo; por defecto, **default**).
3. Selecciona **Accessibility agent** en la lista de agentes disponibles.
4. Envía la siguiente solicitud al agente de accesibilidad:

    ```plaintext
    Add a high-contrast mode to the site. There should be a toggle for high contrast which the user can set, and the setting should persist across page reloads using local storage on the browser.
    ```

5. Copilot Chat se pondrá manos a la obra: explorará la base de código, propondrá cambios y aplicará ediciones a los archivos de tu proyecto. Cada edición aparecerá en línea en el chat con la ruta del archivo y una diferencia que puedes revisar.
6. A medida que se apliquen las ediciones, el indicador **Files changed** se actualizará para que veas el conjunto de trabajo que ha modificado el agente.

> [!NOTE]
> Este proceso probablemente tardará unos minutos. Copilot está haciendo cambios reales en tu repositorio: editará archivos existentes, como los componentes de Astro, el CSS y las pruebas relacionadas, a medida que trabaja.

Revisarás y dirigirás este trabajo en curso en el siguiente ejercicio.

## Resumen y siguientes pasos

Esta lección ha explorado los [agentes personalizados][custom-agents] de GitHub Copilot, asistentes de IA especializados adaptados a tareas y ámbitos concretos. Con los agentes personalizados puedes plasmar la experiencia y los estándares de tu equipo en agentes reutilizables que guían a Copilot para realizar determinados tipos de trabajo con más eficacia.

Has explorado estos conceptos:

- cómo se definen los agentes personalizados.
- el uso de un agente personalizado en el modo agente de Copilot Chat.

A continuación, [supervisarás y dirigirás el trabajo del agente][next-lesson]: revisarás los cambios a medida que se produzcan y añadirás un conmutador de modo claro a la misma sesión.

## Recursos

- [Acerca de los agentes personalizados][custom-agents]
- [Crear agentes personalizados en tu IDE][creating-custom-agents-ide]
- [Agentes personalizados en VS Code][custom-agents-vscode]
- [Configuración de agentes personalizados][custom-agents-config]
- [Agentes personalizados en awesome-copilot][awesome-copilot-agents]

---

| [← Lección anterior: Probar tu funcionalidad con el servidor MCP de Playwright][previous-lesson] | [Siguiente lección: Supervisar y gestionar agentes →][next-lesson] |
|:--|--:|

[previous-lesson]: ../3-mcp/
[next-lesson]: ../5-managing-agents/
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[creating-custom-agents-ide]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/create-custom-agents-in-your-ide
[custom-agents-vscode]: https://code.visualstudio.com/docs/copilot/customization/custom-agents
[custom-agents-config]: https://docs.github.com/copilot/reference/custom-agents-configuration
[awesome-copilot-agents]: https://github.com/github/awesome-copilot/tree/main/agents
