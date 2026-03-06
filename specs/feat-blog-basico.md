# Blog básico Specification
- **Type**: feat
- **Status**: Draft

## Descripción del problema

Necesitamos una primera versión funcional del **Blog de Alan** que permita a cualquier persona navegar por los artículos publicados y leer su contenido, así como ver y añadir comentarios clasificados por temáticas. Actualmente no existe ninguna interfaz ni modelo implementado en Django que cubra este flujo básico.

### Historias de usuario

- Como **persona lectora**, quiero **ver un listado de artículos del blog** para poder elegir cuál leer.
- Como **persona lectora**, quiero **ver el detalle de un artículo** para leer su contenido completo y los comentarios existentes.
- Como **persona lectora**, quiero **añadir un comentario a un artículo** indicando mi nombre, el texto y la temática, para participar en la conversación.

## Visión general de la solución

### Interfaz de usuario / Aplicación

- Página de **listado de artículos**:
  - URL accesible (por ejemplo `/` o `/articles/`).
  - Muestra título y fecha de publicación de cada artículo, ordenados del más reciente al más antiguo.
  - Cada título enlaza a la página de detalle del artículo.

- Página de **detalle de artículo**:
  - Muestra título, contenido y fecha de publicación del artículo.
  - Muestra los comentarios asociados al artículo, incluyendo autor, temática y fecha.
  - Incluye un formulario para añadir un nuevo comentario con:
    - Nombre de autor.
    - Texto del comentario.
    - Selección de temática entre las disponibles.

### Modelo y lógica

- Utilizar los modelos definidos en el `ADD.md`:
  - `Article` con campos `title`, `body`, `published_at`.
  - `Topic` con al menos `name` (y `slug` opcional).
  - `Comment` con `article`, `topic`, `author_name`, `body`, `created_at`.
- La lógica debe:
  - Recuperar los artículos ordenados por `published_at` descendente para el listado.
  - Recuperar un artículo concreto y sus comentarios relacionados para la vista de detalle.
  - Validar los datos del formulario de comentario y asociar correctamente el comentario al artículo y a la temática seleccionada.

### Persistencia

- Al guardar un comentario:
  - Se debe crear un registro en la tabla de comentarios, vinculado a:
    - El artículo correspondiente.
    - La temática seleccionada.
  - Se debe registrar la fecha de creación.
- La base de datos utilizada será SQLite en entorno de desarrollo, gestionada mediante el ORM de Django y sus migraciones.

## Criterios de aceptación

- [ ] Debe existir una URL que muestre el listado de artículos, ordenados por fecha de publicación descendente.
- [ ] Al hacer clic en un artículo del listado, se debe navegar a una página de detalle donde se vea el contenido completo.
- [ ] En la página de detalle se deben mostrar todos los comentarios asociados al artículo, incluyendo autor, temática y fecha.
- [ ] Desde la página de detalle se debe poder enviar un formulario para añadir un nuevo comentario, con validaciones básicas.
- [ ] El comentario guardado debe quedar asociado al artículo y a una temática existente.

