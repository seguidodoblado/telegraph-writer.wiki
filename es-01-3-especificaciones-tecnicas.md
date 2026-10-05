# Especificaciones técnicas

## API de Telegra.ph

Toda la comunicación con Telegra.ph pasa por un único punto (`telegraph_api()`, en `telegraph.py`): peticiones POST
`application/x-www-form-urlencoded` con 30 segundos de tiempo de espera. Se usan cinco métodos:

| Método | Uso |
|---|---|
| `getAccountInfo` | Comprobar la cuenta y su `short_name` |
| `getPageList` | Cargar los artículos de la cuenta (paginado de 200 en 200) |
| `getPage` | Cargar el contenido de un artículo al abrirlo |
| `createPage` | Publicar un artículo nuevo |
| `editPage` | Actualizar un artículo ya publicado |

`getPageList` devuelve como máximo 200 artículos por petición; `fetch_all_pages()` la repite con `offset`
creciente hasta reunir el total de la cuenta. La API valida el campo `ok` de cada respuesta y convierte los
errores en excepciones legibles.

## Conversión Markdown ↔ Telegra.ph

Telegra.ph no recibe Markdown: recibe una lista de nodos JSON (`h3`, `h4`, `p`, `blockquote`, `ul`, `ol`, `pre`,
`hr`, y dentro de un párrafo `strong`, `em`, `code`, `a`, `img`). La conversión tiene dos sentidos, pensados para
que cargar un artículo y volver a publicarlo no pierda estructura:

- **Markdown → nodos**: cada línea de texto es un párrafo; `#`/`##` son encabezados (Telegra.ph solo admite dos
  niveles); `>` son citas; `-`/`*`/`+` y `1.` son listas; los bloques entre ```` ``` ```` no se interpretan; `---`
  es una línea horizontal. Dentro de una línea se reconocen negrita, cursiva, tachado (`~~…~~`), subrayado
  (`__…__`), código, enlaces e imágenes, sin anidar marcas. Tachado y subrayado se corresponden con los nodos
  nativos `s` y `u` de Telegra.ph.
- **Nodos → Markdown**: al cargar un artículo remoto se reconstruye el Markdown correspondiente. Cada bloque
  (párrafo, encabezado, lista, cita, código…) se separa del siguiente con una línea en blanco; las líneas de una
  misma lista, cita o bloque de código quedan juntas. Telegra.ph no guarda las líneas en blanco del artículo
  original —un párrafo separado por una línea en blanco y otro pegado son idénticos en sus nodos—, así que no se
  recupera la maquetación exacta que tuviera el borrador antes de publicarse: se aplica esta regla uniforme.
  Publicar ese texto de nuevo genera los mismos nodos que antes.

## Panel de vista previa (WebKitGTK)

El HTML de la vista previa se genera con los mismos nodos que se envían a publicar, así que coincide con el
resultado real. El panel es un `WebKit.WebView` con una sesión de red efímera (sin cookies ni caché en disco), que
se crea la primera vez que se abre la vista previa. Detalles relevantes:

- **Seguridad de contenido**: la página lleva una cabecera `Content-Security-Policy` que bloquea cualquier script
  propio y solo permite imágenes `http(s)` y estilos en línea.
- **Actualización en vivo**: los cambios en el editor o el título esperan 250 ms desde la última pulsación y
  actualizan el panel. La primera carga usa `load_html()`; las siguientes sustituyen `document.body.innerHTML`
  por JavaScript (`evaluate_javascript`), para no perder la posición de desplazamiento.
- **Enlaces**: se interceptan y se abren en el navegador predeterminado; el panel nunca navega fuera de la vista
  previa.
- **Sin WebKit**: si el typelib `WebKit 6.0` no está instalado, la vista previa se abre como una página HTML en
  el navegador predeterminado, en un fichero temporal.

## Imágenes con Catbox

Telegra.ph tiene deshabilitadas las subidas nuevas de imágenes. **Insertar imagen** sube el archivo a
[Catbox](https://catbox.moe/) con una petición `multipart/form-data` (`reqtype=fileupload`), admite JPG, JPEG,
PNG y GIF con un límite de 200 MB, y la URL pública que devuelve se inserta en el editor como `![](URL)`. Las
imágenes se alojan externamente: no forman parte del borrador Markdown local ni de ninguna copia de seguridad de
la aplicación.

## Temas claro y oscuro

`theme_variant(nombre, oscuro)` (`ui/theming.py`) deriva el tema GTK hermano del tema XSETTINGS del sistema: con temas de Linux
Mint sigue la convención `Mint-Y-Dark-<Acento>`; con cualquier otro añade o quita el sufijo `-dark`
(`Adwaita` ↔ `Adwaita-dark`). La elección es tripartita (`dark_mode`: `None` sigue al sistema, `True` oscuro, `False` claro) y se aplica antes de
crear la ventana. Cambiar `gtk-theme-name` en caliente no repinta una ventana ya presentada en
Cinnamon/Mint, así que cambiar de tema **reinicia el proceso** de la aplicación, guardando antes el borrador en
curso en la configuración para recuperarlo al arrancar.

Los iconos siguen una regla aparte: en oscuro se usa la variante simbólica del icono (`nombre-symbolic`) si el
tema de iconos la tiene, y si no, un equivalente simbólico de una lista fija; en claro se usan los iconos de
color de siempre.

## Formato de artículo

Los artículos publicados o actualizados usan siempre los nodos que genera la conversión Markdown → Telegra.ph.
No hay forma de insertar HTML o un nodo que Markdown no pueda expresar (por ejemplo, contenido incrustado):
cualquier nodo así presente en un artículo cargado se pierde al volver a **Actualizar**.

## Traducciones

La interfaz usa `gettext` (biblioteca estándar de Python), con el español como idioma fuente escrito directamente
en el código: no hace falta un catálogo `es`. `i18n.install()` (en `i18n/__init__.py`) liga el dominio
`telegraph-writer` a la carpeta `i18n/` del paquete y se llama una sola vez, al arrancar (`__main__.py`), antes de
construir cualquier texto; las constantes de módulo no pueden traducirse (se evaluarían antes de esa llamada), así
que cada texto se envuelve en `_()`/`ngettext()` en el punto donde se usa, nunca en una asignación de nivel de
módulo. Los catálogos se generan con `xgettext`/`msgfmt` a partir de `po/*.po` (ver [Instalación y
configuración](es-01-4-instalacion-configuracion) y `po/README.md`); el `.mo` compilado no se versiona.

**Selector de idioma.** El idioma se elige en Ajustes y se guarda en `config.json` (`language`: `es`, `en` o
ausente para «Sistema»). `__main__.py` lo traduce a `$LANGUAGE` antes de instalar las traducciones; con «Sistema»
recupera el `$LANGUAGE` original, que guardó la primera vez en `TELEGRAPH_WRITER_SYSTEM_LANGUAGE`. Al cambiarlo, la
aplicación se reinicia con `subprocess.Popen(["/proc/self/exe", "-m", "telegraph_writer"])` y se cierra (un
`os.execv` dejaría registrada la instancia D-Bus y el proceso nuevo se cerraría sin ventana).

Ver también: [Solución de problemas](es-01-7-solucion-problemas), [Glosario](es-01-8-glosario).
