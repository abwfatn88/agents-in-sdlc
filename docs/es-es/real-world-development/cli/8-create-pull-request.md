---
title: "Lección 8 - Crear y combinar la solicitud de incorporación de cambios de la función"
description: "Revisa el filtrado, las instrucciones, la actualización de la skill, el perfil de control de calidad y las pruebas, después crea una solicitud de incorporación de cambios y utiliza Agent Merge."
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

La implementación del filtrado, las actualizaciones de instrucciones, la actualización de la skill, el perfil de control de calidad y las pruebas están guardados en una rama. Es el momento de revisarlos conjuntamente y abrir una solicitud de incorporación de cambios. Combinaste tú mismo la solicitud de la calificación con estrellas; esta vez permitirás que **Agent Merge** gestione el proceso.

> [!NOTE]
> Normalmente dividiríamos la función, las actualizaciones de instrucciones, la actualización de la skill y el agente de control de calidad en varias solicitudes de incorporación de cambios. Para simplificar el taller, todo el flujo de trabajo de filtrado y calidad se ha mantenido en una conversación y una rama, y todo el trabajo se incluirá en esta solicitud.

En esta lección podrás:

- aprender qué es Agent Merge y cómo automatiza el ciclo de combinación;
- inspeccionar el cambio completo de la función y las evidencias de verificación;
- crear la solicitud de filtrado;
- activar Agent Merge solo después de la revisión y confirmar que la solicitud se combina.

## Escenario

Durante el flujo de filtrado has utilizado Copilot para planificar, implementar y verificar una función. Tailspin Toys quiere automatizar el trabajo restante de la solicitud de incorporación de cambios, pero mantener la autorización de combinación bajo el control del desarrollador.

## Presentación de Agent Merge

**Agent Merge** automatiza el trabajo necesario para integrar una solicitud de incorporación de cambios. Cuando lo activas, Copilot resuelve los elementos que bloquean la solicitud: corrige comprobaciones de integración continua que fallan, responde a comentarios de revisión y vuelve a aplicar cambios si hace falta. Después activa la combinación automática de GitHub si el repositorio lo permite.

Hasta ahora seleccionaste tú **Merge pull request**. Agent Merge puede asumir esa responsabilidad. Revisa el trabajo y decide que está listo antes de activarlo.

## Usar Agent Merge para gestionar la solicitud

Con todo el código creado, revisaremos conjuntamente el conjunto de cambios, crearemos la solicitud de incorporación de cambios y permitiremos que Agent Merge gestione el resto.

1. Vuelve a tu Codespace.
2. Abre el diálogo de agentes introduciendo `/agent`.
3. Selecciona **Default** en la lista y pulsa <kbd>Enter</kbd>.
4. Crea una solicitud nueva mediante `/pr create`.
5. Activa la combinación automática con `/pr agentmerge`.
6. Copilot supervisará el proceso de integración continua de la solicitud. Cuando todo haya finalizado correctamente, realizará la combinación.
7. Comprueba que Copilot muestre un mensaje parecido a «PR #14 was squash-merged successfully».

> [!IMPORTANT]
> Agent Merge no evita las aprobaciones obligatorias, las protecciones de rama, las colas de combinación, la configuración del repositorio ni los permisos que falten. Si queda bloqueado, lee la razón informada y completa manualmente la combinación revisada cuando tu repositorio lo permita.

## Resumen y próximos pasos

Has automatizado varias partes del proceso de desarrollo: generar código, probar y validar el código y, ahora, gestionar la solicitud de incorporación de cambios. En concreto:

- has aprendido qué es Agent Merge y cómo automatiza el ciclo de combinación;
- has inspeccionado el cambio completo de la función y las evidencias de verificación;
- has creado la solicitud de filtrado;
- has activado Agent Merge solo después de la revisión y confirmado la combinación.

A continuación, [explorarás otros comandos útiles con barra de Copilot CLI][next-lesson] para contexto, modelos, uso compartido y delegación opcional a la nube.

## Recursos

- [Gestionar solicitudes de incorporación de cambios con Copilot CLI][manage-prs]
- [Referencia de comandos de Copilot CLI][cli-reference]

[previous-lesson]: ../7-qa-agent/
[next-lesson]: ../9-cli-power-tools/
[manage-prs]: https://docs.github.com/copilot/how-tos/copilot-cli/use-copilot-cli/manage-pull-requests
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
