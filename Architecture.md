# Arquitectura de Telegraph Writer

Este documento explica cómo está construido el programa y qué responsabilidad tiene cada parte del código.

## Resumen

Telegraph Writer es una aplicación de escritorio Python/PyGObject/GTK4. Todo el programa vive en `telegraph_writer.py`, con la clase `TelegraphWriter(Gtk.Application)`, que contiene:

- la ventana principal y sus controles;
- las acciones `Gio.SimpleAction` (ajustes, nuevo, abrir, guardar, publicar, actualizar, vista previa, temas, acerca de);
- la comunicación HTTP con Telegra.ph y Catbox mediante `urllib`;
- la conversión entre Markdown y nodos de Telegra.ph;
- el guardado de configuración y borradores;
- los diálogos asíncronos `Gtk.FileDialog` para abrir, guardar e insertar imágenes.

`telegraph-writer.svg` es el icono del lanzador y del diálogo Acerca de. Los menús usan `Gio.MenuItem` con nombres de icono simbólicos (por ejemplo `weather-clear-symbolic`, `help-about-symbolic`).

## Configuración y constantes

Al principio del archivo se definen el nombre y la versión (`APP_NAME`, `APP_VERSION`), las URLs de las APIs y las rutas locales:

- `API_URL`: API oficial de Telegra.ph.
- `IMAGE_UPLOAD_URL`: API de Catbox para alojar imágenes.
- `CONFIG_FILE`: `~/.config/telegraph-writer/config.json`.
- `DRAFT_DIR`: carpeta inicial `~/Telegra.ph`, donde se guardan los borradores Markdown. La carpeta se puede personalizar desde **Ajustes** y se guarda como `draft_dir` en la configuración.

La versión se lee del fichero `VERSION` (generado por `build-deb.sh` desde `debian/changelog`); si no existe, se extrae de `debian/changelog`, y como último recurso es `0.0.0`. Se muestra en el diálogo **Acerca de**.

`read_config()` lee el JSON de configuración y devuelve un diccionario vacío si no existe o no se puede leer. El diálogo **Ajustes** guarda `access_token` y `draft_dir`; `set_theme()` guarda `dark_mode` (Adwaita / Adwaita-dark).

## Comunicación con servicios externos

Las peticiones de red son síncronas (sin hilos de trabajo): se ejecutan en el hilo de la interfaz con `urllib`. Solo los diálogos de fichero son asíncronos, con retrollamadas (`image_selected`, `file_opened`, `draft_saved`, `folder_selected`) que ignoran el error `GLib.Error` si el usuario cancela.

### API de Telegra.ph

`telegraph_api(method, params, path)` construye peticiones POST codificadas como `application/x-www-form-urlencoded` (tiempo de espera de 30 s). Se usa para:

- `getAccountInfo`: comprobar la cuenta;
- `getPageList`: cargar artículos;
- `getPage`: cargar el contenido de un artículo;
- `createPage`: publicar un artículo nuevo;
- `editPage`: actualizar un artículo existente.

La función valida el campo `ok` de la respuesta y convierte los errores de la API en excepciones `RuntimeError` legibles.

### Imágenes con Catbox

Telegra.ph ha deshabilitado las nuevas subidas de imágenes. `upload_image()` crea manualmente una petición `multipart/form-data` para Catbox, con los campos:

- `reqtype=fileupload`;
- `fileToUpload`: archivo binario seleccionado.

Solo se aceptan JPG, JPEG, PNG y GIF. El límite local aplicado es de 200 MB. Catbox devuelve una URL pública, que se inserta en el editor como `![](URL)`.

## Conversión Markdown ↔ Telegra.ph

Telegra.ph no recibe Markdown directamente: recibe una lista de nodos JSON. El programa tiene dos direcciones de conversión.

### Markdown a nodos

`markdown_to_nodes()` recorre el texto por líneas y reconoce:

- encabezados (`#` → `h3`, `##` a `######` → `h4`, por las limitaciones del formato de Telegra.ph);
- citas (`>` → `blockquote` con `p` dentro);
- listas no ordenadas (`-`, `*`, `+` → `ul` con `li`);
- el resto de líneas se convierten en párrafos (`p`).

`inline_to_nodes()` convierte dentro de cada bloque las imágenes (`img`), los enlaces (`a`), las negritas (`**…**` → `strong`), el código inline (`` `…` `` → `code`) y las cursivas (`*…*` → `em`).

### Nodos a texto

`content_to_text()` reconstruye un borrador legible cuando se carga un artículo remoto:

- imágenes → `![](URL)`;
- `h3` y `h4` → `# …`;
- `br` → salto de línea;
- `li` → `- …`;
- el resto de nodos aportan el texto de sus hijos.

### Vista previa

`preview()` escapa el Markdown del editor a HTML (las imágenes `![](URL)` se convierten en etiquetas `<img>`), guarda el resultado en `/tmp/telegraph_writer_preview.html` y lo abre en el navegador predeterminado.

## Ventana principal

`TelegraphWriter` mantiene el estado de edición:

- `current_path`: identifica un artículo ya publicado;
- `current_url`: URL pública del artículo;
- `current_file`: borrador Markdown local;
- `draft_dir`: carpeta seleccionada para abrir y guardar borradores.

### Acciones principales

- `new_article()`: limpia el editor y elimina la identidad remota.
- `open_file()`: carga Markdown y su archivo lateral `.telegraph.json`.
- `save_file()` y `write_draft()`: guardan el Markdown y un `.telegraph.json` con título, `path` y URL.
- `publish()`: llama a `createPage`, pero se detiene si existe `current_path` o `current_url` para evitar duplicados.
- `update_article()`: exige `current_path` y llama a `editPage`.
- `insert_image()`: selecciona, sube e inserta una imagen.
- `settings()`: permite guardar el access token, elegir la carpeta de borradores y probar la conexión con `getAccountInfo`.

La barra de herramientas y los menús (`build_toolbar()`, `build_menubar()`, `menu_with_icons()`) exponen esas acciones con iconos simbólicos. El tema claro/oscuro se cambia con `set_theme()`.

## Flujo de publicación

1. El usuario escribe título y Markdown.
2. `markdown_to_nodes()` genera el contenido JSON.
3. `publish()` llama a `createPage` si no existe `current_path` ni `current_url`.
4. La respuesta guarda `path` y `url`.
5. Un artículo ya cargado o publicado solo puede modificarse mediante `update_article()`.

Esta separación es intencionada: evita que pulsar accidentalmente **Publicar** cree una copia duplicada.

## Empaquetado Debian

`build-deb.sh` prepara el paquete en la carpeta temporal `.deb-stage`:

- copia `telegraph_writer.py`, `telegraph-writer.svg` y un fichero `VERSION` generado desde `debian/changelog` a `/opt/telegraph-writer`;
- instala el envoltorio `/usr/bin/telegraph-writer`, que ejecuta la aplicación con `/usr/bin/python3`;
- instala el lanzador `.desktop` y el icono.

El `control` generado declara `Depends: python3, python3-gi, gir1.2-gtk-4.0`. La carpeta `debian/` solo contiene `changelog`, `telegraph-writer-launcher` y `telegraph-writer.desktop`. El resultado es un paquete pequeño que utiliza GTK4/PyGObject del sistema.

## Archivos generados que no deben versionarse

Según `.gitignore`, no deben entrar en Git:

- `.deb-stage/`;
- `__pycache__/` y `*.py[cod]`.

El `.deb` final se publica como artefacto de una Release de GitHub; no se guarda dentro del repositorio.
