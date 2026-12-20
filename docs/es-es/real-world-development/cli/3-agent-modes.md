---
title: "Lección 3 - Modos de agente: Plan y Autopilot"
description: "Usa Plan para acordar un enfoque, Autopilot para crear el filtrado desde una incidencia y el modo Interactive para revisar el resultado."
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

Empezamos añadiendo una funcionalidad pequeña al proyecto. Los cambios mayores requieren un proceso más sólido. Por suerte, GitHub Copilot CLI está diseñado para trabajar con el flujo existente de una organización y garantizar que creemos las cosas correctas de la manera adecuada. Esta es la primera de varias lecciones en las que seguirás un proceso típico dirigido por agentes: partirás de una incidencia para generar una nueva funcionalidad, comprobarás que el código sea válido, que la funcionalidad se comporte como se espera y que pueda combinarse correctamente.

> [!NOTE]
> Continuarás con la misma conversación y rama mientras avanzas en el flujo de trabajo de la funcionalidad. Normalmente utilizarías ramas o solicitudes de incorporación de cambios diferentes para distintos tipos de archivos, pero usaremos un atajo para centrarnos en los conceptos principales.

En esta lección:

- iniciarás una nueva conversación de Copilot desde una incidencia de GitHub;
- definirás los requisitos en el modo Plan;
- implementarás la funcionalidad en el modo Autopilot;
- revisarás el código;
- validarás la funcionalidad manualmente en un navegador reenviado.

A medida que continúes con esta funcionalidad, actualizarás las instrucciones del repositorio, personalizarás la habilidad existente `quality-checks`, añadirás validación con MCP, crearás un agente de QA y abrirás la solicitud de incorporación de cambios de la funcionalidad.

## Escenario

El catálogo de Tailspin Toys crece y los visitantes necesitan limitar los juegos por categoría y editor. La incidencia del backlog describe la funcionalidad, pero detalles como la combinación de categorías necesitan acuerdo antes de escribir código. Utilizarás el modo Plan para resolver esas decisiones y, después, autorizarás una implementación acotada con Autopilot.

## Antecedentes

La incorporación de agentes de programación con IA al flujo de desarrollo no cambia los fundamentos. Si acaso, los hace todavía más importantes. La mayoría de los equipos sigue un proceso parecido:

1. Empezar con una incidencia registrada que describe qué hay que hacer.
2. Crear un plan de lo que hay que desarrollar.
3. Crear y revisar el código.
4. Ejecutar las pruebas para validar el código.
5. Validar manualmente la nueva funcionalidad.
6. Crear una solicitud de incorporación de cambios.
7. Combinar el código cuando haya sido revisado y superado la integración continua.

> [!NOTE]
> Según el equipo y la organización, los detalles concretos pueden variar, pero casi siempre siguen este flujo.

Mantener este enfoque estándar garantiza que el código generado por IA cumpla los requisitos y pase por el mismo proceso de revisión que el código escrito a mano.

## Modos de conversación

El **modo de conversación** controla cuánta autonomía tiene el agente. Pulsa <kbd>Shift</kbd>+<kbd>Tab</kbd> para alternar entre modos:

- **Interactive**: tú y el agente trabajáis juntos. El agente propone cambios y espera tus indicaciones antes de continuar.
- **Plan**: el agente crea primero un plan y no puede editar archivos del proyecto.
- **Autopilot**: el agente trabaja de forma autónoma: escribe código, ejecuta pruebas e itera hasta completar la tarea.

Comienza en el modo Plan, revisa el plan y utiliza Autopilot para implementarlo.

## Comienza desde la incidencia

Antes de empezar el trabajo de filtrado, vuelve a tu Codespace y prepara el repositorio y el terminal.

