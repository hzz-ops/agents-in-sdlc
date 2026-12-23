---
title: "Ejercicio 5 - Supervisar y gestionar agentes"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

Al utilizar el modo de agente, Copilot explora el código, propone cambios, edita archivos y ejecuta comandos. Copilot Chat en VS Code muestra las operaciones y ediciones en tiempo real; puedes revisar cada diff, aceptar o rechazar los cambios y orientar la conversación sin salir del editor.

En este ejercicio supervisarás el trabajo del agente de accesibilidad, revisarás los cambios y le pedirás que añada un modo claro junto al modo de alto contraste.

## Escenario

El agente personalizado de accesibilidad del [Ejercicio 4][previous-lesson] está implementando el modo de alto contraste. Mientras trabaja, el equipo de diseño solicita también un control para el modo claro, para los usuarios que encuentran demasiado oscuro el tema predeterminado. En lugar de iniciar otra conversación desde cero, ampliarás la sesión actual.

## Supervisa el progreso de Copilot

1. Vuelve a la vista de Copilot Chat del Ejercicio 4.
2. Mientras trabaja el agente, desplázate por el chat para revisar cada llamada a herramientas. Verás lecturas de archivos, ediciones y comandos del terminal que solicita ejecutar.
3. Cuando proponga una edición, aparecerá una diferencia en línea:
   - selecciona **Keep** para aceptar el cambio.
   - selecciona **Undo** para revertirlo y permitir que el agente lo intente de nuevo.
4. También puedes abrir **Files changed** en la parte superior del chat para revisar todos los archivos modificados durante la sesión.
5. Espera a que termine de implementar el modo de alto contraste. El agente mostrará un mensaje final que resume los cambios.

> [!NOTE]
> Si una operación requiere permiso —por ejemplo, ejecutar un comando del terminal—, Copilot mostrará **Allow**. Aprueba solo los comandos que hayas revisado.

## Pide al agente que añada el modo claro

Ahora ampliarás la misma conversación con un control para el modo claro. Como continuarás en la misma sesión, el agente conservará el contexto de los componentes, los estilos y el patrón de almacenamiento local que ya ha utilizado.

1. En la entrada de Copilot Chat, envía este prompt:

```plaintext
Nice work! Now add a light-mode toggle alongside the high-contrast toggle. Light mode should follow the same pattern — persist via local storage and be accessible from the same area of the UI. The user should be able to enable high-contrast and light mode independently.
```

2. El agente revisará los cambios existentes y propondrá las adiciones para el modo claro.
3. Revisa cada edición con **Keep** o **Undo**.
4. Si el agente se desvía del enfoque que quieres —por ejemplo, intenta reorganizar los controles de una forma que no te convence—, detenlo con **Stop** junto a la entrada del chat y envía una aclaración.

> [!TIP]
> Las instrucciones de seguimiento permiten corregir o ampliar una sesión sin empezar de nuevo y perder el contexto.

Puedes pedir ajustes, como simplificar el CSS con variables en lugar de duplicar selectores, integrar el modo claro en el panel de configuración existente en vez de añadir un tercer control o añadir métodos abreviados de teclado para ambos controles.

## Revisa el conjunto de cambios

1. Abre **Source Control** en VS Code.
2. Revisa todos los archivos modificados, incluidos los componentes Astro, los estilos y las pruebas.
3. Comprueba los atributos ARIA, la navegación con teclado, el HTML semántico y la persistencia en el almacenamiento local.
4. Cuando estés satisfecho, prepara y confirma los cambios. Los publicarás en la siguiente lección.

## Resumen y siguientes pasos

Has supervisado una sesión en curso, revisado y aceptado o rechazado cambios individuales, y ampliado el trabajo con instrucciones de seguimiento. En la [siguiente lección][next-lesson] publicarás el trabajo y revisarás la PR.

## Recursos

- [Copilot Chat en VS Code][copilot-chat-vscode]
- [Usar el modo de agente][agent-mode]

[previous-lesson]: ../4-custom-agents/
[next-lesson]: ../6-iterating/
[copilot-chat-vscode]: https://code.visualstudio.com/docs/copilot/chat/copilot-chat
[agent-mode]: https://code.visualstudio.com/docs/copilot/chat/chat-agent-mode
