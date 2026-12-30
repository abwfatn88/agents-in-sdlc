---
title: "Ejercicio 2 - Agente en la nube de GitHub Copilot"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← Lección anterior: Instrucciones personalizadas][previous-lesson] |
|:--|

Probablemente pocas organizaciones no tengan deudas técnicas. Pueden tratarse de problemas de seguridad sin resolver, código heredado que requiere actualizaciones o solicitudes de funciones que llevan tiempo en la cola porque simplemente no había tiempo para implementarlas. El agente en la nube de GitHub Copilot está diseñado para realizar tareas como actualizar código y añadir funciones de forma autónoma. Cuando el agente termina su trabajo, genera una solicitud de incorporación de cambios en borrador lista para que una persona desarrolladora la revise. Esto permite descargar tareas tediosas y acelerar el desarrollo, además de liberar a las personas desarrolladoras para que se concentren en asuntos de mayor alcance.

Explorarás los siguientes aspectos con el agente en la nube de Copilot:

- personalizar el entorno para generar código;
- garantizar que las operaciones se realicen de forma segura;
- la importancia de definir correctamente el alcance de las incidencias;
- asignar incidencias a Copilot.

## Escenarios

Tailspin Toys tiene deudas técnicas que le gustaría resolver. Las personas contratistas que crearon la primera versión del sitio dejaron la documentación en un estado poco ideal —y, al verlo, comprobarás que no existía por completo. Como primer paso, quieren añadir comentarios de documentación TSDoc a todas las funciones exportadas de la aplicación.

Además, el equipo de diseño está preparado para mejorar el descubrimiento de juegos. Quieren que la página de detalles de cada juego muestre otros juegos relacionados: títulos de la misma categoría, para que las personas puedan seguir explorando. Todavía no necesitan una implementación pulida; solo quieren algo que puedan utilizar para realizar pruebas de aceptación de la experiencia de usuario. Esta tarea es actualmente un bloqueo, pero hay otras incidencias de mayor prioridad.

Son dos ejemplos de tareas que pueden despriorizarse fácilmente y que son adecuadas para asignarse al agente en la nube de Copilot. El agente puede trabajar en ellas de forma asincrónica, permitiendo que la persona desarrolladora se ocupe de otras tareas y después revise el trabajo de Copilot y confirme que todo está como se espera.

## Introducir el agente en la nube de GitHub Copilot

