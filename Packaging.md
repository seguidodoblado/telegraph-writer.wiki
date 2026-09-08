# Empaquetado Debian

## Dependencias

El paquete usa las dependencias GTK4/PyGObject del sistema:

```bash
sudo apt install python3 python3-gi gir1.2-gtk-4.0
```

Las herramientas de construcción y verificación van aparte:

```bash
sudo apt install dpkg-dev devscripts lintian
```

## Versión

La única fuente de verdad es `debian/changelog`: `build-deb.sh` lee de ahí la versión, nombra el `.deb` y genera el fichero `VERSION` dentro del paquete. No hay que editar ninguna constante en el código.

Añade la entrada con `dch`, pasando el texto en el propio comando para no abrir el editor:

```bash
dch -i "Descripción del cambio"   # nueva entrada, sube la versión solo
dch -v X.Y.Z-N "Descripción"      # si quieres fijar la versión tú
dch -r ""                         # estampa la fecha de release sin editor
```

## Construcción local

```bash
./build-deb.sh
sudo apt install ../telegraph-writer_X.Y.Z-N_all.deb
lintian ../telegraph-writer_X.Y.Z-N_all.deb
```

La versión `X.Y.Z-N` se lee de `debian/changelog`.
La carpeta temporal `.deb-stage` está excluida por `.gitignore`.

## GitHub Release

La versión se obtiene automáticamente de la primera entrada de `debian/changelog`.
El `.deb` se adjunta a la *Release*.

## Publicar una versión

1. Añade una entrada en `debian/changelog` con la nueva versión.
2. Actualiza el README si cambia la instalación o el uso.
3. Haz commit y push a `main`.
4. Construye el `.deb`, instálalo y pásale `lintian`.
5. Crea la Release en GitHub con la etiqueta de la versión y adjunta el `.deb`.
