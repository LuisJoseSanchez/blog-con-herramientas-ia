## Implementation Plan for feat-blog-basico.spec

### Step 1: Inicializar proyecto Django y app `blog`
Prepara la base del proyecto para poder implementar el blog.
- [ ] Crear el proyecto Django (por ejemplo `alanblog_project`) usando `django-admin startproject`.
- [ ] Crear la app `blog` dentro del proyecto usando `python manage.py startapp blog`.
- [ ] Registrar la app `blog` en `INSTALLED_APPS`.
- [ ] Verificar que el proyecto arranca correctamente (`python manage.py runserver`).

### Step 2: Definir modelos y migraciones
Implementa los modelos principales descritos en el `ADD.md`.
- [ ] Crear el modelo `Article` con campos `title`, `body`, `published_at`.
- [ ] Crear el modelo `Topic` con campo `name` (y opcionalmente `slug`).
- [ ] Crear el modelo `Comment` con FKs a `Article` y `Topic`, más `author_name`, `body`, `created_at`.
- [ ] Generar y aplicar migraciones para estos modelos.

### Step 3: Vistas y URLs para artículos
Crea el flujo de navegación de artículos (listado y detalle).
- [ ] Definir una vista para el listado de artículos (ordenados por `published_at` descendente).
- [ ] Definir una vista para el detalle de un artículo concreto.
- [ ] Configurar las URLs en `blog/urls.py` para listado y detalle.
- [ ] Incluir las URLs de `blog` en el archivo principal de URLs del proyecto.

### Step 4: Plantillas para listado y detalle
Implementa la interfaz básica de usuario.
- [ ] Crear la plantilla `blog/article_list.html` para mostrar el listado de artículos.
- [ ] Crear la plantilla `blog/article_detail.html` para mostrar el detalle de un artículo y sus comentarios.
- [ ] Asegurarse de que el listado enlaza correctamente a la vista de detalle.

### Step 5: Formulario y lógica de creación de comentarios
Permite añadir comentarios desde la vista de detalle.
- [ ] Añadir un formulario en `article_detail.html` con campos: autor, texto y temática.
- [ ] Implementar la lógica en la vista de detalle para procesar el envío del formulario.
- [ ] Validar los datos básicos (campos requeridos) y crear el `Comment` asociado al `Article` y a un `Topic`.
- [ ] Redirigir al usuario de nuevo a la vista de detalle tras crear el comentario.

### Step 6: Verificación básica
Comprueba que se cumplen los criterios de aceptación de la spec.
- [ ] Verificar manualmente que existe una URL para el listado de artículos con el orden correcto.
- [ ] Verificar que se puede navegar al detalle de un artículo y ver comentarios.
- [ ] Verificar que se pueden añadir comentarios y que se guardan con la temática seleccionada.

