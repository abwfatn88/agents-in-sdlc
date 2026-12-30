---
title: "Ejercicio 1 - Instrucciones personalizadas (agente en la nube)"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← Lección anterior: Requisitos previos][previous-lesson] · [Siguiente lección: Agente en la nube de Copilot →][next-lesson]

El contexto es clave cuando se trabaja con IA generativa. Si una tarea debe hacerse de una forma concreta o Copilot necesita información general, debes asegurarte de que ese contexto esté disponible. Los [archivos de instrucciones][instruction-files] permiten indicar no solo qué quieres hacer, sino cómo quieres que se haga.

En este ejercicio podrás:

- explorar cómo el contexto específico del proyecto, las pautas de programación y los estándares de documentación llegan a Copilot mediante las instrucciones personalizadas del repositorio y los archivos con alcance por ruta;
- añadir un nuevo estándar global al archivo `.github/copilot-instructions.md`.

> [!NOTE]
> A diferencia de los talleres de VS Code y CLI, aquí no ejecutarás una comprobación antes/después: el agente en la nube de Copilot trabaja de forma asincrónica en incidencias de GitHub, por lo que su efecto es difícil de demostrar en paralelo. Verás la influencia del archivo de instrucciones después, al revisar las solicitudes de incorporación de cambios.

## Archivos de instrucciones

Como cualquier buena empresa de desarrollo, Tailspin Toys tiene directrices y requisitos para las prácticas de desarrollo. Incluyen pruebas unitarias para la capa de datos, una interfaz moderna en modo oscuro, comentarios TSDoc en el código y comentarios de cabecera que describan cada archivo.

Las instrucciones personalizadas permiten proporcionar contexto y preferencias para que Copilot comprenda mejor el estilo y los requisitos de programación. Puedes crear instrucciones para todo el repositorio o para tipos concretos de archivos.

Hay dos tipos de archivos:

- `.github/copilot-instructions.md`, enviado a Copilot en todas las solicitudes para el repositorio;
- `.github/instructions/*.instructions.md`, que proporciona pautas para lenguajes, tipos de archivo o tareas concretas.

> [!NOTE]
> Cuando trabajas en el IDE, las instrucciones solo se usan para la generación de código en Copilot Chat, no para completar código o sugerir cambios posteriores. Copilot Chat, Copilot CLI y el agente en la nube usan los archivos del repositorio y los archivos con `applyTo`.

## Explorar las instrucciones de este proyecto

1. Abre `.github/copilot-instructions.md`.
2. Examina las secciones **Agent notes**, **Code standards**, **Scripts** y **Repository Structure**.
3. Abre `.github/instructions` y explora las instrucciones de Astro, Drizzle y pruebas.
4. Abre `.github/instructions/unit-tests.instructions.md` y revisa el campo `applyTo`.
5. Abre `.github/instructions/drizzle.instructions.md` y observa cómo enlaza con otros archivos y ejemplos.

> [!NOTE]
> La sección **Code formatting requirements** todavía no exige documentación dentro del código. En los siguientes pasos añadirás reglas para comentarios TSDoc y cabeceras de archivo.

## Añadir un nuevo estándar del repositorio

Crearás una rama, editarás `.github/copilot-instructions.md` y después enviarás el cambio a `main`.

1. Desde el terminal del codespace, crea y activa una rama:

   ```bash
   git checkout -b custom-instructions-cloud
   ```

2. Reabre `.github/copilot-instructions.md`.
3. Localiza la sección **Code formatting requirements** y añade estas líneas debajo de los estándares existentes:

   ```markdown
   - Every exported function should have a TSDoc comment describing its purpose, parameters, and return value.
   - Before imports or any code, add a comment block to the file that explains its purpose.
   ```

4. Guarda el archivo.

> [!TIP]
> Las instrucciones a nivel de repositorio son el lugar adecuado para estándares globales como esta regla de documentación.

## Confirmar, enviar y combinar la actualización

El agente en la nube lee las instrucciones de la rama que se usa como objetivo de una incidencia. Tus cambios deben llegar a `main` para que el agente los encuentre.

1. Prepara y confirma:

   ```bash
   git add .github/copilot-instructions.md
   git commit -m "Add doc comment and file-header standards to copilot instructions"
   ```

2. Envía la rama:

   ```bash
   git push -u origin custom-instructions-cloud
   ```

3. Abre una solicitud de incorporación de cambios de `custom-instructions-cloud` a `main` en github.com y combínala.

> [!TIP]
> Puedes confirmar directamente en `main` si lo prefieres. El uso de una rama refleja más de cerca el flujo de un proyecto real.

## Resumen y próximos pasos

Has explorado cómo Copilot obtiene contexto de los archivos de instrucciones y has añadido un nuevo estándar global a `.github/copilot-instructions.md`. Verás aplicado ese estándar en las solicitudes que genere el agente en la nube durante el resto del taller.

A continuación, [asignarás tu primera incidencia al agente en la nube de Copilot][next-lesson].

## Recursos

- [Instrucciones personalizadas de GitHub Copilot][instruction-files]
- [Buenas prácticas para crear instrucciones personalizadas][instructions-best-practices]
- [Consejos para escribir mejores instrucciones personalizadas][copilot-instructions-five-tips]
- [Awesome Copilot][awesome-copilot]

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-cloud-agent/
[instruction-files]: https://docs.github.com/copilot/customizing-copilot/about-customizing-github-copilot-chat-responses
[instructions-best-practices]: https://docs.github.com/enterprise-cloud@latest/copilot/using-github-copilot/coding-agent/best-practices-for-using-copilot-to-work-on-tasks#adding-custom-instructions-to-your-repository
[copilot-instructions-five-tips]: https://github.blog/ai-and-ml/github-copilot/5-tips-for-writing-better-custom-instructions-for-copilot/
[awesome-copilot]: https://awesome-copilot.github.com/
