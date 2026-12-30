---
title: "Ejercicio 3 - Probar la función con el servidor MCP de Playwright"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← Lección anterior: Modo agente][previous-lesson] · [Siguiente lección: Agentes personalizados →][next-lesson]

Acabas de crear la función de filtrado con el modo agente. Antes de abrir una solicitud de incorporación de cambios, debes confirmar que funciona en el navegador. En lugar de revisar la aplicación manualmente, conectarás el **servidor MCP de Playwright** y dejarás que Copilot controle un navegador real para probar la función.

En este ejercicio podrás:

- aprender qué es Model Context Protocol (MCP) y cómo los servidores MCP amplían Copilot;
- añadir el servidor MCP de Playwright al espacio de trabajo;
- pedir a Copilot que pruebe manualmente el filtrado en un navegador;
- publicar la rama y abrir una solicitud de incorporación de cambios.

## ¿Qué es Model Context Protocol (MCP)?

El modo agente se vuelve mucho más potente cuando puede acceder a recursos externos al editor. Model Context Protocol (MCP) permite a Copilot hacerlo mediante un estándar para comunicarse con herramientas y servicios externos.

![Diagrama que muestra el funcionamiento interno del modo agente y su interacción con el contexto, el modelo y las herramientas proporcionadas por servidores MCP y extensiones de VS Code](../../../_images/ex1-mcp-diagram.png)

