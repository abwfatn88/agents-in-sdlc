---
title: "Lección 10 - Conclusión y próximos pasos"
description: "Resume el flujo de trabajo de Copilot CLI, dos solicitudes de incorporación de cambios, personalizaciones reutilizables y recursos adicionales."
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

Has utilizado GitHub Copilot CLI a lo largo de un flujo continuo con Tailspin Toys. En concreto:

- preparaste un Codespace, instalaste Copilot CLI, exploraste el proyecto y encontraste la incidencia de filtrado predefinida;
- añadiste calificaciones con estrellas, revisaste el resultado en un navegador reenviado y combinaste manualmente tu primera solicitud de incorporación de cambios;
- comenzaste desde la incidencia de filtrado, definiste el enfoque en el modo Plan, lo construiste en Autopilot y lo revisaste en el modo Interactive;
- orientaste al agente mediante instrucciones personalizadas, personalizaste la skill existente `quality-checks` y la usaste para ejecutar pruebas unitarias, lint y comprobaciones de tipos;
- añadiste el servidor MCP de Playwright y lo utilizaste para explorar el filtrado en un navegador real;
- creaste y seleccionaste un agente personalizado de aseguramiento de calidad para evaluar requisitos, cobertura, resultados de la skill y evidencias del navegador;
- revisaste el cambio completo de filtrado y autorizaste Agent Merge para su solicitud;
- exploraste comandos con barra para contexto, modelos, compartición y delegación opcional a la nube.

## Lo que has publicado

El taller tiene dos solicitudes de incorporación de cambios como hitos, cada una en una rama propia creada desde `main` actualizado:

1. **Calificaciones con estrellas:** muestra la propiedad existente `starRating` y un estado explícito de sin calificar en las tarjetas de juegos.
2. **Flujo de filtrado y calidad:** implementa el filtrado, actualiza las instrucciones y aplícalas a la función, personaliza el informe de `quality-checks`, crea un perfil de control de calidad y añade las pruebas asociadas.

Desde la planificación del filtrado hasta la apertura de su solicitud, utilizaste la misma conversación y rama. Combinamos ese trabajo en una sola solicitud para simplificar el taller.

## Distintas formas de verificación

Has comprobado el código de varias maneras: pruebas automatizadas, inspección propia en el navegador y exploración del navegador por parte de Copilot mediante MCP. La skill `quality-checks` ejecutó pruebas unitarias, lint y comprobaciones de tipos y informó de los resultados en tu nuevo formato. El control de calidad reunió esos resultados con una revisión de requisitos y cobertura de pruebas antes de crear la solicitud.

Las pruebas añadidas deben cubrir lagunas reales; una ejecución de control de calidad que no necesite nuevas pruebas puede ser correcta. Revisa el código y las evidencias antes de autorizar la combinación y actualiza las evidencias afectadas después de realizar cambios.

## Buenas prácticas

El contexto y las herramientas que proporcionas a Copilot determinan su trabajo. En este taller has actualizado instrucciones, personalizado una skill, creado un perfil de control de calidad y configurado un servidor MCP. Reutiliza estas personalizaciones en las conversaciones y ajústalas a medida que cambien las necesidades del equipo. Las instrucciones establecen estándares, las skills describen tareas repetibles, los agentes personalizados definen roles especializados y los servidores MCP conectan herramientas externas. Revisa los cambios reales y los resultados de las herramientas, no solo el resumen del agente.

Haz coincidir el **modo y el modelo** con la tarea. Usa **Plan** para pensar el enfoque antes de construir, **Interactive** para mantener el control en cambios concretos y **Autopilot** para tareas bien acotadas. Elige un modelo más rápido para modificaciones rutinarias y uno más capaz para trabajo complejo.

El contexto sigue siendo tan importante como la infraestructura. Explicar claramente **qué** quieres construir, **por qué** y **cómo** modifica de manera significativa el resultado.

## Más por explorar

Has cubierto el flujo principal. Estas funciones adicionales de la CLI merecen una mirada:

- `/review` para pedir al agente de revisión de código que analice los cambios;
- `/rubber-duck` para hablar de un problema y obtener otra perspectiva;
- `/fleet` para coordinar subtareas independientes en paralelo;
- `/worktree` para aislar una tarea independiente;
- `/delegate` para enviar una tarea al agente en la nube de Copilot.

## Próximos pasos

¡La mejor manera de mejorar con cualquier herramienta es seguir utilizándola! Úsala para código de producción, proyectos personales y esa pequeña aplicación que llevas años pensando crear. Comparte tus aprendizajes con el equipo y aprende de los suyos. Y, como siempre, explora la documentación.

Si quieres ampliar Tailspin Toys desde el terminal, continúa con la serie opcional [Foundry Backer Concierge][foundry]. Para comparar otros entornos, explora el [taller de VS Code][vscode], el [taller de la aplicación GitHub Copilot][app] o el [taller del agente en la nube de Copilot][cloud].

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
