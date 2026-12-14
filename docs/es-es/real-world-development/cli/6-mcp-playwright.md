---
title: "Lección 6 - Validar la funcionalidad con Playwright MCP"
description: "Inspecciona o configura Playwright MCP en Copilot CLI y úsalo para explorar la funcionalidad de filtrado en un navegador."
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

Como ya hemos destacado, desarrollar software es mucho más que escribir código. Necesitamos trabajar con datos, servicios externos e incluso poner a disposición de Copilot automatizaciones adicionales. Ahí es donde entran en juego los servidores MCP. Los servidores MCP permiten a Copilot ir más allá de lo que incluye la CLI, dándole aún más herramientas y servicios.

En esta lección vas a:

- entender qué es el Model Context Protocol (MCP) y cómo lo usa Copilot CLI.
- añadir el servidor Playwright MCP si aún no está disponible.
- pedirle al agente que controle un navegador y explore tu funcionalidad de filtrado.

## Escenario

Aunque las pruebas unitarias y de extremo a extremo son importantes, validar las actualizaciones de la interfaz requiere interactuar realmente con ella. Quieres que Copilot use el sitio web en el que trabajas como lo haría un usuario, para automatizar aún más cómo se hacen los cambios y tener más confianza en que las actualizaciones funcionan como se espera.

## ¿Qué es el Model Context Protocol (MCP)?

[Model Context Protocol (MCP)][mcp-blog-post] ofrece a los agentes de IA una forma de comunicarse con herramientas y servicios externos. Gracias a MCP, los agentes de IA pueden comunicarse con ellos en tiempo real. Esto les permite acceder a información actualizada y realizar acciones en tu nombre.

Se accede a estas herramientas y recursos a través de un servidor MCP, que actúa como puente entre el agente de IA y las herramientas y servicios externos. Cada servidor MCP representa un conjunto distinto de herramientas y recursos a los que puede acceder el agente de IA.

Un par de servidores MCP populares son:

- **[Servidor GitHub MCP][github-mcp]**: ofrece acceso a las API para gestionar repositorios, incidencias y pull requests de GitHub.
- **[Servidor Playwright MCP][playwright-mcp-server]**: ofrece capacidades de automatización del navegador con Playwright.

Hay muchos otros servidores MCP disponibles. GitHub aloja un [registro de MCP][mcp-registry] para facilitar su descubrimiento y las contribuciones al ecosistema.

> [!CAUTION]
> Trata los servidores MCP como cualquier otra dependencia de tu proyecto. Antes de usar uno, revisa su código fuente, verifica al editor y valora las implicaciones de seguridad.

## Añadir el servidor Playwright MCP

Si el servidor Playwright MCP aún no está disponible, añádelo para que Copilot pueda interactuar con el sitio web como lo haría un usuario.

> [!NOTE]
> Si Playwright MCP ya está configurado en Copilot CLI, omite estos pasos de configuración y continúa con la sección siguiente.

1. Vuelve a tu Codespace.
2. Abre el cuadro de diálogo para añadir un servidor MCP escribiendo el siguiente comando en Copilot CLI:

   ```plaintext
   /mcp add
   ```

3. En el nombre, escribe `playwright` y pulsa <kbd>Tab</kbd>.
4. Confirma el tipo de servidor **STDIO** pulsando <kbd>Enter</kbd> y, después, pulsa <kbd>Tab</kbd>.
5. Pega lo siguiente en el campo **Command**:

   ```plaintext
   npx -y @playwright/mcp@latest --headless --no-sandbox
   ```

6. Pulsa <kbd>Control</kbd>+<kbd>S</kbd> (Mac) o <kbd>Ctrl</kbd>+<kbd>S</kbd> (Windows/Linux) para guardar el nuevo servidor MCP.
7. Pulsa <kbd>Esc</kbd> para salir del cuadro de diálogo de MCP.

## Pedir a Copilot que explore la funcionalidad con Playwright

Antes confirmaste manualmente que la funcionalidad se comportaba como se esperaba. ¡Ahora vamos a usar el servidor Playwright MCP disponible en Copilot para hacer lo mismo!

1. Usa el siguiente prompt para indicarle a Copilot que valide la funcionalidad con el servidor Playwright MCP:

   ```plaintext
   Start the app and use Playwright MCP to check filtering against the issue and our plan. Tell me what works and what doesn't, without making changes. Stop the server you started when you're done.
   ```

> [!NOTE]
> En realidad no necesitas decirle a Copilot que use el servidor MCP, porque normalmente lo deduce por sí mismo. Pero como sabes cuál debería usar, nunca está de más orientarlo. Así se obtienen resultados más coherentes y se ahorran algunos tokens.

2. Observa cómo Copilot enumera los distintos pasos que realiza en el navegador para confirmar que la funcionalidad funciona.
3. Lee el informe y comprueba que todo se comporta como se espera.

Copilot iniciará el servidor, usará Playwright para interactuar con el sitio web, detendrá el servidor y te entregará un informe.

## Resumen y siguientes pasos

¡Enhorabuena! Has usado el servidor Playwright MCP para explorar tu funcionalidad en un navegador real desde Copilot CLI. En resumen:

- aprendiste qué es el Model Context Protocol (MCP) y cómo lo usa Copilot CLI.
- añadiste el servidor Playwright MCP si aún no estaba disponible.
- le pediste al agente que controlara un navegador y explorara tu funcionalidad de filtrado.

A continuación, [crearás un agente personalizado de control de calidad][next-lesson] que reúne la habilidad y las herramientas de navegador en un rol especializado.

## Recursos

- [¿Qué es MCP y por qué habla todo el mundo de él?][mcp-blog-post]
- [Servidor Microsoft Playwright MCP][playwright-mcp-server]
- [Añadir servidores MCP a Copilot CLI][add-mcp]

[previous-lesson]: ../5-agent-skills/
[next-lesson]: ../7-qa-agent/
[mcp-blog-post]: https://github.blog/ai-and-ml/llms/what-the-heck-is-mcp-and-why-is-everyone-talking-about-it/
[playwright-mcp-server]: https://github.com/microsoft/playwright-mcp
[github-mcp]: https://github.com/github/github-mcp-server
[mcp-registry]: https://github.com/mcp
[add-mcp]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot/add-mcp-servers
