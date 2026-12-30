---
title: "Ejercicio 1 - Instrucciones personalizadas (VS Code)"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← Lección anterior: Requisitos previos][previous-lesson] · [Siguiente lección: Modo agente →][next-lesson]

El contexto es clave al trabajar con IA generativa. Si una tarea debe hacerse de una forma determinada —o si hay información de contexto que Copilot debería conocer— debes asegurarte de que ese contexto esté disponible. Los [archivos de instrucciones][instruction-files] permiten proporcionar esa orientación sobre la generación de código.

En este ejercicio podrás:

- explorar cómo el contexto específico del proyecto, las pautas de programación y los estándares de documentación llegan a Copilot mediante las instrucciones personalizadas del repositorio y los archivos de instrucciones con alcance por ruta;
- generar el primer fragmento de datos para el filtrado con las instrucciones actuales;
- añadir un nuevo estándar global a `.github/copilot-instructions.md`;
- ejecutar de nuevo la misma solicitud y comprobar que el código generado adopta el nuevo estándar;
- confirmar la actualización de las instrucciones y el fragmento de filtrado en `main`, para que Copilot pueda usar la orientación actualizada en el siguiente ejercicio.

> [!CAUTION]
> El código generado puede diferir de algunos estándares definidos. Copilot no es determinista. El objetivo del ejercicio es observar la tendencia de cambio de comportamiento después de actualizar las instrucciones, no conseguir una coincidencia carácter por carácter.

## Archivos de instrucciones

### Escenario

Como cualquier buena empresa de desarrollo, Tailspin Toys tiene directrices y requisitos para las prácticas de desarrollo. Estos incluyen:

- La capa de datos siempre necesita pruebas unitarias.
- La interfaz debe usar el modo oscuro y tener una apariencia moderna.
- La documentación debe añadirse al código mediante comentarios de documentación TSDoc.
- Debe añadirse un bloque de comentarios al principio de cada archivo que describa su función.

Mediante los archivos de instrucciones te asegurarás de que Copilot tenga la información adecuada para realizar las tareas según estas prácticas.

### Instrucciones personalizadas

Las instrucciones personalizadas permiten proporcionar contexto y preferencias para que Copilot comprenda mejor tu estilo de programación y tus requisitos. Puedes crear instrucciones para todo el repositorio o para tipos específicos de archivos.

Hay dos tipos de archivos:

- `.github/copilot-instructions.md`, enviado a Copilot en todas las solicitudes para el repositorio. Debe contener información del proyecto, como la tecnología utilizada, una visión general de lo construido y las normas globales.
- Los archivos `.github/instructions/*.instructions.md`, que proporcionan pautas para lenguajes, tipos de archivo o tareas concretas.

> [!NOTE]
> Cuando trabajas en el IDE, las instrucciones solo se usan para generar código en Copilot Chat, no para completado de código ni sugerencias de siguiente edición.
>
> Copilot Chat, Copilot CLI y el agente en la nube utilizan los archivos globales del repositorio y los archivos `*.instructions.md` con frontmatter `applyTo`.
>
> Finalmente, Copilot también admite otros estándares, incluidos archivos `AGENTS.md` y `CLAUDE.md`.

### Buenas prácticas para gestionar archivos de instrucciones

Una conversación completa sobre cómo crear archivos de instrucciones excede el alcance del taller. Sin embargo, los ejemplos del proyecto muestran un enfoque representativo:

- Mantén las instrucciones de `copilot-instructions.md` centradas en orientación a nivel de proyecto.
- Usa `*.instructions.md` para tipos de archivo o tareas concretas.
- Utiliza lenguaje natural y proporciona ejemplos claros.

No existe una única forma correcta de crear instrucciones ni de usar IA. La experimentación te ayudará a determinar qué funciona mejor.

> [!TIP]
> Todo proyecto que utiliza GitHub Copilot debería tener una colección sólida de archivos de instrucciones. Como verás al explorar este proyecto, existen archivos para [actualizaciones de interfaz][ui-instructions] y [Astro][astro-instructions].

