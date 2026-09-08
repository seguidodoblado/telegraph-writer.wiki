# Empaquetado Debian

## Dependencias

```bash
sudo apt install dpkg-dev lintian
```

El paquete usa las dependencias GTK4/PyGObject del sistema (`python3`, `python3-gi`, `gir1.2-gtk-4.0`) y no incluye un entorno virtual.

## Construcción local

```bash
./build-deb.sh
sudo apt install ../telegraph-writer_X.Y.Z-N_all.deb
lintian ../telegraph-writer_X.Y.Z-N_all.deb
```

La versión `X.Y.Z-N` se lee de `debian/changelog`. El entorno `.venv` y la carpeta temporal `.deb-stage` están excluidos por `.gitignore`.

## GitHub Release

La versión se obtiene automáticamente de la primera entrada de `debian/changelog`; no hay que editar una constante de versión.

## PPA de Launchpad

Launchpad necesita el paquete fuente, no el `.deb` binario:

```bash
debuild -S -sa
dput ppa:seguidodoblado/telegraph-writer ../telegraph-writer_X.Y.Z-N_source.changes
```