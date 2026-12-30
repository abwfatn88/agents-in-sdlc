---
title: "Ejercicio 2 - Añadir nueva funcionalidad con el modo agente de Copilot"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

Incluso las actualizaciones más sencillas de una aplicación suelen requerir modificaciones en varios archivos y operaciones como ejecutar pruebas. Como persona desarrolladora, el flujo habitual consiste en localizar los archivos necesarios, realizar los cambios, ejecutar las pruebas, depurar, detectar el archivo olvidado y volver a hacer una modificación. El proceso no termina.

Aquí es donde entra en juego el modo agente de Copilot.

El modo agente de Copilot está diseñado para actuar con mayor autonomía en el IDE. Se comporta de forma parecida a una persona desarrolladora: empieza explorando la estructura del proyecto, realiza las actualizaciones necesarias, ejecuta tareas como pruebas y corrige automáticamente los errores detectados. Exploraremos cómo usar el modo agente para introducir una funcionalidad nueva.

> [!NOTE]
> Aunque sus nombres sean similares, el modo agente y el agente en la nube están diseñados para experiencias distintas. El modo agente realiza las tareas en el IDE y permite ciclos rápidos de revisión e interacción. El agente en la nube está diseñado como una persona compañera de programación que trabaja de forma asincrónica, como un miembro del equipo, mediante incidencias y solicitudes de incorporación de cambios.

En este ejercicio aprenderás cómo:

- el modo agente de Copilot puede explorar el proyecto, identificar los archivos relevantes y realizar cambios coordinados;
- el modo agente puede implementar funciones nuevas en la interfaz y en la capa de datos;
- revisar los cambios y las pruebas generados antes de combinar una modificación en el código.

## Escenario

A medida que crece la lista de juegos, quieres permitir que las personas filtren por categoría y editor. Ya añadiste el ayudante de editores en el ejercicio anterior y ahora completarás el trabajo restante de la capa de datos, la interfaz y las pruebas con el modo agente.

## Ejecutar el sitio web de Tailspin Toys

Antes de hacer cambios, exploraremos el sitio de Tailspin Toys para comprender su funcionamiento actual.

El sitio es una plataforma de financiación colectiva para juegos de mesa con temática de desarrollo. Permite listar juegos y mostrar sus detalles. Es una única aplicación Astro que convierte las páginas en HTML estático durante la compilación. Las páginas consultan directamente una base de datos SQLite local en el frontmatter mediante Drizzle ORM: no hay una API de backend independiente ni un framework de interfaz cliente. Los ayudantes reutilizables de acceso a datos están en `src/lib/`, y la interactividad se añade con un pequeño elemento `<script>` de Astro que usa APIs DOM estándar.

### Iniciar el sitio

Para facilitar la ejecución del sitio, se ha proporcionado la tarea `npm run dev`, que inicia el servidor único de Astro.

1. Vuelve al codespace. Deberías haber vuelto a `main` después del ejercicio anterior.
2. Abre un terminal nuevo dentro del codespace con <kbd>Control</kbd>+<kbd>\`</kbd> (Mac) o <kbd>Ctrl</kbd>+<kbd>\`</kbd> (Windows/Linux).
3. Crea y activa una rama nueva para el trabajo de filtrado:

   ```bash
   git checkout main
   git pull
   git checkout -b filtering-vscode
   ```

4. Ejecuta:

   ```bash
   npm run dev
   ```

   Cuando el servidor de Astro esté listo, verás un mensaje con la URL:

   ```bash
   🚀 Tailspin Toys is ready!
      Astro server: http://localhost:4321
      Press Ctrl-C to stop.
   ```

> [!NOTE]
> Si aparece un diálogo para abrir `http://localhost:4321`, ciérralo seleccionando **x**.

5. Mantén pulsada <kbd>Command</kbd> (Mac) o <kbd>Ctrl</kbd> (Windows/Linux) y selecciona la dirección `http://localhost:4321` en el terminal.

> [!NOTE]
> En un codespace, seleccionar el enlace de `localhost` desde el terminal redirigirá automáticamente a `https://<nombre-del-codespace>-4321.app.github.dev/`. Este túnel privado permitirá acceder al servidor web alojado en el codespace.

### Explorar el sitio

Cuando el sitio esté ejecutándose, puedes explorar sus funciones principales:

- **Página principal**: muestra una lista de juegos de mesa con títulos, imágenes y descripciones.
- **Página de detalles**: al seleccionar un juego, se muestra información adicional, incluido su título, descripción, editor y categoría.

## Explorar la cola de trabajo con Copilot

> [!TIP]
> **Abrir Copilot Chat**
>
> Antes de comenzar los pasos siguientes, vuelve al codespace, abre el panel de Copilot Chat y selecciona **New Chat**.

