# Instalación

## Requisitos

- Linux con Python 3 (3.10 o posterior) y PyGObject (`python3-gi`, `gir1.2-gtk-4.0`).
- GTK 4.10 o posterior: la aplicación usa `Gtk.FileDialog.save()`, `select_folder()` y `Gtk.AlertDialog`, disponibles a partir de esa versión (Ubuntu 24.04 «noble» incluye GTK 4.14; en Ubuntu 22.04, con GTK 4.6, esos diálogos no existen y la aplicación fallaría).

## Paquete `.deb` desde GitHub

Descarga el último paquete `.deb` desde [Releases](https://github.com/seguidodoblado/telegraph-writer/releases) e instala con:

```bash
sudo apt install ./telegraph-writer_x.x.x-x_all.deb
```

## Código fuente

El código fuente está disponible en [GitHub](https://github.com/seguidodoblado/telegraph-writer) y [GitLab](https://gitlab.com/seguidodoblado/telegraph-writer)

```bash
git clone https://github.com/seguidodoblado/telegraph-writer.git
cd telegraph-writer
sudo apt install python3 python3-gi gir1.2-gtk-4.0
python3 telegraph_writer.py
```
