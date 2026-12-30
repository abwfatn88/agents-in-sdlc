---
title: "Ejercicio 0: Requisitos previos"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

Antes de empezar los ejercicios de VS Code, necesitas tener todo preparado. Crearás tu propia copia del repositorio Tailspin Toys, iniciarás un [codespace][codespaces] y confirmarás que GitHub Copilot Chat funciona en el editor.

## Configurar el repositorio del laboratorio

Para crear una copia del repositorio, crea una instancia a partir de la [plantilla][template-repository].

1. En una ventana nueva del navegador, navega a la [plantilla de Tailspin Toys][tailspin-template].
2. Selecciona **Use this template** y después **Create a new repository**.
3. Anota la ruta del repositorio creado, porque la utilizarás durante el laboratorio.

> [!NOTE]
> Al crear el repositorio a partir de la plantilla se genera automáticamente una cola de incidencias de GitHub.

## Crear un codespace

1. Navega al repositorio creado.
2. Selecciona el botón verde **Code**.
3. Selecciona la pestaña **Codespaces** y pulsa **+** para crear un codespace.

El codespace tardará varios minutos en prepararse.

> [!CAUTION]
> Volverás al codespace en futuros ejercicios. De momento, déjalo abierto.

## Usar GitHub Copilot Chat y el modo agente

Para usar Copilot Chat, la extensión debe estar instalada en el IDE.

> [!TIP]
> Si no tienes instalada la extensión, puedes [instalarla desde Visual Studio Marketplace][copilot-chat-extension]. También puedes abrir la vista Extensions, buscar **GitHub Copilot Chat** y seleccionar **Install**.

1. Vuelve al codespace.
2. Si Copilot Chat no aparece a la derecha del editor, selecciona el icono de Copilot Chat.
3. Escribe «Hello world» en la ventana de chat y pulsa <kbd>Enter</kbd>.
4. Si no estás autenticado, sigue las instrucciones para iniciar sesión en tu cuenta de GitHub.
5. Después de autenticarte, debería aparecer la ventana de Copilot Chat.

## Resumen

Has creado una copia del repositorio del laboratorio y has iniciado el codespace que utilizarás al escribir código.

## Próximo paso

Vamos a comenzar a trabajar con Copilot. Continúa con [Ejercicio 1 - Instrucciones personalizadas][next-lesson].

## Recursos

- [Introducción a GitHub Codespaces][codespaces]
- [Crear un repositorio a partir de una plantilla][template-repository]
- [Introducción a Codespaces][codespaces-quickstart]

[tailspin-template]: https://github.com/github-samples/tailspin-toys
[template-repository]: https://docs.github.com/repositories/creating-and-managing-repositories/creating-a-template-repository
[codespaces]: https://github.com/features/codespaces
[codespaces-quickstart]: https://docs.github.com/codespaces/getting-started/quickstart
[copilot-chat-extension]: https://marketplace.visualstudio.com/items?itemName=GitHub.copilot-chat
[next-lesson]: ../1-custom-instructions/
