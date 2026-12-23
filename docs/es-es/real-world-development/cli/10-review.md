---
title: "Lección 10 - Repaso y pasos siguientes"
description: "Repasa el flujo de trabajo con Copilot CLI, las dos solicitudes de incorporación de cambios, las personalizaciones reutilizables y otros recursos."
authors:
  - geektrainer
lastUpdated: 2026-09-29
---

Has utilizado GitHub Copilot CLI a lo largo de un flujo de trabajo continuo con Tailspin Toys. Has preparado un Codespace, instalado Copilot CLI, explorado el proyecto y encontrado la incidencia de filtrado; añadido valoraciones por estrellas y combinado manualmente tu primera solicitud de incorporación de cambios; planificado el filtrado en modo Plan, implementado con Autopilot y revisado en modo Interactive; personalizado instrucciones y la habilidad `quality-checks`; añadido Playwright MCP; creado un agente QA, y revisado el cambio completo antes de autorizar Agent Merge. También has explorado comandos de barra para el contexto, los modelos, el uso compartido y la delegación a la nube.

## Qué has entregado

El taller incluye dos hitos de PR, cada uno en su propia rama creada desde `main` actualizado:

1. **Valoraciones por estrellas:** mostrar el valor existente de `starRating` y un estado explícito para los juegos sin valorar.
2. **Filtrado y flujo de calidad:** implementar el filtrado, actualizar las instrucciones y aplicarlas a la funcionalidad, personalizar el informe de `quality-checks`, crear un perfil QA e incluir las pruebas asociadas.

Desde la planificación del filtrado hasta la creación de su PR, has utilizado la misma conversación y rama para simplificar el taller.

## Diferentes tipos de verificación

Has comprobado el código mediante pruebas automáticas, una inspección en el navegador y la exploración del navegador por parte de Copilot con MCP. La habilidad `quality-checks` ejecutó las pruebas unitarias, el lint y la comprobación de tipos. QA reunió esos resultados con la revisión de requisitos y cobertura. Las pruebas nuevas deben cubrir lagunas reales; es correcto que una ejecución de QA no necesite añadir pruebas. Revisa el código y las pruebas y vuelve a generar las evidencias afectadas si se producen cambios.

## Prácticas recomendadas

El contexto y las herramientas que proporcionas influyen en el trabajo de Copilot. En este taller has actualizado instrucciones, personalizado una habilidad, creado un perfil QA y configurado un servidor MCP. Reutiliza y adapta estas personalizaciones a las necesidades del equipo. Las instrucciones definen estándares; las habilidades, tareas repetibles; los agentes personalizados, roles especializados, y los servidores MCP, conexiones a herramientas externas. Revisa los cambios y resultados de las herramientas, no solo el resumen del agente.

Elige el **modo y el modelo** adecuados para cada tarea. Usa **Plan** para definir un enfoque antes de implementarlo, **Interactive** para mantener el control de cambios concretos y **Autopilot** para tareas bien acotadas. Elige un modelo rápido para ediciones rutinarias y otro más capaz para tareas complejas.

El contexto sigue siendo tan importante como la infraestructura. Explicar claramente *qué* quieres crear, *por qué* y *cómo* influye de forma importante en el resultado.

## Más opciones para explorar

- `/review` para pedir al agente de revisión que analice los cambios.
- `/rubber-duck` para explicar un problema y obtener otra perspectiva.
- `/fleet` para coordinar tareas independientes en paralelo.
- `/worktree` para aislar una tarea distinta.
- `/delegate` para enviar una tarea al agente de Copilot en la nube.

## Próximos pasos

La mejor forma de mejorar con una herramienta es seguir utilizándola: para código de producción, proyectos personales o esa pequeña aplicación que llevas años queriendo crear. Comparte lo aprendido con tu equipo y consulta la documentación.

Para ampliar Tailspin Toys desde el terminal, continúa con la serie opcional [Foundry Backer Concierge][foundry]. También puedes comparar otros entornos en los talleres de [VS Code][vscode], la [aplicación GitHub Copilot][app] o el [agente de Copilot en la nube][cloud].

## Recursos

- [Acerca de GitHub Copilot CLI][about-cli]
- [Referencia de comandos de Copilot CLI][cli-reference]
- [Personalizar Copilot CLI][customize-cli]
- [Gestionar solicitudes de incorporación de cambios con Copilot CLI][manage-prs]

[previous-lesson]: ../9-cli-power-tools/
[foundry]: ../8-foundry-agent/
[vscode]: ../../vscode/
[app]: ../../app/
[cloud]: ../../cloud/
[about-cli]: https://docs.github.com/copilot/concepts/agents/about-copilot-cli
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
[customize-cli]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot
[manage-prs]: https://docs.github.com/copilot/how-tos/copilot-cli/use-copilot-cli/manage-pull-requests
