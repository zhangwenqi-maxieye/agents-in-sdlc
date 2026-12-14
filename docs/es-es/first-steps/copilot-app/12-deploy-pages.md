---
title: "Lección 12 - Desplegar el sitio con GitHub Pages"
description: "Usa la aplicación GitHub Copilot para configurar un flujo de trabajo de Pages, revisar su pull request y verificar el Space Quiz publicado."
authors:
  - jamesmontemagno
lastUpdated: 2026-10-12
---

Dale al Space Quiz una sede pública desplegándolo con GitHub Pages. Copilot puede preparar el flujo de trabajo y guiar el despliegue, pero tú sigues siendo responsable de revisar los cambios y de confirmar que el sitio está publicado.

En esta lección vas a:

- pedirle a Copilot que configure un despliegue en GitHub Pages.
- revisar el flujo de trabajo y la pull request antes de fusionarla.
- seguir el despliegue y verificar el sitio publicado.

## Escenario

El Space Quiz ya está en un repositorio de GitHub, pero la gente aún necesita una forma sencilla de probarlo. Publicar el sitio de un solo archivo con GitHub Pages lo hace accesible desde una URL pública sin añadir un servidor ni dependencias de runtime.

## Pedir a Copilot que prepare el despliegue

> [!WARNING]
> Crear una pull request puede confirmar y enviar código. Revisa tu configuración de aprobaciones y el repositorio de destino antes de enviar este prompt. Con **Approve all**, no esperes un aviso de confirmación independiente.

En la sesión de la aplicación Copilot para `space-quiz`, envía este prompt:

```plaintext
Prepare a GitHub Pages deployment for this repository. Create a GitHub Actions workflow that builds the website if needed and deploys it to GitHub Pages after changes reach the default branch. Add a README describing the app and how to run it locally if one does not already exist. Create a pull request with these changes and report its link and any required Pages settings or permissions. Do not merge, enable auto-merge, change Pages settings, or deploy. Stop and wait for my review.
```

## Revisar el flujo de trabajo y la pull request

1. Confirma que el README se añade solo si el repositorio no tiene ya uno.
2. Revisa los cambios de la pull request, incluidos los pasos de compilación y despliegue del flujo de trabajo, sus desencadenadores y sus permisos.
3. Confirma que el flujo de trabajo despliega desde la rama predeterminada, no desde una pull request sin fusionar.
4. Solicita las correcciones necesarias y revisa el diff actualizado. Espera a que se superen las comprobaciones requeridas de la pull request antes de autorizar una fusión.

## Autorizar la fusión y el despliegue

> [!WARNING]
> El siguiente prompt autoriza al agente a fusionar la pull request revisada, cambiar la configuración de Pages del repositorio y publicar el sitio. Envíalo solo después de completar tu revisión y de confirmar el repositorio y la pull request. Es posible que la configuración de aprobaciones permita estas acciones sin otro aviso de confirmación.

Sustituye `<PR_NUMBER>` por el número de la pull request que has revisado y, después, envía este prompt independiente:

```plaintext
I have reviewed pull request <PR_NUMBER> in this repository and authorize its merge and deployment. Enable GitHub Pages using GitHub Actions, merge that pull request only after required checks pass, and monitor the deployment until it succeeds. Report the final URL of the live website. If you lack permission to enable Pages or merge, tell me exactly what I need to approve or do; do not report success until the site is live.
```

![Diagrama de tres etapas: una pull request fusionada de space-quiz; una ejecución correcta de GitHub Actions Deploy website con los pasos Build website, Upload artifact y Deploy to Pages; y el Space Quiz publicado en yourname.github.io/space-quiz/.](../../../_images/first-steps-app-pages-deploy.svg)

## Verificar el despliegue

1. Sigue la ejecución de despliegue de GitHub Actions hasta que termine correctamente.
2. Abre la URL indicada y confirma que el Space Quiz se carga.

Si el agente no puede habilitar Pages ni fusionar la pull request, sigue las instrucciones concretas que te indique. No des la tarea por completada hasta que el despliegue termine correctamente y el sitio publicado se cargue.

## Resumen y siguientes pasos

Tu Space Quiz ya está disponible como sitio publicado y has verificado el despliegue en lugar de fiarte del informe del agente. Continúa con la [Lección 13: Repaso y pasos siguientes][next-lesson].

[next-lesson]: ../13-review/