El [agente en la nube de GitHub Copilot](https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent#overview-of-copilot-cloud-agent-formerly-copilot-coding-agent) puede realizar tareas en segundo plano, de forma similar a una persona desarrolladora. Al igual que al trabajar con una persona, esta colaboración puede realizarse de varias maneras, incluida la [asignación de una incidencia de GitHub a Copilot](https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions). Cuando se asigna una incidencia, Copilot crea una solicitud de incorporación de cambios en borrador para seguir el progreso, prepara un entorno y comienza a trabajar. Puedes consultar la sesión de Copilot mientras está en curso o cuando haya terminado. Cuando esté lista para que la revises, Copilot te etiquetará en la solicitud de incorporación de cambios.

## La importancia de unas instrucciones bien acotadas

No hay magia en GitHub Copilot: no te permite saltarte el razonamiento. Incluso las operaciones aparentemente sencillas tienen complejidad cuando se examinan en detalle, así que [ten cuidado al acotar las tareas para el agente en la nube][cloud-agent-best-practices]. Trátalo como a una persona que programa contigo: trabaja por etapas, aprende, experimenta y adapta el enfoque según avanzas. Los fundamentos del desarrollo de software no cambian por la incorporación de IA generativa.

## Instrucciones personalizadas en este repositorio

Los ejercicios anteriores presentan las instrucciones personalizadas y explican cómo orientan a Copilot. Si ya has realizado una práctica de instrucciones personalizadas, habrás visto `.github/copilot-instructions.md` en acción; si no, este es un buen momento para echarle un vistazo rápido. Antes de asignar trabajo al agente en la nube, lee los archivos de instrucciones que ya incluye este repositorio para identificar su efecto más adelante.

Abre los siguientes archivos en la interfaz web de GitHub de tu repositorio o en un codespace si ya tienes uno abierto:

- `.github/copilot-instructions.md`: revisa la sección **Code standards**, especialmente las expectativas sobre convenciones de TypeScript y comentarios de documentación TSDoc.
- `.github/instructions/unit-tests.instructions.md`: fíjate en el frontmatter `applyTo`, que limita estas instrucciones a los archivos `**/*.test.ts`.

Cuando asignes la incidencia `Code lacks documentation` a Copilot en la siguiente sección, observa la solicitud de incorporación de cambios resultante para comprobar los comentarios TSDoc, las convenciones de TypeScript y las cabeceras de comentario. Las instrucciones proceden de estos archivos.

## Preparar el entorno de desarrollo del agente en la nube de Copilot

Crear código, independientemente de quién participe, suele requerir un entorno específico y scripts de configuración. Lo mismo ocurre al asignar tareas a Copilot, que realiza las tareas de forma similar a una persona de ingeniería de software.

El agente en la nube utiliza [GitHub Actions][github-actions] para su entorno. Puedes personalizarlo creando un [flujo de trabajo de configuración especial][setup-workflow], definido en `.github/workflows/copilot-setup-steps.yml`, que se ejecuta antes de que Copilot empiece a trabajar. Esto permite disponer de las herramientas de desarrollo y las dependencias necesarias. El flujo ya está configurado para el laboratorio:

```yaml
name: "Copilot Setup Steps"

# Permite probar los pasos de configuración desde la pestaña "Actions" del repositorio
on: workflow_dispatch

env:
  ASTRO_TELEMETRY_DISABLED: "1"

jobs:
  copilot-setup-steps:
    runs-on: ubuntu-latest
    # Establece los permisos mínimos necesarios para tus pasos. Copilot recibirá su propio token para las operaciones.
    permissions:
      # Si quieres clonar el repositorio como parte de los pasos de configuración, por ejemplo para instalar dependencias, necesitarás el permiso `contents: read`. Si no lo haces, Copilot realizará la clonación automáticamente cuando terminen los pasos.
      contents: read
    steps:
      - name: Checkout code
        uses: actions/checkout@v5

      # Configuración de frontend/aplicación: Node.js (la aplicación utiliza Astro + Drizzle/libSQL)
      - name: Set up Node.js
        uses: actions/setup-node@v6
        with:
          node-version: "lts/*"
          cache: "npm"
          cache-dependency-path: "./package-lock.json"

      - name: Install JavaScript dependencies
        run: npm ci

      - name: Install Playwright browsers
        run: npx playwright install --with-deps chromium

      # Migra y carga la base de datos SQLite local para que las compilaciones y pruebas tengan datos.
      - name: Set up the database
        run: npm run db:setup
```

Se parece a cualquier otro archivo de flujo de trabajo, pero tiene varios elementos clave:

- Contiene un único job llamado `copilot-setup-steps`. GitHub Actions ejecuta este job antes de que Copilot empiece a trabajar en la solicitud de incorporación de cambios.
- El desencadenador `workflow_dispatch` permite ejecutar el flujo de trabajo manualmente desde la pestaña **Actions**. Esto resulta útil para comprobar que funciona antes de esperar a que Copilot lo ejecute.

## Añadir documentación

Aunque todo el mundo entiende la importancia de la documentación, muchos proyectos tienen información desactualizada o carecen de ella por completo. Este tipo de deuda técnica suele quedar sin resolver, reduce la productividad y dificulta mantener el código o incorporar a nuevas personas al equipo. Por suerte, Copilot destaca creando documentación, por lo que esta es una incidencia adecuada para asignarla al agente en la nube. Trabajará en segundo plano para generar la documentación necesaria. Después volverás a revisar su trabajo.

1. Navega a tu repositorio en github.com desde una pestaña nueva del navegador.
2. Selecciona la pestaña **Issues**.
3. Selecciona **New issue**.
4. Selecciona **Blank issue**.
5. Establece el **Title** en `Code lacks documentation`.
6. Establece el **Description** en:

   ```plaintext
   Our organization has a requirement that functions and methods include TSDoc doc comments where helpful. Unfortunately, recent updates haven't followed this standard. We need to update the existing code to ensure doc comments are included where they clarify behavior.
   ```

7. Selecciona **Create**.
8. En la parte derecha, selecciona **Assign to Copilot**.

   ![Asignar Copilot a una incidencia](../../../_images/shared-assign-copilot.png)

9. Selecciona **Assign**.

   ![Detalles de la asignación a Copilot](../../../_images/ex4-assign-copilot-details.png)

10. Selecciona la pestaña **Pull Requests**.
11. Abre la solicitud de incorporación de cambios recién creada, que tendrá un título parecido a `[WIP]: Code lacks documentation`. Si todavía no aparece, espera unos minutos y actualiza la página.
12. Después de unos minutos, Copilot debería haber creado una lista de tareas.

> [!NOTE]
> La lista de tareas puede tardar varios minutos en aparecer en la solicitud. Copilot prepara su entorno, ejecuta el flujo de trabajo anterior, analiza el proyecto y determina el mejor enfoque.

13. Revisa la lista y las tareas que va a completar.
14. Desplázate por la cronología de la solicitud y busca una actualización que indique que Copilot ha empezado a trabajar.
15. Selecciona el botón **View session**.

   ![Vista de la sesión de Copilot](../../../_images/ex4-view-session.png)

> [!CAUTION]
> Puede que tengas que actualizar la ventana para ver el indicador actualizado.

16. Observa que puedes desplazarte por la sesión activa y ver cómo Copilot resuelve el problema: explora el código, comprende su estado, pausa para pensar y decidir el plan adecuado y crea código.

Este proceso puede tardar varios minutos. Uno de los principales objetivos del agente en la nube es permitirle trabajar de forma asincrónica y liberar a las personas desarrolladoras para que se concentren en otras tareas. Aprovecharemos esta función asignando otra tarea y dedicándonos a escribir código para añadir funciones a la aplicación.

## Añadir una sección de juegos relacionados a la página de detalles

Una ventaja importante del agente en la nube es la división del trabajo: tú puedes concentrarte en una serie de tareas mientras Copilot se ocupa de otra. Añadir una sección de juegos relacionados podría no llevar mucho tiempo, pero ese tiempo puede dedicarse a otras tareas. ¡Asignémosla al agente!

1. Vuelve a tu repositorio en github.com.
2. Selecciona la pestaña **Issues**.
3. Selecciona **New issue**.
4. Selecciona **Blank issue**.
5. Establece el **Title** en `Show related games on the game details page`.
6. Establece el **Description** en:

   ```markdown
   We want to help people discover more games by showing related games on each game's details page. The design team wants to explore the UX and do some acceptance testing. Our requirements are:

   - Add a data-access helper in `src/lib/` that returns other games in the same category as a given game, excluding that game
   - Show a "Related games" section on the game details page that uses the helper
   - Handle the case where a game has no related games
   - There should be unit tests created for the new helper
   - Before creating the PR, ensure all tests pass
   ```

7. Selecciona **Create**.
8. En la parte derecha, selecciona **Assign to Copilot**.

   ![Asignar Copilot a una incidencia](../../../_images/shared-assign-copilot.png)

9. Selecciona **Assign**.

Poco después, deberías ver 👀 en el primer comentario de la incidencia, indicando que Copilot está trabajando.

![Copilot utiliza el emoji de ojos para indicar que está trabajando en la incidencia](../../../_images/ex4-issue-eyes-emoji.png)

Copilot trabajará diligentemente en tu segunda solicitud. El agente en la nube actúa de forma parecida a una persona de ingeniería de software: no es necesario supervisarlo continuamente, sino revisar el trabajo cuando haya terminado. Mientras tanto, vamos a crear y utilizar agentes personalizados.

## Resumen y próximos pasos

Esta lección ha presentado el [agente en la nube de GitHub Copilot][copilot-agents]. Con él puedes asignar incidencias para que Copilot las resuelva de forma asincrónica, resolver deuda técnica, crear nuevas funciones o ayudar a migrar código.

Has explorado:

- personalizar el entorno de generación de código;
- garantizar operaciones seguras;
- la importancia de definir bien el alcance de las tareas;
- asignar incidencias a Copilot.

Mientras el agente trabaja en segundo plano, puedes pasar a crear y utilizar agentes personalizados. [El agente en la nube también puede utilizar servidores MCP][cloud-agent-mcp] y tiene a su disposición las instrucciones personalizadas que vimos anteriormente.

## Recursos

- [Acerca del agente en la nube de Copilot][copilot-agents]
- [Asignar incidencias de GitHub a Copilot][assign-issue]
- [Buenas prácticas para el flujo de configuración del agente en la nube][cloud-agent-best-practices]

| [Siguiente lección: Agentes personalizados →][next-lesson] |
|--:|

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-custom-agents/
[cloud-agent-mcp]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/extend-cloud-agent-with-mcp
[assign-issue]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
[setup-workflow]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[copilot-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-agent-best-practices]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[github-actions]: https://docs.github.com/actions
