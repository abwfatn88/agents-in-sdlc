---
title: "Ejercicio 0: Requisitos previos"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

Antes de comenzar los ejercicios del agente en la nube de Copilot, prepara tu entorno. Crearás tu propia copia del repositorio Tailspin Toys y iniciarás un [codespace][codespaces] que podrás utilizar para editar archivos de instrucciones y revisar el trabajo generado por el agente.

## Configurar el repositorio del laboratorio

Para crear una copia del repositorio con el código que utilizarás, debes crear una instancia a partir de la [plantilla][template-repository]. La instancia nueva contendrá todos los archivos necesarios para el laboratorio y la usarás a lo largo de los ejercicios.

1. En una ventana nueva del navegador, navega a la [plantilla de Tailspin Toys][tailspin-template].
2. Crea tu propia copia del repositorio seleccionando el botón **Use this template** de la página del laboratorio y después **Create a new repository**.

   ![Botón Use this template](../../../_images/ex0-use-template.png)

3. Si realizas el taller como parte de un evento dirigido por GitHub o Microsoft, sigue las instrucciones de los mentores. En otro caso, crea el repositorio nuevo dentro de una organización en la que tengas acceso a GitHub Copilot.

   ![Configuración del repositorio creado a partir de la plantilla](../../../_images/ex0-repository-settings.png)

4. Anota la ruta del repositorio creado (**organization-or-user-name/repository-name**), ya que la utilizarás más adelante.

## Crear un codespace

A continuación, utilizarás un codespace para completar los ejercicios del laboratorio.

[GitHub Codespaces][codespaces] es un entorno de desarrollo basado en la nube que permite escribir, ejecutar y depurar código directamente desde el navegador. Incluye un IDE completo compatible con varios lenguajes de programación, extensiones y herramientas.

1. Navega al repositorio creado.
2. Selecciona el botón verde **Code**.

   ![Botón Code](../../../_images/ex0-code-button.png)

3. Selecciona la pestaña **Codespaces** y pulsa el botón **+** para crear un codespace nuevo.

   ![Crear un codespace nuevo](../../../_images/ex0-create-codespace.png)

La creación del codespace tarda varios minutos, aunque es mucho más rápida que instalar manualmente todos los servicios. Puedes utilizar este tiempo para explorar otras funciones de GitHub Copilot, que veremos a continuación.

> [!CAUTION]
> Volverás al codespace en un ejercicio futuro. De momento, déjalo abierto en una pestaña del navegador.

> [!NOTE]
> Este taller está diseñado para ejecutarse dentro de un codespace o de un [contenedor de desarrollo][dev-containers] local. Ambos garantizan que el entorno tenga instalados los requisitos previos necesarios. Si prefieres ejecutar el taller localmente, abre el repositorio clonado en VS Code y selecciona **Reopen in Container** cuando se solicite. VS Code construirá el mismo contenedor de desarrollo que utiliza el codespace.

## Resumen

¡Enhorabuena! Has creado una copia del repositorio del laboratorio y has iniciado la creación de tu codespace, que utilizarás mientras trabajas con el agente en la nube de Copilot.

## Próximo paso

Vamos a añadir las instrucciones personalizadas que seguirá el agente en la nube. Continúa con [Ejercicio 1 - Instrucciones personalizadas][next-lesson].

## Recursos

- [Introducción a GitHub Codespaces][codespaces]
- [Crear un repositorio a partir de una plantilla][template-repository]
- [Primeros pasos con Codespaces][codespaces-quickstart]

[tailspin-template]: https://github.com/github-samples/tailspin-toys
[template-repository]: https://docs.github.com/repositories/creating-and-managing-repositories/creating-a-template-repository
[codespaces]: https://github.com/features/codespaces
[dev-containers]: https://code.visualstudio.com/docs/devcontainers/containers
[codespaces-quickstart]: https://docs.github.com/codespaces/getting-started/quickstart
[next-lesson]: ../1-custom-instructions/
