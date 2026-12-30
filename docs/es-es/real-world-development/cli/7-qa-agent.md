---
title: "Lección 7 - Crear y utilizar un agente de control de calidad"
description: "Crea un agente personalizado de control de calidad que combine los requisitos de la incidencia, la skill quality-checks y Playwright MCP."
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

Has utilizado la skill `quality-checks` para ejecutar comprobaciones automatizadas y Playwright MCP para observar la experiencia de filtrado en un navegador. Ahora reunirás esas funciones en un agente personalizado con un proceso de control de calidad claramente definido.

En esta lección podrás:

- explorar cómo un agente personalizado trabaja con instrucciones, skills y herramientas MCP;
- crear e inspeccionar un perfil reutilizable de aseguramiento de calidad;
- seleccionar el agente de control de calidad y revisar sus conclusiones frente a la incidencia de filtrado.

## Escenario

Tailspin Toys quiere una revisión coherente de los requisitos, la calidad del código, las comprobaciones automatizadas, la cobertura de pruebas y el comportamiento en el navegador antes de abrir una solicitud de incorporación de cambios. Un agente personalizado puede coordinar ese proceso y proporcionar un informe reutilizable.

## ¿Qué es un agente personalizado?

Un agente personalizado es una versión especializada de Copilot definida en un perfil Markdown. El perfil describe el propósito del agente, sus instrucciones y las herramientas disponibles. En este taller definirás un rol de control de calidad en `.github/agents/qa.agent.md` y lo seleccionarás en Copilot CLI.

Las personalizaciones que has usado tienen trabajos distintos. Las instrucciones del repositorio describen los estándares del equipo. La skill `quality-checks` empaqueta comprobaciones repetibles. Playwright MCP proporciona herramientas de navegador. El perfil de control de calidad indica a Copilot cómo usar esas funciones para evaluar los requisitos e informar de las conclusiones. No las sustituye ni requiere otra conversación.

## Crear el perfil de control de calidad

Antes de abrir la solicitud de incorporación de cambios de la función, pedirás a Copilot que cree un perfil reutilizable de control de calidad. El perfil definirá las comprobaciones que realiza y los límites que debe respetar.

1. Vuelve a tu Codespace y confirma que la conversación de filtrado está en el modo Interactive.
2. Pide al agente predeterminado que cree el agente personalizado nuevo:

   ```plaintext
   Create a custom agent named QA in .github/agents/qa.agent.md. It should check features against their issues and agreed requirements, follow the repository instructions, run the quality-checks skill, use Playwright MCP to verify behavior, and add tests when coverage is missing.

   Have it report each requirement as pass, fail, or blocked with supporting evidence. It must ask before changing implementation code, and it must not commit changes or open pull requests.

   Just create the profile for now so I can review it.
   ```

## Inspeccionar el perfil

Antes de usar el nuevo agente, revisa su perfil para confirmar que Copilot ha capturado el flujo de control de calidad y sus límites previstos. Así evitarás que un agente incompleto o demasiado amplio cambie la función cuando solo quieres verificarla.

1. Introduce `/diff` y abre `.github/agents/qa.agent.md`.
2. Lee el frontmatter. `description` es obligatorio; `name` es opcional, pero incluirlo proporciona un nombre claro en la interfaz.
3. Lee las instrucciones del perfil y confirma que el control de calidad empieza por los requisitos, sigue las instrucciones del repositorio, ejecuta la skill `quality-checks` y utiliza Playwright MCP.
4. Confirma que informa de las evidencias, pide permiso antes de modificar el código de implementación y no confirma cambios ni abre solicitudes de incorporación de cambios.
5. Si al perfil generado le faltan estas responsabilidades o límites, pide al agente predeterminado que lo revise antes de continuar.

## Ejecutar el control de calidad frente a la incidencia

Copilot CLI carga los agentes del proyecto cuando empieza una conversación. Reanuda la misma conversación de filtrado después de crear el perfil y selecciona el agente de control de calidad para que pueda usar la incidencia y las decisiones de planificación que ya están en el contexto.

1. Activa el agente con la siguiente solicitud:

   ```plaintext
   /agent QA
   ```

> [!NOTE]
> Como acabas de crear el agente, es posible que todavía no aparezca en la lista de agentes disponibles. Está disponible y el comando anterior lo activará.

2. Usa la siguiente solicitud para pedir al agente de control de calidad que revise la función:

   ```plaintext
   Review the filtering feature against the issue and the decisions in our plan. Is it ready for a PR?
   ```

3. ¡El agente de control de calidad comienza a trabajar!
4. Lee el informe que proporciona al finalizar.

## Resumen y próximos pasos

Has añadido un rol especializado reutilizable al flujo de trabajo y revisado su trabajo. En esta lección:

- has explorado cómo un agente personalizado trabaja con instrucciones, skills y herramientas MCP;
- has creado e inspeccionado un perfil reutilizable de aseguramiento de calidad;
- has seleccionado el agente de control de calidad y revisado sus conclusiones frente a la incidencia de filtrado.

Ya tienes listos para revisar la implementación, la actualización de la skill, el perfil de control de calidad, las pruebas y el informe de verificación. A continuación, [los reunirás en una solicitud de incorporación de cambios y utilizarás Agent Merge][next-lesson].

## Recursos

- [Crear agentes personalizados para Copilot CLI][create-agents]
- [Configuración de agentes personalizados][agent-config]

[previous-lesson]: ../6-mcp-playwright/
[next-lesson]: ../8-create-pull-request/
[create-agents]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot/create-custom-agents-for-cli
[agent-config]: https://docs.github.com/copilot/reference/custom-agents-configuration
