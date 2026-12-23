---
title: "Ejercicio 4 - Agentes personalizados"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

## ¿Qué son los agentes personalizados?

Los [agentes personalizados][custom-agents] de GitHub Copilot son asistentes de IA especializados, adaptados a tareas o ámbitos concretos del flujo de trabajo de desarrollo. Al definirlos en archivos Markdown dentro de `.github/agents`, puedes proporcionar instrucciones específicas, prácticas recomendadas, patrones de programación y conocimientos del dominio que orienten al agente para realizar determinados tipos de trabajo de forma más eficaz. Los equipos pueden codificar sus conocimientos en agentes reutilizables: por ejemplo, un agente de accesibilidad que aplique las directrices de [WCAG][wcag], uno de seguridad que siga prácticas de programación segura o uno de pruebas que mantenga patrones coherentes.

También puedes definir agentes personalizados globalmente en `~/.copilot/agents`. Cada archivo tiene un frontmatter YAML que incluye al menos `name` y `description`, seguido de un prompt en Markdown que define el comportamiento, la experiencia y las instrucciones del agente.

### Agentes personalizados y habilidades de agente

Los agentes personalizados y las [habilidades de agente][agent-skills] se solapan en algunos aspectos: ambos suelen definirse en archivos Markdown y explican a la IA cómo realizar operaciones. La distinción más clara es que el **agente personalizado** es quien realiza el trabajo y las **habilidades** son herramientas.

Cada agente dispone de su propia ventana de contexto y está diseñado para coordinar habilidades e incluso otros agentes como parte del trabajo. En este ejercicio, el agente de accesibilidad revisará y actualizará el sitio según las pautas de accesibilidad; para ello, podría recurrir a habilidades para gestionar una solicitud de incorporación de cambios o ejecutar pruebas.

> [!NOTE]
> No hay una única forma correcta de crear un agente personalizado. Como ocurre con cualquier herramienta de IA, prueba distintas opciones e itera para encontrar lo que funciona en tu entorno y tus escenarios.

## Escenario

Tailspin Toys quiere que su plataforma de financiación colectiva sea accesible para todas las personas, independientemente de sus capacidades visuales o preferencias. Los comentarios de usuarios indican que algunas personas tienen dificultades para leer el tema oscuro por el bajo contraste entre el texto y el fondo. El equipo de diseño solicita un modo de alto contraste que se pueda activar y desactivar. Utilizarás el agente personalizado existente para generar la funcionalidad.

En este ejercicio revisarás un agente personalizado de accesibilidad existente y lo utilizarás en Copilot Chat para implementar el modo de alto contraste.

## Revisa el agente personalizado de accesibilidad

El proyecto ya incluye un agente personalizado de accesibilidad. Revisa su contenido para comprender cómo orientará a Copilot. Vuelve al Codespace, abre un terminal y crea una rama nueva a partir de `main` para mantener separado este trabajo de la PR de filtrado del Ejercicio 3:

```bash
git checkout main
git pull
git checkout -b accessibility-vscode
```

1. Abre `.github/agents/accessibility.md`.
2. Revisa el frontmatter YAML con los campos `name` y `description`.

> [!CAUTION]
> Los campos `name` y `description` del frontmatter son obligatorios.

3. Lee las secciones sobre las responsabilidades principales, las prácticas recomendadas para crear un sitio accesible, los ejemplos de HTML, CSS y JavaScript, y los problemas y errores habituales.

## Usa el agente personalizado en Copilot Chat

VS Code muestra todos los agentes personalizados de `.github/agents` en el selector de agentes de Copilot Chat. Puedes elegir un agente personalizado para que la conversación utilice sus instrucciones y herramientas.

> [!TIP]
> **Abre Copilot Chat**
>
> Vuelve al Codespace, abre Copilot Chat y selecciona **New Chat** para iniciar una conversación nueva. El modo y el modelo varían según el ejercicio; las instrucciones de cada paso indicarán cuál debes usar.

1. En el selector de agentes de Chat, elige **Agent** si aún no está seleccionado.

   ![Selector de agentes en la vista de Chat](../../../_images/shared-chat-mode-selector.png)

2. Abre el selector de agentes en la parte inferior de Chat; de forma predeterminada muestra **default**.
3. Selecciona **Accessibility agent** en la lista de agentes.
4. Envía este prompt al agente de accesibilidad:

```plaintext
Add a high-contrast mode to the site. There should be a toggle for high contrast which the user can set, and the setting should persist across page reloads using local storage on the browser.
```

5. Copilot Chat explorará el código, propondrá cambios y editará los archivos del proyecto. Cada edición aparecerá en el chat con la ruta del archivo y las diferencias para que las revises.
6. El indicador **Files changed** se actualizará conforme el agente modifique archivos.

> [!NOTE]
> El proceso puede tardar varios minutos. Copilot realizará cambios reales en el repositorio y puede editar componentes Astro, CSS y pruebas relacionadas.

Revisarás y guiarás el trabajo en curso en el siguiente ejercicio.

## Resumen y siguientes pasos

Has explorado los agentes personalizados de GitHub Copilot, asistentes especializados en tareas y ámbitos concretos que permiten convertir la experiencia y los estándares del equipo en agentes reutilizables. Has revisado cómo se definen y has utilizado en Copilot Chat el agente personalizado para implementar el modo de alto contraste.

Después, [supervisarás y guiarás el trabajo del agente][next-lesson], revisarás los cambios mientras se realizan y añadirás un control para el modo claro en la misma sesión.

## Recursos

- [Acerca de los agentes personalizados][custom-agents]
- [Crear agentes personalizados en el IDE][creating-custom-agents-ide]
- [Agentes personalizados en VS Code][custom-agents-vscode]
- [Configuración de agentes personalizados][custom-agents-config]
- [Agentes personalizados en Awesome Copilot][awesome-copilot-agents]

---

| [← Lección anterior: Probar la funcionalidad con el servidor MCP de Playwright][previous-lesson] | [Siguiente lección: Supervisar y gestionar agentes →][next-lesson] |
|:--|--:|

[previous-lesson]: ../3-mcp/
[next-lesson]: ../5-managing-agents/
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[agent-skills]: https://docs.github.com/copilot/concepts/agents/about-agent-skills
[creating-custom-agents-ide]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/create-custom-agents-in-your-ide
[custom-agents-vscode]: https://code.visualstudio.com/docs/copilot/customization/custom-agents
[custom-agents-config]: https://docs.github.com/copilot/reference/custom-agents-configuration
[awesome-copilot-agents]: https://github.com/github/awesome-copilot/tree/main/agents
[wcag]: https://www.w3.org/WAI/standards-guidelines/wcag/
