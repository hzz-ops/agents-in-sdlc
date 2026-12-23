---
title: "Ejercicio 3 - Probar la funcionalidad con el servidor MCP de Playwright"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← Lección anterior: Modo de agente][previous-lesson] · [Siguiente lección: Agentes personalizados →][next-lesson]

Has implementado el filtrado con el modo de agente. Antes de abrir una solicitud de incorporación de cambios (PR), comprobarás que funciona en el navegador. Configurarás el **servidor MCP de Playwright** para que Copilot controle un navegador real y pruebe la funcionalidad. Después publicarás la rama y abrirás la PR.

En este ejercicio:

- aprenderás qué es Model Context Protocol (MCP) y cómo los servidores MCP amplían las herramientas de Copilot.
- añadirás el servidor MCP de Playwright al espacio de trabajo.
- pedirás a Copilot que lo utilice para probar manualmente el filtrado en un navegador.
- publicarás la rama y abrirás una PR con el trabajo de filtrado.

## ¿Qué es Model Context Protocol (MCP)?

[Model Context Protocol (MCP)][mcp-blog-post] permite que los agentes de IA se comuniquen con herramientas y servicios externos. Con MCP, los agentes pueden acceder a información actualizada mediante recursos y realizar acciones en nombre del usuario mediante herramientas.

Los recursos y las herramientas se exponen a través de servidores MCP, que hacen de puente entre el agente y los servicios externos, como API existentes o herramientas locales instaladas mediante paquetes de npm. Cada servidor ofrece al agente un conjunto distinto de herramientas y recursos.

Entre los servidores MCP habituales:

- **[GitHub MCP Server][github-mcp-server]** proporciona acceso a API para gestionar repositorios de GitHub, crear repositorios y administrar incidencias y solicitudes de incorporación de cambios.
- **[Playwright MCP Server][playwright-mcp-server]** ofrece automatización de navegadores con Playwright para navegar por páginas web, rellenar formularios y seleccionar botones.

Hay muchos otros servidores MCP. GitHub mantiene un [registro MCP][mcp-registry] para facilitar su descubrimiento y fomentar las contribuciones al ecosistema.

![Diagrama del modo de agente y su interacción con el contexto, el modelo y las herramientas, incluidas las proporcionadas por servidores MCP y extensiones de VS Code](../../../_images/ex1-mcp-diagram.png)

> [!CAUTION]
> Trata los servidores MCP como cualquier otra dependencia. Revisa el código, verifica quién lo publica y valora las implicaciones de seguridad. Utiliza solo servidores de confianza y ten cuidado al conceder acceso a recursos u operaciones sensibles.

## Revisa la configuración MCP

El archivo `.vscode/mcp.json` configura los servidores MCP disponibles en este espacio de trabajo de VS Code.

1. Abre `.vscode/mcp.json` en tu Codespace.
2. Comprueba que ya hay un servidor `github` configurado:

```json
{
  "servers": {
    "github": {
      "type": "http",
      "url": "https://api.githubcopilot.com/mcp/"
    }
  }
}
```

Esta entrada viene con la plantilla, por eso Copilot pudo leer la lista de incidencias en el ejercicio anterior. Utiliza el [servidor MCP remoto de GitHub][remote-github-mcp-server]; VS Code se conecta por HTTP y la primera vez que Copilot utilice una herramienta de GitHub te autenticarás.

## Añade el servidor MCP de Playwright

El [servidor MCP de Playwright][playwright-mcp-server] proporciona a Copilot un navegador controlable que utilizarás para probar la funcionalidad.

1. En `.vscode/mcp.json`, añade una entrada `playwright` junto a `github`:

```json
{
  "servers": {
    "github": {
      "type": "http",
      "url": "https://api.githubcopilot.com/mcp/"
    },
    "playwright": {
      "command": "npx",
      "args": ["@playwright/mcp@latest", "--headless"]
    }
  }
}
```

2. Guarda el archivo.

A diferencia del servidor remoto `github`, `playwright` es local: VS Code lo inicia en tu equipo mediante `npx @playwright/mcp@latest`. El indicador `--headless` ejecuta el navegador sin una ventana visible, necesario en Codespaces porque no hay un escritorio que la muestre.

> [!NOTE]
> El proyecto utiliza Playwright para las pruebas de extremo a extremo, por lo que el navegador normalmente ya está instalado. Si falta, ejecuta `npx playwright install chromium`.

## Inicia y autoriza el servidor

VS Code inicia los servidores MCP cuando se necesitan por primera vez y solicita confirmar que confías en ellos.

