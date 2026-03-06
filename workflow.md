# Flujo de trabajo: El Blog de Alan

## Visión general

Este proyecto se desarrolla como **aplicación Django guiada por IA**, donde las personas definen la intención y los requisitos en Markdown y los **Agents/Skills** generan y mantienen el código.

## Pasos principales del flujo

1. **Briefing inicial**
   - Documento: `blog.briefing.md`
   - Contenido: idea general del blog, alcance básico y objetivos.
   - Rol principal: tú (humano), con ayuda puntual de la IA.

2. **Definición de requisitos (PRD)**
   - Documento: `PRD.md`
   - Contenido: requisitos funcionales y no funcionales del blog.
   - Rol/Agent: `Analyst` (adaptado al proyecto), usando skills de generación de PRD.

3. **Diseño de arquitectura**
   - Documento: `ADD.md` (Architectural Design Document)
   - Contenido: módulos, apps Django, modelo de datos a alto nivel, decisiones técnicas clave.
   - Rol/Agent: `Architect`, a partir del `PRD.md`.

4. **Especificación de funcionalidades**
   - Documentos: `specs/*.md` (una especificación por funcionalidad o conjunto de cambios).
   - Contenido: historias de usuario, criterios de aceptación, reglas de negocio concretas.
   - Rol/Agent: `Product Owner`.

5. **Plan de implementación**
   - Documento: `plan.md` (por spec o conjunto de tareas).
   - Contenido: pasos de desarrollo, archivos a tocar, orden de ejecución.
   - Rol/Agent: `Engineer` o similar.

6. **Implementación de código**
   - Artefactos: código Django (models, views, urls, templates, tests…).
   - Fuente de verdad: las specs y planes en Markdown.
   - Rol/Agent: `Coder`, apoyado en skills de código para Python/Django.

7. **Pruebas y verificación**
   - Documentos: resultados de pruebas, posibles `test-plan.md`.
   - Rol/Agent: `Tester`, que ejecuta tests y propone correcciones.

8. **Mantenimiento y limpieza**
   - Rol/Agent: `Cleaner` u otros, encargados de refactorizar, eliminar código muerto y mantener la documentación al día.

## Idea clave

- **Las decisiones viven en Markdown**; 
- **la IA escribe y modifica el código** siguiendo esos documentos; 
- tú supervisas, ajustas los ficheros de especificación y decides qué Agents/Skills activar en cada momento.

