---
title: "Ejercicio 3 - Probar la funcionalidad con el servidor MCP de Playwright"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← Lección anterior: Modo agente][previous-lesson] · [Siguiente lección: Agentes personalizados →][next-lesson]

Antes de abrir una solicitud de incorporación de cambios, confirma que la funcionalidad funciona en el navegador. El servidor MCP de Playwright permite a Copilot controlar un navegador real y probarla.

## Escenario

La funcionalidad de filtrado ya está implementada. Ahora quieres confirmar en un navegador real que las listas y las combinaciones de filtros se comportan como se espera.

## ¿Qué es Model Context Protocol (MCP)?

Model Context Protocol (MCP) permite a los agentes comunicarse con herramientas y servicios externos. Los servidores MCP proporcionan recursos y herramientas que Copilot puede utilizar.

![Diagrama del modo agente y su interacción con contexto, LLM y herramientas MCP](../../../_images/ex1-mcp-diagram.png)

> [!CAUTION]
> Trata los servidores MCP como cualquier otra dependencia: revisa su código, verifica al editor y considera las implicaciones de seguridad.

## Revisa la configuración MCP

El archivo `.vscode/mcp.json` configura los servidores disponibles:

```json
{
  "servers": {
    "github": {
      "type": "http",
      "url": "https://api.githubcopilot.com/mcp/"
    }
  }
}
```

La entrada `github` ya está incluida en la plantilla y permite a Copilot consultar el backlog.

## Añade Playwright MCP

Añade una entrada `playwright`:

```json
{
  "servers": {
    "github": {
      "type": "http",
      "url": "https://api.githubcopilot.com/mcp/"
    },
    "playwright": {
      "command": "npx",
      "args": ["@playwright/mcp@latest", "--headless"]
    }
  }
}
```

Guarda el archivo. VS Code iniciará el servidor MCP local la primera vez que Copilot lo necesite.

## Inicia y confía en el servidor

VS Code inicia los servidores MCP bajo demanda. Selecciona **Start** sobre la entrada `playwright` y confirma que confías en su configuración.

## Prueba el filtrado

Con la aplicación ejecutándose en `http://localhost:4321`, pide a Copilot:

```text
Using the Playwright MCP server, open a browser to the running app at http://localhost:4321 and verify the new game filtering feature:

1. Go to the games page and note how many games are listed.
2. Apply a category filter and confirm the list updates to only show games in that category.
3. Clear it, then apply a publisher filter and confirm the list updates to that publisher.
4. Combine a category and a publisher filter and confirm the results respect both.

Report what you observe at each step, and call out anything that does not behave as expected.
```

Revisa el informe frente a los criterios de aceptación. Si algo falla, pide a Copilot que corrija el código antes de abrir una solicitud de incorporación de cambios.

## Publica la rama y crea la solicitud

1. Abre la vista **Source Control**, revisa los cambios y confirma los cambios con el botón **Sparkle**.
2. Selecciona **Publish** para enviar la rama.
3. Abre Copilot Chat, inicia una conversación nueva y selecciona **Agent**.
4. Pide a Copilot que encuentre la incidencia relacionada y cree la solicitud de incorporación de cambios.
5. Revisa la solicitud, pero no la combines todavía.

## Resumen y siguientes pasos

Has añadido Playwright MCP, utilizado un navegador real para probar el filtrado y publicado la rama.

A continuación, [crearás un agente personalizado][next-lesson].

[previous-lesson]: ../2-agent-mode/
[next-lesson]: ../4-custom-agents/
