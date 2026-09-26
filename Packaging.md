# Empaquetado Debian

## Dependencias

El paquete usa las dependencias GTK4/PyGObject del sistema y declara `gir1.2-gtk-4.0 (>= 4.12)`, el mínimo que necesita el código (`Gtk.FileDialog` y `Gtk.AlertDialog` desde 4.10, y `Gtk.CssProvider.load_from_string()` desde 4.12). Además **recomienda** `gir1.2-webkit-6.0`, que aporta el panel de vista previa; sin él la aplicación funciona igual y abre la vista previa en el navegador. Con `apt install --no-install-recommends` no se instala:

```bash
sudo apt install python3 python3-gi gir1.2-gtk-4.0 gir1.2-webkit-6.0
```

Las herramientas de construcción y verificación van aparte:

```bash
sudo apt install dpkg-dev devscripts lintian
```

## Versión

La única fuente de verdad es `debian/changelog`: `build-deb.sh` lee de ahí la versión, nombra el `.deb` y genera el fichero `VERSION` dentro del paquete. No hay que editar ninguna constante en el código.

El `VERSION` instalado en `/opt/telegraph-writer` guarda la versión completa, con la revisión Debian (por ejemplo `2.4.0-1`), que es la que muestra el diálogo **Acerca de**.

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

`build-deb.sh` arma la estructura a mano, así que `lintian` no sale del todo limpio. El script ya instala `copyright` y `changelog.Debian.gz` en `usr/share/doc/telegraph-writer` y fija los permisos con `install -m` (no dependen del `umask`). Quedan dos avisos conocidos:

- `E: dir-or-file-in-opt`: consecuencia intencionada de instalar en `/opt/telegraph-writer` (uno por fichero y por directorio).
- `W: no-manual-page`: no hay página de manual.

Hay que revisar que no aparezca ninguno **nuevo**.

## GitHub Release

El repositorio no tiene CI: no hay `.github/workflows`, así que el paquete se construye y se adjunta a la *Release* a mano. La versión se obtiene de la primera entrada de `debian/changelog`.

## Publicar una versión

1. Añade una entrada en `debian/changelog` con la nueva versión.
2. Ejecuta las pruebas (`python3 -m unittest discover -s tests`) y actualiza el wiki (y el README, si cambia lo que describe) cuando cambie el comportamiento.
3. Haz commit y push de `main` a GitHub y a GitLab (el espejo).
4. Construye el `.deb`, instálalo y pásale `lintian`.
5. Crea y sube la etiqueta de la versión (`vX.Y.Z`) a ambos remotos.
6. Crea la Release en GitHub (solo allí) con esa etiqueta y adjunta el `.deb`.
