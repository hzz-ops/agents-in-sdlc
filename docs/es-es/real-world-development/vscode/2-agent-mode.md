---
title: "Ejercicio 2 - Añadir funcionalidades con el modo de agente de Copilot"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

Incluso los cambios sencillos de una aplicación suelen requerir modificar varios archivos y ejecutar tareas como las pruebas. Un desarrollador localiza los archivos necesarios, realiza los cambios y ejecuta las pruebas; después depura errores, descubre qué archivo falta y vuelve a modificar el proyecto. El proceso puede continuar así varias veces.

El modo de agente de Copilot ayuda con este trabajo. Puede explorar la estructura del proyecto, realizar los cambios necesarios, ejecutar tareas como las pruebas y corregir automáticamente los errores que detecte. En este ejercicio lo utilizarás para añadir una funcionalidad.

> [!NOTE]
> Aunque los nombres sean parecidos, el modo de agente y el agente en la nube ofrecen experiencias distintas. El modo de agente trabaja en tu IDE para permitir ciclos rápidos de comentarios e interacción. El agente en la nube trabaja de forma asíncrona como un compañero del equipo y se comunica contigo mediante incidencias y solicitudes de incorporación de cambios.

En este ejercicio aprenderás cómo:

- el modo de agente de Copilot explora el proyecto, identifica los archivos relevantes y coordina cambios.
- el modo de agente implementa funcionalidades en la interfaz y la capa de datos.
- revisar los cambios y las pruebas antes de combinar el código en el repositorio.

## Escenario

A medida que crece la lista de juegos, quieres permitir que los usuarios filtren por categoría y editorial. En el ejercicio anterior añadiste un ayudante de editoriales; ahora completarás con Copilot el resto del trabajo en la capa de datos, la interfaz y las pruebas.

## Ejecuta el sitio web Tailspin Toys

Antes de cambiar nada, explora el sitio para conocer su funcionalidad actual. Es una plataforma de financiación colectiva de juegos de mesa con temática de desarrollo. Permite mostrar listas de juegos y sus detalles. El sitio es una única aplicación Astro que genera páginas HTML estáticas durante la compilación. Las páginas consultan directamente una base de datos SQLite local mediante Drizzle ORM; no hay una API de backend independiente ni un framework de interfaz en el cliente. Los ayudantes de acceso a datos reutilizables están en `src/lib/`, y la interactividad se implementa con scripts `<script>` de Astro pequeños y acotados que utilizan las API estándar del DOM.

### Inicia el sitio

La tarea `npm run dev` inicia el único servidor de desarrollo de Astro.

1. Vuelve a tu Codespace. Después del ejercicio anterior, deberías estar en `main`.
2. Abre un terminal con <kbd>Control</kbd>+<kbd>\`</kbd> (Mac) o <kbd>Ctrl</kbd>+<kbd>\`</kbd> (Windows/Linux).
3. Actualiza `main` y crea una rama para el filtrado:

   ```bash
   git checkout main
   git pull
   git checkout -b filtering-vscode
   ```

4. Inicia el sitio:

   ```bash
   npm run dev
   ```

   Cuando el servidor de Astro esté listo, aparecerá una dirección parecida a `http://localhost:4321`.

> [!NOTE]
> Si aparece un cuadro que te pregunta si quieres abrir el navegador en `http://localhost:4321`, ciérralo seleccionando **x**.

5. Mantén pulsada la tecla <kbd>Command</kbd> (Mac) o <kbd>Ctrl</kbd> (Windows/Linux) y selecciona `http://localhost:4321` en el terminal para abrir el sitio.

> [!NOTE]
> En Codespaces, al seleccionar el enlace localhost del terminal se redirige a una dirección privada como `https://<your-codespace-name>-4321.app.github.dev/`. Es un túnel privado al servidor web que se ejecuta en el Codespace.

### Explora el sitio

Entre sus funciones principales:

- **Página de inicio**: muestra juegos de mesa con sus títulos, imágenes y descripciones.
- **Página de detalles del juego**: al seleccionar un juego, muestra más información, como el título, la descripción, la editorial y la categoría.

## Explora el backlog con Copilot

> [!TIP]
> **Abre Copilot Chat**
>
> Vuelve al Codespace, abre Copilot Chat y selecciona **New Chat** para iniciar una conversación nueva. El modo y el modelo varían según el ejercicio; las instrucciones de cada paso indicarán cuál debes usar.

La primera versión del sitio funciona, pero queremos añadir capacidades. El repositorio de plantilla incluye una lista de incidencias. Pide a GitHub Copilot que te muestre esos elementos:

1. En el selector de agentes de Chat, selecciona **Agent**. El agente planifica e implementa cambios en varios archivos, ejecuta comandos del terminal y utiliza herramientas.

   ![Selector de agentes en la vista Chat](../../../_images/shared-chat-mode-selector.png)

2. Selecciona **Claude Sonnet 4.5** en la lista de modelos disponibles.

> [!CAUTION]
> Los autores del taller no expresan una preferencia por un modelo concreto. Durante su desarrollo se utilizó Claude Sonnet 4.5 con la esperanza de que las sugerencias fueran relativamente coherentes y ofrecieran una experiencia adecuada. Como los modelos de lenguaje son probabilísticos, es normal que las sugerencias varíen.

> [!NOTE]
> Copilot puede utilizar un comando MCP diferente, pero debería poder completar la tarea.

