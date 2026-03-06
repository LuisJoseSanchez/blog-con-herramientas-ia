# AGENTS - El Blog de Alan

## Resumen del producto

- **El Blog de Alan** es una aplicación web tipo blog para publicar artículos y recoger comentarios clasificados por temáticas.
- El sistema permite que cada artículo tenga múltiples comentarios, y que cada comentario esté asociado a una temática concreta.

## Implementación técnica (vista rápida)

- **Lenguaje**: Python 3.x  
- **Framework**: Django (proyecto monolítico con una app principal `blog`)  
- **Base de datos (dev)**: SQLite (por defecto en Django)  
- **Plantillas**: sistema de templates de Django  
- **Entorno**: desarrollo local con entorno virtual `venv`

## Estructura esperada del proyecto

> Esta estructura es orientativa y se irá concretando según avance el desarrollo.

```text
.                         # Raíz del proyecto
├── AGENTS.md             # Este archivo con la visión técnica del proyecto
├── README.md             # Resumen general del proyecto
├── blog.briefing.md      # Briefing funcional del Blog de Alan
├── PRD.md                # Requisitos de producto
├── ADD.md                # Diseño de arquitectura
├── workflow.md           # Descripción del flujo de trabajo
├── guion-blog-con-herramientas-ia.md  # Guion paso a paso (meta)
├── .agents/              # Configuración y skills específicos (plantillas reutilizables)
├── manage.py             # Entrada de gestión de Django
├── alanblog_project/     # Carpeta del proyecto Django (settings, urls, wsgi, etc.)
└── blog/                 # App Django principal con modelos, vistas, urls y plantillas
```

## Stack y convenciones

- Usar modelos `Article`, `Comment` y `Topic` para representar artículos, comentarios y temáticas.
- Mantener los nombres de clases y campos en inglés cuando sea práctico, documentándolos en español en los ficheros Markdown.
- Seguir las convenciones habituales de Django para:
  - Organización de apps.
  - Definición de modelos y migraciones.
  - Enrutado de URLs y uso de vistas.
  - Ubicación de plantillas (`templates/blog/...`).


