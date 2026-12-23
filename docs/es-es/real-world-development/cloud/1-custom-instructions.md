---
title: "Ejercicio 1 - Instrucciones personalizadas (agente en la nube)"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

El contexto es esencial al trabajar con IA generativa. Si una tarea debe realizarse de una forma concreta o Copilot necesita información previa, las [instrucciones personalizadas][instruction-files] proporcionan esa orientación para que Copilot entienda qué debe hacer y cómo.

En este ejercicio:

- explorarás cómo llegan a Copilot el contexto del proyecto, las directrices de programación y los estándares de documentación mediante las instrucciones del repositorio y las instrucciones específicas para ciertas rutas.
- añadirás un estándar general al archivo `.github/copilot-instructions.md`.

> [!NOTE]
> A diferencia de los ejercicios de VS Code y CLI, aquí no compararás prompts antes y después. El agente de Copilot en la nube trabaja de forma asíncrona con incidencias de GitHub, por lo que su efecto es más difícil de mostrar en tiempo real. Verás cómo influyen las instrucciones cuando revises las PR del agente.

## Archivos de instrucciones

### Escenario

Tailspin Toys tiene varias directrices de desarrollo: las pruebas unitarias deben cubrir siempre la capa de datos; la interfaz debe tener un tema oscuro y un aspecto moderno; el código debe documentarse con comentarios TSDoc, y cada archivo debe comenzar con un bloque de comentarios que explique su propósito.

Los archivos de instrucciones permiten proporcionar a Copilot la información necesaria para que sus tareas sigan estas prácticas.

### Instrucciones personalizadas

Hay dos tipos de archivos de instrucciones:

- `.github/copilot-instructions.md`: un único archivo que se envía a Copilot en todas las solicitudes del repositorio. Contiene información general como la pila tecnológica, una descripción del proyecto y las prácticas recomendadas.
- `.github/instructions/*.instructions.md`: archivos con directrices para lenguajes, tipos de archivo o tareas concretas.

> [!NOTE]
> En un IDE, los archivos de instrucciones se utilizan para generar código en Copilot Chat, pero no para completar código ni sugerencias de siguiente edición. Copilot Chat, Copilot CLI y el agente de Copilot en la nube pueden utilizar las instrucciones del repositorio y los archivos `*.instructions.md` con frontmatter `applyTo`. Copilot también admite otros formatos, como AGENTS.md y CLAUDE.md.

### Prácticas recomendadas para gestionar archivos de instrucciones

Los ejemplos del proyecto muestran un enfoque práctico:

- Mantén `.github/copilot-instructions.md` centrado en directrices generales del proyecto, como su descripción, estructura y estándares globales de programación.
- Usa `*.instructions.md` para instrucciones específicas de tipos de archivo, como pruebas unitarias, componentes Astro o la capa de datos.
- Escribe en lenguaje natural, con directrices claras y ejemplos de código correcto e incorrecto.

No existe una única forma de crear archivos de instrucciones, igual que no hay una única manera de usar la IA. La experimentación permitirá encontrar el enfoque adecuado para el proyecto.

> [!TIP]
> Los archivos de instrucciones del proyecto incluyen directrices para [actualizaciones de la interfaz][ui-instructions] y [Astro][astro-instructions]. Copilot también puede ayudar a generar estos archivos; la experiencia depende de la interfaz, por ejemplo, **Configure Chat → Generate Agent Instructions** en VS Code o `/init` en Copilot CLI. Para consultar plantillas, explora [Awesome Copilot][awesome-copilot].

## Explora los archivos de instrucciones

Abre los archivos desde la interfaz web de GitHub o desde un Codespace:

1. Abre `.github/copilot-instructions.md` y revisa la descripción del proyecto y las secciones **Agent notes**, **Code standards**, **Scripts** y **Repository Structure**.
2. Explora `.github/instructions`, donde hay instrucciones para Astro, la capa de datos Drizzle, pruebas y otros temas.
3. Abre `.github/instructions/unit-tests.instructions.md` y observa el campo `applyTo`, que determina las rutas afectadas.
4. Revisa las instrucciones específicas de las pruebas unitarias.
5. Abre `.github/instructions/drizzle.instructions.md` y examina los enlaces a otros archivos de instrucciones y ejemplos.

