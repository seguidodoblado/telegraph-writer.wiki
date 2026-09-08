# Instalación

## Requisitos

- Linux con Python 3.10 o posterior.
- GTK4 y PyGObject (`python3-gi`, `gir1.2-gtk-4.0`).

## Paquete `.deb` desde GitHub

Descarga el último paquete `.deb` desde [Releases](https://github.com/seguidodoblado/telegraph-writer/releases) e instala con:

```bash
sudo apt install ./telegraph-writer_x.x.x-x_all.deb
```

## Código fuente

El código fuente está disponible en [GitHub](https://github.com/seguidodoblado/telegraph-writer), [Launchpad](https://git.launchpad.net/telegraph-writer) y [GitLab](https://gitlab.com/seguidodoblado/telegraph-writer)

```bash
git clone https://git.launchpad.net/telegraph-writer
cd telegraph-writer
sudo apt install python3 python3-gi gir1.2-gtk-4.0
python3 telegraph_writer.py
```
