# El Blog de Alan

## Nota previa sobre Cursor y VS Code

En **Cursor**, las skills y configuración de agentes se detectan automáticamente desde carpetas estándar como `.agents/skills/`, por lo que no es necesario editar `settings.json` para registrarlas.  
En **VS Code**, en cambio, puede ser necesario configurar explícitamente rutas o extensiones para que reconozca las skills/agents.

## 0. Descripción

Esta práctica consiste en la implementación de un blog al que llamaremos **El Blog de Alan**.

El blog contiene artículos y cada artículo puede contener comentarios.

Los comentarios se clasifican en diferentes temáticas y cada uno de ellos se guarda con el nombre del autor y la fecha de publicación.

## 1. Crea el entorno de trabajo

Crea el entorno virtual de Python.

```
python -m venv venv
source venv/bin/activate
```

Crea el archivo `.gitignore` para evitar que se suban al repositorio los archivos del entorno virtual (librerías python, etc.)

```
venv/
__pycache__/
*.pyc
*.pyo
*.pyd
*.pyw
*.pyz
*.pywz
*.pyzw
*.pyzwz
```

## 2. Prepara el repositorio en GitHub

Realiza los siguientes pasos para tener el proyecto en GitHub:

- Crea el repositorio en local.
- Haz commit.
- Haz push para subirlo a GitHub.

## 3. Crea el boceto de la aplicación

Archivo `blog.briefing.md`:

```
# El Blog de Alan - Briefing

Una aplicación tipo blog para publicar artículos.
- Cada **artículo** tiene un título, un contenido y una fecha de publicación.
- Cada **comentario** pertenece a un artículo y almacena autor, texto, temática y fecha de creación.
- Las **temáticas** agrupan comentarios por tipo (por ejemplo: dudas, sugerencias, críticas).
- Un artículo puede tener cero o muchos comentarios; cada comentario debe estar siempre vinculado a una temática.
```

## 4. Crea el `README.md`

Crea `README.md` con:

- Una descripción del proyecto **El Blog de Alan**.
- Una nota indicando que la implementación se realizará con ayuda de **IA (Agents/Skills)** a partir de ficheros Markdown.

## 5. Crea el briefing del blog

Crea `blog.briefing.md` con el briefing breve del blog (artículos, comentarios y temáticas), siguiendo el ejemplo incluido más arriba.

## 6. Define el flujo de trabajo

Crea `workflow.md` describiendo el flujo de trabajo general:

- Briefing → PRD → ADD → specs → plan → código → pruebas → mantenimiento.

## 7. Redacta el PRD del proyecto

Crea `PRD.md` en la raíz del proyecto, siguiendo la plantilla de la skill `generating-prd` y adaptándolo al contexto del Blog de Alan.

## 8. Diseña la arquitectura en el ADD

Crea `ADD.md` en la raíz del proyecto, siguiendo la plantilla de la skill `generating-add` y definiendo:

- El stack tecnológico (Python + Django + SQLite).
- La arquitectura de una app `blog` con modelos `Article`, `Comment` y `Topic`.
- Los ADRs básicos (uso de Django y app única `blog` en el MVP).

## 9. Documenta la visión técnica en `AGENTS.md`

Crea `AGENTS.md` en la raíz del proyecto, describiendo:

- Los documentos clave (`blog.briefing.md`, `PRD.md`, `ADD.md`, `workflow.md`, `guion-blog-con-herramientas-ia.md`).
- El stack y la estructura esperada del proyecto (carpetas principales, app `blog`, etc.).
- Las convenciones básicas de modelos (`Article`, `Comment`, `Topic`) y organización del código.

## 10. Escribe la primera especificación funcional

Crea la primera especificación funcional en `specs/feat-blog-basico.md`, que defina:

- El blog básico con listado de artículos, página de detalle y comentarios.
- Las historias de usuario, el modelo y la lógica previstos.
- Los criterios de aceptación para considerar completado este primer feature.

## 11. Crea el plan de implementación del blog básico

Crea un plan de implementación en `plans/feat-blog-basico.plan.md`, siguiendo la plantilla de `planning-specs/plan.md`, donde desgloses la spec en pasos y tareas, por ejemplo:

- Inicializar el proyecto Django y la app `blog`.
- Definir modelos y migraciones.
- Crear vistas y URLs para listado y detalle de artículos.
- Crear plantillas para listado y detalle.
- Añadir formulario y lógica de creación de comentarios.
- Verificar que se cumplen los criterios de aceptación de la spec.

## 12. Implementa el blog básico siguiendo el plan

Usa la IA (por ejemplo, el agente de “Coder” o el chat de Cursor) para ir ejecutando, paso a paso, las tareas definidas en `plans/feat-blog-basico.plan.md`:

- Inicializa el proyecto Django y la app `blog`.
- Implementa los modelos, vistas, URLs y plantillas según el `ADD.md`, la spec y el plan.
- Asegúrate de que se cumplen los criterios de aceptación definidos en `specs/feat-blog-basico.md`.


