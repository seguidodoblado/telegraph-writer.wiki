# Uso

## Configuración

1. Abre **Ajustes**.
2. Introduce el access token de tu cuenta de Telegra.ph.
3. Usa **Comprobar conexión** para verificar que el token es válido.
4. Si quieres, elige una carpeta personalizada para los borradores locales. La ubicación predeterminada es `~/Telegra.ph`.
5. Guarda la configuración.

## Imágenes y alojamiento externo

Las nuevas subidas de imágenes de Telegra.ph están actualmente deshabilitadas por el propio servicio. Por ese motivo, **Insertar imagen** utiliza [Catbox](https://catbox.moe/) como servicio alternativo de alojamiento.

La aplicación sube la imagen a Catbox, recibe una URL pública y la inserta en el artículo mediante Markdown. Esto permite que la imagen aparezca tanto en la publicación como en **Vista previa**, pero implica depender de la disponibilidad y de las condiciones de uso de Catbox. Las imágenes se almacenan externamente y no forman parte del borrador Markdown local. Solo se admiten JPG, JPEG, PNG y GIF, con un límite de 200 MB.

## Flujo de trabajo

- Usa **Nuevo** para empezar un artículo.
- Usa **Guardar** para conservar una copia local en Markdown.
- Usa **Publicar** cuando el artículo todavía no exista en Telegra.ph.
- Usa **Actualizar** para aplicar cambios a un artículo ya publicado.
- Si se intenta publicar un artículo ya existente, la aplicación lo bloquea para evitar crear un duplicado.
- **Vista previa** abre el borrador en el navegador como texto plano con saltos de línea e imágenes. No aplica formato: la negrita, la cursiva y el resto de marcas se ven como texto Markdown sin procesar.
- **Insertar imagen** sube una imagen compatible a Catbox y añade su referencia Markdown en el editor.

## Borradores

Guardar crea un Markdown y un archivo `.telegraph.json` con título, ruta y URL. Los borradores se guardan en `~/Telegra.ph`.

## Publicar frente a actualizar

Si el documento ya tiene una ruta o una URL de Telegra.ph, **Publicar** se bloquea para evitar duplicados. Usa **Actualizar** para aplicar cambios a un artículo ya publicado.

## Seguridad

El access token permite modificar los artículos de la cuenta. No lo compartas ni subas `~/.config/telegraph-writer/config.json` a un repositorio.
