# Estructura de archivos

## Datos de usuario

| Ruta | Contenido |
|---|---|
| `~/.config/telegraph-writer/config.json` | Access token, carpeta de borradores (`draft_dir`), idioma (`language`), preferencia de tema (`dark_mode`) y, temporalmente, el borrador sin guardar mientras se reinicia por un cambio de tema o de idioma (`_pending_session`). Permisos `0600`. |
| `~/Telegra.ph/` (o la carpeta elegida en Ajustes) | Borradores locales: un `.md` por artículo. |
| `~/Telegra.ph/<artículo>.telegraph.json` | Metadatos de ese borrador: título, `path` y URL en Telegra.ph, si el artículo ya está publicado. |

No hay más rutas locales: no se guarda caché de artículos ni copia de las imágenes (se alojan en Catbox) ni base
de datos alguna. Todo lo demás vive en la cuenta de Telegra.ph.

## Escritura del archivo de configuración

`config.json` se escribe siempre de forma atómica (a un archivo temporal, que luego se renombra), para no dejarlo
a medio escribir si la aplicación se cierra en mitad de una escritura.

## Código fuente (repositorio)

Telegraph Writer es una aplicación Python sin dependencias fuera de la biblioteca estándar y PyGObject:

```
telegraph-writer/
├── src/telegraph_writer/
│   ├── __init__.py         # Versión (__version__)
│   ├── __main__.py         # Arranque: idioma de Ajustes → $LANGUAGE, i18n.install() y la interfaz
│   ├── config.py           # Rutas y ajustes del usuario: config.json (escritura atómica), idioma y tema
│   ├── markdown.py         # Conversión Markdown ↔ nodos de Telegra.ph, sin GTK ni red
│   ├── preview.py          # HTML de la vista previa (mismos nodos que se publican, sin scripts)
│   ├── telegraph.py        # API de Telegra.ph y subida de imágenes a Catbox
│   ├── assets/
│   │   └── telegraph-writer.svg   # Icono del lanzador y del diálogo Acerca de (código fuente)
│   ├── i18n/
│   │   ├── __init__.py            # Traducciones con gettext: install(), _() y ngettext()
│   │   └── en/LC_MESSAGES/        # telegraph-writer.mo compilado (no versionado)
│   └── ui/
│       ├── gui.py          # Ventana principal, lista de artículos, editor, vista previa y diálogos (clase TelegraphWriter)
│       ├── toolbar.py      # Barra de formato Markdown del editor
│       └── theming.py      # Tema GTK hermano claro/oscuro y elección de icono
├── pyproject.toml          # Metadatos, pytest y ruff
├── tests/
│   ├── conftest.py                # Aísla HOME y fija LANGUAGE=es antes de importar el paquete
│   ├── test_telegraph_writer.py   # Markdown ↔ nodos, vista previa, paginación y config.json
│   ├── test_telegraph.py          # API de Telegra.ph y subida a Catbox, con dobles
│   ├── test_config.py             # Ajustes: idioma y tema
│   ├── test_theming.py            # Variantes de tema e iconos
│   ├── test_i18n.py               # Pruebas de las traducciones
│   ├── test_input_method.py       # Método de entrada: IBus pasa a «simple»
│   ├── test_gui.py                # Lanza tests/gui en otro proceso, con servidor X y bus D-Bus propios
│   └── gui/
│       └── test_flows.py          # Flujos sobre la ventana real (Gtk.Application), lanzados por test_gui.py
├── po/
│   ├── telegraph-writer.pot       # Plantilla de traducción, generada por i18n-extract.sh
│   ├── en.po                      # Traducción al inglés
│   └── README.md                  # Cómo añadir o cambiar un texto, o un idioma nuevo
├── i18n-extract.sh         # Regenera po/telegraph-writer.pot y actualiza los .po
├── i18n-compile.sh         # Compila los .po a src/telegraph_writer/i18n/<idioma>/LC_MESSAGES/*.mo
├── debian/
│   ├── changelog                  # Única fuente de verdad de la versión
│   ├── control, copyright, postinst, rules   # Metadatos del paquete (copyright DEP-5, GPL-3+)
│   ├── telegraph-writer-launcher  # Envoltorio de /usr/bin/telegraph-writer
│   ├── telegraph-writer.desktop   # Lanzador de escritorio
│   └── telegraph-writer.1, telegraph-writer.es.1   # Páginas de manual en inglés y español
├── build-deb.sh            # Construye el .deb a partir de debian/changelog (compila antes las traducciones)
├── .github/workflows/
│   ├── ci.yml              # ruff, pytest y .deb con lintian (también reutilizable desde cd.yml)
│   │   # (job «tests»: ruff y pytest sin GTK; job «gui»: tests/gui con X virtual y D-Bus; job «deb»: .deb y lintian)
│   └── cd.yml              # Al subir una etiqueta vX.Y.Z: CI y, si pasa, release en borrador con el .deb del CI
├── docs/screenshot.png     # Captura para el README
├── COPYING                 # GPL-3.0 o posterior
├── README.md               # Presentación del proyecto, en español e inglés (un solo fichero)
├── CHANGELOG.md            # Registro de cambios por versión
├── PRIVACY.md              # Política de privacidad, en español e inglés
└── CONTRIBUTING.md, SECURITY.md, SUPPORT.md, CODE_OF_CONDUCT.md   # Bilingües, en un solo fichero
```

El código se reparte en un paquete con la lógica sin interfaz (`markdown`, `preview`, `telegraph`, `config`, `i18n`,
cubiertos por las pruebas) y un subpaquete `ui/` con todo lo que importa GTK. La clase
`TelegraphWriter(Gtk.Application)`, en `ui/gui.py`, contiene la ventana, los diálogos y el estado de edición; su
identificador de aplicación es `io.github.seguidodoblado.TelegraphWriter`. En el paquete instalado, el código
vive en `/usr/share/telegraph-writer/telegraph_writer/`.

## Archivos generados que no se versionan

Según `.gitignore`: `.deb-stage/` (carpeta temporal de construcción), el paquete resultante (`*.deb`),
`__pycache__/`/`*.py[cod]`, `.venv/`, `.pytest_cache/`, `.ruff_cache/` y los catálogos de traducción compilados (`src/telegraph_writer/i18n/*/LC_MESSAGES/*.mo`, generados por
`i18n-compile.sh` a partir de `po/*.po`). El `.deb` final se publica como artefacto de una Release de GitHub, no
dentro del repositorio.

Ver también: [Especificaciones técnicas](es-01-3-especificaciones-tecnicas).
