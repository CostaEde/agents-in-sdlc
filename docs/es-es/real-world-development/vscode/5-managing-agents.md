---
title: "Ejercicio 5 - Supervisar y gestionar agentes"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← Lección anterior: Agentes personalizados][previous-lesson] |
|:--|

Cuando Copilot trabaja en modo agente, puede explorar el repositorio, editar archivos y ejecutar comandos mientras tú supervisas su progreso.

En este ejercicio:

- supervisarás el trabajo del agente de accesibilidad;
- revisarás y aceptarás los cambios propuestos;
- dirigirás la sesión para añadir un modo claro.

## Escenario

El agente de accesibilidad está implementando el modo de alto contraste. El equipo también quiere un modo claro para usuarios que encuentren demasiado oscuro el tema predeterminado.

## Supervisa el progreso

1. Vuelve a la vista de Copilot Chat.
2. Observa las lecturas, modificaciones y comandos que ejecuta el agente.
3. En cada diff, selecciona **Keep** para aceptar el cambio o **Undo** para revertirlo.
4. Si una herramienta solicita permiso, revisa el comando y decide si quieres permitirlo.

## Añade el modo claro

Envía una continuación a la misma conversación:

```plaintext
Nice work! Now add a light-mode toggle alongside the high-contrast toggle. Light mode should follow the same pattern — persist via local storage and be accessible from the same area of the UI. The user should be able to enable high-contrast and light mode independently.
```

Revisa cada cambio nuevo con **Keep** o **Undo**. Si el agente toma una dirección indeseada, utiliza **Stop** y añade una aclaración.

## Revisa el conjunto de archivos modificados

1. Abre la vista **Source Control**.
2. Revisa los archivos modificados.
3. Comprueba los atributos ARIA, la navegación por teclado, el HTML semántico y la persistencia con local storage.
4. Confirma y publica los cambios cuando estén listos.

## Resumen y siguientes pasos

Has supervisado una sesión de agente, aceptado o rechazado cambios y dirigido el trabajo con nuevas instrucciones.

A continuación, [iterarás sobre el trabajo de Copilot][next-lesson].

[previous-lesson]: ../4-custom-agents/
[next-lesson]: ../6-iterating/
