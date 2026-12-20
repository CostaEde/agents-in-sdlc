---
title: "Ejercicio 4 - Agentes personalizados"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

## Qué son los agentes personalizados

Los [agentes personalizados][custom-agents-concept] permiten crear asistentes especializados para tareas o ámbitos concretos del flujo de desarrollo. Se definen mediante archivos Markdown en `.github/agents` y pueden incluir instrucciones, buenas prácticas, patrones de código y conocimientos específicos.

Los archivos deben tener frontmatter YAML con `name` y `description`, seguido de las instrucciones del agente.

### Agentes personalizados frente a habilidades de agente

Un agente personalizado define el trabajador especializado y sus herramientas. Las habilidades agrupan tareas repetibles que el agente puede invocar.

## Escenario

Tailspin Toys quiere mejorar la accesibilidad de su plataforma. El equipo de diseño ha solicitado un modo de alto contraste que los usuarios puedan activar y desactivar.

## Revisa el agente de accesibilidad

1. Abre `.github/agents/accessibility.md`.
2. Observa los campos obligatorios `name` y `description`.
3. Revisa las responsabilidades principales, las buenas prácticas, los ejemplos y los errores habituales.

> [!CAUTION]
> Los campos `name` y `description` son obligatorios en el frontmatter.

## Utiliza el agente en Copilot Chat

1. Abre Copilot Chat y empieza una conversación nueva.
2. Abre la lista de agentes y selecciona **Accessibility agent**.
3. Envía:

   ```plaintext
   Add a high-contrast mode to the site. There should be a toggle for high contrast which the user can set, and the setting should persist across page reloads using local storage on the browser.
   ```

4. Revisa los cambios que propone el agente.

## Resumen y siguientes pasos

Has utilizado un agente personalizado especializado para implementar una funcionalidad de accesibilidad.

A continuación, [supervisarás y dirigirás el trabajo del agente][next-lesson].

## Recursos

- [Acerca de los agentes personalizados][custom-agents]
- [Crear agentes personalizados en el IDE][creating-custom-agents-ide]

[previous-lesson]: ../3-mcp/
[next-lesson]: ../5-managing-agents/
[custom-agents-concept]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[creating-custom-agents-ide]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/create-custom-agents-in-your-ide
