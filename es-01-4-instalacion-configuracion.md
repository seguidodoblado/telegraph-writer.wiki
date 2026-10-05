# Instalación y configuración

## Paquete DEB (recomendado)

Descarga el `.deb` de la [última release](https://github.com/seguidodoblado/telegraph-writer/releases) e
instálalo:

```bash
sudo apt install ./telegraph-writer_<versión>_all.deb
```

El paquete instala la aplicación en `/usr/share/telegraph-writer` y el lanzador en `/usr/bin/telegraph-writer`.
`apt` instala por defecto `python3`, `python3-gi` y `gir1.2-gtk-4.0` (≥ 4.12), y **recomienda**
`gir1.2-webkit-6.0` para el panel de vista previa; sin él, la aplicación funciona igual y la vista previa se abre
en el navegador. Con `apt install --no-install-recommends` no se instala.

## Idioma

El idioma se elige en **Ajustes → Idioma** (Sistema, Español o English) y se aplica reiniciando la aplicación, que
conserva el borrador sin guardar. Con «Sistema» sigue el idioma del escritorio o la variable `$LANGUAGE`, que
además permite forzarlo sin cambiar la configuración: español, el idioma en el que está escrito el código, y como
único idioma adicional por ahora, inglés.

```bash
LANGUAGE=en telegraph-writer   # instalada; desde el código: LANGUAGE=en PYTHONPATH=src python3 -m telegraph_writer
```

Si tu idioma no tiene traducción todavía, la aplicación se ve en español (gettext deja el texto tal cual cuando
no encuentra catálogo). Añadir un idioma o una cadena nueva se explica en [`po/README.md`](https://github.com/seguidodoblado/telegraph-writer/blob/main/po/README.md) del repositorio; en resumen:
`./i18n-extract.sh` regenera la plantilla y actualiza los `.po`, se traduce a mano, y `./i18n-compile.sh` genera
los `.mo` (necesita el paquete `gettext`: `sudo apt install gettext`). `build-deb.sh` ya llama a
`i18n-compile.sh`, así que el paquete siempre lleva las traducciones compiladas.

## Entorno de desarrollo

Dependencias del sistema (Debian/Ubuntu/Mint):

```bash
sudo apt install python3 python3-gi gir1.2-gtk-4.0 gir1.2-webkit-6.0
```

Dependencias de desarrollo (pruebas y estilo) en un entorno virtual que ve los paquetes del sistema:

```bash
git clone https://github.com/seguidodoblado/telegraph-writer.git
cd telegraph-writer
python3 -m venv --system-site-packages .venv
.venv/bin/pip install pytest ruff
sh i18n-compile.sh   # compila las traducciones (necesita gettext)
PYTHONPATH=src python3 -m telegraph_writer
```

La aplicación no tiene dependencias de Python fuera de la biblioteca estándar y PyGObject.

El código también está en [GitLab](https://gitlab.com/seguidodoblado/telegraph-writer) como espejo.

## Access token de Telegra.ph

La aplicación no crea cuentas. Si aún no tienes un access token, ábrelo en el navegador (con tus propios
nombres):

```
https://api.telegra.ph/createAccount?short_name=TuNombre&author_name=TuNombre
```

y copia el valor de `access_token` de la respuesta JSON. Luego, en la aplicación:

1. Abre **Ajustes**.
2. Introduce el access token.
3. Usa **Comprobar conexión** para verificar que es válido.
4. Si quieres, elige una carpeta personalizada para los borradores locales (por defecto `~/Telegra.ph`).
5. Guarda la configuración.

El access token permite modificar los artículos de la cuenta: no lo compartas ni lo subas a un repositorio. La
aplicación lo guarda en `~/.config/telegraph-writer/config.json` con permisos `0600` (solo tu usuario puede leer
o escribir el archivo).

## Construir el paquete DEB desde el código

```bash
./build-deb.sh
sudo apt install ../telegraph-writer_<versión>_all.deb
```

La versión se lee de `debian/changelog`, la única fuente de verdad: no hay que editar ninguna constante en el
código.

## Comprobaciones (para contribuir)

```bash
.venv/bin/ruff check .
sh i18n-compile.sh && xvfb-run -a .venv/bin/pytest -q
./build-deb.sh && lintian --fail-on error ../telegraph-writer_*_all.deb
```

Son las mismas comprobaciones que ejecuta el CI (`ci.yml`: ruff y pytest; después, el `.deb` y lintian). Las
pruebas cubren las funciones que no dependen de la ventana (conversión Markdown ↔ nodos, temas, iconos, vista
previa, paginación, ajustes y traducciones) y no usan la red; `xvfb-run` es necesario solo si hay pantalla
virtual disponible para las pruebas que crean widgets de GTK. Lo que sí depende de la ventana (el panel WebKit, los
colores de los botones, los diálogos) se comprueba a mano en pantalla, en modo claro y oscuro.

Al subir una etiqueta `vX.Y.Z`, `cd.yml` ejecuta antes el CI y, solo si pasa, deja una release en borrador con el
mismo `.deb` que construyó el CI.

Ver también: [Guía de uso](es-01-5-guia-uso), [Estructura de archivos](es-01-6-estructura-archivos).
