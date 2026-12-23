---
title: "Ejercicio 5: Iterar sobre el trabajo de GitHub Copilot"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← Lección anterior: Supervisar y gestionar agentes][previous-lesson] |
|:--|

Durante este taller has pedido a Copilot que documente el código, añada juegos relacionados y mejore la accesibilidad con modos de alto contraste y claro. Ahora revisarás los cambios y, si hace falta, pedirás ajustes antes de integrar el trabajo.

## Revisión del trabajo

### Escenario

Las prácticas de diseño de software y DevOps siguen siendo importantes al utilizar IA generativa. Revisa el código generado y sigue el proceso habitual antes de activar la revisión del resto del equipo.

## Seguridad y agente de Copilot en la nube

El agente trabaja de forma asíncrona y sin supervisión directa. Para proteger el repositorio:

- Copilot tiene acceso de lectura al repositorio y acceso de escritura solo a su propia rama.
- El agente trabaja en un entorno efímero independiente de GitHub Actions.
- Una persona debe aprobar los flujos de trabajo de GitHub Actions antes de ejecutarlos.
- El acceso a recursos externos, incluidos los servidores MCP, está limitado de forma predeterminada.

El agente realiza estas tareas dentro de GitHub Actions y en un entorno efímero. Por este motivo, los flujos de trabajo deben aprobarse manualmente antes de ejecutarse. En las PR verás si hay comprobaciones pendientes de aprobación; revisa primero los cambios propuestos y, cuando estés conforme, aprueba y ejecuta los flujos.

## Revisa la documentación generada

Empieza por la primera solicitud de incorporación de cambios (PR), creada para añadir documentación al código:

> [!NOTE]
> Es posible que la PR muestre una advertencia de que GitHub Copilot está bloqueado por un cortafuegos. Es normal: el acceso a recursos externos está limitado de forma predeterminada, incluidas las llamadas a servidores MCP.

1. Abre tu repositorio en github.com en una pestaña nueva del navegador.
2. Selecciona **Pull Requests** para abrir la lista de solicitudes.
3. Abre la solicitud creada por Copilot. Su título puede ser **Add missing documentation** o algo más descriptivo.
4. Si Copilot aún está trabajando, la PR incluirá la marca **[WIP]**. Espera a que termine; el trabajo puede tardar unos minutos. Aprovecha para tomar un descanso o repasar lo aprendido.
5. Cuando la PR esté lista, selecciona **Files changed** y revisa las modificaciones.

   ![Pestaña Files changed](../../../_images/shared-pr-files-changed.png)

6. Examina el código actualizado, incluidos los comentarios TSDoc y la documentación añadida. Los cambios concretos pueden variar. Comprueba también las convenciones de TypeScript y los encabezados de los comentarios: provienen de los archivos de instrucciones personalizados que revisaste al principio del Ejercicio 2.
7. Cuando hayas revisado los cambios, vuelve a la pestaña **Conversation** y desplázate hacia abajo.
8. Comprueba si hay flujos de trabajo a la espera de aprobación. Si los hay, selecciona **Approve and run workflows**.

   ![Botón Approve and run workflows](../../../_images/shared-approve-workflows.png)

9. Comprueba que los flujos aparezcan en la sección de comprobaciones de la PR. Si todo va bien, las comprobaciones del proyecto de Astro se completarán correctamente; puede tardar varios minutos.

## Solicita cambios a GitHub Copilot

La colaboración con Copilot no termina al crear la PR. Puedes mencionar a Copilot en los comentarios de la conversación o en comentarios en línea sobre el código. Copilot verá esos comentarios e iniciará otra sesión para atender la petición. Como las respuestas de IA no son deterministas, no hay una frase única que garantice un resultado concreto. Puedes pedir, por ejemplo, que:

- añada encabezados breves al principio de los archivos de código.
- añada comentarios TSDoc a archivos TypeScript y Astro.
- cree un README que describa la estructura de la aplicación Astro.

1. Añade un comentario que solicite un cambio en la documentación generada y menciona a **@copilot**, como mencionarías a cualquier integrante del equipo. Puedes elegir una de las ideas anteriores o proponer otra mejora.
2. Selecciona **View Session** para observar cómo Copilot inicia una nueva sesión y trabaja en los cambios. Si quieres volver a la PR, selecciona **Back to pull request**.

   ![Volver a la solicitud de incorporación de cambios](../../../_images/ex7-back-to-pr.png)

3. Cuando Copilot termine, aparecerá un nuevo commit en la PR. Selecciona **Files changed** para revisar sus cambios.
4. Sigue iterando hasta que estés conforme. Después, puedes marcar la PR como lista para revisión y combinarla.

## Revisa la funcionalidad de juegos relacionados

1. Vuelve a tu repositorio en GitHub.com.
2. Selecciona **Pull Requests**.
3. Abre la PR que tenga un título como **Show related games on the game details page**.
4. Selecciona **Files changed** para revisar el código generado.
5. Cuando hayas terminado la revisión, vuelve a **Conversation** y desplázate hacia abajo.
6. Si hay flujos de trabajo a la espera de aprobación, selecciona **Approve and run workflows**.

   ![Botón Approve and run workflows](../../../_images/shared-approve-workflows.png)

