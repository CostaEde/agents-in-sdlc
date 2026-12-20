---
title: "Ejercicio 2 - Añadir nuevas funcionalidades con el modo agente de Copilot"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

Las aplicaciones suelen requerir cambios coordinados en varios archivos y la ejecución de pruebas. El modo agente de Copilot puede explorar el proyecto, realizar los cambios necesarios, ejecutar tareas y corregir errores detectados.

> [!NOTE]
> El modo agente trabaja dentro del IDE y permite ciclos rápidos de revisión. El agente en la nube trabaja de forma asincrónica como parte del flujo de GitHub.

## Escenario

A medida que crece el catálogo de juegos, quieres permitir filtrar por categoría y editor. Ya existe un ayudante de editores y ahora terminarás el trabajo de capa de datos, interfaz y pruebas.

## Ejecuta el sitio de Tailspin Toys

Tailspin Toys es una aplicación Astro que representa páginas HTML estáticas y consulta una base de datos SQLite local mediante Drizzle ORM. Los componentes reutilizables viven en `src/lib/` y la interactividad utiliza scripts Astro pequeños con las API estándar del DOM.

### Inicia el sitio

El proyecto incluye una tarea `npm run dev` que inicia el servidor de Astro.

## Ejecuta el sitio

1. Vuelve a tu codespace y asegúrate de estar en `main`.
2. Crea una rama:

   ```bash
   git checkout main
   git pull
   git checkout -b filtering-vscode
   ```

3. Inicia el sitio:

   ```bash
   npm run dev
   ```

4. Abre `http://localhost:4321` desde el terminal.

## Examina el backlog

1. Abre una conversación nueva en Copilot Chat y selecciona **Agent**.
2. Selecciona un modelo disponible, como Claude Sonnet 4.5.
3. Pide a Copilot que muestre el backlog y priorice las incidencias:

   ```plaintext
   Please show me the backlog of items from my GitHub repository. Help me prioritize them based on those which will be most useful to the user.
   ```

## Implementa el filtrado

1. Revisa `.github/instructions/ui.instructions.md`.
2. Añade las instrucciones de interfaz al contexto de Copilot.
3. Selecciona **Agent** y envía:

   ```plaintext
   Please update the site to include filtering by publisher and category based on the requirements from the related GitHub issue in the backlog. A publishers helper already exists from the previous exercise, so preserve and refine that work as needed while completing the remaining data-layer, UI, and tests. Ensure all tests are passing before completion. The server is already running, so you do not need to start it up.
   ```

4. Revisa los archivos modificados y las pruebas que ejecuta Copilot.
5. Cuando estés satisfecho, selecciona **Keep**.

> [!CAUTION]
> Revisa siempre el código generado por Copilot o cualquier herramienta de IA.

## Resumen y siguientes pasos

Has utilizado el modo agente para implementar una funcionalidad a través de la interfaz, la capa de datos y las pruebas.

Siguiente, [probarás la funcionalidad con el servidor MCP de Playwright][next-lesson].

## Recursos

- [Modos Ask, Edit y Agent de Copilot][choose-mode]
- [Modo agente en VS Code][vs-code-agent-mode]

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-mcp/
[choose-mode]: https://github.blog/ai-and-ml/github-copilot/copilot-ask-edit-and-agent-modes-what-they-do-and-when-to-use-them/
[vs-code-agent-mode]: https://code.visualstudio.com/docs/copilot/chat/chat-agent-mode
