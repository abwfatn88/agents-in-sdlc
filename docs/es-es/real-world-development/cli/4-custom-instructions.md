---
title: "Lección 4 - Orientar a Copilot con instrucciones personalizadas"
description: "Explora las instrucciones del repositorio, añade un estándar de documentación y aplícalo al código de filtrado."
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

El contexto es clave cuando se trabaja con IA generativa. Si una tarea debe hacerse de una forma concreta, esa orientación debe estar disponible para Copilot. Los [archivos de instrucciones][instruction-files] describen no solo **qué** código quieres, sino **cómo** debe estructurarse. Ahora que has creado el filtrado, explorarás las instrucciones que Copilot utilizó, añadirás un estándar de documentación y lo aplicarás al código.

En esta lección podrás:

- explorar cómo las instrucciones del repositorio y los archivos de instrucciones con alcance por ruta llegan al agente;
- actualizar el archivo de instrucciones para garantizar que se sigan los estándares de código;
- observar el impacto de los archivos de instrucciones en el código.

## Escenario

Como cualquier buena empresa de desarrollo, Tailspin Toys dispone de un conjunto de directrices y requisitos para las prácticas de desarrollo. Estos incluyen:

- Los comentarios deben explicar la intención y las decisiones no evidentes, no repetir el código.
- Las funciones exportadas en `db/` y `src/lib/` deben documentar su propósito, sus parámetros y el valor de retorno con comentarios TSDoc/JSDoc, incluido un argumento `db` inyectable cuando exista.
- Los componentes reutilizables de Astro deben documentar sus contratos `Props` y los comentarios deben mantenerse actualizados cuando cambie el código relacionado.
- Deben conservarse las pautas existentes de formato y lint.

Mediante los archivos de instrucciones te asegurarás de que Copilot disponga de la información correcta para realizar las tareas de acuerdo con las prácticas destacadas.

## Archivos de instrucciones

Las instrucciones personalizadas permiten proporcionar contexto y preferencias a Copilot, de modo que pueda comprender mejor tu estilo de programación y tus requisitos. Esta función puede ayudarte a orientar a Copilot hacia sugerencias y fragmentos de código más relevantes. Puedes indicar convenciones de programación, bibliotecas e incluso los tipos de comentarios que prefieres incluir. Puedes crear instrucciones para todo el repositorio o para tipos concretos de archivo y contexto de tareas.

Hay dos tipos de archivos de instrucciones:

- `.github/copilot-instructions.md`, un único archivo de instrucciones enviado a Copilot en todas las solicitudes realizadas para el repositorio. Debe contener información general del proyecto relevante para la mayoría de las solicitudes.
- Los archivos `.github/instructions/*.instructions.md`, que proporcionan pautas para lenguajes, tipos de archivo o tareas concretas.

> [!NOTE]
> Los demás formatos de instrucciones y su compatibilidad varían según el entorno. Consulta la [referencia de soporte de instrucciones personalizadas][custom-instructions-support] antes de depender de un formato concreto.

## Explorar los archivos de instrucciones personalizadas de este proyecto

Para empezar, el proyecto incluye un conjunto de archivos de instrucciones. Exploraremos qué contiene antes de realizar un cambio y observaremos su efecto.

1. Vuelve a tu Codespace.
2. En el editor de Codespaces, pero no en el terminal, abre `.github/copilot-instructions.md`.
3. Explora el archivo y fíjate en la descripción breve del proyecto y sus pautas de código. Estas instrucciones se aplican a cada interacción con Copilot en este repositorio.
4. Abre la carpeta `.github/instructions` y explora los archivos. Verás instrucciones para archivos Astro, la capa de datos Drizzle, las pruebas y otros elementos.
5. Abre `.github/instructions/unit-tests.instructions.md`. Fíjate en el campo `applyTo` que aparece al principio; establece un glob que determina a qué archivos se aplican las instrucciones.
6. Abre `.github/instructions/drizzle.instructions.md` y revisa sus enlaces a otros archivos de instrucciones y a archivos existentes del proyecto. Esto permite dividir conjuntos grandes de instrucciones en archivos reutilizables y dirigir a Copilot hacia ejemplos que debe seguir.

## Actualizar los archivos de instrucciones para coincidir con las pautas del equipo

Aunque los archivos existentes son un buen comienzo, todavía existe una ausencia. Modificaremos el archivo principal `copilot-instructions.md` para garantizar que los comentarios TSDoc se añadan al nuevo TypeScript generado.

1. En `.github/copilot-instructions.md`, encuentra la sección titulada **Code formatting guidance**, que debería estar cerca de la línea 35.
2. Añade el siguiente elemento como último bullet:

   ```markdown
   - All new TypeScript should contain TSDocs comments for documentation purposes.
   ```

El archivo se guardará automáticamente.

## Usar la orientación actualizada

Copilot CLI carga las instrucciones del repositorio cuando empieza una conversación. Después de guardar las instrucciones actualizadas, sal de la conversación y reanuda la conversación de filtrado para que Copilot se inicie con la orientación nueva sin perder el contexto de la función.

1. Si la conversación de filtrado sigue abierta, introduce `/exit` para cerrarla. Copilot CLI guarda las conversaciones automáticamente.
2. Desde la raíz del repositorio y en la rama `game-filters-cli`, reanuda la conversación guardada:

   ```bash
   copilot --resume
   ```

   Si se solicita, selecciona la conversación de filtrado y confirma que la rama `game-filters-cli` esté activada.
3. Pide a Copilot que aplique la orientación actualizada:

   ```plaintext
   We just updated our instructions and code guidance. Can you please update the code you generated to match that guidance?
   ```

4. Introduce `/diff` y lee los archivos TypeScript modificados. Fíjate en los comentarios TSDoc nuevos y confirma que explican correctamente el código.

## Resumen y próximos pasos

Has explorado cómo Copilot CLI obtiene contexto de los archivos de instrucciones y has aplicado un nuevo estándar a tu función. En concreto:

- has explorado cómo las instrucciones del repositorio y los archivos con alcance por ruta llegan al agente;
- has actualizado el archivo de instrucciones para garantizar que se sigan los estándares de código;
- has observado el impacto de los archivos de instrucciones en el código.

A continuación, [personalizarás y ejecutarás la skill reusable `quality-checks`][next-lesson] para asegurarte de que se ejecuten siempre el lint y las pruebas.

## Recursos

- [Añadir instrucciones personalizadas a Copilot CLI][instruction-files]
- [Compatibilidad con instrucciones personalizadas][custom-instructions-support]
- [Buenas prácticas para crear instrucciones personalizadas][instructions-best-practices]
- [Awesome Copilot: colección de recursos][awesome-copilot]

[instruction-files]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot/add-custom-instructions
[instructions-best-practices]: https://docs.github.com/copilot/concepts/prompting/response-customization#writing-effective-custom-instructions
[awesome-copilot]: https://awesome-copilot.github.com/
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support
[previous-lesson]: ../3-agent-modes/
[next-lesson]: ../5-agent-skills/
