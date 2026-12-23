---
title: "Ejercicio 4 - Supervisar y gestionar agentes"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

En los ejercicios anteriores has asignado al agente de Copilot en la nube tres tareas para mejorar la experiencia y añadir funcionalidades. Aunque trabaja de forma autónoma y asíncrona, es importante supervisar su progreso.

La [página de agentes][agents-page] de GitHub permite consultar las tareas con PR abiertas, revisar las operaciones realizadas y orientar las sesiones en curso.

## Escenario

Mientras el agente implementa el modo de alto contraste, el equipo decide añadir también un modo claro. Guiarás la sesión activa para incluir esta nueva petición.

## Revisa las tareas del agente

1. Abre la [página de agentes de Copilot](https://github.com/copilot/agents).
2. Revisa las tareas asignadas en el panel principal y el panel lateral. Deberías encontrar tareas para documentar el código, generar API para modificar juegos y añadir un modo de alto contraste.
3. Selecciona una tarea en curso y revisa las operaciones realizadas por Copilot. Pueden incluir la obtención del código, la preparación del entorno, la configuración de servidores MCP y los pasos para completar la tarea.
4. Revisa el panel de la solicitud de incorporación de cambios a la derecha para supervisar la PR y los archivos modificados.

> [!NOTE]
> Los pasos concretos varían según el estado del trabajo y el enfoque del agente.

## Guía la sesión

1. Selecciona la sesión relacionada con el modo de alto contraste. El título exacto depende del nombre que use Copilot y del estado del trabajo.
2. Espera unos minutos hasta que el agente indique que ha terminado de configurar el entorno y ha empezado a trabajar.
3. En el diálogo **Steer active session while Copilot is working**, escribe:

   ```plaintext
   While we are working on a high contrast mode, let's also add a light mode. There should be a switch for this mode as well where users can select their desired display mode.
   ```

4. Pulsa <kbd>Enter</kbd> para enviar el prompt. Copilot confirmará la petición y la añadirá al flujo de trabajo.

![Sesión de accesibilidad en el panel de agentes](../../../_images/ex6-accessibility-session.png)

![Tarea del agente en la nube en la página de agentes, con el diálogo para guiar la sesión activa resaltado](../../../_images/ex6-steer-cloud-agent-task.png)

El agente incorporará la nueva petición después de terminar el paso en curso.

## Resumen y siguientes pasos

Has usado la página de agentes para supervisar las tareas y orientar una sesión en curso. A continuación, [iterarás sobre las solicitudes de incorporación de cambios][next-lesson] creadas por Copilot.

## Recursos

- [Página de agentes de Copilot][agents-page]
- [Acerca de los agentes personalizados][custom-agents]

[previous-lesson]: ../3-custom-agents/
[next-lesson]: ../5-iterating/
[agents-page]: https://github.blog/changelog/2025-07-03-agents-page-for-copilot-coding-agent-in-public-preview
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
