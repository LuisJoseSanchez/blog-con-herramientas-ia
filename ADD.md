# El Blog de Alan - Architectural Design Document (ADD)

Una aplicación tipo blog para publicar artículos y clasificar sus comentarios por temática.

## Tabla de contenidos

- Stack y herramientas
- Arquitectura de sistemas
- Arquitectura de software
- Registros de decisiones de arquitectura (ADR)

## Stack y herramientas

### Stack tecnológico

- **Lenguaje**: Python 3.x  
- **Framework web**: Django (versión LTS estable)  
- **Base de datos (dev)**: SQLite (por defecto en proyectos Django)  
- **Plantillas**: Sistema de templates de Django  
- **Entorno virtual**: `venv` de Python  

### Herramientas de desarrollo

- **Editor/IDE**: Cursor (VS Code compatible) con Agents/Skills configurados.  
- **Control de versiones**: Git (repositorio local y remoto opcional en GitHub).  
- **Automatización/IA**: Agents y Skills definidos en `.agents/` para generación de PRD, ADD, specs y código.  

## Arquitectura de sistemas

El sistema se compone de una única aplicación web monolítica basada en Django, desplegada inicialmente en entorno de desarrollo local.

- Cliente web: navegador del usuario, que accede a páginas HTML renderizadas en el servidor.
- Servidor de aplicación: Django gestionando peticiones HTTP y renderizando plantillas.
- Base de datos: SQLite gestionada por Django ORM.

Diagrama lógico simplificado en mermaid:

```mermaid
flowchart LR
  Browser -->|HTTP| DjangoApp
  DjangoApp -->|ORM| SQLiteDB
```

## Arquitectura de software

### Organización en apps Django

- **Proyecto Django raíz** (por ejemplo `alanblog_project`).
- **App `blog`**:
  - Modelos: `Article`, `Comment`, `Topic` (nombres en inglés para el código, conceptos explicados en español en la documentación).
  - Vistas para:
    - Listar artículos.
    - Ver detalle de un artículo.
    - Crear comentarios asociados a un artículo.
  - URLs propias (`blog/urls.py`) enlazadas desde las URLs principales del proyecto.
  - Plantillas:
    - `blog/article_list.html`
    - `blog/article_detail.html` (incluyendo listado y formulario de comentarios).

### Modelo de datos (alto nivel)

- **Article**
  - `title: str`
  - `body: text`
  - `published_at: datetime`
  - Relación: uno-a-muchos con `Comment` (un artículo tiene muchos comentarios).

- **Topic**
  - `name: str` (único)
  - `slug: str` (único, para URLs opcionalmente)
  - Relación: uno-a-muchos con `Comment` (una temática agrupa muchos comentarios).

- **Comment**
  - `article: FK -> Article`
  - `topic: FK -> Topic`
  - `author_name: str`
  - `body: text`
  - `created_at: datetime`

### Flujo básico de navegación

1. El usuario accede a la página de listado de artículos (`/` o `/articles/`).
2. Selecciona un artículo y navega a la vista de detalle (`/articles/<id-o-slug>/`).
3. En la vista de detalle ve:
   - Contenido del artículo.
   - Listado de comentarios ya publicados.
   - Formulario para añadir un nuevo comentario (con selección de temática).
4. Al enviar el formulario:
   - Se valida la información.
   - Se guarda el comentario vinculado al artículo y a la temática.
   - Se redirige de nuevo a la vista de detalle del artículo.

## Registros de decisiones de arquitectura (ADR)

### ADR 1: Uso de Django como framework principal
- **Decisión**: Utilizar Django como framework web para implementar El Blog de Alan.
- **Status**: Accepted
- **Contexto**: El proyecto es didáctico, centrado en el uso de IA con un stack conocido y productivo en Python. Django ofrece un ORM integrado, panel de administración y estructura clara.
- **Consecuencias**: Se aprovechan las convenciones de Django (apps, modelos, migraciones, templates), y la IA puede generar código siguiendo patrones estándar del framework.

### ADR 2: App única `blog` en el MVP
- **Decisión**: Implementar todo el dominio del blog (artículos, comentarios, temáticas) dentro de una sola app Django llamada `blog` para el MVP.
- **Status**: Accepted
- **Contexto**: El alcance inicial es reducido y no requiere una división en múltiples apps. Una app simplifica la estructura y es suficiente para los objetivos didácticos.
- **Consecuencias**: Menor complejidad de organización en el inicio; si el proyecto crece, se podrían extraer futuras apps (por ejemplo, `accounts`, `moderation`) en iteraciones posteriores.

