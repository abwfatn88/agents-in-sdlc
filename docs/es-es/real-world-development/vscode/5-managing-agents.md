---
title: "Ejercicio 5 - Supervisar y gestionar agentes"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← Lección anterior: Agentes personalizados][previous-lesson] |
|:--|

Cuando activas el modo agente de GitHub Copilot, este trabaja de forma autónoma: explora el código, propone cambios, modifica archivos y ejecuta comandos. Como el trabajo se realiza en tu equipo, Copilot Chat muestra cada llamada de herramienta y cada modificación. Puedes revisar los diffs, aceptar o rechazar cambios individuales y orientar la conversación con solicitudes de seguimiento.

En este ejercicio podrás:

- supervisar el trabajo del agente de accesibilidad en tiempo real;
- revisar y aceptar las modificaciones propuestas;
- orientar al agente durante la sesión para añadir un modo claro junto al modo de alto contraste.

## Escenario

El agente personalizado de accesibilidad utilizado en el [Ejercicio 4][previous-lesson] está implementando el modo de alto contraste. Mientras trabaja, el equipo de diseño solicita también un modo claro para las personas que encuentran el tema predeterminado demasiado oscuro. Orientarás la sesión existente para ampliar el trabajo.

## Supervisar el progreso de Copilot

La vista de Copilot Chat muestra cada paso: archivos explorados, comandos ejecutados y modificaciones propuestas.

1. Vuelve a la vista de Copilot Chat del Ejercicio 4.
2. Mientras el agente trabaja, desplázate por la conversación para observar las llamadas de herramientas.
3. Cuando se proponga un diff:
   - selecciona **Keep** para aceptar el cambio;
   - selecciona **Undo** para revertirlo y permitir otro intento.
4. Abre el indicador **Files changed** para ver todos los archivos modificados.

> [!NOTE]
> Si una llamada solicita permiso para ejecutar un comando, el agente se detendrá y mostrará **Allow**. Aprueba solo los comandos con los que te sientas cómodo.

5. Espera a que termine la implementación del modo de alto contraste. Deberías ver un resumen final.

## Orientar al agente para añadir el modo claro

Ahora puedes ampliar la conversación existente con una solicitud de seguimiento:

```plaintext
Nice work! Now add a light-mode toggle alongside the high-contrast toggle. Light mode should follow the same pattern — persist via local storage and be accessible from the same area of the UI. The user should be able to enable high-contrast and light mode independently.
```

El agente utilizará el contexto anterior y propondrá las modificaciones necesarias para el modo claro.

1. Revisa cada diff.
2. Usa **Keep** o **Undo**.
3. Si el agente toma una dirección indeseada, deténlo con **Stop** y añade una aclaración.

> [!TIP]
> Orientar una sesión activa suele ser más rápido que empezar de cero. Puedes pedir simplificaciones, correcciones o ampliar el alcance mediante solicitudes de seguimiento.

## Revisar el conjunto de cambios

Antes de confirmar, haz una revisión rápida de los archivos modificados.

1. Abre la vista **Source Control** de VS Code.
2. Revisa todos los archivos cambiados.
3. Abre algunos diffs y confirma que se mantienen patrones de accesibilidad:
   - atributos ARIA;
   - navegación con teclado;
   - HTML semántico;
   - persistencia mediante `localStorage`.
4. Cuando estés satisfecho, prepara y confirma los cambios.

## Resumen y próximos pasos

Has supervisado una sesión de agente, revisado cada modificación y utilizado solicitudes de seguimiento para ampliar el trabajo sin perder contexto.

En esta lección has explorado:

- la supervisión del trabajo de un agente en tiempo real;
- la aceptación o rechazo de modificaciones individuales;
- la orientación de una sesión activa.

En la [siguiente lección][next-lesson] publicarás el trabajo de accesibilidad y revisarás los cambios producidos por el agente.

## Recursos

- [Copilot Chat en VS Code][copilot-chat-vscode]
- [Uso del modo agente][agent-mode]

---

| [← Lección anterior: Agentes personalizados][previous-lesson] | [Siguiente lección: Iterar sobre el trabajo de Copilot →][next-lesson] |
|:--|--:|

[previous-lesson]: ../4-custom-agents/
[next-lesson]: ../6-iterating/
[copilot-chat-vscode]: https://code.visualstudio.com/docs/copilot/chat/copilot-chat
[agent-mode]: https://code.visualstudio.com/docs/copilot/chat/chat-agent-mode
