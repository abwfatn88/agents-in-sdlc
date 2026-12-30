---
title: "Ejercicio 4 - Supervisar y gestionar agentes"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

En los ejercicios anteriores pediste al agente en la nube que realizara varias tareas. Aunque el agente está diseñado para operar de forma asincrónica y autónoma, sigue siendo importante supervisar su trabajo.

En esta lección podrás:

- explorar la página de agentes para supervisar las tareas;
- orientar una sesión activa para solicitar funciones adicionales.

## Revisar las tareas del agente

1. Navega a la [página de agentes de Copilot](https://github.com/copilot/agents).
2. Observa las tareas asignadas en el panel principal y el panel lateral.
3. Selecciona una tarea activa y revisa las operaciones realizadas por Copilot.
4. En el panel derecho, revisa la solicitud de incorporación de cambios y los archivos modificados.

> [!NOTE]
> Los pasos exactos varían según el estado del trabajo y el enfoque que haya elegido Copilot.

## Orientar al agente

El equipo ha decidido que conviene añadir también un modo claro junto al modo de alto contraste.

1. Selecciona la sesión destinada a añadir el modo de alto contraste.

   ![Sesión de accesibilidad en el centro de control](../../../_images/ex6-accessibility-session.png)

2. Cuando la sesión indique que ha terminado la configuración y empezado a trabajar, abre el diálogo **Steer active session while Copilot is working**.
3. Envía:

   ```plaintext
   While we are working on a high contrast mode, let's also add a light mode. There should be a switch for this mode as well where users can select their desired display mode.
   ```

4. Pulsa <kbd>Enter</kbd>.
5. Copilot reconocerá la solicitud y la incorporará a su flujo.

## Resumen y próximos pasos

Has utilizado la página de agentes como centro de control para supervisar y redirigir el trabajo del agente en la nube. A continuación, [iterarás sobre las solicitudes de incorporación de cambios creadas por Copilot][next-lesson].

[previous-lesson]: ../3-custom-agents/
[next-lesson]: ../5-iterating/
[agents-page]: https://github.blog/changelog/2025-07-03-agents-page-for-copilot-coding-agent-in-public-preview
