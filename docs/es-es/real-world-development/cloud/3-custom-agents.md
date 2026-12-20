---
title: "Ejercicio 3 - Agentes personalizados"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

Los [agentes personalizados][custom-agents] permiten crear asistentes especializados para tareas concretas del flujo de desarrollo. Se definen en archivos Markdown dentro de `.github/agents` y pueden contener instrucciones, buenas prácticas y patrones de código.

## ¿Qué son los agentes personalizados?

Un agente personalizado permite codificar en archivos reutilizables la experiencia de un equipo. Los agentes pueden especializarse en accesibilidad, seguridad, pruebas o cualquier otro ámbito.

## Agentes personalizados frente a habilidades de agente

Un agente personalizado es el trabajador; una habilidad proporciona herramientas o instrucciones repetibles. Un agente puede orquestar varias habilidades como parte de una tarea.

## Escenario

Tailspin Toys quiere añadir un modo de alto contraste al sitio. Utilizarás el agente personalizado de accesibilidad existente.

## Revisa el agente de accesibilidad

1. Abre `.github/agents/accessibility.md`.
2. Comprueba los campos `name` y `description` del frontmatter.
3. Revisa las responsabilidades, las buenas prácticas, los ejemplos y los errores habituales.

> [!CAUTION]
> Los campos `name` y `description` son obligatorios.

## Crea y asigna una incidencia

1. Crea una incidencia titulada `Add high contrast mode to website`.
2. Describe que se necesita un interruptor de alto contraste que guarde su estado en local storage.
3. Asigna la incidencia a Copilot.
4. Selecciona **Accessibility agent** en la lista de agentes personalizados.
5. Selecciona **Assign**.

Copilot comenzará la tarea en segundo plano.

## Resumen y siguientes pasos

Has usado un agente personalizado para orientar una tarea de accesibilidad.

A continuación, [supervisarás y dirigirás la sesión][next-lesson].

[previous-lesson]: ../2-cloud-agent/
[next-lesson]: ../4-managing-agents/
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
