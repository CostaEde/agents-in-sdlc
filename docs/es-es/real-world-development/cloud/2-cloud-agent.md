---
title: "Ejercicio 2 - Agente de GitHub Copilot en la nube"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

El agente en la nube puede realizar tareas asincrónicas, como actualizar código y añadir funcionalidades. Cuando completa el trabajo, crea una solicitud de incorporación de cambios en borrador lista para que la revise una persona.

## Escenarios

Tailspin Toys tiene deuda técnica que quiere resolver. Además, el equipo de diseño quiere mostrar juegos relacionados en la página de detalles para ayudar a descubrir más títulos.

Ambas tareas pueden despriorizarse fácilmente y son buenas candidatas para que el agente en la nube trabaje de forma asincrónica.

## Presentación del agente de GitHub Copilot en la nube

[GitHub Copilot cloud agent](https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent) puede realizar tareas en segundo plano de manera similar a una persona desarrolladora. Cuando una incidencia se asigna a Copilot, este crea una PR en borrador, prepara un entorno y empieza a trabajar.

## Preparación del entorno de desarrollo

El agente utiliza GitHub Actions para preparar el entorno antes de trabajar. El flujo de configuración puede instalar Node.js, las dependencias, los navegadores de Playwright y preparar la base de datos SQLite.

## Importancia de las tareas bien acotadas

Incluso las tareas aparentemente sencillas tienen complejidad. Describe claramente los requisitos y trabaja por etapas. Los fundamentos del desarrollo no cambian con la IA generativa.

## Añade documentación

1. Abre tu repositorio en GitHub.
2. Selecciona **Issues** y después **New issue**.
3. Utiliza el título `Code lacks documentation`.
4. Describe que las funciones y métodos necesitan comentarios TSDoc cuando aporten claridad.
5. Crea la incidencia y selecciónala con **Assign to Copilot**.

Copilot crea una solicitud de incorporación de cambios, prepara el entorno y trabaja en segundo plano. Desde la PR puedes seguir la sesión y revisar el progreso.

## Añade una sección de juegos relacionados

Crea una segunda incidencia:

**Título:** `Show related games on the game details page`

**Requisitos:**

- Añadir un ayudante de acceso a datos en `src/lib/` que devuelva juegos de la misma categoría que el juego actual, excluyéndolo.
- Mostrar una sección «Related games» en la página de detalles.
- Gestionar el caso en que no existan juegos relacionados.
- Crear pruebas unitarias para el ayudante.
- Ejecutar todas las pruebas antes de crear la PR.

Asigna esta incidencia a Copilot y continúa con otras tareas mientras el agente trabaja.

## Resumen y siguientes pasos

Has asignado varias tareas al agente en la nube y has aprendido a describirlas con claridad.

A continuación, [crearás y utilizarás un agente personalizado][next-lesson].

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-custom-agents/
