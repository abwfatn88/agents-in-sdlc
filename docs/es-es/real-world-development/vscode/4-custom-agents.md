---
title: "Ejercicio 4 - Agentes personalizados"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

## ¿Qué son los agentes personalizados?

[Los agentes personalizados][custom-agents-concept] de GitHub Copilot permiten crear asistentes especializados para tareas o ámbitos concretos dentro del flujo de desarrollo. Al definirlos mediante archivos Markdown en la carpeta `.github/agents` del repositorio, puedes proporcionar instrucciones, buenas prácticas, patrones de código y conocimientos específicos que orienten a Copilot.

Los agentes personalizados se definen con archivos Markdown en `.github/agents` o globalmente en `~/.copilot/agents`. Cada archivo tiene frontmatter YAML con al menos `name` y `description`, seguido de un perfil Markdown que define su comportamiento.

### Agentes personalizados y skills

Los [agentes personalizados][custom-agents-concept] y las [skills de agente][agent-skills-concept] tienen cierta relación: ambos se definen principalmente con archivos Markdown y indican a una IA cómo realizar operaciones. De forma sencilla, un agente personalizado es el trabajador y las skills son herramientas.

Los agentes personalizados tienen su propia ventana de contexto y pueden coordinar skills e incluso otros agentes. En este laboratorio, el agente de accesibilidad revisa y actualiza el sitio según las pautas de accesibilidad.

> [!NOTE]
> No existe una única forma correcta de crear un agente personalizado. Comprueba su funcionamiento e itera hasta encontrar el enfoque adecuado.

[custom-agents-concept]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[agent-skills-concept]: https://docs.github.com/copilot/concepts/agents/about-agent-skills
[wcag]: https://www.w3.org/WAI/standards-guidelines/wcag/

## Escenario

Tailspin Toys está comprometido con que su plataforma sea accesible para todas las personas. Los comentarios recientes indican que algunas usuarias encuentran el tema oscuro difícil de leer por el contraste insuficiente. El equipo de diseño ha solicitado un modo de alto contraste que se pueda activar y desactivar.

Queremos implementar esta necesidad lo antes posible mediante un agente personalizado.

En este ejercicio podrás:

- revisar un agente personalizado de accesibilidad existente;
- usar ese agente en Copilot Chat para implementar el modo de alto contraste.

## Revisar el agente personalizado de accesibilidad

1. Vuelve al codespace y abre `.github/agents/accessibility.md`.
2. Revisa el frontmatter con los campos `name` y `description`.

> [!CAUTION]
> Los campos `name` y `description` son obligatorios.

3. Examina las responsabilidades principales, las buenas prácticas, los ejemplos de HTML, CSS y JavaScript y los errores frecuentes.

## Usar el agente personalizado en Copilot Chat

VS Code muestra los agentes definidos en `.github/agents` en el menú desplegable de Copilot Chat.

> [!TIP]
> **Abrir Copilot Chat**
>
> Antes de comenzar, abre el panel de Copilot Chat y selecciona **New Chat**.

1. Selecciona **Agent** si todavía no está seleccionado.
2. Abre el menú desplegable de agentes y elige **Accessibility agent**.
3. Envía la siguiente solicitud:

   ```plaintext
   Add a high-contrast mode to the site. There should be a toggle for high contrast which the user can set, and the setting should persist across page reloads using local storage on the browser.
   ```

4. Copilot explorará el código, propondrá cambios y aplicará modificaciones. Revisa cada diff.
5. Observa el indicador **Files changed**.

> [!NOTE]
> El proceso puede tardar varios minutos. Copilot puede modificar componentes Astro, CSS y pruebas.

Revisarás y orientarás este trabajo durante el siguiente ejercicio.

## Resumen y próximos pasos

Has explorado los agentes personalizados de GitHub Copilot y has visto cómo un agente especializado puede aplicar los estándares del equipo.

En concreto:

- has aprendido cómo se definen los agentes personalizados;
- has utilizado un agente personalizado en el modo agente de Copilot Chat.

A continuación, [supervisarás y orientarás el trabajo del agente][next-lesson] y añadirás un modo claro a la misma sesión.

## Recursos

- [Acerca de los agentes personalizados][custom-agents]
- [Crear agentes personalizados en el IDE][creating-custom-agents-ide]
- [Agentes personalizados en VS Code][custom-agents-vscode]
- [Configuración de agentes personalizados][custom-agents-config]
- [Agentes personalizados en awesome-copilot][awesome-copilot-agents]

---

| [← Lección anterior: Probar la función con el servidor MCP de Playwright][previous-lesson] | [Siguiente lección: Supervisar y gestionar agentes →][next-lesson] |
|:--|--:|

[previous-lesson]: ../3-mcp/
[next-lesson]: ../5-managing-agents/
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[creating-custom-agents-ide]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/create-custom-agents-in-your-ide
[custom-agents-vscode]: https://code.visualstudio.com/docs/copilot/customization/custom-agents
[custom-agents-config]: https://docs.github.com/copilot/reference/custom-agents-configuration
[awesome-copilot-agents]: https://github.com/github/awesome-copilot/tree/main/agents
