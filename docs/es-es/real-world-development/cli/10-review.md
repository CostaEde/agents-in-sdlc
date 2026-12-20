---
title: "Lección 10 - Repaso y siguientes pasos"
description: "Recapitula el flujo de trabajo de Copilot CLI, las dos solicitudes de incorporación de cambios, las personalizaciones reutilizables y los recursos adicionales."
authors:
  - geektrainer
lastUpdated: 2026-09-29
---

Has utilizado GitHub Copilot CLI a lo largo de un flujo de trabajo continuo en Tailspin Toys:

- has preparado un Codespace, instalado Copilot CLI, explorado el proyecto y localizado la incidencia de filtrado;
- has añadido valoraciones con estrellas y combinado tu primera solicitud de incorporación de cambios;
- has partido de la incidencia de filtrado, definido el enfoque en el modo Plan y revisado el resultado en el modo Interactive;
- has guiado al agente con instrucciones personalizadas y personalizado la habilidad `quality-checks`;
- has añadido el servidor Model Context Protocol (MCP) de Playwright y lo has usado para explorar el filtrado;
- has creado un agente personalizado de control de calidad y revisado sus conclusiones;
- has autorizado Agent Merge para la solicitud de incorporación de cambios del filtrado;
- has explorado los comandos rápidos para gestionar el contexto, los modelos, las sesiones compartidas y la delegación opcional.

## Qué has publicado

El taller incluye dos hitos de solicitudes de incorporación de cambios:

1. **Valoraciones con estrellas**: muestra `starRating` y un estado claro para juegos sin valorar.
2. **Flujo de filtrado y calidad**: implementa el filtrado, actualiza las instrucciones y la habilidad `quality-checks`, crea un perfil de QA y añade las pruebas asociadas.

## Diferentes tipos de verificación

Has comprobado el código mediante pruebas automatizadas, inspección manual en el navegador y exploración del navegador con MCP. La habilidad `quality-checks` ejecutó las pruebas unitarias, el lint y las comprobaciones de tipos. QA reunió esos resultados con la revisión de requisitos y cobertura.

Revisa el código y las evidencias antes de autorizar una combinación y actualiza las evidencias afectadas después de realizar cambios.

## Buenas prácticas

El contexto y las herramientas proporcionados a Copilot determinan su trabajo. En este taller has actualizado instrucciones, personalizado una habilidad, creado un perfil de QA y configurado MCP. Puedes reutilizar estas personalizaciones y ajustarlas a las necesidades del equipo.

Adapta el **modo y el modelo** a la tarea: usa **Plan** para pensar el enfoque, **Interactive** para mantener el control en cambios concretos y **Autopilot** para tareas acotadas.

## Más por explorar

- `/review` para pedir al agente de revisión de código que analice los cambios;
- `/rubber-duck` para hablar de un problema y obtener otra perspectiva;
- `/fleet` para coordinar subtareas independientes;
- `/worktree` para aislar una tarea;
- `/delegate` para enviar una tarea al agente de GitHub Copilot en la nube.

## Siguientes pasos

La mejor manera de mejorar con una herramienta es seguir utilizándola. Úsala en código de producción, en proyectos personales y en aplicaciones que siempre hayas querido crear. Comparte lo aprendido con tu equipo y aprende de los demás.

Si quieres ampliar Tailspin Toys desde el terminal, continúa con la serie opcional [Foundry Backer Concierge][foundry]. Para comparar otros entornos, consulta el taller de [VS Code][vscode], el taller de la [aplicación GitHub Copilot][app] o el taller del [agente de GitHub Copilot en la nube][cloud].

## Recursos

- [Acerca de GitHub Copilot CLI][about-cli]
- [Referencia de comandos de Copilot CLI][cli-reference]
- [Personalizar Copilot CLI][customize-cli]
- [Gestionar solicitudes de incorporación de cambios][manage-prs]

[previous-lesson]: ../9-cli-power-tools/
[foundry]: ../8-foundry-agent/
[vscode]: ../../vscode/
[app]: ../../app/
[cloud]: ../../cloud/
[about-cli]: https://docs.github.com/copilot/concepts/agents/about-copilot-cli
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
[customize-cli]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot
[manage-prs]: https://docs.github.com/copilot/how-tos/copilot-cli/use-copilot-cli/manage-pull-requests
