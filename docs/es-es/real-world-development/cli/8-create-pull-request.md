---
title: "Lección 8 - Crear y combinar la solicitud de incorporación de cambios"
description: "Revisa el filtrado, las instrucciones, la actualización de la habilidad, el perfil de QA y las pruebas; después crea una PR y utiliza Agent Merge."
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

La implementación del filtrado, las actualizaciones de instrucciones, la habilidad, el perfil de control de calidad y las pruebas están guardadas en una rama. Ya puedes revisar todo y abrir una solicitud de incorporación de cambios (PR). Esta vez permitirás que **Agent Merge** gestione el proceso.

> [!NOTE]
> Normalmente separaríamos la funcionalidad, las instrucciones, la habilidad y el agente de QA en varias PR. Para agilizar el taller, todo el flujo de filtrado y calidad se mantiene en una conversación y una rama.

En esta lección:

- aprenderás qué hace Agent Merge y cómo automatiza el ciclo de combinación;
- inspeccionarás el cambio completo y las evidencias de verificación;
- crearás la PR del filtrado;
- activarás Agent Merge solo después de la revisión y comprobarás que la PR se ha combinado.

## Escenario

Durante el flujo de filtrado has utilizado Copilot para planificar, implementar y verificar una funcionalidad. Tailspin Toys quiere automatizar el resto del trabajo de la PR, pero mantener la autorización de combinación bajo el control del desarrollador.

## Presentamos Agent Merge

**Agent Merge** automatiza el trabajo necesario para completar una solicitud de incorporación de cambios. Cuando lo activas, Copilot atiende los bloqueos: corrige las comprobaciones fallidas de integración continua (CI), responde a comentarios de revisión y vuelve a aplicar cambios si hace falta. Después activa la combinación automática de GitHub si la configuración lo permite.

Hasta ahora seleccionabas **Merge pull request** tú mismo. Agent Merge puede asumir esa responsabilidad, pero debes revisar el trabajo y confirmar que está listo antes de activarlo.

## Utiliza Agent Merge

1. Vuelve a tu Codespace.
2. Abre el diálogo de agentes con `/agent`.
3. Selecciona **Default** y pulsa <kbd>Intro</kbd>.
4. Crea una PR con `/pr create`.
5. Activa la combinación con `/pr agentmerge`.
6. Copilot supervisará CI. Cuando todo sea correcto, realizará la combinación.
7. Confirma que aparece un mensaje similar a «PR #14 was squash-merged successfully».

> [!IMPORTANT]
> Agent Merge no evita aprobaciones obligatorias, protecciones de rama, colas de combinación, configuraciones del repositorio ni permisos ausentes. Si se bloquea, lee el motivo y completa manualmente la combinación revisada cuando tu repositorio lo permita.

## Resumen y siguientes pasos

Has automatizado varias partes del proceso de desarrollo:

- has aprendido qué es Agent Merge;
- has inspeccionado el cambio completo y las evidencias;
- has creado la PR del filtrado;
- has activado Agent Merge después de la revisión.

A continuación, [explorarás otros comandos rápidos útiles de Copilot CLI][next-lesson].

## Recursos

- [Gestionar solicitudes de incorporación de cambios con Copilot CLI][manage-prs]
- [Referencia de comandos de Copilot CLI][cli-reference]

[previous-lesson]: ../7-qa-agent/
[next-lesson]: ../9-cli-power-tools/
[manage-prs]: https://docs.github.com/copilot/how-tos/copilot-cli/use-copilot-cli/manage-pull-requests
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
