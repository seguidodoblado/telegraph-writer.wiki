# Uso

## Configuración

Necesitas un access token de Telegra.ph. La aplicación no crea cuentas: si aún no tienes uno, abre en el navegador `https://api.telegra.ph/createAccount?short_name=TuNombre&author_name=TuNombre` (con tus propios nombres) y copia el valor de `access_token` de la respuesta JSON.

1. Abre **Ajustes**.
2. Introduce el access token de tu cuenta de Telegra.ph.
3. Usa **Comprobar conexión** para verificar que el token es válido.
4. Si quieres, elige una carpeta personalizada para los borradores locales. La ubicación predeterminada es `~/Telegra.ph`.
5. Guarda la configuración.

## Imágenes y alojamiento externo

Las nuevas subidas de imágenes de Telegra.ph están actualmente deshabilitadas por el propio servicio. Por ese motivo, **Insertar imagen** utiliza [Catbox](https://catbox.moe/) como servicio alternativo de alojamiento.

La aplicación sube la imagen a Catbox, recibe una URL pública y la inserta en el artículo mediante Markdown. Esto permite que la imagen aparezca tanto en la publicación como en **Vista previa**, pero implica depender de la disponibilidad y de las condiciones de uso de Catbox. Las imágenes se almacenan externamente y no forman parte del borrador Markdown local. Solo se admiten JPG, JPEG, PNG y GIF, con un límite de 200 MB.

## Formato Markdown admitido

Cada línea de texto es un párrafo (las líneas en blanco se ignoran). Se reconocen:

- encabezados: `# Título` (grande) y `## Subtítulo` (los niveles `###` a `######` también salen como subtítulo);
- **negrita** (`**…**`), *cursiva* (`*…*`), `código` (`` `…` ``), enlaces (`[texto](URL)`) e imágenes (`![](URL)`); no se pueden anidar (por ejemplo, un enlace dentro de una negrita);
- citas (`> …`);
- listas con viñetas (`-`, `*` o `+`) y numeradas (`1.`);
- bloques de código entre líneas ```` ``` ```` y líneas horizontales (`---`).

Al cargar un artículo de la barra lateral se reconstruye el mismo Markdown, conservando enlaces, negritas, cursivas y niveles de encabezado. Los bloques (párrafos, encabezados, listas, citas, código…) se separan con una línea en blanco; las líneas de una misma lista, cita o bloque de código quedan juntas. Telegra.ph no guarda las líneas en blanco del original, así que no se recupera tu maquetación exacta (dos o tres retornos seguidos quedan en uno), y volver a **Publicar** o **Actualizar** genera los mismos bloques que antes. Lo que Markdown no puede expresar (por ejemplo vídeos o contenido incrustado) se pierde al volver a **Actualizar**.

## Flujo de trabajo

- Usa **Nuevo** para empezar un artículo.
- Usa **Guardar** para conservar una copia local en Markdown.
- Usa **Publicar** (verde) cuando el artículo todavía no exista en Telegra.ph.
- Usa **Actualizar** (azul) para aplicar cambios a un artículo ya publicado. Está deshabilitado mientras el artículo no esté publicado (un artículo nuevo o un borrador sin publicar) y se habilita al publicarlo, cargarlo de la barra lateral o abrir un borrador que ya tenga ruta.
- Si se intenta publicar un artículo ya existente, la aplicación lo bloquea para evitar crear un duplicado.
- **Nuevo**, **Abrir** y cargar un artículo de la barra lateral avisan antes de descartar los cambios sin guardar («Hay cambios sin guardar»); elige **Cancelar** para volver al editor. Cargar un artículo de Telegra.ph no lo asocia a ningún borrador local, así que **Guardar** pedirá un nombre de fichero nuevo.
- **Vista previa** muestra u oculta un panel a la derecha del editor con el artículo tal como quedará en Telegra.ph (encabezados, negritas, listas, citas, código e imágenes). Se actualiza mientras escribes, también al cambiar el título, y conserva la posición de desplazamiento. Los enlaces se abren en el navegador. Si `gir1.2-webkit-6.0` no está instalado, el botón abre la vista previa en el navegador, como antes.
- **Insertar imagen** sube una imagen compatible a Catbox y añade su referencia Markdown en el editor.

## Tema claro y oscuro

El menú **Tema** cambia entre claro y oscuro. La ventana se reinicia para aplicarlo; el título y el texto sin guardar, y el panel de vista previa si estaba abierto, se recuperan solos. En oscuro los botones y menús usan los iconos simbólicos monocromos del tema de iconos (los de `-symbolic`); en claro se conservan los iconos de color de siempre. Si no hay preferencia guardada, se sigue el tema del sistema.

**Ayuda → Acerca de** abre la ventana estándar de GNOME con la versión, la descripción, el enlace al repositorio, el autor, los servicios de terceros (Telegra.ph y Catbox) y la licencia.

## Borradores

Guardar crea un Markdown y un archivo `.telegraph.json` con título, ruta y URL. Se escriben en la carpeta configurada en **Ajustes** (`draft_dir`), que por defecto es `~/Telegra.ph`. Si esa carpeta no se puede crear o no tiene permiso de escritura, la aplicación muestra el error; usa **Ajustes → Elegir…** para apuntar a otra.

## Publicar frente a actualizar

Si el documento ya tiene una ruta o una URL de Telegra.ph, **Publicar** se bloquea para evitar duplicados. Usa **Actualizar** para aplicar cambios a un artículo ya publicado.

## Diagnóstico

- **La lista de artículos sale vacía**: sin access token no hay nada que cargar; la barra lateral muestra «Sin configurar» y vacía la lista (también si borras el token en **Ajustes**). Con un token incorrecto verás «Sin conexión» y el motivo en la barra de estado.
- **Tarda en arrancar con muchos artículos**: la lista se pide a Telegra.ph de 200 en 200 y la interfaz espera a que termine.
- **Error al subir imágenes**: Catbox puede rechazar el archivo; comprueba la extensión (JPG, JPEG, PNG o GIF), el tamaño (menos de 200 MB) y la conexión de red.
- **«Este artículo ya existe en Telegra.ph»**: es la protección contra duplicados; usa **Actualizar**.
- **El botón Actualizar está deshabilitado**: el artículo todavía no está publicado; usa **Publicar** para crearlo (si esperabas actualizar uno existente, cárgalo desde la barra lateral).
- **La vista previa se abre en el navegador y no en un panel**: falta `gir1.2-webkit-6.0` (`sudo apt install gir1.2-webkit-6.0`).
- **Al cargar un artículo desaparecen mis retornos de carro**: Telegra.ph no guarda las líneas en blanco; el editor separa los bloques con una sola (ver *Formato Markdown admitido*).
- **Icono genérico en el lanzador**: `telegraph-writer.svg` debe acompañar a `telegraph_writer.py` (en el paquete queda en `/opt/telegraph-writer`).
- **El tema no cambia en la ventana abierta**: es esperado; la aplicación reinicia el proceso para aplicarlo (ver [Arquitectura](Architecture)).
- **Texto sin guardar al cambiar de tema**: se conserva en `config.json` bajo la clave temporal `_pending_session` y se recupera al reiniciar. Si la aplicación se cierra por la fuerza justo en ese momento, revisa ese archivo antes de borrarlo.

## Seguridad

El access token permite modificar los artículos de la cuenta. No lo compartas ni subas `~/.config/telegraph-writer/config.json` a un repositorio; la aplicación lo crea con permisos `0600` (solo lectura y escritura para tu usuario). Ten en cuenta además que, mientras se aplica un cambio de tema, ese archivo puede contener temporalmente el título y el texto del borrador en curso (`_pending_session`).
