# El Blog de Alan - Product Requirements Document (PRD)

Una aplicación tipo blog para publicar artículos y clasificar sus comentarios por temática.

## Visión y Alcance

**Propósito y objetivos**  
El Blog de Alan es una aplicación web sencilla que permite publicar artículos de blog y recoger comentarios de los lectores, organizados por temáticas. El objetivo es disponer de un ejemplo didáctico para practicar el uso de IA (Agents/Skills) en el desarrollo de una aplicación Django guiada por documentación en Markdown.

**Usuarios objetivo**  
- Personas que leen los artículos del blog (lectores anónimos o identificados de forma simple, por nombre).  
- La persona administradora/autora que crea y gestiona los artículos (en esta práctica puede ser directamente a través del panel de administración de Django).

**Alcance del producto (MVP)**  
- Gestión básica de artículos de blog.
- Gestión básica de comentarios asociados a artículos.
- Clasificación de comentarios por temáticas.
- Interfaz mínima para listar artículos, ver el detalle y añadir comentarios.

**Fuera de alcance (en esta primera versión)**  
- Sistema completo de autenticación y registro de usuarios finales.
- Moderación avanzada de comentarios (aprobación, bloqueo, reportes).
- Buscador avanzado, etiquetas libres, o paginación sofisticada.
- Integraciones externas (redes sociales, pasarelas de pago, etc.).

## Requisitos Funcionales

### FR1 - Gestión de artículos
- El sistema debe permitir crear, editar, listar y ver el detalle de artículos de blog.
- Cada artículo debe tener, como mínimo: título, contenido y fecha de publicación.
- **Status**: NotStarted

### FR2 - Comentarios por artículo
- El sistema debe permitir que se añadan comentarios a un artículo concreto.
- Cada comentario debe almacenar: nombre del autor, texto del comentario, temática y fecha de creación.
- **Status**: NotStarted

### FR3 - Clasificación por temáticas
- Cada comentario debe estar vinculado a una temática (por ejemplo: dudas, sugerencias, críticas).
- El sistema debe permitir definir temáticas y asociarlas a los comentarios.
- **Status**: NotStarted

### FR4 - Navegación básica
- Debe existir una página de listado de artículos (por orden de publicación).
- Debe existir una página de detalle de artículo que muestre su contenido y sus comentarios.
- Desde la página de detalle se debe poder añadir un nuevo comentario.
- **Status**: NotStarted

## Requisitos Técnicos

### TR1 - Framework y lenguaje
- El backend debe estar implementado con Python y Django.
- Se utilizará SQLite como base de datos por defecto en desarrollo.
- **Status**: NotStarted

### TR2 - Desarrollo guiado por IA y Markdown
- Las decisiones de producto y diseño se documentarán en archivos Markdown (`blog.briefing.md`, `PRD.md`, `ADD.md`, `specs/*.md`, `workflow.md`, etc.).
- La implementación del código se realizará principalmente mediante IA (Agents/Skills) siguiendo estos documentos como fuente de verdad.
- **Status**: NotStarted

### TR3 - Estructura básica del proyecto
- El proyecto Django debe organizarse al menos en una app para el blog que contenga los modelos de Artículo, Comentario y Temática (u organización equivalente acordada en el ADD).
- Deben existir migraciones para crear las tablas necesarias en la base de datos.
- **Status**: NotStarted

