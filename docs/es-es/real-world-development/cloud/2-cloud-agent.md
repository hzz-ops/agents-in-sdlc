---
title: "Ejercicio 2 - Agente de GitHub Copilot en la nube"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← Lección anterior: Instrucciones personalizadas][previous-lesson] |
|:--|

Es probable que casi todas las organizaciones tengan problemas de deuda técnica: incidencias de seguridad sin resolver, código heredado que necesita actualizaciones o funcionalidades que siguen pendientes porque no ha habido tiempo para implementarlas. El agente de GitHub Copilot en la nube está diseñado para tareas como actualizar código y añadir funcionalidades de manera autónoma. Cuando termina, crea un borrador de solicitud de incorporación de cambios (PR) para que una persona revise el resultado. Así puedes delegar tareas tediosas, acelerar el desarrollo y centrarte en cuestiones de mayor alcance.

En este ejercicio explorarás cómo personalizar el entorno de generación de código, realizar las operaciones de forma segura, definir incidencias con un alcance claro y asignar trabajo a Copilot.

## Escenario

Tailspin Toys tiene deuda técnica. Los contratistas que crearon la primera versión del sitio dejaron la documentación en mal estado: prácticamente no hay. Como primer paso, el equipo quiere añadir comentarios TSDoc a todas las funciones exportadas de la aplicación.

Además, el equipo de diseño quiere mejorar la búsqueda de juegos. Quiere mostrar otros juegos de la misma categoría en cada página de detalles para que las personas puedan seguir explorando. No necesita una implementación pulida todavía; quiere una versión que permita hacer pruebas de aceptación de la experiencia. Aunque esto bloquea su trabajo, hay incidencias de mayor prioridad.

Son ejemplos de tareas que pueden quedar relegadas. Puedes asignarlas al agente de Copilot en la nube para que trabaje de forma asíncrona mientras te ocupas de otras tareas y, después, revisar el resultado.

## Acerca del agente de Copilot en la nube

El [agente de GitHub Copilot en la nube][copilot-agents] puede realizar tareas en segundo plano de forma parecida a un desarrollador. Puedes asignarle una incidencia de GitHub; entonces creará una PR en borrador para registrar el progreso, preparará un entorno y empezará a trabajar. Puedes consultar la sesión mientras trabaja o después de que termine. Cuando la solución esté lista para revisarla, te mencionará en la PR.

## Define instrucciones con un alcance claro

GitHub Copilot no sustituye la reflexión ni evita la complejidad del trabajo de desarrollo. Define cuidadosamente el alcance de las tareas para el agente y trátalo como un compañero de programación con IA: trabaja por etapas, aprende, experimenta y adapta el enfoque. Los fundamentos del desarrollo de software no cambian al añadir IA generativa. Consulta las [prácticas recomendadas para definir el alcance del trabajo del agente][cloud-agent-best-practices].

## Instrucciones personalizadas del repositorio

Antes de asignar trabajo, inspecciona los archivos de instrucciones que ya existen:

- `.github/copilot-instructions.md`: revisa **Code standards**, incluidas las convenciones de TypeScript y los comentarios TSDoc.
- `.github/instructions/unit-tests.instructions.md`: observa `applyTo`, que aplica las instrucciones a `**/*.test.ts`.

Las instrucciones afectan al trabajo del agente; más adelante podrás comprobar su efecto en las PR.

## Prepara el entorno de desarrollo

El agente utiliza GitHub Actions y puede ejecutar el flujo de trabajo especial `.github/workflows/copilot-setup-steps.yml` antes de empezar. En el repositorio del taller, la configuración proporciona Node.js, dependencias, navegadores de Playwright y una base de datos SQLite migrada y precargada.

El archivo de configuración del taller contiene este flujo de trabajo, preparado de antemano para facilitar los ejercicios y ofrecer una oportunidad de aprendizaje:

```yaml
name: "Copilot Setup Steps"

# Permite probar los pasos de configuración desde la pestaña "Actions" del repositorio.
on: workflow_dispatch

env:
  ASTRO_TELEMETRY_DISABLED: "1"

jobs:
  copilot-setup-steps:
    runs-on: ubuntu-latest
    # Configura los permisos mínimos necesarios para estos pasos. Copilot obtiene su propio token para sus operaciones.
    permissions:
      # Para clonar el repositorio durante la configuración (por ejemplo, para instalar dependencias), se necesita contents: read. Si no se clona el repositorio en estos pasos, Copilot lo hará automáticamente al terminar.
      contents: read
    steps:
      - name: Checkout code
        uses: actions/checkout@v5

      # Configuración de la aplicación Astro y Node.js.
      - name: Set up Node.js
        uses: actions/setup-node@v6
        with:
          node-version: "lts/*"
          cache: "npm"
          cache-dependency-path: "./package-lock.json"

      - name: Install JavaScript dependencies
        run: npm ci

      - name: Install Playwright browsers
        run: npx playwright install --with-deps chromium

      # Migra y precarga la base de datos SQLite local para la compilación y las pruebas.
      - name: Set up the database
        run: npm run db:setup
```

El archivo se parece a cualquier otro flujo de trabajo de GitHub, pero tiene algunos aspectos importantes:

- Tiene un único trabajo llamado `copilot-setup-steps`, que se ejecuta en GitHub Actions antes de que Copilot empiece a trabajar en la solicitud de incorporación de cambios.
- El activador `workflow_dispatch` permite ejecutarlo manualmente desde la pestaña **Actions** del repositorio. Así puedes probarlo sin esperar a que Copilot lo ejecute.

