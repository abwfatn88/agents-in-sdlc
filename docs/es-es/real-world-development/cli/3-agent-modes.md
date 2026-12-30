---
title: "Lección 3 - Modos de agente: Plan y piloto automático"
description: "Usa Plan para acordar un enfoque, el piloto automático para crear el filtrado a partir de una incidencia y el modo Interactive para revisar el resultado."
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

Comenzamos por añadir una función pequeña a nuestro proyecto, pero los cambios mayores requieren un proceso más sólido. Por suerte, GitHub Copilot CLI está diseñado para integrarse con el flujo existente de una organización y garantizar que construyamos las cosas correctas de la manera adecuada. Esta es la primera de varias lecciones en las que seguirás un proceso típico de desarrollo dirigido por agentes: partirás de una incidencia, acordarás un plan, generarás el código, validarás que sea correcto y que la función se comporte como se espera, y acabarás por combinarla.

> [!NOTE]
> Utilizarás la misma conversación y rama mientras continúas con el flujo de la función. Normalmente tendrías ramas o solicitudes de incorporación de cambios distintas para distintos tipos de archivos, pero usaremos este atajo para concentrarnos en los conceptos principales.

En esta lección podrás:

- iniciar una conversación nueva de Copilot a partir de una incidencia de GitHub;
- definir los requisitos en el modo Plan;
- implementar la función nueva con el modo Autopilot;
- revisar el código;
- validar la función manualmente en un navegador reenviado.

A medida que continúes con esta función, actualizarás las instrucciones del repositorio, personalizarás la skill `quality-checks`, añadirás validación con MCP, crearás un agente de control de calidad y abrirás la solicitud de incorporación de cambios.

## Escenario

El catálogo de Tailspin Toys está creciendo y las personas que lo visitan necesitan limitar los juegos por categoría y editor. La incidencia de la cola describe la función, pero detalles como la combinación de categorías requieren acuerdo antes de escribir código. Usarás el modo Plan para resolver estas decisiones y después autorizarás una implementación acotada con Autopilot.

## Fundamentos

Introducir agentes de programación con IA en el flujo de desarrollo no cambia los fundamentos. Si acaso, los hace aún más importantes. La mayoría de los desarrolladores sigue un flujo parecido:

1. Empezar desde una incidencia que describe lo que hay que hacer.
2. Crear un plan de lo que se debe construir.
3. Crear y revisar el código.
4. Ejecutar las pruebas para validar el código.
5. Validar manualmente la nueva función.
6. Crear una solicitud de incorporación de cambios.
7. Cuando el código haya sido revisado y el proceso de integración continua haya finalizado, combinarlo.

> [!NOTE]
> Según el equipo y la organización, los detalles exactos pueden variar, pero la mayoría sigue esta secuencia.

Al mantener este enfoque estándar, te aseguras de que el código generado por IA cumple los requisitos establecidos y pasa por el mismo proceso de revisión que el código escrito a mano.

## Modos de conversación

El **modo de conversación** controla cuánta autonomía tiene el agente. Pulsa <kbd>Shift</kbd>+<kbd>Tab</kbd> para cambiar entre modos:

- **Interactive**: tú y el agente trabajáis juntos. El agente propone cambios y espera tus indicaciones antes de continuar.
- **Plan**: el agente crea primero un plan y no puede editar los archivos del proyecto.
- **Autopilot**: el agente trabaja de forma autónoma: escribe código, ejecuta pruebas y itera hasta completar la tarea.

Empieza en el modo Plan, revisa el plan y después usa Autopilot para implementarlo.

## Empezar desde la incidencia

Antes de empezar el trabajo de filtrado, vuelve a tu Codespace y prepara el repositorio y el terminal.

1. Vuelve a tu Codespace. Si está detenido, reinícialo antes de continuar.
2. Confirma que la solicitud de incorporación de cambios de la calificación con estrellas está combinada.
3. Si el terminal no está abierto, pulsa <kbd>Control</kbd>+<kbd>\`</kbd> (Mac) o <kbd>Ctrl</kbd>+<kbd>\`</kbd> (Windows/Linux).
4. Actualiza `main` y crea una rama para el trabajo de filtrado:

   ```bash
   git checkout main
   git pull --ff-only
   git checkout -b game-filters-cli
   ```

5. Inicia Copilot CLI:

   ```bash
   copilot --yolo
   ```

6. Pulsa <kbd>Tab</kbd> dos veces para abrir la pestaña **Issues**.
7. Pulsa <kbd>A</kbd> para mostrar todas las incidencias.
8. Usa las flechas para seleccionar la incidencia titulada **Allow users to filter games by category and publisher**.
9. Pulsa <kbd>C</kbd> para añadir la incidencia a la solicitud y volver a la pestaña **Session**.

Observa que la solicitud ahora comienza con `#7` o un número parecido. El símbolo `#` permite incorporar una incidencia o una solicitud de incorporación de cambios de GitHub al contexto.