1. Vuelve a tu Codespace. Si está detenido, reinícialo antes de continuar.
2. Confirma que la solicitud de incorporación de cambios de valoraciones está combinada.
3. Si el terminal no está abierto, pulsa <kbd>Control</kbd>+<kbd>\`</kbd> (Mac) o <kbd>Ctrl</kbd>+<kbd>\`</kbd> (Windows/Linux).
4. Actualiza `main` y crea una rama para el trabajo de filtrado:

   ```bash
   git checkout main
   git pull --ff-only
   git checkout -b game-filters-cli
   ```

5. Inicia Copilot CLI:

   ```bash
   copilot --yolo
   ```

6. Pulsa <kbd>Tab</kbd> dos veces para abrir la pestaña **Issues**.
7. Pulsa <kbd>A</kbd> para mostrar todas las incidencias.
8. Usa las flechas para seleccionar la incidencia titulada **Allow users to filter games by category and publisher**.
9. Pulsa <kbd>C</kbd> para añadir la incidencia a la petición y volver a la pestaña **Session**.

Observa cómo la petición comienza con `#7` (o un número similar). El carácter `#` permite incorporar una incidencia o solicitud de incorporación de cambios de GitHub al contexto.

## Planifica la funcionalidad de filtrado

La planificación permite acordar el enfoque antes de entregarlo a Copilot. Es recomendable dedicar tiempo a planificar cualquier tarea compleja.

1. Pulsa <kbd>Shift</kbd>+<kbd>Tab</kbd> para cambiar al modo Plan. Confirma que el indicador muestra **Plan**.
2. Tras la referencia a la incidencia añadida en el paso anterior, introduce la siguiente petición:

   ```plaintext
   Create a plan for implementing this feature.
   ```

Copilot empieza a explorar el proyecto y a determinar el mejor enfoque.

3. Puede formularte preguntas sobre el funcionamiento de los filtros. Respóndelas según tus preferencias.
4. Cuando el plan esté completo, pulsa <kbd>Control</kbd>+<kbd>E</kbd> (Mac) o <kbd>Ctrl</kbd>+<kbd>E</kbd> (Windows/Linux) para ampliarlo.
5. Desplázate por el plan para revisarlo.
6. Pide a Copilot que revise cualquier parte que no coincida con tus decisiones.

## Aprueba Autopilot

Con el plan escrito y revisado, ya puedes implementarlo.

1. Selecciona **Accept plan and build on autopilot (recommended)** o la opción con etiqueta similar en tu versión instalada.
2. Confirma que el indicador muestra **Autopilot**.
3. Observa cómo Copilot itera sobre el plan establecido, genera código y ejecuta pruebas.

> [!NOTE]
> La aprobación puede iniciar la implementación de inmediato, así que revisa primero el plan. Si Copilot informa de dependencias ausentes o un conflicto de puerto, resuelve la configuración antes de dar por válidas las comprobaciones.

## Revisa y verifica la implementación

El código generado debe revisarse antes de combinarse, como cualquier otro código.

1. Pulsa <kbd>Shift</kbd>+<kbd>Tab</kbd> para entrar en el modo Interactive. Confirma que el indicador ya no muestra **Plan** ni **Autopilot**.
2. Introduce `/diff` e inspecciona la implementación del filtrado y sus pruebas.
3. Compara el resultado con la incidencia y las decisiones tomadas durante la planificación.
4. Cuando hayas revisado el código, pulsa <kbd>Esc</kbd> para salir de la vista de diferencias.
5. Revisa la salida de las comprobaciones del proyecto y pide a Copilot que resuelva los errores.

## Explora la nueva funcionalidad

Comprueba si el código funciona. Inicia la aplicación como antes y abre el sitio a través del puerto reenviado de Codespaces.

1. Pide a Copilot que inicie la aplicación:

   ```plaintext
   Start the app so I can try the filtering feature in my browser. Tell me the URL and leave the server running.
   ```

2. Cuando Codespaces indique que el puerto `4321` está disponible, selecciona **Open in Browser**.
3. Prueba el filtrado por categoría, por editor y por las combinaciones acordadas.
4. Confirma que el restablecimiento y el estado sin resultados coinciden con la incidencia y tus decisiones.
5. Vuelve a tu Codespace y pide a Copilot que detenga el servidor.

## Resumen y siguientes pasos

Has utilizado distintos modos de conversación para crear y revisar una funcionalidad.

A continuación, profundizarás en la generación de código y la documentación de prácticas mediante [instrucciones personalizadas][next-lesson].

## Recursos

- [Autopilot in GitHub Copilot CLI][autopilot]
- [Copilot CLI command reference][cli-reference]

[autopilot]: https://docs.github.com/copilot/concepts/agents/copilot-cli/autopilot
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
[previous-lesson]: ../2-add-star-rating/
[next-lesson]: ../4-custom-instructions/
