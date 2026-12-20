---
title: "Ejercicio 0: Requisitos previos"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

Antes de comenzar los ejercicios de VS Code, prepara el entorno. Crearás tu propia copia del repositorio Tailspin Toys, iniciarás un [codespace][codespaces] y comprobarás que GitHub Copilot Chat funciona en el editor.

## Configura el repositorio del taller

1. Abre el [repositorio plantilla de Tailspin Toys][tailspin-template] en una ventana nueva.
2. Selecciona **Use this template** y, después, **Create a new repository**.

   ![Botón Use this template](../../../_images/ex0-use-template.png)

3. Crea el repositorio en una organización donde tengas acceso a GitHub Copilot o en tu cuenta personal.
4. Anota la ruta del repositorio (**organization-or-user-name/repository-name**), que necesitarás durante el taller.

   ![Configuración del repositorio creado a partir de la plantilla](../../../_images/ex0-repository-settings.png)

> [!NOTE]
> Al crear el repositorio desde la plantilla, se genera automáticamente un backlog de incidencias. Trabajarás con esas incidencias; no necesitas crear ninguna.

## Crea un codespace

[GitHub Codespaces][codespaces] es un entorno de desarrollo basado en la nube que permite escribir, ejecutar y depurar código desde el navegador.

1. Abre el repositorio creado.
2. Selecciona el botón verde **Code**.
3. Abre la pestaña **Codespaces** y selecciona **+** para crear un Codespace.

   ![Crear un codespace](../../../_images/ex0-create-codespace.png)

> [!CAUTION]
> Conserva el codespace abierto en una pestaña del navegador. Lo volverás a utilizar en ejercicios posteriores.

> [!NOTE]
> Este taller puede ejecutarse dentro de un codespace o de un [dev container][dev-containers]. Ambas opciones incluyen los requisitos necesarios.

## Utiliza Copilot Chat y el modo agente

Necesitas tener instalada la extensión GitHub Copilot Chat. Normalmente ya estará disponible en un codespace.

1. Vuelve al codespace.
2. Si Copilot Chat no aparece a la derecha del editor, selecciona el icono de Copilot Chat.
3. Escribe «Hello world» en Copilot Chat y pulsa <kbd>Intro</kbd>.
4. Si te pide autenticarte, inicia sesión en tu cuenta de GitHub y sigue las instrucciones.
5. Comprueba que aparece la ventana de Copilot Chat.

> [!TIP]
> Si no tienes instalada la extensión, puedes [instalarla desde Visual Studio Code Marketplace][copilot-chat-extension].

## Resumen

Has creado una copia del repositorio y preparado un codespace para las próximas prácticas.

## Siguiente paso

Continúa con [Ejercicio 1: Instrucciones personalizadas][next-lesson].

## Recursos

- [Información general de GitHub Codespaces][codespaces]
- [Crear un repositorio desde una plantilla][template-repository]
- [Primeros pasos con Codespaces][codespaces-quickstart]

[tailspin-template]: https://github.com/github-samples/tailspin-toys
[template-repository]: https://docs.github.com/repositories/creating-and-managing-repositories/creating-a-template-repository
[codespaces]: https://github.com/features/codespaces
[codespaces-quickstart]: https://docs.github.com/codespaces/getting-started/quickstart
[dev-containers]: https://code.visualstudio.com/docs/devcontainers/containers
[copilot-chat-extension]: https://marketplace.visualstudio.com/items?itemName=GitHub.copilot-chat
[next-lesson]: ../1-custom-instructions/
