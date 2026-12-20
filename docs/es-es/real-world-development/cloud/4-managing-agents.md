---
title: "Ejercicio 4 - Supervisar y gestionar agentes"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

La [página de agentes][agents-page] permite supervisar las tareas asignadas al agente en la nube y dirigir sesiones que todavía están en curso.

## Escenario

Después de asignar al agente la creación del modo de alto contraste, el equipo también quiere añadir un modo claro. Dirigirás la sesión activa para incluir ambas funcionalidades.

## Revisa las tareas

1. Abre https://github.com/copilot/agents.
2. Comprueba la lista de tareas asignadas.
3. Selecciona una tarea para ver las operaciones realizadas y la solicitud de incorporación de cambios asociada.

> [!NOTE]
> Los pasos mostrados dependen del estado de la sesión y del enfoque utilizado por Copilot.

## Dirige una sesión activa

Ahora el equipo quiere añadir también un modo claro. Mientras Copilot trabaja en el modo de alto contraste:

1. Selecciona la sesión relacionada con la accesibilidad.
2. Abre **Steer active session while Copilot is working**.
3. Envía:

   ```plaintext
   While we are working on a high contrast mode, let's also add a light mode. There should be a switch for this mode as well where users can select their desired display mode.
   ```

4. Pulsa <kbd>Intro</kbd>.

Copilot incorporará la nueva petición a su flujo.

## Resumen y siguientes pasos

Has supervisado tareas del agente en la nube y redirigido una sesión en curso.

A continuación, [iterarás sobre las solicitudes de incorporación de cambios][next-lesson].

[previous-lesson]: ../3-custom-agents/
[next-lesson]: ../5-iterating/
[agents-page]: https://github.blog/changelog/2025-07-03-agents-page-for-copilot-coding-agent-in-public-preview