3. Envía este prompt:

   ```plaintext
   Please show me the backlog of items from my GitHub repository. Help me prioritize them based on those which will be most useful to the user.
   ```

4. Selecciona **Continue** para permitir que Copilot enumere las incidencias.
5. Revisa la lista generada.

Copilot también habrá priorizado los elementos según lo que considera más útil para los usuarios.

## Revisa los archivos de instrucciones

Antes de pedir al agente que genere código, revisa el archivo de [instrucciones de interfaz][ui-instructions]. Proporciona a Copilot contexto sobre cómo añadir funcionalidades al sitio.

1. En el Codespace, abre `.github/instructions/ui.instructions.md`.
2. Revisa las directrices, entre ellas:
   - una descripción de la arquitectura.
   - principios de diseño de componentes, capacidad de prueba y accesibilidad.
   - enlaces a archivos de instrucciones para Astro, Tailwind CSS y Drizzle.

> [!TIP]
> Los archivos de instrucciones permiten enlazar otros archivos de instrucciones y archivos del proyecto. Las rutas son relativas a la ubicación del propio archivo. Así puedes reutilizar directrices, dividir conjuntos complejos en partes más pequeñas y proporcionar ejemplos y plantillas.

## Implementa el filtrado

La funcionalidad necesita al menos tres cambios:

- añadir o ajustar la lógica restante de filtrado en la capa de datos (`src/lib/`).
- añadir o actualizar las pruebas del comportamiento de filtrado.
- actualizar la página de listado de juegos con la interfaz de filtrado.

Las pruebas deben ejecutarse y superarse antes de combinar los cambios.

1. Continúa en la conversación actual o selecciona **New Chat**.
2. Selecciona **Add Context**, **Instructions** y **ui** para incluir el archivo de instrucciones.

   ![Ejemplo de selección del archivo de instrucciones de interfaz](../../../_images/ex3-select-instructions-file.png)

3. En el selector de agentes de Chat, confirma que está seleccionado **Agent**.
4. Confirma que el modelo seleccionado es **Claude Sonnet 4.5**.
5. Pide a Copilot que implemente la funcionalidad según la incidencia relacionada del backlog:

   ```plaintext
   Please update the site to include filtering by publisher and category based on the requirements from the related GitHub issue in the backlog. A publishers helper already exists from the previous exercise, so preserve and refine that work as needed while completing the remaining data-layer, UI, and tests. Ensure all tests are passing before completion. The server is already running, so you do not need to start it up.
   ```

6. Observa cómo Copilot explora el proyecto, localiza los archivos de acceso a datos, la interfaz y las pruebas, modifica los archivos y ejecuta las pruebas.

   ![Copilot explora los archivos del proyecto](../../../_images/ex3-agent-mode-explores.png)

> [!NOTE]
> Copilot puede tardar varios minutos en explorar, editar y ejecutar pruebas. Mientras trabaja, pueden aparecer **Keep** y **Undo** en el editor. No tienes que seleccionarlos mientras Copilot trabaja; cuando termine, podrás aceptar o descartar los cambios.

7. Cuando Copilot lo solicite, selecciona **Continue** para ejecutar las pruebas.

   ![Diálogo de Copilot Chat que solicita confirmación para ejecutar pruebas](../../../_images/ex3-agent-mode-run-tests.png)

8. Es normal que haya pausas o que fallen algunas pruebas durante el proceso. Copilot itera entre la generación de código y las pruebas hasta terminar y dejar de detectar errores.
9. Inspecciona el código generado por si hubiera problemas.

   ![Sesión completa de Copilot Chat en modo de agente con los cambios propuestos](../../../_images/ex3-agent-mode-proposed-changes.png)

> [!CAUTION]
> Revisa siempre el código generado por Copilot o por cualquier otra herramienta de IA.

10. Vuelve al navegador con el sitio en ejecución y explora la nueva funcionalidad.
11. Cuando hayas confirmado que funciona y revisado el código, selecciona **Keep** en Copilot Chat.

## Resumen y siguientes pasos

Has utilizado el modo de agente de GitHub Copilot para añadir capacidades al sitio Tailspin Toys. Has aprendido cómo puede implementar funcionalidades en la interfaz y la capa de datos, explorar el proyecto e identificar archivos relevantes, coordinar cambios y ejecutar pruebas. También has revisado los cambios antes de combinarlos.

A continuación, [probarás la funcionalidad con el servidor MCP de Playwright][next-lesson] y abrirás una solicitud de incorporación de cambios.

### Ejercicio extra: implementa paginación

A medida que crezca la lista de juegos, puede que haga falta paginación. Utiliza lo aprendido y pide a Copilot que la implemente. Considera estas cuestiones:

- seguir las prácticas recomendadas y utilizar los archivos de instrucciones existentes.
- decidir si el usuario puede seleccionar el tamaño de página o si debe ser fijo.
- proporcionar a Copilot la orientación necesaria en el prompt.
- iterar con Copilot, solicitando cambios y aportando contexto; es una práctica normal.

## Recursos

- [Modos Ask, Edit y Agent de Copilot: para qué sirven y cuándo utilizarlos][choose-mode]
- [Modo de agente en VS Code][vs-code-agent-mode]

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-mcp/
[ui-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md
[choose-mode]: https://github.blog/ai-and-ml/github-copilot/copilot-ask-edit-and-agent-modes-what-they-do-and-when-to-use-them/
[vs-code-agent-mode]: https://code.visualstudio.com/docs/copilot/chat/chat-agent-mode