La implementación inicial funciona, pero queremos ampliarla con nuevas funciones. Primero revisaremos la cola de trabajo. Cuando configuraste el proyecto a partir de la plantilla se crearon incidencias automáticamente. Pide a GitHub Copilot que muestre esos elementos.

1. Selecciona **Agent** en el menú desplegable de agentes.
2. Selecciona **Claude Sonnet 4.5** entre los modelos disponibles.

> [!CAUTION]
> Los autores no indican preferencia por un modelo concreto. Para crear este taller se utilizó Claude Sonnet 4.5 y se incluye esa indicación para mantener una experiencia relativamente coherente. Como los modelos no son deterministas, las sugerencias pueden diferir.

> [!NOTE]
> Debido a la naturaleza probabilística de los modelos, Copilot puede utilizar una instrucción MCP distinta, aunque debería completar la tarea.

3. Pide a Copilot que muestre la cola:

   ```plaintext
   Please show me the backlog of items from my GitHub repository. Help me prioritize them based on those which will be most useful to the user.
   ```

4. Selecciona **Continue** para ejecutar el comando que lista las incidencias.
5. Revisa la lista generada.

## Revisar los archivos de instrucciones

Antes de iniciar al agente para generar código, conviene revisar los archivos de instrucciones que proporcionarán contexto a Copilot. Aprovecharás el archivo de [interfaz de usuario (UI)](https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md).

1. Navega a `.github/instructions/ui.instructions.md`.
2. Observa las pautas generales:
   - visión general de la arquitectura;
   - principios de diseño de componentes, testabilidad y accesibilidad;
   - enlaces a instrucciones específicas para Astro, Tailwind CSS y Drizzle.

> [!TIP]
> Los archivos de instrucciones pueden enlazar otros archivos y archivos del proyecto mediante rutas relativas a su ubicación.

## Implementar la funcionalidad de filtrado

Para completar el filtrado se requieren al menos tres cambios:

- añadir o perfeccionar la lógica de filtrado en `src/lib/`;
- añadir o actualizar las pruebas;
- actualizar la página de juegos para incorporar la interfaz de filtrado.

Las pruebas deben pasar antes de combinar. Copilot puede realizar estas tareas.

1. Continúa en la conversación actual o inicia una nueva con **New Chat**.
2. Selecciona **Add Context**, **Instructions** y `ui`.

   ![Captura que muestra la selección del archivo de instrucciones UI](../../../_images/ex3-select-instructions-file.png)

3. Comprueba que **Agent** sigue seleccionado.

   ![Captura que muestra el selector de agente en la vista de Chat](../../../_images/shared-chat-mode-selector.png)

4. Mantén seleccionado **Claude Sonnet 4.5**.
5. Pide a Copilot que implemente la función:

   ```plaintext
   Please update the site to include filtering by publisher and category based on the requirements from the related GitHub issue in the backlog. A publishers helper already exists from the previous exercise, so preserve and refine that work as needed while completing the remaining data-layer, UI, and tests. Ensure all tests are passing before completion. The server is already running, so you do not need to start it up.
   ```

6. Observa cómo Copilot localiza los ayudantes de datos, la interfaz y las pruebas, modifica los archivos y ejecuta las pruebas.

> [!NOTE]
> Copilot puede tardar varios minutos. Durante el proceso pueden aparecer controles **Keep** y **Undo**.

7. Cuando Copilot te lo solicite, selecciona **Continue** para ejecutar las pruebas.
8. Pueden aparecer errores temporales. Copilot debe corregirlos hasta que el trabajo esté completo.
9. Revisa el código generado para detectar posibles problemas.

> [!CAUTION]
> Siempre es importante revisar el código generado por Copilot o por cualquier herramienta de IA.

10. Vuelve al navegador y explora la nueva funcionalidad.
11. Cuando hayas confirmado el funcionamiento y revisado el código, selecciona **Keep**.

## Resumen y próximos pasos

Has aprendido a usar el modo agente para añadir funciones a Tailspin Toys:

- implementar funciones en la interfaz y la capa de datos;
- explorar el proyecto e identificar los archivos relevantes;
- revisar los cambios y las pruebas antes de combinar.

A continuación, [probarás la función con el servidor MCP de Playwright][next-lesson].

### Exploración opcional: implementar paginación

Como crece la lista de juegos, puede ser necesario implementar paginación. Pide a Copilot que actualice el sitio y considera si quieres permitir elegir el tamaño de página o fijarlo.

## Recursos

- [Modos ask, edit y agent de Copilot: qué hacen y cuándo usarlos][choose-mode]
- [Modo agente en VS Code][vs-code-agent-mode]

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-mcp/
[choose-mode]: https://github.blog/ai-and-ml/github-copilot/copilot-ask-edit-and-agent-modes-what-they-do-and-when-to-use-them/
[vs-code-agent-mode]: https://code.visualstudio.com/docs/copilot/chat/chat-agent-mode
