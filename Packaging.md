# Empaquetado Debian

## Dependencias

El paquete usa las dependencias GTK4/PyGObject del sistema y declara `gir1.2-gtk-4.0 (>= 4.10)`, el mínimo que necesita el código:

```bash
sudo apt install python3 python3-gi gir1.2-gtk-4.0
```

Las herramientas de construcción y verificación van aparte:

```bash
sudo apt install dpkg-dev devscripts lintian
```

## Versión

La única fuente de verdad es `debian/changelog`: `build-deb.sh` lee de ahí la versión, nombra el `.deb` y genera el fichero `VERSION` dentro del paquete. No hay que editar ninguna constante en el código.

El `VERSION` instalado en `/opt/telegraph-writer` guarda la versión completa, con la revisión Debian (por ejemplo `2.3.2-1ubuntu1`), que es la que muestra el diálogo **Acerca de**.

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

### Salida esperada de `lintian`

El paquete no está pensado para los archivos del proyecto Debian, sino que `build-deb.sh` arma la estructura a mano, así que `lintian` no sale limpio:

- `E: dir-or-file-in-opt`: consecuencia intencionada de instalar en `/opt/telegraph-writer`.
- `E: no-changelog` y `E: no-copyright-file`: el paquete no instala `changelog.Debian.gz` ni `copyright` en `usr/share/doc/`.
- `W: no-manual-page` y `W: non-standard-dir-perm` / `non-standard-file-perm`: no hay página de manual y los permisos dependen del `umask` del sistema donde se construye.

Se consideran conocidos: hay que revisar que no aparezca ninguno **nuevo**.

## GitHub Release

El repositorio no tiene CI: no hay `.github/workflows`, así que el paquete se construye y se adjunta a la *Release* a mano. La versión se obtiene de la primera entrada de `debian/changelog`.

## Publicar una versión

1. Añade una entrada en `debian/changelog` con la nueva versión.
2. Actualiza el README si cambia la instalación o el uso.
3. Haz commit y push a `main`.
4. Construye el `.deb`, instálalo y pásale `lintian`.
5. Crea la Release en GitHub con la etiqueta de la versión y adjunta el `.deb`.
