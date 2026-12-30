---
title: "Ejercicio 5 - Iterar sobre el trabajo de GitHub Copilot"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← Lección anterior: Gestión de agentes][previous-lesson]

Los fundamentos del diseño de software y de DevOps no cambian por el uso de IA generativa. Hay que revisar el código generado y seguir el proceso habitual de DevOps.

## Revisar la documentación generada

Abre la solicitud de incorporación de cambios que añadió documentación al código.

1. Selecciona **Pull Requests** y abre la solicitud creada por Copilot.
2. Revisa la pestaña **Files changed**.
3. Comprueba los comentarios TSDoc, las convenciones de TypeScript y las cabeceras de archivo.
4. Si hay flujos de trabajo esperando aprobación, selecciona **Approve and run workflows**.

![Aprobar y ejecutar flujos de trabajo](../../../_images/shared-approve-workflows.png)

## Solicitar cambios a Copilot

Puedes comentar en una solicitud de incorporación de cambios o en una línea concreta del código y etiquetar `@copilot`. Copilot iniciará una sesión nueva para atender el comentario.

Puedes pedir, por ejemplo:

- cabeceras de comentario en todos los archivos;
- comentarios TSDoc en los archivos TypeScript y Astro;
- un README que describa la estructura de la aplicación.

Después de los cambios, vuelve a revisar el diff y convertir la solicitud de borrador a lista para revisión.

## Revisar los juegos relacionados

Abre la solicitud que implementa la función de juegos relacionados.

1. Revisa los archivos modificados.
2. Comprueba el ayudante de acceso a datos, la sección de juegos relacionados y el manejo del caso sin resultados.
3. Aprueba los flujos de trabajo si están pendientes.
4. Opcionalmente, cambia a la rama creada por Copilot en el Codespace y prueba la función.

## Revisar las funciones de accesibilidad

Revisa la solicitud que implementa el modo de alto contraste y el modo claro.

1. Comprueba los componentes que permiten cambiar de modo.
2. Comprueba el uso de `localStorage`.
3. Revisa los cambios de CSS y los atributos ARIA.
4. Prueba la navegación con teclado y persiste las preferencias después de recargar.

## Resumen y próximos pasos

Has completado el taller del agente en la nube. Has asignado incidencias, creado y utilizado agentes personalizados, supervisado una sesión, revisado solicitudes de incorporación de cambios y solicitado correcciones.

En tu propio repositorio puedes probar:

- asignar a Copilot una incidencia de refactorización o cobertura de pruebas;
- crear un agente personalizado para otro dominio;
- configurar `copilot-setup-steps.yml` para otra tecnología.

[previous-lesson]: ../4-managing-agents/
