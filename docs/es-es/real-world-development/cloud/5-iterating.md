---
title: "Ejercicio 5: Iterar sobre el trabajo de GitHub Copilot"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← Lección anterior: Gestionar agentes][previous-lesson] |
|:--|

## Revisa el trabajo

Debes revisar siempre el código generado y seguir el proceso habitual de DevOps. En este ejercicio revisarás las solicitudes creadas por el agente en la nube para documentación, juegos relacionados y accesibilidad.

## Revisar el trabajo generado

Las solicitudes creadas por el agente deben revisarse con el mismo proceso que el trabajo de una persona desarrolladora.

## Seguridad

El agente en la nube realiza las tareas de forma asincrónica y cuenta con varias limitaciones:

- Solo tiene acceso de lectura al repositorio y puede escribir en la rama que utiliza.
- Se ejecuta dentro de GitHub Actions en un entorno efímero.
- Los flujos de trabajo deben recibir aprobación humana.
- El acceso a recursos externos está limitado por defecto.

## Revisa la documentación

1. Abre la solicitud de incorporación de cambios titulada, por ejemplo, **Add missing documentation**.
2. Selecciona **Files changed** y revisa los comentarios TSDoc, los convenios de TypeScript y los encabezados.
3. Si los flujos de trabajo esperan aprobación, selecciona **Approve and run workflows**.
4. Espera a que terminen las comprobaciones del proyecto.

Para solicitar cambios, etiqueta a `@copilot` en un comentario y utiliza una petición clara, por ejemplo para añadir encabezados o documentación TSDoc. Copilot iniciará una nueva sesión y añadirá una confirmación. Revisa el nuevo diff y marca la PR como lista cuando estés satisfecho.

## Revisa juegos relacionados

Abre la solicitud titulada **Show related games on the game details page** y revisa:

- el ayudante de acceso a datos;
- la sección «Related games»;
- el manejo de casos sin juegos relacionados;
- las pruebas unitarias;
- las comprobaciones de CI.

Puedes cambiar a la rama creada por Copilot y ejecutar manualmente la aplicación si lo necesitas.

## Revisa la accesibilidad

Abre la solicitud del modo de alto contraste. Revisa la interfaz de los interruptores, local storage, los cambios de CSS, los atributos ARIA y la navegación por teclado.

Pide ajustes a Copilot mediante comentarios si detectas problemas.

## Resumen y siguientes pasos

Has asignado tareas al agente en la nube, creado un agente personalizado, supervisado sesiones y revisado solicitudes de incorporación de cambios.

Para seguir aprendiendo:

- asigna tareas de refactorización o mejora de cobertura;
- crea agentes personalizados para otros ámbitos;
- configura `copilot-setup-steps.yml` para otra pila tecnológica.

## Recursos

- [GitHub Copilot][github-copilot]
- [Acerca de los agentes de Copilot][copilot-agents]
- [Asignar incidencias a Copilot][assign-issue]
- [Configurar el cortafuegos del agente en la nube][agent-firewall]

[previous-lesson]: ../4-managing-agents/
[github-copilot]: https://github.com/features/copilot
[copilot-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[assign-issue]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
[agent-firewall]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-firewall