7. Comprueba que los flujos estén en cola en la sección de comprobaciones de la PR y espera a que finalicen correctamente.
8. **Opcional:** puedes cambiar a esta rama en el Codespace para probar manualmente la funcionalidad. Abre el terminal y ejecuta estos comandos; sustituye `<branch-name>` por el nombre de la rama creada por Copilot (por ejemplo, `copilot/fix-8`):

   ```bash
   git fetch origin
   git checkout <branch-name>
   ```

¡Copilot ha creado la funcionalidad de juegos relacionados! Puedes seguir iterando para solicitar ajustes; por ejemplo, cambiar cuántos juegos se muestran o añadir encabezados y comentarios TSDoc. Recuerda que esta tarea se asignó antes de actualizar las instrucciones personalizadas, así que podrías tener que pedir estos cambios en un nuevo comentario de la pestaña **Conversation**. Copilot verá la solicitud e iniciará otra sesión.

## Revisa las funciones de accesibilidad

Por último, revisa la PR de accesibilidad. Debe incluir tanto el modo de alto contraste asignado en el Ejercicio 3 como el modo claro solicitado en el Ejercicio 4.

1. Vuelve al repositorio en GitHub.com y selecciona **Pull Requests**.
2. Abre la PR que tenga un título parecido a **Add high contrast mode to website**. Si Copilot todavía trabaja en ella, aparecerá la marca **[WIP]**; espera unos minutos a que termine.
3. Selecciona **Files changed** y revisa la implementación. Presta atención a:
   - los controles para cambiar de modo.
   - el uso del almacenamiento local para conservar las preferencias.
   - los cambios de CSS para los modos de alto contraste y claro.
   - los atributos de accesibilidad, como las etiquetas ARIA y la navegación con teclado.
   - el JavaScript o TypeScript que controla el cambio de modo.
4. Cuando hayas revisado los cambios, vuelve a **Conversation** y desplázate hacia abajo.
5. Si hay flujos de trabajo a la espera de aprobación, selecciona **Approve and run workflows**.

   ![Botón Approve and run workflows](../../../_images/shared-approve-workflows.png)

6. Comprueba que los flujos se pongan en cola en la sección de comprobaciones de la PR y espera a que las verificaciones del proyecto terminen correctamente.
7. **Opcional:** cambia a la rama de Copilot en el terminal del Codespace para probar manualmente la funcionalidad. Sustituye `<branch-name>` por el nombre de la rama creada por Copilot:

   ```bash
   git fetch origin
   git checkout <branch-name>
   ```

   Después, inicia la aplicación y prueba los controles para los modos de alto contraste y claro en el navegador. Comprueba que funcionen como esperas y que las preferencias se mantengan al volver a cargar la página.

Si detectas problemas de accesibilidad, puedes pedir actualizaciones mencionando a **@copilot** en un comentario.

> [!NOTE]
> El agente puede mostrar una advertencia de bloqueo del cortafuegos. Es normal: el acceso a recursos externos está limitado de forma predeterminada. Puedes [configurar el cortafuegos][agent-firewall] si necesitas ampliar el acceso.

## Ejercicio opcional: sigue delegando

El agente funciona mejor cuando puede ocuparse de elementos reales del backlog mientras tú trabajas en otra cosa. Para practicarlo, crea algunas incidencias y asígnaselas a Copilot. Por ejemplo, puedes crear un formulario de interés en la página de detalles de un juego, implementar paginación en la página de lista de juegos o añadir validación de entradas y gestión de errores en los ayudantes de acceso a datos.

## Resumen

Has completado el recorrido del agente en la nube. En estas lecciones:

- has inspeccionado los archivos de instrucciones personalizadas para comprobar su efecto en el trabajo del agente.
- has asignado incidencias al agente y observado cómo prepara el entorno, planifica y ejecuta tareas de forma asíncrona.
- has creado y utilizado un agente personalizado de accesibilidad para añadir controles de modo de alto contraste y modo claro.
- has usado la página de agentes como centro de control para supervisar y orientar una sesión en curso.
- has revisado e iterado sobre las solicitudes de incorporación de cambios del agente, mencionando a `@copilot` y aprobando flujos de trabajo.

## Revisar y seguir aprendiendo

Si quieres seguir explorando, los otros talleres complementan lo que has practicado:

- [Taller de VS Code](../../vscode/): explora el modo de agente de Copilot Chat y la integración MCP directamente desde el IDE.
- [Taller de CLI](../../cli/): entrega dos cambios revisados desde el terminal con los modos Plan y Autopilot, habilidades de agente, un agente de QA personalizado, MCP de Playwright, Agent Merge y el puente opcional `/delegate` hacia el agente en la nube.

En tus propios repositorios, prueba estas ideas:

- asigna al agente una incidencia de refactorización o cobertura de pruebas.
- crea un agente personalizado para otro ámbito.
- configura `copilot-setup-steps.yml` para otra pila tecnológica.

## Recursos

- [GitHub Copilot][github-copilot]
- [Acerca de los agentes de Copilot][copilot-agents]
- [Asignar incidencias de GitHub a Copilot][assign-issue]
- [Prácticas recomendadas para configurar el entorno del agente][cloud-agent-best-practices]
- [Configurar el cortafuegos del agente][agent-firewall]

[previous-lesson]: ../4-managing-agents/

| [← Lección anterior: Supervisar y gestionar agentes][previous-lesson] |
|:--|

[github-copilot]: https://github.com/features/copilot
[copilot-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[assign-issue]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
[cloud-agent-best-practices]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[agent-firewall]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-firewall
