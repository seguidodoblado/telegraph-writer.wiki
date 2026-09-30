# Glosario

**Telegra.ph**
: Plataforma de publicación minimalista de Telegram ([telegra.ph](https://telegra.ph/)), sin registro de usuario
tradicional: cada cuenta se identifica por un access token.

**Access token**
: Cadena que identifica una cuenta de Telegra.ph y permite crear y modificar sus artículos. Se obtiene con
`createAccount` y se introduce en **Ajustes**; la aplicación no crea cuentas nuevas por ti.

**Nodo**
: Unidad del formato que usa la API de Telegra.ph para representar el contenido de un artículo (por ejemplo
`h3`, `p`, `strong`, `img`). Telegra.ph no recibe Markdown: recibe una lista de nodos JSON.

**`path`**
: Identificador corto de un artículo en Telegra.ph (distinto de su URL pública), que usan `editPage` y `getPage`
para referirse a él.

**Publicar** / **Actualizar**
: Publicar crea un artículo nuevo (`createPage`); se bloquea si el documento ya tiene `path` o URL, para evitar
duplicados. Actualizar aplica cambios a un artículo ya existente (`editPage`).

**Bloque**
: Elemento de nivel superior de un artículo (un párrafo, un encabezado, una lista, una cita, un bloque de
código…). Al reconstruir el Markdown de un artículo cargado, cada bloque queda separado del siguiente por una
línea en blanco.

**Vista previa**
: Panel (o página en el navegador, sin WebKit) que muestra el Markdown del editor convertido a los mismos nodos
que se enviarían a Telegra.ph al publicar, para verlo tal como va a quedar.

**Catbox**
: Servicio externo de alojamiento de imágenes ([catbox.moe](https://catbox.moe/)) que usa **Insertar imagen**,
porque Telegra.ph tiene deshabilitadas las subidas nuevas de imágenes.

**Borrador**
: Copia local en Markdown de un artículo, guardada como un archivo `.md` junto a un `.telegraph.json` con su
título, `path` y URL, en la carpeta configurada en **Ajustes**.

**WebKitGTK / panel de vista previa**
: Motor de renderizado web (`gir1.2-webkit-6.0`) usado por el panel de vista previa. Es una dependencia
recomendada, no obligatoria: sin ella, la vista previa se abre en el navegador.

**Iconos simbólicos**
: Variante monocroma de un icono (con el sufijo `-symbolic`), usada por la aplicación en modo oscuro en lugar del
icono de color, si el tema de iconos del sistema la tiene.

Ver también: [Especificaciones técnicas](es-01-3-especificaciones-tecnicas).
