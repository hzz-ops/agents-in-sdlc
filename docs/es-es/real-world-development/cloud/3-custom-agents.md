---
title: "Ejercicio 3 - Agentes personalizados"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

## ¿Qué son los agentes personalizados?

Los [agentes personalizados][custom-agents] son asistentes de IA especializados en tareas o ámbitos concretos del desarrollo. Se definen mediante archivos Markdown en `.github/agents` o globalmente en `~/.copilot/agents`. El frontmatter YAML debe incluir `name` y `description`; el resto del archivo describe el comportamiento, la experiencia y las instrucciones del agente.

Los agentes personalizados y las [habilidades de agente][agent-skills] se definen principalmente con Markdown, pero cumplen funciones distintas: el agente es quien realiza el trabajo y las habilidades son herramientas que puede utilizar. Cada agente tiene su propia ventana de contexto y puede coordinar habilidades e incluso otros agentes. En este taller, el agente de accesibilidad revisará y actualizará el sitio según las pautas de accesibilidad; para ello, podría recurrir a habilidades que gestionen solicitudes de incorporación de cambios o ejecuten pruebas.

> [!NOTE]
> No hay una única forma correcta de crear un agente. Pruébalo e itera para encontrar lo que funciona en tu entorno.

## Escenario

Tailspin Toys quiere que su plataforma de financiación colectiva sea accesible para todas las personas, independientemente de sus capacidades visuales o preferencias. Los comentarios de usuarios indican que algunas personas tienen dificultades para leer el tema oscuro por el bajo contraste entre el texto y el fondo. El equipo de diseño solicita un modo de alto contraste que se pueda activar y desactivar.

La accesibilidad es importante y el equipo quiere implementar esta funcionalidad rápidamente. Utilizarás un agente personalizado para generar el código.

## Revisa el agente personalizado de accesibilidad

El proyecto ya incluye un agente personalizado de accesibilidad. Vuelve al Codespace y abre `.github/agents/accessibility.md`. Revisa el frontmatter YAML con los campos `name` y `description`.

> [!CAUTION]
> Los campos `name` y `description` del frontmatter son obligatorios.

Después, revisa las secciones siguientes, que describen:

- las responsabilidades principales al generar código para un sitio accesible.
- las prácticas recomendadas de accesibilidad.
- ejemplos de HTML, CSS y JavaScript.
- errores y problemas habituales.

## Crea y asigna una incidencia

1. Abre el repositorio en GitHub y selecciona **Issues**.
2. Selecciona **New issue** para abrir el formulario de incidencia y, después, **Blank issue**.
3. Usa el título `Add high contrast mode to website`.
4. En la descripción, solicita un modo de alto contraste con un control para activarlo y que guarde la preferencia en el almacenamiento local del navegador.
5. Selecciona **Create** y, en el panel lateral, **Assign to Copilot**.
6. Selecciona **Accessibility agent** en la lista de agentes personalizados.

![Diálogo de asignación del agente en la nube con el agente de accesibilidad seleccionado](../../../_images/ex5-select-custom-agent.png)

7. Selecciona **Assign**. Copilot empezará a trabajar en segundo plano.

## Resumen y siguientes pasos

Has explorado los agentes personalizados de GitHub Copilot, asistentes especializados en tareas y ámbitos concretos. Permiten codificar la experiencia y los estándares del equipo en agentes reutilizables. Has revisado cómo se definen y has asignado una tarea al agente personalizado.

Mientras Copilot implementa el modo de alto contraste, puedes [supervisar y guiar su sesión][next-lesson] desde el panel de agentes.

## Recursos

- [Acerca de los agentes personalizados][custom-agents]
- [Preparar los agentes personalizados para una organización][org-custom-agents]
- [Preparar los agentes personalizados para una empresa][enterprise-custom-agents]

[previous-lesson]: ../2-cloud-agent/
[next-lesson]: ../4-managing-agents/
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[agent-skills]: https://docs.github.com/copilot/concepts/agents/about-agent-skills
[org-custom-agents]: https://docs.github.com/copilot/how-tos/administer-copilot/manage-for-organization/prepare-for-custom-agents
[enterprise-custom-agents]: https://docs.github.com/copilot/how-tos/administer-copilot/manage-for-enterprise/manage-agents/prepare-for-custom-agents
