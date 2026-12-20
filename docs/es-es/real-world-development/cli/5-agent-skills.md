---
title: "Lección 5 - Personalizar y utilizar una habilidad quality-checks"
description: "Explora la habilidad existente quality-checks, personaliza el formato del informe y utilízala para validar el filtrado."
authors:
  - geektrainer
lastUpdated: 2026-09-29
---

Escribir código es solo una parte del trabajo. Ya hemos comprobado manualmente que el código funciona y hemos usado archivos de instrucciones para garantizar que siga nuestros estándares. ¿Y las pruebas, el lint y el resto de las tareas de integración continua (CI)?

Para este tipo de tareas, las **habilidades de agente** son la opción adecuada. Las habilidades ayudan a Copilot a ejecutar correctamente operaciones como estas.

En esta lección:

- explorarás la habilidad existente `quality-checks`;
- personalizarás el formato de sus resultados;
- recargarás y ejecutarás la habilidad.

## Escenario

Tailspin Toys utiliza la habilidad `quality-checks` para las pruebas unitarias, el lint y las comprobaciones de tipos. El equipo quiere mejorar el informe para que los resultados sean más fáciles de leer.

## Instrucciones, scripts y recursos

Las habilidades de agente agrupan instrucciones de tareas reutilizables, scripts ejecutables y recursos de apoyo que un agente carga cuando los necesita. En esencia, son una carpeta con el nombre de la habilidad que contiene un archivo Markdown llamado `SKILL.md`. El Markdown incluye frontmatter con un nombre y una descripción que indican qué es la habilidad, qué hace y cuándo debe llamarse. La carpeta también puede contener subcarpetas con scripts y otros recursos.

> [!NOTE]
> Las carpetas y los archivos adicionales no son obligatorios. La habilidad `quality-checks` de Tailspin Toys contiene solo `SKILL.md`, porque utiliza los comandos existentes del proyecto.

Las habilidades pueden residir en `.github/skills` del proyecto para que el equipo las comparta y reutilice, o en la carpeta de habilidades del usuario `~/.copilot/skills`.

## Explora la habilidad

1. Vuelve a tu Codespace y abre `.github/skills/quality-checks/SKILL.md`.
2. Lee los campos `name` y `description` del principio. La descripción ayuda a Copilot a determinar cuándo debe usar la habilidad.
3. Lee las instrucciones y observa cómo guían a Copilot en las pruebas y el lint.
4. Comprueba que la habilidad todavía no contiene una sección **Results output formatting**.

## Ejecuta la habilidad antes de realizar cambios

Las habilidades se pueden invocar directamente desde Copilot CLI o mediante lenguaje natural.

1. Vuelve a la conversación de filtrado en modo Interactive.
2. Utiliza la siguiente petición:

   ```plaintext
   Run the quality-checks skill for unit tests, lint, and type checks.
   ```

3. Observa el informe final.

## Personaliza el informe

Queremos un informe que indique qué se ejecutó, si terminó correctamente y qué comunicaron las herramientas.

1. Vuelve a `.github/skills/quality-checks/SKILL.md`.
2. Añade al final la siguiente sección:

   ```markdown
   ## Results output formatting

   Upon completion, report each command that ran and whether it passed, failed, or was blocked. Include test counts, durations, errors, warnings, and other metrics only when the tool reports them. Identify the next action for any failure or blocker, and never describe a skipped or incomplete check as passed.
   ```

3. El archivo se guarda automáticamente.

## Ejecuta la habilidad actualizada

1. Introduce:

   ```plaintext
   /skills reload
   ```

2. Utiliza exactamente la misma petición que antes:

   ```plaintext
   Run the quality-checks skill for unit tests, lint, and type checks.
   ```

3. Observa el nuevo informe y compáralo con el primero.

## Resumen y siguientes pasos

Has personalizado y utilizado una habilidad de agente existente. En esta lección:

- has explorado la habilidad `quality-checks`;
- has personalizado el formato de sus resultados;
- has recargado y ejecutado la habilidad.

Este cambio acompañará al filtrado en la solicitud de incorporación de cambios. A continuación, permitirás que Copilot interactúe directamente con el sitio [mediante el servidor MCP de Playwright][next-lesson].

## Más ejemplos de habilidades

Estos ejemplos de la comunidad son referencias, no tareas adicionales:

- [Especificación de Agent Skills][skill-spec]
- [Flujo de contribución: `make-repo-contribution`][contribution-example]
- [Documentos de requisitos: `prd`][prd-example]
- [Diagramas y script de exportación incluido: `drawio`][drawio-example]
- [Pruebas del navegador: `webapp-testing`][browser-example]

[previous-lesson]: ../4-custom-instructions/
[next-lesson]: ../6-mcp-playwright/
[skill-spec]: https://agentskills.io/specification
[contribution-example]: https://github.com/github/awesome-copilot/tree/main/skills/make-repo-contribution
[prd-example]: https://github.com/github/awesome-copilot/tree/main/skills/prd
[drawio-example]: https://github.com/github/awesome-copilot/tree/main/skills/drawio
[browser-example]: https://github.com/github/awesome-copilot/tree/main/skills/webapp-testing