El trabajo asignado a Copilot se ejecuta en GitHub Actions, dentro de un entorno efímero independiente. El agente solo tiene acceso de lectura al repositorio y acceso de escritura a su propia rama. Los flujos de trabajo de Actions requieren la aprobación de una persona antes de ejecutarse. El acceso a recursos externos, incluidos los servidores MCP, está limitado de forma predeterminada.

## Añade documentación

La documentación desactualizada o inexistente genera deuda técnica. Copilot puede crearla en segundo plano, por lo que este es un buen ejemplo de tarea para delegar.

1. Abre el repositorio en github.com en una pestaña nueva.
2. Selecciona **Issues** y, después, **New issue**.
3. Selecciona **Blank issue**.
4. Establece el título `Code lacks documentation`.
5. En la descripción, introduce:

   ```plaintext
   Our organization has a requirement that functions and methods include TSDoc doc comments where helpful. Unfortunately, recent updates haven't followed this standard. We need to update the existing code to ensure doc comments are included where they clarify behavior.
   ```

6. Selecciona **Create** para crear la incidencia.
7. En el panel lateral, selecciona **Assign to Copilot** para abrir el diálogo de asignación.

   ![Asignación de Copilot a una incidencia](../../../_images/shared-assign-copilot.png)

8. Selecciona **Assign**.
9. Selecciona la pestaña **Pull Requests** y abre la PR recién creada, cuyo título será parecido a `[WIP]: Code lacks documentation`. Si aún no aparece, espera un momento y actualiza la página.
10. Espera a que Copilot cree una lista de tareas. Puede tardar varios minutos mientras configura el entorno (con el flujo de trabajo descrito anteriormente), analiza el proyecto y determina el enfoque.

   ![Detalles de asignación de Copilot](../../../_images/ex4-assign-copilot-details.png)

11. Revisa la lista de tareas y las operaciones que realizará Copilot.
12. Desplázate por la cronología de la PR y busca una actualización que indique que Copilot ha empezado a trabajar en la incidencia.
13. Selecciona **View session** para abrir la sesión.

   ![Vista de la sesión de Copilot](../../../_images/ex4-view-session.png)

> [!CAUTION]
> Es posible que debas actualizar la ventana para ver el indicador actualizado.

14. Recorre la sesión en directo y observa cómo Copilot explora el código, analiza el estado del proyecto, se detiene a planificar y crea código.

## Añade una sección de juegos relacionados a la página de detalles del juego

Mientras el agente trabaja, puedes ocuparte de otra tarea. Una de las ventajas del agente en la nube es que permite dividir el trabajo. Aunque añadir una sección de juegos relacionados quizá no lleve mucho tiempo, puedes dedicar ese tiempo a otras tareas y delegárselo a Copilot. Para ello, crea una incidencia:

1. Vuelve al repositorio en GitHub.com.
2. Selecciona **Issues** y, después, **New issue**.
3. Selecciona **Blank issue**.
4. Usa el título `Show related games on the game details page`.
5. Introduce esta descripción:

```markdown
We want to help people discover more games by showing related games on each game's details page. The design team wants to explore the UX and do some acceptance testing. Our requirements are:

- Add a data-access helper in `src/lib/` that returns other games in the same category as a given game, excluding that game
- Show a "Related games" section on the game details page that uses the helper
- Handle the case where a game has no related games
- There should be unit tests created for the new helper
- Before creating the PR, ensure all tests pass
```

6. Selecciona **Create**.
7. En el panel lateral, selecciona **Assign to Copilot** para abrir el diálogo de asignación.

   ![Asignación de Copilot a una incidencia](../../../_images/shared-assign-copilot.png)

8. Selecciona **Assign**.

Poco después, verás el emoji de ojos 👀 en el primer comentario de la incidencia: indica que Copilot está trabajando en ella. No hace falta supervisar continuamente al agente; como un desarrollador, trabajará en segundo plano y podrás revisar el resultado cuando termine. Ahora puedes continuar con la creación y el uso de agentes personalizados.

![Copilot utiliza el emoji de ojos para indicar que está trabajando en la incidencia](../../../_images/ex4-issue-eyes-emoji.png)

## Resumen y siguientes pasos

Has explorado el agente de GitHub Copilot en la nube, preparado su entorno y asignado incidencias para resolver deuda técnica y crear una funcionalidad. El agente puede ocuparse de estas tareas de forma asíncrona; también has revisado las instrucciones del proyecto.

El agente puede utilizar [servidores MCP][cloud-agent-mcp] y las instrucciones personalizadas que has explorado en ejercicios anteriores.

En el siguiente ejercicio, [revisarás y utilizarás agentes personalizados][next-lesson].

## Recursos

- [Acerca del agente de Copilot en la nube][copilot-agents]
- [Asignar incidencias de GitHub a Copilot][assign-issue]
- [Prácticas recomendadas para configurar el entorno del agente][cloud-agent-best-practices]

| [Siguiente lección: Agentes personalizados →][next-lesson] |
|--:|

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-custom-agents/
[cloud-agent-mcp]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/extend-cloud-agent-with-mcp
[copilot-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[assign-issue]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
[cloud-agent-best-practices]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[setup-workflow]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[github-actions]: https://docs.github.com/actions