[ui-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md
[astro-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/astro.instructions.md
[awesome-copilot]: https://github.com/github/awesome-copilot
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support

## Explorar los archivos de instrucciones de este proyecto

Dedica un momento a leer los archivos que incluye el repositorio: hay un archivo principal `copilot-instructions.md` y una colección de archivos `*.instructions.md`.

1. Abre `.github/copilot-instructions.md`.
2. Examina la descripción del proyecto y las secciones **Agent notes**, **Code standards**, **Scripts** y **Repository Structure**.
3. Abre `.github/instructions` y explora las instrucciones de Astro, la capa de datos Drizzle, las pruebas y otros elementos.
4. Abre `.github/instructions/unit-tests.instructions.md` y observa el campo `applyTo`.
5. Revisa las instrucciones específicas para crear pruebas unitarias.
6. Abre `.github/instructions/drizzle.instructions.md` y desplázate hasta el final. Observa los enlaces a otros archivos de instrucciones y a archivos existentes del proyecto.

> [!NOTE]
> La sección **Code formatting requirements** documenta los estándares de programación del proyecto, pero todavía no exige documentación dentro del código. En los siguientes pasos añadirás reglas para comentarios TSDoc y cabeceras de archivo.

## Crear una rama para los cambios

Sigue las buenas prácticas y crea una rama para los cambios.

1. Vuelve al codespace.
2. Abre un terminal nuevo con <kbd>Control</kbd>+<kbd>\`</kbd> (Mac) o <kbd>Ctrl</kbd>+<kbd>\`</kbd> (Windows/Linux).
3. Crea y activa una rama nueva:

   ```bash
   git checkout -b custom-instructions
   ```

## Usar Copilot Chat antes de actualizar las instrucciones

1. Cierra las pestañas abiertas para que Copilot reciba solo el contexto necesario.
2. Abre `src/lib/publishers.ts`.
3. Selecciona **Agent** en el menú desplegable de agentes.

   ![Captura que muestra el selector de agente en la vista de Chat](../../../_images/shared-chat-mode-selector.png)
4. Envía:

   ```plaintext
   Create or update src/lib/publishers.ts with a data-access helper that returns a list of all publishers with the name and id for each. Apply the file changes.
   ```

5. Copilot explorará el proyecto y aplicará cambios en el ayudante y sus pruebas.
6. Observa que el ayudante propuesto es una función tipada que recibe un cliente `db` como primer argumento y devuelve una matriz tipada.
7. Comprueba que el código propuesto no incluye comentarios TSDoc ni una cabecera de archivo.

> [!CAUTION]
> Debido a que Copilot no es determinista, puede añadir comentarios incluso sin indicárselo. Si ocurre, la mejora de consistencia después de actualizar las instrucciones sigue siendo el objetivo.

## Añadir un nuevo estándar

`.github/copilot-instructions.md` proporciona información a nivel de proyecto. Añade las siguientes reglas debajo de los estándares existentes:

```markdown
- Every exported function should have a TSDoc comment describing its purpose, parameters, and return value.
- Before imports or any code, add a comment block to the file that explains its purpose.
```

Guarda `copilot-instructions.md`.

## Volver a ejecutar la solicitud

1. Vuelve a Copilot Chat y selecciona **New Chat**.
2. Abre de nuevo `src/lib/publishers.ts`.
3. Envía la misma solicitud anterior.
4. Comprueba que el archivo nuevo empieza con un bloque de comentarios parecido a:

   ```typescript
   /**
    * Ayudantes de acceso a datos de editores para la plataforma Tailspin Toys Crowd Funding.
    * Proporciona funciones para recuperar información de editores de la base de datos.
    */
   ```

5. Comprueba que la función incluye comentarios TSDoc parecidos a:

   ```typescript
   /**
    * Devuelve una lista de todos los editores con su identificador y nombre.
    *
    * @param db - Cliente de base de datos Drizzle.
    * @returns Una promesa que se resuelve con una matriz de objetos de editor.
    */
   ```

Has conseguido que Copilot siga un estándar nuevo y aplicarlo a código real.

## Confirmar las instrucciones y enviar la rama

1. Abre un terminal nuevo y ejecuta:

   ```bash
   git status
   ```

2. Prepara y confirma los cambios:

   ```bash
   git add .github/copilot-instructions.md src/lib/publishers.ts
   git commit -m "Add doc comment standards and publishers helper foundation"
   ```

3. Envía la rama:

   ```bash
   git push -u origin custom-instructions
   ```

## Crear y combinar una solicitud de incorporación de cambios

Pide a Copilot que encuentre la incidencia relacionada con las instrucciones, cree una solicitud de incorporación de cambios y la cierre:

```plaintext
Find the issue related to updating the instructions file. Create a new PR from the current branch, highlight that the PR closes that issue, and include that we also added the publishers helper foundation for the upcoming filtering work.
```

Después pide a Copilot que combine la solicitud y vuelva a `main`:

```plaintext
Merge the PR into main. Then return to main locally, and pull the latest code so we are up to date.
```

## Resumen y próximos pasos

Has explorado cómo Copilot recibe contexto de los archivos de instrucciones y has aplicado un nuevo estándar. A continuación, pondrás esas instrucciones a trabajar en [modo agente][next-lesson].

## Recursos

- [Archivos de instrucciones de GitHub Copilot][instruction-files]
- [Buenas prácticas para crear instrucciones personalizadas][instructions-best-practices]
- [5 consejos para escribir mejores instrucciones personalizadas][copilot-instructions-five-tips]
- [Instrucciones personalizadas personales][personal-instructions]
- [Awesome Copilot][awesome-copilot]

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-agent-mode/
[instruction-files]: https://code.visualstudio.com/docs/copilot/copilot-customization
[instructions-best-practices]: https://docs.github.com/enterprise-cloud@latest/copilot/using-github-copilot/coding-agent/best-practices-for-using-copilot-to-work-on-tasks#adding-custom-instructions-to-your-repository
[copilot-instructions-five-tips]: https://github.blog/ai-and-ml/github-copilot/5-tips-for-writing-better-custom-instructions-for-copilot/
[personal-instructions]: https://docs.github.com/copilot/customizing-copilot/adding-personal-custom-instructions-for-github-copilot