[Model Context Protocol (MCP)](https://github.blog/ai-and-ml/llms/what-the-heck-is-mcp-and-why-is-everyone-talking-about-it/) proporciona a los agentes de IA una forma de comunicarse con herramientas y servicios externos en tiempo real.

Las herramientas y los recursos se acceden a través de un servidor MCP, que actúa como puente entre el agente y las herramientas externas. El servidor gestiona la comunicación con APIs, paquetes locales u otros servicios.

- **[Servidor MCP de GitHub](https://github.com/github/github-mcp-server)**: proporciona acceso a APIs para gestionar repositorios, incidencias y solicitudes de incorporación de cambios.
- **[Servidor MCP de Playwright](https://github.com/microsoft/playwright-mcp)**: proporciona automatización del navegador mediante Playwright.

GitHub aloja un [registro MCP](https://github.com/mcp) para mejorar el descubrimiento de servidores.

> [!CAUTION]
> Trata los servidores MCP como cualquier otra dependencia. Antes de utilizarlos, revisa su código fuente, verifica la identidad del publicador y considera sus implicaciones de seguridad.

## Revisar la configuración MCP

El archivo `.vscode/mcp.json` configura los servidores disponibles en el espacio de trabajo.

1. Abre `.vscode/mcp.json`.
2. Deberías ver ya configurado el servidor `github`:

   ```json
   {
     "servers": {
       "github": {
         "type": "http",
         "url": "https://api.githubcopilot.com/mcp/"
       }
     }
   }
   ```

Esta entrada proporciona el [servidor MCP remoto de GitHub][remote-github-mcp-server]. No hace falta instalarlo localmente: VS Code se conecta por HTTP y Copilot te pedirá autenticarte la primera vez que use sus herramientas.

## Añadir el servidor MCP de Playwright

Ahora añadirás un segundo servidor. El [servidor MCP de Playwright][playwright-mcp-server] proporciona a Copilot un navegador controlable.

1. Añade una entrada `playwright` junto a `github`:

   ```json
   {
     "servers": {
       "github": {
         "type": "http",
         "url": "https://api.githubcopilot.com/mcp/"
       },
       "playwright": {
         "command": "npx",
         "args": ["@playwright/mcp@latest", "--headless"]
       }
     }
   }
   ```

2. Guarda el archivo.

El servidor `playwright` es local: VS Code lo inicia mediante `npx @playwright/mcp@latest`. El argumento `--headless` ejecuta el navegador sin una ventana visible.

> [!NOTE]
> Tailspin Toys ya utiliza Playwright para las pruebas de extremo a extremo. Si Copilot informa de que falta un navegador, haz que ejecuta `npx playwright install chromium`.

## Iniciar y confiar en el servidor

VS Code inicia los servidores MCP bajo demanda. La primera vez que Copilot necesita sus herramientas, VS Code lo inicia y solicita confirmación.

1. En `.vscode/mcp.json`, selecciona **Start** encima de `playwright`.
2. Si VS Code pide confirmación de confianza, revisa la configuración y decide si confiar en el servidor.

## Probar la función de filtrado

El servidor MCP de Playwright proporciona a Copilot un navegador real. Con el servidor conectado y la aplicación ejecutándose, pide a Copilot que pruebe la función:

```text
Using the Playwright MCP server, open a browser to the running app at http://localhost:4321 and verify the new game filtering feature:

1. Go to the games page and note how many games are listed.
2. Apply a category filter and confirm the list updates to only show games in that category.
3. Clear it, then apply a publisher filter and confirm the list updates to that publisher.
4. Combine a category and a publisher filter and confirm the results respect both.

Report what you observe at each step, and call out anything that does not behave as expected.
```

Copilot abrirá un navegador, seguirá los pasos y informará de los resultados. Compara su resumen con los criterios de aceptación de la incidencia.

> [!NOTE]
> La aplicación debe estar disponible en `http://localhost:4321`. Si detuviste el servidor, reinícialo antes de enviar la solicitud.

## Publicar la rama y crear una solicitud de incorporación de cambios

Ahora puedes abrir una solicitud de incorporación de cambios para que el equipo revise la función.

1. Abre la vista **Source Control** del codespace.
2. Revisa los cambios realizados por Copilot.
3. Prepara los cambios seleccionando el icono **+**.
4. Genera un mensaje de confirmación mediante el botón **Sparkle**.

   ![Captura de la vista Source Control con los cambios realizados](../../../_images/ex3-source-control-changes.png)

5. Selecciona **Publish** para enviar la rama al repositorio.

## Crear la solicitud de incorporación de cambios

Ahora puedes pedir a Copilot que encuentre la incidencia relacionada y cree la solicitud:

1. Abre el panel de Copilot Chat y selecciona **New Chat**.
2. Confirma que **Agent** está seleccionado.
3. Envía la siguiente solicitud:

   ```plaintext
   Find the issue in the repo related to filtering by category and publisher. Create a new pull request for the current branch, and associate it with the correct issue.
   ```

4. Selecciona **Continue** cuando sea necesario para permitir que Copilot use las herramientas de GitHub.
5. Revisa el enlace generado y abre la solicitud, pero todavía no la combines.

## Resumen y próximos pasos

En este ejercicio has aprendido MCP, añadido Playwright MCP y utilizado un navegador real para validar el filtrado antes de publicar la función.

A continuación, [crearás un agente personalizado][next-lesson] para tareas específicas como la revisión de accesibilidad.

## Recursos

- [Qué es MCP y por qué está generando tanta atención][mcp-blog-post]
- [Servidor MCP de Microsoft Playwright][playwright-mcp-server]
- [Servidor MCP de GitHub][github-mcp-server]
- [Registro MCP de GitHub][mcp-registry]
- [Servidores MCP en VS Code][vscode-mcp-config]

[previous-lesson]: ../2-agent-mode/
[next-lesson]: ../4-custom-agents/
[mcp-blog-post]: https://github.blog/ai-and-ml/llms/what-the-heck-is-mcp-and-why-is-everyone-talking-about-it/
[playwright-mcp-server]: https://github.com/microsoft/playwright-mcp
[github-mcp-server]: https://github.com/github/github-mcp-server
[mcp-registry]: https://github.com/mcp
[remote-github-mcp-server]: https://github.blog/changelog/2025-06-12-remote-github-mcp-server-is-now-available-in-public-preview/
[vscode-mcp-config]: https://code.visualstudio.com/docs/agents/reference/mcp-configuration
