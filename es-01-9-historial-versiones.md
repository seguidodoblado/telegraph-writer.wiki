# Historial de versiones

Este es un resumen de los hitos principales. El detalle completo, versión a versión, está en
[`CHANGELOG.md`](https://github.com/seguidodoblado/telegraph-writer/blob/main/CHANGELOG.md) y
[`debian/changelog`](https://github.com/seguidodoblado/telegraph-writer/blob/main/debian/changelog) del
repositorio.

## Versión actual: 2.7.1 (2026-10-05)

## Hitos principales

- **2.1.0–2.1.2** — Primer paquete Debian: lanzador de escritorio, icono e instalación del envoltorio ejecutable.
- **2.2.0** — Rediseño del estilo gráfico (versión anterior sobre PySide6/Qt).
- **2.3.0** — Migración completa a GTK4 y PyGObject.
- **2.3.1** — Deja de forzar el tema Adwaita al cambiar de tema; respeta el color de acento del tema del sistema.
- **2.3.2** — Corrección del cambio de vuelta a tema claro: el proceso se reinicia para aplicar el tema, derivando
  la variante clara/oscura del tema Mint-Y del sistema para conservar el acento en ambos modos.
- **2.3.3** — Corrección del reinicio al cambiar de tema en el paquete instalado; conserva el icono del panel.
- **2.4.0** — Corrección de pérdida de datos al actualizar un artículo cargado (conserva formato en línea y
  niveles de encabezado), aviso antes de descartar cambios sin guardar, paginación de la lista de artículos,
  archivo de configuración privado, listas numeradas, bloques de código y líneas horizontales, copyright y
  changelog en el paquete.
- **2.4.1** — La vista previa renderiza el Markdown como lo hace Telegra.ph, en lugar de como texto plano.
- **2.4.2** — Iconos simbólicos monocromos en el tema oscuro (el tema claro conserva los iconos de color).
- **2.4.3** — Al cargar un artículo desde Telegra.ph, el editor separa los bloques con una línea en blanco.
- **2.5.0** — La vista previa pasa a ser un panel WebKit junto al editor, que se actualiza mientras escribes;
  botones **Publicar** (verde) y **Actualizar** (azul), este último deshabilitado hasta que el artículo esté
  publicado.
- **2.5.1** — El diálogo «Acerca de» pasa a ser la ventana estándar de GNOME.
- **2.6.0** — Barra de formato Markdown sobre el editor (negrita, cursiva, tachado, subrayado, título, listas,
  cita, código, enlace), portada de Bloguero; tachado y subrayado son nuevos en el dialecto Markdown de la
  aplicación, con su propio nodo en Telegra.ph.
- **2.7.0** — La interfaz se puede traducir (`gettext`): el español sigue siendo el idioma fuente y se añade el
  inglés como primer idioma traducido, con pluralización real para los contadores (artículos, vistas).
- **2.7.1** — Estandarización del proyecto: código en `src/telegraph_writer/` con la interfaz en `ui/`, `pytest`
  y `ruff`, CI y CD, selector de idioma en Ajustes, tema Sistema/Claro/Oscuro, empaquetado en `/usr/share` con
  manuales, licencia GPL-3.0 o posterior y documentos en español e inglés (política de privacidad incluida).

## Sin publicar (en `main`)

- Corrección de las tildes flotantes al escribir con IBus 1.5.29 + GTK4 (cambia a `simple` el método de entrada).
- Pruebas automáticas de la interfaz (`tests/gui/`), lanzadas en un servidor X y un bus D-Bus propios, en su
  propio job de CI.
- Documentos en doble idioma en un único fichero (`CONTRIBUTING`, `PRIVACY`, `README`, `SECURITY`, `SUPPORT`),
  como ya tenía `CODE_OF_CONDUCT.md`; el logotipo pasa de la raíz del repositorio a
  `src/telegraph_writer/assets/`. Ver
  [`CHANGELOG.md`](https://github.com/seguidodoblado/telegraph-writer/blob/main/CHANGELOG.md).

Ver también: [Solución de problemas](es-01-7-solucion-problemas).
