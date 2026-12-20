---
title: "Ejercicio 1 - Instrucciones personalizadas (agente en la nube)"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← Lección anterior: Requisitos previos][previous-lesson] · [Siguiente lección: Agente en la nube →][next-lesson]

Las [instrucciones personalizadas][instruction-files] permiten proporcionar a Copilot el contexto y las preferencias necesarias para entender no solo qué quieres que haga, sino cómo quieres que lo haga.

## Escenario

Tailspin Toys tiene unos estándares de desarrollo que incluyen pruebas unitarias, una interfaz moderna en modo oscuro, comentarios TSDoc y encabezados de archivo.

## Archivos de instrucciones

Las instrucciones personalizadas permiten proporcionar contexto y preferencias a Copilot.

Hay dos tipos de archivos de instrucciones:

- `.github/copilot-instructions.md`, una única instrucción enviada en todas las solicitudes del repositorio.
- Los archivos `.github/instructions/*.instructions.md`, que contienen directrices para lenguajes, tipos de archivo o tareas concretas.

> [!NOTE]
> Copilot Chat, Copilot CLI y el agente en la nube utilizan las instrucciones del repositorio y los archivos con `applyTo` al generar código.

## Explora las instrucciones

1. Abre `.github/copilot-instructions.md`.
2. Revisa las secciones **Agent notes**, **Code standards**, **Scripts** y **Repository Structure**.
3. Abre `.github/instructions/unit-tests.instructions.md` y observa su campo `applyTo`.
4. Abre `.github/instructions/drizzle.instructions.md` y revisa los enlaces a otras instrucciones y archivos del proyecto.

## Añade un nuevo estándar

Desde una rama nueva:

```bash
git checkout -b custom-instructions-cloud
```

Abre `.github/copilot-instructions.md`, busca **Code formatting requirements** y añade:

```markdown
- Every exported function should have a TSDoc comment describing its purpose, parameters, and return value.
- Before imports or any code, add a comment block to the file that explains its purpose.
```

Guarda el archivo.

## Confirma y combina la actualización

```bash
git add .github/copilot-instructions.md
git commit -m "Add doc comment and file-header standards to copilot instructions"
git push -u origin custom-instructions-cloud
```

Crea una solicitud de incorporación de cambios desde `custom-instructions-cloud` hacia `main` y combínala. Cuando asignes una incidencia en el siguiente ejercicio, el agente podrá leer las nuevas instrucciones.

## Resumen y siguientes pasos

Has actualizado las instrucciones que utilizará el agente en la nube. A continuación, [asignarás tu primera incidencia a Copilot][next-lesson].

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-cloud-agent/
[instruction-files]: https://docs.github.com/copilot/customizing-copilot/about-customizing-github-copilot-chat-responses