En `.github/instructions/unit-tests.instructions.md`, un patrón como `**/*.test.ts` coincide con todos los archivos de pruebas TypeScript. Las rutas que aparecen en los archivos de instrucciones son relativas a la ubicación del propio archivo, no necesariamente a la raíz del repositorio.

> [!NOTE]
> La sección **Code formatting requirements** documenta los estándares del proyecto, pero aún no exige documentación dentro del código. Añadirás directrices para comentarios TSDoc y encabezados de archivo.

## Añade un estándar para todo el repositorio

El agente leerá las instrucciones de la rama de destino de la incidencia. Por eso, los cambios deben llegar a `main` antes de asignarle una incidencia.

1. En el terminal del Codespace, crea una rama nueva:

   ```bash
   git checkout -b custom-instructions-cloud
   ```

2. Abre `.github/copilot-instructions.md` y busca **Code formatting requirements**, cerca de la línea 27. La sección describe los estándares actuales, pero aún no exige documentación dentro del código.
3. Añade estas líneas Markdown inmediatamente después de los estándares existentes:

   ```markdown
   - Every exported function should have a TSDoc comment describing its purpose, parameters, and return value.
   - Before imports or any code, add a comment block to the file that explains its purpose.
   ```

4. Guarda el archivo.

> [!TIP]
> Como has visto en la lección anterior, las instrucciones del repositorio deben estar en `.github/copilot-instructions.md`; las directrices específicas de lenguajes, tipos de archivo o tareas deben estar en `*.instructions.md`.

## Confirma las instrucciones y publica la rama

Los archivos de instrucciones se gestionan mediante el control de código fuente, igual que los demás recursos del repositorio.

1. Abre un terminal con <kbd>Control</kbd>+<kbd>\`</kbd> (Mac) o <kbd>Ctrl</kbd>+<kbd>\`</kbd> (Windows/Linux).
2. Comprueba que estén la actualización de instrucciones y los cambios del ayudante:

   ```bash
   git status
   ```

3. Prepara y confirma la actualización de instrucciones:

   ```bash
   git add .github/copilot-instructions.md
   git commit -m "Add doc comment and file-header standards to copilot instructions"
   ```

4. Publica la rama:

   ```bash
   git push -u origin custom-instructions-cloud
   ```

## Crea y combina la solicitud de incorporación de cambios

1. En github.com, crea una solicitud de incorporación de cambios desde `custom-instructions-cloud` a `main`.
2. Combina la PR. El agente de Copilot en la nube leerá estas instrucciones cuando trabaje en incidencias asignadas en el siguiente ejercicio.

> [!TIP]
> Si prefieres trabajar directamente en `main`, puedes omitir la rama y confirmar los cambios directamente. La rama permite que el taller refleje un flujo de trabajo habitual en un proyecto real.

## Resumen y siguientes pasos

Has explorado cómo Copilot utiliza los archivos de instrucciones y has añadido un estándar para todo el repositorio. Verás su efecto en las PR que genere el agente en los siguientes ejercicios.

Después, [asignarás tu primera incidencia al agente de Copilot en la nube][next-lesson].

## Recursos

- [Archivos de instrucciones para personalizar GitHub Copilot][instruction-files]
- [Prácticas recomendadas para crear instrucciones personalizadas][instructions-best-practices]
- [Cinco consejos para escribir mejores instrucciones personalizadas][copilot-instructions-five-tips]
- [Awesome Copilot: instrucciones y otros recursos][awesome-copilot]

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-cloud-agent/
[instruction-files]: https://docs.github.com/copilot/customizing-copilot/about-customizing-github-copilot-chat-responses
[instructions-best-practices]: https://docs.github.com/enterprise-cloud@latest/copilot/using-github-copilot/coding-agent/best-practices-for-using-copilot-to-work-on-tasks#adding-custom-instructions-to-your-repository
[copilot-instructions-five-tips]: https://github.blog/ai-and-ml/github-copilot/5-tips-for-writing-better-custom-instructions-for-copilot/
[awesome-copilot]: https://github.com/github/awesome-copilot
[ui-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md
[astro-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/astro.instructions.md
