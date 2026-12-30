---
title: "Ejercicio 3 - Agentes personalizados"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

## ¿Qué son los agentes personalizados?

[Los agentes personalizados][custom-agents-concept] permiten crear asistentes especializados para tareas o ámbitos concretos del flujo de desarrollo. Se definen mediante archivos Markdown en `.github/agents/`. Puedes proporcionar instrucciones específicas, buenas prácticas, patrones de código y conocimientos del dominio para que Copilot realice mejor una clase concreta de trabajo.

Los agentes personalizados tienen en común con las [skills][agent-skills-concept] que ambos utilizan archivos Markdown e indican a una IA cómo realizar operaciones. La diferencia principal es que un agente personalizado actúa como el trabajador y las skills son herramientas.

> [!NOTE]
> No existe una única forma correcta de crear un agente personalizado. Comprueba su comportamiento e itera hasta encontrar un diseño adecuado a tu entorno.

[custom-agents-concept]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[agent-skills-concept]: https://docs.github.com/copilot/concepts/agents/about-agent-skills

## Escenario

Tailspin Toys quiere que su plataforma sea accesible para todas las personas. El equipo ha solicitado un modo de alto contraste que pueda activarse y desactivarse.

## Revisar el agente de accesibilidad

Ya existe un agente personalizado de accesibilidad en el proyecto.

1. Abre `.github/agents/accessibility.md`.
2. Revisa los campos `name` y `description` del frontmatter.

> [!CAUTION]
> El frontmatter con `name` y `description` es obligatorio en los agentes personalizados.

3. Examina las responsabilidades principales, las buenas prácticas de accesibilidad, los ejemplos de HTML, CSS y JavaScript y la lista de errores frecuentes.

## Crear y asignar una incidencia

1. Navega al repositorio y abre la pestaña de incidencias.
2. Selecciona **New issue** y después **Blank issue**.
3. Pon como título `Add high contrast mode to website`.
4. Como descripción, utiliza:

   ```plaintext
   We need a high contrast mode for the site. There should be a toggle for high contrast which the user can set. It should store the setting in local storage on the browser.
   ```

5. Crea la incidencia.
6. Selecciona **Assign to Copilot** y elige el agente personalizado **Accessibility**.
7. Selecciona **Assign**.

## Resumen y próximos pasos

Has creado y utilizado un agente personalizado especializado en accesibilidad. A continuación, supervisarás y orientarás la sesión desde el [centro de control de agentes][next-lesson].

## Recursos

- [Acerca de los agentes personalizados][custom-agents]
- [Preparar el uso de agentes personalizados en una organización][org-custom-agents]
- [Preparar el uso de agentes personalizados en una empresa][enterprise-custom-agents]

[previous-lesson]: ../2-cloud-agent/
[next-lesson]: ../4-managing-agents/
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[org-custom-agents]: https://docs.github.com/copilot/how-tos/administer-copilot/manage-for-organization/prepare-for-custom-agents
[enterprise-custom-agents]: https://docs.github.com/copilot/how-tos/administer-copilot/manage-for-enterprise/manage-agents/prepare-for-custom-agents