1. En `.vscode/mcp.json`, selecciona **Start** encima de la entrada `playwright` para iniciar el servidor y confirmar que la configuración es correcta.
2. Si VS Code te pregunta si confías en el servidor, revisa su configuración y confirma que confías en él.

Iniciarlo manualmente es opcional: si no lo haces, VS Code lo iniciará la próxima vez que Copilot necesite sus herramientas y te pedirá que confirmes que confías en él.

## Prueba el filtrado

Con el servidor conectado y la aplicación en ejecución, pide a Copilot que realice estas comprobaciones en el navegador:

```text
Using the Playwright MCP server, open a browser to the running app at http://localhost:4321 and verify the new game filtering feature:

1. Go to the games page and note how many games are listed.
2. Apply a category filter and confirm the list updates to only show games in that category.
3. Clear it, then apply a publisher filter and confirm the list updates to that publisher.
4. Combine a category and a publisher filter and confirm the results respect both.

Report what you observe at each step, and call out anything that does not behave as expected.
```

Copilot iniciará el navegador mediante el servidor MCP de Playwright, realizará cada paso y comunicará los resultados. Compara su informe con los criterios de aceptación de la incidencia; si detectas un problema, formula preguntas o pídele que corrija el código antes de crear la PR.

El servidor MCP de Playwright utiliza el [árbol de accesibilidad][playwright-mcp-server] de la página en lugar de capturas de pantalla. Así, el agente razona sobre elementos estructurados y etiquetados, como botones, enlaces e elementos de lista, igual que hace la tecnología de asistencia. Una comprobación funcional también sirve como revisión básica de accesibilidad.

> [!NOTE]
> La aplicación debe ejecutarse en `http://localhost:4321`. Si detuviste el servidor de desarrollo, vuelve a iniciarlo antes de enviar el prompt. La primera vez que Copilot use Playwright MCP puede que tenga que descargar un navegador; si informa de que falta, pídele que ejecute `npx playwright install chromium` y vuelva a intentarlo.

## Publica la rama y crea una PR

Ahora que has comprobado la funcionalidad, publica la rama `filtering-vscode`:

1. En el Codespace, abre **Source Control** y revisa los cambios de Copilot.
2. Prepara los cambios con el icono **+**.
3. Genera un mensaje de confirmación con el botón **Sparkle**.

   ![Panel Source Control con los cambios realizados por Copilot](../../../_images/ex3-source-control-changes.png)

4. Selecciona **Publish** para enviar la rama al repositorio.

Después, pide a Copilot que cree una PR y la asocie con la incidencia:

1. En Copilot Chat, selecciona **New Chat** para iniciar una conversación nueva.
2. Confirma que está seleccionado **Agent** para que Copilot pueda utilizar las herramientas de GitHub.
3. Envía este prompt:

   ```plaintext
   Find the issue in the repo related to filtering by category and publisher. Create a new pull request for the current branch, and associate it with the correct issue.
   ```

4. Si hace falta, selecciona **Continue** para permitir que Copilot recopile información y realice operaciones. La primera vez que utilice una herramienta de GitHub, puede que tengas que autenticarte.
5. Comprueba que Copilot localiza la incidencia correcta y crea la PR.
6. Selecciona el enlace generado por Copilot y revisa la solicitud, pero **no la combines todavía**.

## Resumen y siguientes pasos

Has aprendido qué es MCP, has añadido Playwright y has probado el filtrado en un navegador antes de publicar la rama y abrir una PR. Después, [crearás un agente personalizado][next-lesson] para tareas especializadas como la revisión de accesibilidad.

## Recursos

- [Qué es MCP y por qué se habla tanto de ello][mcp-blog-post]
- [Servidor MCP de Microsoft Playwright][playwright-mcp-server]
- [GitHub MCP Server][github-mcp-server]
- [Registro MCP de GitHub][mcp-registry]
- [Servidores MCP en VS Code][vscode-mcp-config]

[previous-lesson]: ../2-agent-mode/
[next-lesson]: ../4-custom-agents/
[mcp-blog-post]: https://github.blog/ai-and-ml/llms/what-the-heck-is-mcp-and-why-is-everyone-talking-about-it/
[playwright-mcp-server]: https://github.com/microsoft/playwright-mcp
[github-mcp-server]: https://github.com/github/github-mcp-server
[mcp-registry]: https://github.com/mcp
[remote-github-mcp-server]: https://github.blog/changelog/2025-06-12-remote-github-mcp-server-is-now-available-in-public-preview/
[vscode-mcp-config]: https://code.visualstudio.com/docs/agents/reference/mcp-configuration
