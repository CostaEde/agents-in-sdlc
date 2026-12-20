---
title: "Lección 7 - Crear y utilizar un agente de QA"
description: "Crea un agente personalizado de QA que combine los requisitos de una incidencia, la habilidad quality-checks y Playwright MCP."
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

Ya has usado la habilidad `quality-checks` para ejecutar comprobaciones automatizadas y Playwright MCP para observar la experiencia de filtrado en un navegador. Ahora reunirás esas capacidades en un agente personalizado con un proceso de QA claramente definido.

En esta lección:

- explorarás cómo un agente personalizado utiliza instrucciones, habilidades y herramientas MCP;
- crearás e inspeccionarás un perfil reutilizable de control de calidad;
- seleccionarás el agente de QA y revisarás sus conclusiones frente a la incidencia del filtrado.

## Escenario

Tailspin Toys quiere una revisión uniforme de requisitos, calidad del código, comprobaciones automatizadas, cobertura de pruebas y comportamiento del navegador antes de abrir una solicitud de incorporación de cambios. Un agente personalizado puede coordinar ese proceso y proporcionar un informe reutilizable.

## ¿Qué es un agente personalizado?

Un agente personalizado es una versión especializada de Copilot definida en un perfil Markdown. El perfil describe su finalidad, sus instrucciones y las herramientas disponibles. En este taller definirás un rol de QA en `.github/agents/qa.agent.md` y lo seleccionarás en Copilot CLI.

Las personalizaciones utilizadas tienen tareas diferentes: las instrucciones del repositorio describen los estándares del equipo, la habilidad `quality-checks` agrupa comprobaciones repetibles, Playwright MCP proporciona herramientas del navegador y el perfil de QA indica a Copilot cómo utilizar esas capacidades para evaluar requisitos y informar de los resultados.

## Crea el perfil de QA

1. Vuelve a tu Codespace y confirma que la conversación de filtrado está en el modo Interactive.
2. Pide al agente predeterminado que cree el nuevo agente personalizado:

   ```plaintext
   Create a custom agent named QA in .github/agents/qa.agent.md. It should check features against their issues and agreed requirements, follow the repository instructions, run the quality-checks skill, use Playwright MCP to verify behavior, and add tests when coverage is missing.

   Have it report each requirement as pass, fail, or blocked with supporting evidence. It must ask before changing implementation code, and it must not commit changes or open pull requests.

   Just create the profile for now so I can review it.
   ```

## Inspecciona el perfil

Revisa el perfil antes de utilizar al nuevo agente.

1. Introduce `/diff` y abre `.github/agents/qa.agent.md`.
2. Lee el frontmatter. El campo `description` es obligatorio; `name` es opcional, pero ayuda a asignar un nombre claro al agente.
3. Revisa las instrucciones y confirma que QA comienza con los requisitos, sigue las instrucciones del repositorio, ejecuta `quality-checks` y utiliza Playwright MCP.
4. Confirma que informa de evidencia, pide permiso antes de modificar código y no confirma cambios ni abre solicitudes de incorporación de cambios.
5. Si falta alguna responsabilidad o límite, pide al agente predeterminado que revise el perfil.

## Ejecuta QA frente a la incidencia

1. Activa el agente con la siguiente petición:

   ```plaintext
   /agent QA
   ```

> [!NOTE]
> Como acabas de crear el agente, puede que aún no aparezca en la lista. Sí está disponible y el comando anterior lo activará.

2. Pide al agente de QA que revise la funcionalidad:

   ```plaintext
   Review the filtering feature against the issue and the decisions in our plan. Is it ready for a PR?
   ```

3. Lee el informe proporcionado por el agente.

## Resumen y siguientes pasos

Has añadido un rol especializado reutilizable al flujo de trabajo.

A continuación, [reunirás todo en una solicitud de incorporación de cambios y utilizarás Agent Merge][next-lesson].

## Recursos

- [Crear agentes personalizados para Copilot CLI][create-agents]
- [Configuración de agentes personalizados][agent-config]

[previous-lesson]: ../6-mcp-playwright/
[next-lesson]: ../8-create-pull-request/
[create-agents]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot/create-custom-agents-for-cli
[agent-config]: https://docs.github.com/copilot/reference/custom-agents-configuration
