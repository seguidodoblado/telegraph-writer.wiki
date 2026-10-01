# Estructura de archivos

## Datos de usuario

| Ruta | Contenido |
|---|---|
| `~/.config/telegraph-writer/config.json` | Access token, carpeta de borradores (`draft_dir`), preferencia de tema (`dark_mode`) y, temporalmente, el borrador sin guardar mientras se reinicia por un cambio de tema (`_pending_session`). Permisos `0600`. |
| `~/Telegra.ph/` (o la carpeta elegida en Ajustes) | Borradores locales: un `.md` por artículo. |
| `~/Telegra.ph/<artículo>.telegraph.json` | Metadatos de ese borrador: título, `path` y URL en Telegra.ph, si el artículo ya está publicado. |

No hay más rutas locales: no se guarda caché de artículos ni copia de las imágenes (se alojan en Catbox) ni base
de datos alguna. Todo lo demás vive en la cuenta de Telegra.ph.

## Escritura del archivo de configuración

`config.json` se escribe siempre de forma atómica (a un archivo temporal, que luego se renombra), para no dejarlo
a medio escribir si la aplicación se cierra en mitad de una escritura.

## Código fuente (repositorio)

Telegraph Writer es una aplicación de un solo archivo, sin dependencias de Python fuera de la biblioteca
estándar:

```
telegraph-writer/
├── telegraph_writer.py     # Toda la aplicación: funciones de módulo + clase TelegraphWriter(Gtk.Application)
├── telegraph-writer.svg    # Icono del lanzador y del diálogo Acerca de (código fuente)
├── tests/
│   ├── test_telegraph_writer.py   # Pruebas unitarias de las funciones de módulo
│   └── test_i18n.py               # Pruebas de las traducciones (ver «Traducciones» abajo)
├── po/
│   ├── telegraph-writer.pot       # Plantilla de traducción, generada por i18n-extract.sh
│   ├── en.po                      # Traducción al inglés
│   └── README.md                  # Cómo añadir o cambiar un texto, o un idioma nuevo
├── i18n-extract.sh          # Regenera po/telegraph-writer.pot y actualiza los .po
├── i18n-compile.sh          # Compila los .po a i18n/<idioma>/LC_MESSAGES/*.mo (no versionado)
├── debian/
│   ├── changelog                  # Única fuente de verdad de la versión
│   ├── telegraph-writer-launcher  # Envoltorio de /usr/bin/telegraph-writer
│   └── telegraph-writer.desktop   # Lanzador de escritorio
├── build-deb.sh             # Construye el .deb a partir de debian/changelog (compila antes las traducciones)
├── docs/screenshot.png      # Captura para el README
├── LICENSE                  # GPL-3
├── README.md, README.en.md  # Presentación del proyecto, en español e inglés
└── CONTRIBUTING.md, CODE_OF_CONDUCT.md, SECURITY.md, SUPPORT.md
```

Dentro de `telegraph_writer.py`, las funciones de módulo (sin dependencia de la ventana, cubiertas por las
pruebas) hacen la conversión Markdown ↔ nodos, la vista previa, los temas y los iconos, las traducciones
(`install_i18n()`, `_()`, `ngettext()`) y el acceso a las APIs de Telegra.ph y Catbox. La clase
`TelegraphWriter(Gtk.Application)` contiene la ventana, los diálogos y el estado de edición.

## Archivos generados que no se versionan

Según `.gitignore`: `.deb-stage/` (carpeta temporal de construcción), el paquete resultante (`*.deb`),
`__pycache__/`/`*.py[cod]` y los catálogos de traducción compilados (`i18n/*/LC_MESSAGES/*.mo`, generados por
`i18n-compile.sh` a partir de `po/*.po`). El `.deb` final se publica como artefacto de una Release de GitHub, no
dentro del repositorio.

Ver también: [Especificaciones técnicas](es-01-3-especificaciones-tecnicas).
