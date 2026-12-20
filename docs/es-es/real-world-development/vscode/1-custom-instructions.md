---
title: "Ejercicio 1 - Instrucciones personalizadas (VS Code)"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← Lección anterior: Requisitos previos][previous-lesson] · [Siguiente lección: Modo agente →][next-lesson]

El contexto es clave al trabajar con IA generativa. Las [instrucciones personalizadas][instruction-files] permiten indicar no solo qué código quieres, sino cómo debe generarse.

En este ejercicio:

- explorarás las instrucciones del repositorio y los archivos con alcance por ruta;
- generarás una primera parte de los datos para el filtrado;
- añadirás un estándar en `.github/copilot-instructions.md`;
- volverás a ejecutar la misma petición y observarás cómo cambia el código generado.

> [!CAUTION]
> El código generado puede diferir de los estándares indicados porque Copilot es probabilista. El objetivo es observar la tendencia después de actualizar las instrucciones, no obtener una salida idéntica.

## Archivos de instrucciones

Tailspin Toys utiliza varios estándares de desarrollo:

- La capa de datos necesita pruebas unitarias.
- La interfaz debe tener un aspecto moderno y el modo oscuro.
- El código debe incluir documentación TSDoc donde sea útil.
- Cada archivo debe comenzar con un bloque de comentarios que explique su finalidad.

Hay dos tipos principales de instrucciones:

- `.github/copilot-instructions.md`, aplicadas a todas las solicitudes del repositorio.
- `.github/instructions/*.instructions.md`, aplicadas a lenguajes, tipos de archivo o tareas mediante `applyTo`.

### Buenas prácticas para gestionar archivos de instrucciones

- Mantén las instrucciones globales centradas en el proyecto y sus estándares.
- Usa archivos con alcance por ruta para lenguajes, componentes o pruebas concretas.
- Escribe las directrices con lenguaje claro y proporciona ejemplos.
- Prueba y ajusta las instrucciones según las necesidades del proyecto.

## Explora las instrucciones del proyecto

1. Abre `.github/copilot-instructions.md`.
2. Revisa las secciones **Agent notes**, **Code standards**, **Scripts** y **Repository Structure**.
3. Abre `.github/instructions` y explora las instrucciones para Astro, Drizzle y pruebas.
4. Abre `.github/instructions/unit-tests.instructions.md` y observa su campo `applyTo`.
5. Abre `.github/instructions/drizzle.instructions.md` y revisa sus enlaces a otros archivos e instrucciones.

## Crea una rama

```bash
git checkout -b custom-instructions
```

## Observa el comportamiento antes de actualizar las instrucciones

1. Abre Copilot Chat y empieza una conversación nueva.
2. Selecciona el modo **Agent**.
3. Abre `src/lib/publishers.ts`.
4. Envía:

   ```plaintext
   Create or update src/lib/publishers.ts with a data-access helper that returns a list of all publishers with the name and id for each. Apply the file changes.
   ```

5. Revisa el código propuesto y observa si incluye comentarios TSDoc y encabezados de archivo.

## Añade un nuevo estándar

1. Abre `.github/copilot-instructions.md`.
2. Localiza la sección **Code formatting requirements**.
3. Añade estas reglas:

   ```markdown
   - Every exported function should have a TSDoc comment describing its purpose, parameters, and return value.
   - Before imports or any code, add a comment block to the file that explains its purpose.
   ```

4. Guarda el archivo.

## Repite la petición

1. Inicia una conversación nueva en Copilot Chat.
2. Vuelve a abrir `src/lib/publishers.ts`.
3. Envía la misma petición que antes.
4. Comprueba que el archivo y la función incluidos ahora tienen documentación TSDoc.

## Confirma y envía los cambios

1. Ejecuta `git status`.
2. Añade los archivos modificados y confirma:

   ```bash
   git add .github/copilot-instructions.md src/lib/publishers.ts
   git commit -m "Add doc comment standards and publishers helper foundation"
   git push -u origin custom-instructions
   ```

3. Crea una solicitud de incorporación de cambios y combínala. Después vuelve a `main` y actualiza el repositorio.

## Resumen y siguientes pasos

Has explorado cómo las instrucciones llegan a Copilot, añadido un estándar de documentación y comprobado su efecto en el código generado.

Siguiente, pondrás estas instrucciones en práctica con el [modo agente][next-lesson].

## Recursos

- [Archivos de instrucciones de GitHub Copilot][instruction-files]
- [Buenas prácticas para instrucciones personalizadas][instructions-best-practices]
- [Awesome Copilot][awesome-copilot]

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-agent-mode/
[instruction-files]: https://code.visualstudio.com/docs/copilot/copilot-customization
[instructions-best-practices]: https://docs.github.com/enterprise-cloud@latest/copilot/using-github-copilot/coding-agent/best-practices-for-using-copilot-to-work-on-tasks#adding-custom-instructions-to-your-repository
[awesome-copilot]: https://github.com/github/awesome-copilot
