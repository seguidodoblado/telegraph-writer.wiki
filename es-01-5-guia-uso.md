# Guía de uso

## Crear y publicar un artículo

1. Usa **Nuevo** para empezar (o sigue escribiendo si la ventana ya está vacía).
2. Escribe un **título** y el cuerpo en Markdown en el editor.
3. Activa **Vista previa** para comprobar cómo quedará antes de publicar.
4. Pulsa **Publicar**. Si no hay access token configurado, la barra de estado lo indica; abre **Ajustes**.
5. El artículo queda publicado en tu cuenta de Telegra.ph y aparece en **Mis artículos**.

Si el documento ya tiene una ruta o una URL de Telegra.ph (porque se acaba de publicar o se cargó desde la barra
lateral), **Publicar** se bloquea con un aviso para no crear un duplicado: usa **Actualizar**.

## Editar un artículo ya publicado

1. Búscalo en **Mis artículos** y haz clic; el Markdown se reconstruye en el editor.
2. Haz los cambios.
3. Pulsa **Actualizar** (habilitado solo con un artículo publicado).

## Formato Markdown admitido

Cada línea de texto es un párrafo (las líneas en blanco se ignoran al escribir). Se reconocen:

- encabezados: `# Título` (grande) y `## Subtítulo` (los niveles `###` a `######` también salen como subtítulo,
  por las limitaciones del formato de Telegra.ph);
- **negrita** (`**…**`), *cursiva* (`*…*`), ~~tachado~~ (`~~…~~`), __subrayado__ (`__…__`), `código`
  (`` `…` ``), enlaces (`[texto](URL)`) e imágenes (`![](URL)`); no se pueden anidar (por ejemplo, un
  enlace dentro de una negrita);
- citas (`> …`);
- listas con viñetas (`-`, `*` o `+`) y numeradas (`1.`);
- bloques de código entre líneas ```` ``` ```` y líneas horizontales (`---`).

Al cargar un artículo de la barra lateral se reconstruye el mismo Markdown, conservando enlaces, negritas,
cursivas, tachados, subrayados y niveles de encabezado. Los bloques se separan con una línea en blanco (las
líneas de una misma lista, cita o bloque de código quedan juntas); Telegra.ph no guarda las líneas en blanco del
original, así que no se recupera tu maquetación exacta. Volver a **Publicar** o **Actualizar** genera los mismos
bloques que antes.

## Barra de formato

Sobre el editor hay una barra de botones que aplican la sintaxis Markdown correspondiente sobre el texto
seleccionado (o la insertan en el cursor si no hay selección): negrita, cursiva, tachado, subrayado, título
(alterna H1/H2/normal), lista con viñetas, lista numerada, cita, código y enlace. No sustituye al editor de
texto: solo escribe la sintaxis Markdown por ti.

## Vista previa

**Vista previa** muestra u oculta un panel junto al editor con el artículo tal como quedará en Telegra.ph. Se
actualiza mientras escribes, también al cambiar el título, y conserva la posición de desplazamiento. Los enlaces
se abren en el navegador. Sin `gir1.2-webkit-6.0` instalado, el botón abre la vista previa en el navegador en su
lugar.

## Insertar una imagen

**Insertar imagen** abre un selector de archivos, sube la imagen elegida (JPG, JPEG, PNG o GIF, menos de 200 MB)
a Catbox y añade su referencia Markdown (`![](URL)`) en el punto donde estuviera el cursor.

## Borradores locales

- **Guardar** crea un archivo Markdown y otro `.telegraph.json` (con título, ruta y URL) en la carpeta configurada
  en **Ajustes** (por defecto `~/Telegra.ph`).
- **Abrir** carga un borrador Markdown junto con su `.telegraph.json`, si existe.
- Cargar un artículo directamente desde Telegra.ph (barra lateral) no lo asocia a ningún borrador local: **Guardar**
  pedirá un nombre de archivo nuevo.

## Cambios sin guardar

**Nuevo**, **Abrir** y cargar un artículo de la barra lateral avisan antes de descartar cambios sin guardar («Hay
cambios sin guardar»); elige **Cancelar** para volver al editor y **Descartar cambios** para continuar.

## Diagnóstico rápido

- **La lista de artículos sale vacía**: sin access token no hay nada que cargar. Con un token incorrecto verás
  «Sin conexión» y el motivo en la barra de estado.
- **El botón Actualizar está deshabilitado**: el artículo todavía no está publicado; usa **Publicar** o carga uno
  existente desde la barra lateral.
- **«Este artículo ya existe en Telegra.ph»**: protección contra duplicados; usa **Actualizar**.

Consulta [Solución de problemas](es-01-7-solucion-problemas) para más casos.

Ver también: [Interfaz de usuario](es-01-2-interfaz-usuario), [Especificaciones técnicas](es-01-3-especificaciones-tecnicas).