## Planificar la función de filtrado

La planificación te permite definir el enfoque de implementación antes de entregar la tarea a Copilot. Conviene dedicar tiempo a planificar las tareas complejas. Cambia al modo Plan y pide a Copilot que cree el plan.

1. Pulsa <kbd>Shift</kbd>+<kbd>Tab</kbd> para cambiar al modo Plan. Confirma que el indicador bajo la solicitud muestra **Plan**.
2. Después de la referencia a la incidencia añadida antes, introduce la siguiente solicitud:

   ```plaintext
   Create a plan for implementing this feature.
   ```

Copilot empieza a construir el plan: primero explorará el proyecto y después determinará el mejor enfoque.

3. Durante el proceso, Copilot puede hacer preguntas sobre el funcionamiento de los filtros. Respóndelas según tus preferencias. ¡No hay respuestas incorrectas!
4. Cuando el plan esté completo, pulsa <kbd>Control</kbd>+<kbd>E</kbd> (Mac) o <kbd>Ctrl</kbd>+<kbd>E</kbd> (Windows/Linux) para ampliarlo.
5. Desplázate hacia arriba y hacia abajo para revisar el plan.
6. Pide a Copilot que revise cualquier parte que no coincida con tus decisiones.

## Aprobar Autopilot

Con el plan creado y revisado, es el momento de implementarlo. Deja que Copilot haga su trabajo con el modo Autopilot.

Autopilot permite a Copilot iterar sobre el problema hasta que considere que está completo.

1. Selecciona **Accept plan and build on autopilot (recommended)** o la opción con un nombre parecido en la versión instalada.
2. Confirma que el indicador bajo la solicitud muestra **Autopilot**.
3. Observa cómo Copilot itera sobre el plan establecido, genera código y ejecuta las pruebas.

> [!NOTE]
> La aprobación puede iniciar la implementación inmediatamente, así que revisa primero el plan. Si Copilot informa de dependencias ausentes o un conflicto de puerto, resuelve el problema de configuración antes de considerar que las comprobaciones están completas.

## Revisar y comprobar la implementación

Una vez generado el código, debe revisarse antes de combinarlo, como cualquier otro código. Revisaremos el código y ejecutaremos el sitio para asegurarnos de que todo funciona.

1. Pulsa <kbd>Shift</kbd>+<kbd>Tab</kbd> para entrar en el modo Interactive. Confirma que el indicador ya no muestra **Plan** ni **Autopilot**.
2. Introduce `/diff` y revisa la implementación del filtrado y las pruebas.
3. Compara el resultado con la incidencia y las decisiones que tomaste durante la planificación.
4. Cuando hayas revisado el código, pulsa <kbd>Esc</kbd> para salir de la vista de diferencias.
5. Revisa la salida de las comprobaciones del proyecto y pide a Copilot que resuelva los errores.

## Explorar la nueva función

El código parece correcto, pero ¿funciona? Iniciaremos la aplicación como hicimos antes y abriremos el sitio a través del puerto reenviado por Codespaces.

1. Pide a Copilot que inicie la aplicación:

   ```plaintext
   Start the app so I can try the filtering feature in my browser. Tell me the URL and leave the server running.
   ```

2. Cuando Codespaces indique que el puerto `4321` está disponible, selecciona **Open in Browser**.
3. Prueba el filtrado por categoría, el filtrado por editor y las combinaciones acordadas en el plan.
4. Confirma que el restablecimiento y el comportamiento sin resultados coinciden con la incidencia y tus decisiones.
5. Vuelve a tu Codespace y pide a Copilot que detenga el servidor de desarrollo iniciado.

## Resumen y próximos pasos

Has utilizado distintos modos de conversación para crear y revisar una función. En esta lección:

- has iniciado una conversación nueva de Copilot a partir de una incidencia de GitHub;
- has definido los requisitos en el modo Plan;
- has implementado la función nueva con Autopilot;
- has revisado el código;
- has validado la función manualmente en un navegador reenviado.

A continuación, profundizaremos en cómo se genera el código y en cómo asegurar que siga las prácticas documentadas mediante [instrucciones personalizadas][next-lesson].

## Recursos

- [Piloto automático en GitHub Copilot CLI][autopilot]
- [Referencia de comandos de Copilot CLI][cli-reference]

[autopilot]: https://docs.github.com/copilot/concepts/agents/copilot-cli/autopilot
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
[previous-lesson]: ../2-add-star-rating/
[next-lesson]: ../4-custom-instructions/
