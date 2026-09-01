# Instalación

## Paquete .deb desde GitHub

Descarga el paquete desde [Releases](https://github.com/seguidodoblado/telegraph-writer/releases) e instala con:

```bash
sudo apt install ./telegraph-writer_x.x.x-x_all.deb
```

## Ejecución desde el código fuente

Para desarrollo o pruebas, instala las dependencias del sistema:

```bash
sudo apt install python3 python3-gi gir1.2.-gtk-4.0
python3 telegraph_writer_py
```

Después puedes clonar este repositorio en el directorio que prefieras con:

```bash
git clone https://git.launchpad.net/telegraph-writer
cd telegraph-writer
```

Y ejecuta la aplicación de prueba con:

```bash
python3 telegraph_writer.py
```

## Configuración inicial

Abre **Ajustes** e introduce el access token de Telegra.ph. Desde ese mismo diálogo también puedes elegir la carpeta donde se guardan los borradores locales. La ubicación predeterminada es ~/Telegra.ph.

El access token y la carpeta seleccionada se guardan localmente en ~/.config/telegraph-writer/config.json.
