---
title: "Lección 9 - Comandos rápidos en GitHub Copilot CLI"
description: "Explora los comandos rápidos para gestionar el contexto, seleccionar modelos, compartir sesiones y delegar opcionalmente a la nube."
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

Como cualquier buena herramienta de CLI, GitHub Copilot CLI incluye numerosos comandos rápidos para interactuar con ella. Estos comandos exponen funcionalidades avanzadas, información interna y opciones de configuración adicionales. Ya has usado comandos como `/diff`, `/mcp`, `/skills`, `/agent` y `/pr`. Ahora exploraremos algunos más.

En esta lección:

- usarás `/context` y `/compact` para ver cómo Copilot gestiona el contexto;
- usarás `/model` para explorar los modelos disponibles;
- aprenderás cómo `/share` puede exportar o compartir una sesión;
- explorarás opciones para trabajo paralelo, árboles de trabajo y delegación al agente en la nube.

## Escenario

Has completado el flujo principal de CLI. Ahora veremos algunas capacidades adicionales: gestión del contexto, cambio de modelos, uso compartido de sesiones y delegación opcional al [agente de GitHub Copilot en la nube][about-cloud-agent].

## Explora el contexto de Copilot CLI

1. Vuelve a tu Codespace y inicia Copilot CLI desde la raíz del repositorio.
2. Introduce:

   ```plaintext
   /context
   ```

3. Anota el modelo, el uso actual de tokens y cómo se divide el contexto.
4. Compacta la conversación:

   ```plaintext
   /compact
   ```

5. Introduce `/context` de nuevo y compara el resultado.

> [!NOTE]
> Copilot CLI compacta automáticamente el contexto cuando se llena la ventana. Usa `/compact` para elegir el momento. Usa `/clear` o `/new` al cambiar a una tarea no relacionada y quieres una conversación nueva.

## Elige tu modelo

1. Introduce:

   ```plaintext
   /model
   ```

2. Explora los modelos disponibles y la información de uso.
3. Conserva el modelo actual, selecciona otro o pulsa <kbd>Esc</kbd> para cerrar la lista.

## Comparte una sesión

La colaboración y el intercambio de aprendizajes ayudan a todo el equipo a mejorar el uso de las herramientas de IA. `/share` puede exportar una sesión a Markdown o HTML, crear un enlace compartible o publicar un gist de GitHub.

1. Introduce `/help` y revisa las opciones de `/share` disponibles en tu versión.
2. Si quieres compartir la sesión, elige el destino adecuado, como `/share file` para exportarla a Markdown.
3. Revisa el contenido exportado antes de enviarlo a alguien o publicar un gist.

No publiques enlaces o gists con contenido que tu equipo no tenga previsto compartir.

## Opcional: escala el trabajo o delega

Las herramientas principales del taller ya están completas. Copilot CLI también proporciona comandos para tareas mayores:

- `/fleet` divide subtareas independientes entre subagentes y las ejecuta en paralelo;
- `/worktree` crea un árbol de trabajo Git aislado;
- `/delegate` envía una tarea al agente de GitHub Copilot en la nube.

Estos comandos son opcionales porque pueden crear trabajo adicional. Antes de utilizarlos, empieza una tarea nueva y bien acotada y revisa el resultado.

## Resumen y siguientes pasos

Has usado comandos rápidos para configurar Copilot CLI, compartir sesiones y ver su funcionamiento interno.

Ahora, [repasa lo aprendido][next-lesson] y descubre qué puedes explorar después.

## Recursos

- [Referencia de comandos de Copilot CLI][cli-reference]
- [Gestión del contexto en Copilot CLI][context-management]
- [Acerca del agente de GitHub Copilot en la nube][about-cloud-agent]

[previous-lesson]: ../8-create-pull-request/
[next-lesson]: ../10-review/
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
[context-management]: https://docs.github.com/copilot/concepts/agents/copilot-cli/context-management
[about-cloud-agent]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
