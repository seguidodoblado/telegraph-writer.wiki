# Arquitectura de Telegraph Writer

Este documento explica cómo está construido el programa y qué responsabilidad tiene cada parte del código.

## Resumen

Telegraph Writer es una aplicación de escritorio Python/PyGObject/GTK4. Todo el programa vive en `telegraph_writer.py`, que tiene dos partes:

- **funciones de módulo**, sin dependencia de la ventana: `telegraph_api()` y `fetch_all_pages()` (API de Telegra.ph), `upload_image()` (Catbox), `write_config()`, `markdown_to_nodes()`, `inline_to_nodes()`, `content_to_text()`, `render_preview()` (con `preview_body()` y `preview_update_script()`), `theme_variant()`, `is_dark_theme()` e `icon_variant()`. Son las que cubren las pruebas automáticas (ver [Pruebas](#pruebas));
- **la clase `TelegraphWriter(Gtk.Application)`**, que contiene la ventana principal y sus controles, el estado de edición, el guardado de borradores y los diálogos asíncronos `Gtk.FileDialog` para abrir, guardar e insertar imágenes.

`telegraph-writer.svg` es el icono del lanzador y, cuando la aplicación se ejecuta desde el código fuente, el logo del diálogo Acerca de (instalada, el logo sale del tema de iconos). Los menús (`build_menubar()` → `menu_popover()`) son `Gtk.MenuButton` con un `Gtk.Popover` de botones e iconos del tema (`document-new`, `weather-clear`, `help-about`…), y la barra de herramientas (`build_toolbar()`) sigue ese mismo estilo. No hay menús `Gio.Menu`, ni acciones `Gio.SimpleAction`, ni atajos de teclado: los controles llaman directamente a los métodos de la clase. Los iconos de menús y botones se piden con `icon()` (ver [Temas claro y oscuro](#temas-claro-y-oscuro)).

## Configuración y constantes

Al principio del archivo se definen el nombre y la versión (`APP_NAME`, `APP_VERSION`), las URLs de las APIs y las rutas locales:

- `API_URL`: API oficial de Telegra.ph.
- `IMAGE_UPLOAD_URL`: API de Catbox para alojar imágenes.
- `PAGE_LIST_LIMIT`: 200, el máximo de artículos que devuelve `getPageList` por petición.
- `CONFIG_FILE`: `~/.config/telegraph-writer/config.json`.
- `AUTHOR`, `REPO_URL` y `LICENSE_TEXT`: los datos que muestra el diálogo **Acerca de**.
- `ACTION_CSS`: el CSS que colorea los botones **Publicar** (verde) y **Actualizar** (azul); se registra con un `Gtk.CssProvider` en `on_activate`.
- `PREVIEW_CSP`: la política de contenido del HTML de la vista previa (ver [Vista previa](#vista-previa)).
- `DRAFT_DIR`: carpeta inicial `~/Telegra.ph`, donde se guardan los borradores Markdown. La carpeta se puede personalizar desde **Ajustes** y se guarda como `draft_dir` en la configuración.

La versión se lee del fichero `VERSION` (generado por `build-deb.sh` desde `debian/changelog`); si no existe, se extrae de `debian/changelog`, y como último recurso es `0.0.0`. Se muestra en el diálogo **Acerca de**. El `VERSION` que se instala en `/opt/telegraph-writer` contiene la versión completa, con la revisión Debian (por ejemplo `2.4.0-1`), de modo que el diálogo muestra la misma cadena en la versión instalada y al ejecutar el código fuente.

`read_config()` lee el JSON de configuración y devuelve un diccionario vacío si no existe, no se puede leer o no es un objeto JSON; `access_token()` es el atajo para leer el token. Toda escritura pasa por `write_config()`, que escribe en un fichero temporal y lo renombra (escritura atómica) y deja `config.json` con permisos `0600`, porque contiene el access token. El diálogo **Ajustes** guarda `access_token` y `draft_dir`; `set_theme()` guarda `dark_mode` y aplica `theme_variant()`.

### Temas claro y oscuro

`theme_variant(name, dark)` deriva el tema hermano a partir del tema XSETTINGS del sistema (capturado en `on_activate` como `system_theme`). Quita el sufijo `-dark` (sin distinguir mayúsculas) para el modo claro y, para el oscuro:

- con temas de Linux Mint sigue la convención `Mint-Y-Dark-<Acento>`;
- con cualquier otro añade `-dark` al final (`Adwaita` → `Adwaita-dark`, `Yaru-blue` → `Yaru-blue-dark`).

Así no se pierde el color de acento del usuario en ninguno de los dos modos. `is_dark_theme(name)` indica si un tema GTK es una variante oscura (contiene `-dark`).

**Iconos.** Los iconos de color se ven bien en claro, pero en oscuro se usan los simbólicos (monocromos, `*-symbolic`). No se cambia de tema de iconos: se pide otro nombre. `icon_variant(name, dark, has_icon)` devuelve `name + "-symbolic"` en oscuro si el tema la tiene y, si no, `name`; `SYMBOLIC_ALTERNATIVES` sustituye los iconos de color que `Mint-Y-Yaru` no trae en versión simbólica (`applications-internet` → `network-workgroup`, `preferences-desktop-theme` → `preferences-desktop-appearance`). El método `icon(name)` de la clase aplica esa regla con el tema de iconos actual. Como los iconos se eligen al construir la interfaz, `self.dark` (la preferencia `dark_mode` guardada o, si no hay, `is_dark_theme(system_theme)`) se decide en `on_activate` antes de `build_ui()`.

Cambiar `gtk-theme-name` en caliente no repinta una ventana ya presentada en Cinnamon/Mint, así que si la aplicación ya está en marcha `set_theme()` **reinicia el proceso** con `os.execve("/proc/self/exe", …)`. Se usa el intérprete real (`/proc/self/exe`) y no `sys.executable` porque, una vez instalada, el lanzador ejecuta `exec -a telegraph-writer python3 …` y `sys.executable` apuntaría al propio script `/usr/bin/telegraph-writer`; se conserva `sys.orig_argv[0]` para que el dock siga mostrando el icono.

Antes de reiniciar, `set_theme()` guarda el borrador en curso en `config.json` bajo la clave temporal `_pending_session` (título, texto, fichero, `path`, URL, si tenía cambios sin guardar y si el panel de vista previa estaba abierto); `restore_pending_session()` lo recupera al arrancar y elimina la clave. Mientras esa clave exista, `config.json` contiene el título y el texto del artículo.

## Comunicación con servicios externos

Las peticiones de red son síncronas (sin hilos de trabajo): se ejecutan en el hilo de la interfaz con `urllib`. Solo los diálogos de fichero son asíncronos, con retrollamadas (`image_selected`, `file_opened`, `draft_saved`, `folder_selected`) que ignoran el error `GLib.Error` si el usuario cancela. Los errores de lectura o escritura de borradores (`OSError`, JSON inválido…) se muestran en un diálogo de aviso.

### API de Telegra.ph

`telegraph_api(method, params, path)` construye peticiones POST codificadas como `application/x-www-form-urlencoded` (tiempo de espera de 30 s) y es el **único punto de acceso** a la API: todas las llamadas pasan por ella y el tercer argumento `path` se usa en `getPage` y `editPage`. Se usa para:

- `getAccountInfo`: comprobar la cuenta;
- `getPageList`: cargar artículos;
- `getPage`: cargar el contenido de un artículo;
- `createPage`: publicar un artículo nuevo;
- `editPage`: actualizar un artículo existente.

La función valida el campo `ok` de la respuesta y convierte los errores de la API en excepciones `RuntimeError` legibles. Devuelve directamente el valor de `result`, así que cada llamada solo lee los campos que necesita (`pages`, `short_name`, `path`, `url`…).

`getPageList` devuelve como máximo 200 artículos por petición, así que `fetch_all_pages(token)` la repite con `offset` creciente hasta reunir `total_count` artículos y devuelve la lista completa y el total. `load_pages()` la usa, y `account_name()` usa `getAccountInfo`.

### Imágenes con Catbox

Telegra.ph ha deshabilitado las nuevas subidas de imágenes. `upload_image()` crea manualmente una petición `multipart/form-data` para Catbox, con los campos:

- `reqtype=fileupload`;
- `fileToUpload`: archivo binario seleccionado.

Solo se aceptan JPG, JPEG, PNG y GIF. El límite local aplicado es de 200 MB. Catbox devuelve una URL pública, que se inserta en el editor como `![](URL)`.

## Conversión Markdown ↔ Telegra.ph

Telegra.ph no recibe Markdown directamente: recibe una lista de nodos JSON. El programa tiene dos direcciones de conversión y están diseñadas para que ida y vuelta (cargar un artículo y volver a **Actualizar**) no pierdan estructura.

### Markdown a nodos

`markdown_to_nodes()` recorre el texto por líneas y reconoce:

- encabezados (`#` → `h3`, `##` a `######` → `h4`, por las limitaciones del formato de Telegra.ph);
- citas (`>` → un `blockquote` con un `p` por línea; las líneas consecutivas comparten el mismo bloque);
- listas no ordenadas (`-`, `*`, `+` → `ul`) y ordenadas (`1.` o `1)` → `ol`), con un `li` por elemento; los elementos consecutivos del mismo tipo forman una sola lista;
- bloques de código delimitados con ```` ``` ```` (→ `pre`, sin interpretar su contenido);
- líneas horizontales (`---`, `***` o `___` → `hr`);
- el resto de líneas se convierten en párrafos (`p`): cada línea es un párrafo y las líneas en blanco se ignoran.

`inline_to_nodes()` convierte dentro de cada bloque las imágenes (`img`), los enlaces (`a`), las negritas (`**…**` → `strong`), el código inline (`` `…` `` → `code`) y las cursivas (`*…*` → `em`). No se admiten marcas anidadas (por ejemplo, un enlace dentro de una negrita).

### Nodos a texto

`content_to_text()` reconstruye un borrador Markdown legible cuando se carga un artículo remoto. Cada nodo de bloque genera un bloque de texto, y los bloques se separan con una línea en blanco (`"\n\n".join`), salvo las líneas de una misma lista, cita o bloque de código, que quedan juntas. Telegra.ph no almacena líneas en blanco (un párrafo separado por una línea en blanco y otro pegado son idénticos en el contenido), así que la maquetación original no se puede recuperar: se aplica una regla uniforme. Publicar ese texto de nuevo produce los mismos bloques. El formato en línea se conserva mediante `inline_to_text()`:

- `h3` → `# …` y `h4` → `## …`;
- `blockquote` → `> …`;
- `ul` → `- …` y `ol` → `1. …`;
- `pre` → bloque ```` ``` ````, `hr` → `---`, `figure` → su contenido;
- en un párrafo, `a` → `[texto](URL)`, `strong`/`b` → `**…**`, `em`/`i` → `*…*`, `code` → `` `…` `` e `img` → `![](URL)`;
- `br` → salto de línea, y el resto de nodos aportan el texto de sus hijos.

Lo que Markdown no puede expresar (por ejemplo `aside`, `iframe` o `video`) se pierde al volver a **Actualizar**.

### Vista previa

`render_preview(title, text)` convierte el Markdown del editor con `markdown_to_nodes()` y `nodes_to_html()`, los mismos nodos que se envían al publicar, así que se ve como en Telegra.ph (encabezados, negritas, listas, citas, código, imágenes y enlaces). `preview_body()` devuelve solo el cuerpo (`<h1>` con el título y los nodos) y `render_preview()` lo envuelve en la página completa con `PREVIEW_STYLE`. Los enlaces e imágenes pasan por `preview_url()`: las rutas relativas de Telegra.ph (`/file/…`) se resuelven contra su dominio y solo se admiten `http(s)`.

La página incluye una política de contenido (`PREVIEW_CSP`: `default-src 'none'; img-src http: https:; style-src 'unsafe-inline'`) que bloquea cualquier script propio de la página y solo deja pasar imágenes `http(s)` y estilos en línea.

**Panel WebKit.** El botón **Vista previa** (`Gtk.ToggleButton`) llama a `set_preview_visible()`, que añade o quita el panel como hijo final de `preview_paned` (un `Gtk.Paned` entre el editor y el panel; cerrado, el editor ocupa todo el ancho). `create_preview_view()` crea el `WebKit.WebView` la primera vez que se abre el panel, porque WebKit consume memoria, con una sesión de red efímera (`NetworkSession.new_ephemeral()`, sin cookies ni caché en disco) y conecta `on_preview_policy()`, que abre en el navegador los enlaces pulsados e ignora la navegación del panel.

**Actualización en vivo.** Los cambios del editor y del título llaman a `schedule_preview()`, que espera 250 ms desde la última pulsación (`preview_timer`) y ejecuta `refresh_preview()`. La primera vez carga la página con `load_html()` (con base `https://telegra.ph/`); cuando termina (`preview_ready`), las siguientes veces `preview_update_script()` genera el JavaScript que sustituye `document.body.innerHTML` y el título, y se ejecuta con `evaluate_javascript()`. Así el panel no vuelve al principio mientras escribes. La política de contenido bloquea los scripts de la página pero no los que se ejecutan desde la API.

**Sin WebKit.** `webkit_available()` comprueba si el typelib `WebKit 6.0` está instalado sin cargarlo. Si no lo está (o falla al importarse), **Vista previa** es un botón normal que llama a `preview_in_browser()`: escribe la página en un fichero temporal creado con `tempfile` (borra el anterior) y lo abre en el navegador predeterminado.

## Ventana principal

`TelegraphWriter` mantiene el estado de edición:

- `current_path`: identifica un artículo ya publicado;
- `current_url`: URL pública del artículo;
- `current_file`: borrador Markdown local;
- `clean_state`: título y texto en el último guardado, publicación o carga (ver [Cambios sin guardar](#cambios-sin-guardar));
- `draft_dir`: carpeta seleccionada para abrir y guardar borradores;
- `pages`: lista completa de artículos, que alimenta el buscador;
- `system_theme`, `dark` y `presented`: tema XSETTINGS capturado al arrancar, si se usa el modo oscuro y si la ventana ya se ha presentado (ver [Temas claro y oscuro](#temas-claro-y-oscuro));
- `preview_view`, `preview_visible`, `preview_ready` y `preview_timer`: el `WebView` del panel (`None` hasta abrirlo la primera vez), si el panel está abierto, si la página ya cargó y el temporizador de actualización (ver [Vista previa](#vista-previa)).

### Acciones principales

- `new_article()` → `reset_editor()`: limpia el editor y elimina la identidad remota.
- `open_file()` → `file_opened()` → `load_draft()`: carga Markdown y su archivo lateral `.telegraph.json`.
- `save_file()`, `draft_saved()` y `write_draft()`: guardan el Markdown y un `.telegraph.json` con título, `path` y URL; si no se puede escribir, avisan con un diálogo.
- `publish()`: llama a `createPage`, pero se detiene si existe `current_path` o `current_url` para evitar duplicados.
- `update_article()`: exige `current_path` y título, y llama a `editPage`. El botón **Actualizar** solo está habilitado con un artículo publicado: `update_action_buttons()` lo activa o desactiva según `current_path` y se llama al arrancar, al cargar un artículo o un borrador, al vaciar el editor y al publicar.
- `insert_image()`: selecciona, sube e inserta una imagen.
- `settings()`: permite guardar el access token, elegir la carpeta de borradores y probar la conexión con `getAccountInfo`.
- `about()`: abre un `Gtk.AboutDialog` estándar (nombre, versión, descripción, web, copyright, autor, licencia y una sección «Servicios de terceros» con Telegra.ph y Catbox).

La barra de herramientas (`build_toolbar()`) y los menús (`build_menubar()` → `menu_popover()`) llaman directamente a esos métodos, con iconos del tema. Los tres botones inferiores los crea `build_editor()`: **Vista previa** (neutro), **Publicar** (clase CSS `publish-action`) y **Actualizar** (clase `update-action`). El tema claro/oscuro se cambia con `set_theme()`.

### Cambios sin guardar

`mark_clean()` guarda una copia del título y el texto (`clean_state`) al cargar, guardar, publicar o actualizar, y `is_dirty()` la compara con el contenido actual. **Nuevo**, **Abrir** (una vez elegido el fichero) y cargar un artículo de la barra lateral pasan por `confirm_discard()`, que si hay cambios sin guardar muestra un `Gtk.AlertDialog` («Cancelar» / «Descartar cambios») antes de continuar. El estado también sobrevive al reinicio por cambio de tema.

Cargar un artículo remoto (`open_remote_article()`) borra `current_file`: un artículo de Telegra.ph no está asociado a ningún borrador local y, de lo contrario, **Guardar** sobrescribiría el borrador abierto anteriormente.

### Barra lateral

`build_sidebar()` construye la lista **MIS ARTÍCULOS**:

- `self.search` (`Gtk.SearchEntry`) filtra en memoria sobre `self.pages` mediante `filter_articles()`, que reconstruye las filas de `self.article_list` (`Gtk.ListBox`) con el título y el número de vistas; cada fila guarda su `page` completo, que `load_article()` usa al activarla.
- El indicador de conexión (`connection_dot` y `connection_label`) empieza en rojo con «Sin configurar» y pasa a verde («Conectado») o rojo («Sin conexión») según el resultado de `load_pages()`.
- `account_label` muestra el `short_name` de la cuenta que devuelve `account_name()`, y `article_count_label` el número total de artículos de la cuenta.

`load_pages()` se ejecuta al arrancar, al guardar **Ajustes** y después de publicar o actualizar. Sin access token vacía la lista y restablece el indicador a «Sin configurar»; con token, pide todos los artículos con `fetch_all_pages()` y los vuelca en la lista. `load_article()` pide confirmación si hace falta y `open_remote_article()` pide `getPage` y reconstruye el editor con `content_to_text()`, fijando `current_path` y `current_url` para que **Publicar** quede bloqueado y el artículo solo se pueda **Actualizar**.

### Barra de estado

`self.statusbar` es un `Gtk.Label` que muestra el resultado de la última operación (artículos cargados, guardado, publicación, errores de red…). No hay contador de palabras ni de caracteres.

## Flujo de publicación

1. El usuario escribe título y Markdown.
2. `markdown_to_nodes()` genera el contenido JSON.
3. `publish()` llama a `createPage` si no existe `current_path` ni `current_url`.
4. La respuesta guarda `path` y `url`.
5. Un artículo ya cargado o publicado solo puede modificarse mediante `update_article()`.

Esta separación es intencionada: evita que pulsar accidentalmente **Publicar** cree una copia duplicada.

## Empaquetado Debian

`build-deb.sh` prepara el paquete en la carpeta temporal `.deb-stage`:

- instala con `install -m` (los permisos no dependen del `umask`) `telegraph_writer.py`, `telegraph-writer.svg` y un fichero `VERSION` con la versión completa de `debian/changelog` en `/opt/telegraph-writer`;
- instala el envoltorio `/usr/bin/telegraph-writer`, que ejecuta la aplicación con el `python3` del `PATH`;
- instala el lanzador `.desktop` y el icono;
- instala en `/usr/share/doc/telegraph-writer` un `copyright` (formato Debian, que remite a `/usr/share/common-licenses/GPL-3`) y el `changelog.Debian.gz`.

El `control` generado declara `Depends: python3, python3-gi, gir1.2-gtk-4.0 (>= 4.12)`, que es el mínimo de GTK que necesita el código (`Gtk.FileDialog.save()`, `select_folder()` y `Gtk.AlertDialog` desde 4.10, y `Gtk.CssProvider.load_from_string()` desde 4.12), y `Recommends: gir1.2-webkit-6.0` para el panel de vista previa. La carpeta `debian/` solo contiene `changelog`, `telegraph-writer-launcher` y `telegraph-writer.desktop`. Las pruebas (`tests/`) no se incluyen en el paquete. El resultado es un paquete pequeño que utiliza GTK4/PyGObject del sistema.

## Pruebas

`tests/test_telegraph_writer.py` cubre con `unittest` las funciones de módulo: conversión Markdown ↔ nodos (incluido el viaje de ida y vuelta y la separación de bloques con líneas en blanco), `theme_variant()`, `is_dark_theme()`, `icon_variant()`, `render_preview()`, `preview_body()` y `preview_update_script()` (panel de vista previa), la paginación de `fetch_all_pages()` y los permisos de `write_config()`. No abren ventana ni usan la red. Lo que sí depende de la ventana (el panel WebKit, los colores de los botones, el diálogo Acerca de) se comprueba a mano en pantalla, en claro y en oscuro. Se ejecutan con:

```bash
python3 -m unittest discover -s tests
```

## Archivos generados que no deben versionarse

Según `.gitignore`, no deben entrar en Git:

- `.deb-stage/`;
- el paquete resultante (`*.deb`);
- `__pycache__/` y `*.py[cod]`.

El `.deb` final se publica como artefacto de una Release de GitHub; no se guarda dentro del repositorio. El proceso es manual: el repositorio no tiene CI ni flujos de GitHub Actions.
