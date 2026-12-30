---
title: "Lección 9 - Comandos con barra en GitHub Copilot CLI"
description: "Explora comandos con barra para gestionar el contexto, seleccionar modelos, compartir sesiones y delegar opcionalmente a la nube."
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

Como cualquier buena herramienta de línea de comandos, GitHub Copilot CLI incluye muchos comandos con barra para interactuar con él. Estos comandos exponen funciones avanzadas, información interna y opciones de configuración adicionales. Ya has usado comandos como `/diff`, `/mcp`, `/skills`, `/agent` y `/pr`. Ahora exploraremos otros útiles.

En esta lección podrás:

- usar `/context` y `/compact` para ver cómo Copilot gestiona el contexto de la conversación;
- usar `/model` para explorar los modelos disponibles;
- aprender cómo `/share` puede exportar o compartir una sesión;
- explorar comandos opcionales para el trabajo paralelo, los árboles de trabajo y la delegación al agente en la nube.

## Escenario

Ya has completado el flujo principal de la CLI. Ahora veremos algunas funciones adicionales: gestionar el contexto, cambiar de modelo, compartir sesiones y, opcionalmente, delegar trabajo al [agente en la nube de Copilot][about-cloud-agent].

## Explorar el contexto de Copilot CLI

Cuando trabajas en tareas mayores o más complejas, puedes llegar a la ventana máxima de contexto del modelo. Copilot CLI compacta automáticamente la conversación cuando hace falta, y puedes inspeccionarla o compactarla tú mismo con comandos con barra.

1. Vuelve a tu Codespace y, si Copilot CLI no está abierto, inicia Copilot desde la raíz del repositorio.
2. Introduce:

   ```plaintext
   /context
   ```

3. Fíjate en el modelo, el uso actual de tokens y cómo se divide el contexto entre instrucciones del sistema, herramientas, mensajes y espacio libre.
4. Compacta la conversación:

   ```plaintext
   /compact
   ```

5. Introduce `/context` otra vez y compara el resultado. Puede haber pocos cambios si la conversación ya era breve.

> [!NOTE]
> Copilot CLI compacta automáticamente el contexto a medida que se llena la ventana. Usa `/compact` cuando quieras elegir el momento. Usa `/clear` o `/new` al cambiar a una tarea distinta y quieras una conversación nueva.

## Elegir el modelo

Los distintos modelos tienen puntos fuertes diferentes y los desarrolladores tienen preferencias distintas. Copilot CLI permite listar y seleccionar el modelo que quieres usar.

1. Introduce:

   ```plaintext
   /model
   ```

2. Explora los modelos disponibles y la información de uso.
3. Mantén el modelo actual, selecciona otro o pulsa <kbd>Esc</kbd> para cerrar la lista.

## Compartir una sesión

Trabajar en equipo y compartir los aprendizajes ayuda a mejorar el uso de las herramientas de IA. El comando `/share` puede exportar una sesión a un archivo Markdown o HTML, crear un enlace compartible o publicar un gist de GitHub.

1. Introduce `/help` y revisa las opciones de `/share` disponibles en tu versión instalada.
2. Si quieres compartir esta sesión, elige el destino que mejor se adapte a tus necesidades, por ejemplo `/share file` para una exportación Markdown local.
3. Revisa el contenido exportado antes de enviarlo a alguien o publicarlo. Las exportaciones pueden incluir solicitudes, respuestas y detalles del proyecto.

Publicar un enlace o gist es opcional. No publiques contenido del repositorio o de la conversación que tu equipo no tenga previsto compartir.

## Opcional: ampliar el trabajo o delegar

El taller principal está completo. Copilot CLI también proporciona comandos para tareas mayores:

- `/fleet` puede dividir subtareas independientes entre subagentes y ejecutarlas en paralelo.
- `/worktree` puede crear un árbol de trabajo Git aislado para una tarea independiente.
- `/delegate` puede enviar una tarea al agente en la nube de Copilot, que trabaja de forma asincrónica y puede abrir una solicitud de incorporación de cambios.

Estos comandos son opcionales porque pueden crear más árboles de trabajo o trabajo remoto. Antes de usarlos, inicia una tarea nueva y bien acotada y revisa el resultado mediante tu flujo habitual. Si quieres profundizar en el trabajo asincrónico de agentes, continúa con el [taller del agente en la nube][cloud-workshop].

## Resumen y próximos pasos

Usar comandos con barra en Copilot CLI permite configurar la herramienta, compartir sesiones y ver qué ocurre detrás de escenas. En esta lección:

- has usado `/context` y `/compact` para explorar cómo Copilot gestiona el contexto;
- has usado `/model` para explorar los modelos disponibles;
- has aprendido cómo `/share` puede exportar o compartir una sesión;
- has explorado comandos opcionales para trabajo paralelo, árboles de trabajo y delegación al agente en la nube.

Hay más comandos con barra disponibles para seguir explorando Copilot CLI. Cerraremos el recorrido [revisando lo aprendido][next-lesson] y algunas próximas acciones.

## Recursos

- [Referencia de comandos de Copilot CLI][cli-reference]
- [Gestión del contexto en Copilot CLI][context-management]
- [Acerca del agente en la nube de Copilot][about-cloud-agent]

[previous-lesson]: ../8-create-pull-request/
[next-lesson]: ../10-review/
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
[context-management]: https://docs.github.com/copilot/concepts/agents/copilot-cli/context-management
[about-cloud-agent]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-workshop]: ../../cloud/
