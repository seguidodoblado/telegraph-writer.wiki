# Instalación

## Paquete `.deb` desde GitHub

Descarga el paquete `.deb` desde [Releases](https://github.com/seguidodoblado/telegraph-writer/releases) e instala con:

```bash
sudo apt install ./telegraph-writer_x.x.x-x_all.deb
```

El paquete utiliza Python 3 y GTK4/PyGObject del sistema y crea el lanzador de escritorio.

## Código fuente

El código fuente está disponible en [GitHub](https://github.com/seguidodoblado/telegra-writer), [Launchpad](https://launchpad.net/telegra-writer) y [GitLab](https://gitlab.com/seguidodoblado/telegra-writer)

```bash
git clone https://git.launchpad.net/telegraph-writer
cd telegraph-writer
sudo apt install python3 python3-gi gir1.2-gtk-4.0
python3 telegraph_writer.py
```

## Configuración inicial

Configura el access token desde **Ajustes**. Desde ese mismo diálogo también puedes elegir la carpeta donde se guardan los borradores locales. La ubicación predeterminada es `~/Telegra.ph`.

El access token y la carpeta seleccionada se guardan en `~/.config/telegraph-writer/config.json`.
