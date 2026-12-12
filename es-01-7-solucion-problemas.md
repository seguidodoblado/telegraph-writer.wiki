# Solución de problemas

## La lista de artículos sale vacía

Sin access token no hay nada que cargar; la barra lateral muestra «Sin configurar» y vacía la lista (también si
borras el token en **Ajustes**). Con un token incorrecto verás «Sin conexión» y el motivo en la barra de estado.
Abre **Ajustes**, introduce el token y usa **Comprobar conexión**.

## El botón Actualizar está deshabilitado

El artículo actual todavía no está publicado en Telegra.ph: usa **Publicar** para crearlo, o carga un artículo ya
publicado desde la barra lateral si querías modificar ese.

## «Este artículo ya existe en Telegra.ph»

Es la protección contra duplicados: se activa cuando el documento ya tiene una ruta o una URL de Telegra.ph
(porque se publicó, se cargó desde la barra lateral o desde un borrador local con esos datos). Usa **Actualizar**
en su lugar.

## Tarda en arrancar con muchos artículos

La lista se pide a Telegra.ph de 200 en 200 (`getPageList`) y la interfaz espera a que termine de reunir todos
los artículos de la cuenta antes de mostrarlos.

## Error al subir imágenes

Catbox puede rechazar el archivo; comprueba la extensión (JPG, JPEG, PNG o GIF), el tamaño (menos de 200 MB) y la
conexión de red.

## Las tildes quedan flotando al escribir

Con IBus 1.5.29 y GTK4, la tecla muerta no se confirma y la tilde queda como pre-edición. Si la sesión usa
`GTK_IM_MODULE=ibus`, la aplicación lo cambia sola a `simple` (el método de entrada integrado de GTK) al arrancar.
Tildes, ñ, Compose y el cambio de distribución de teclado siguen funcionando; dentro de la aplicación se pierden los
motores de IBus que componen caracteres (japonés, chino, coreano…).

## La vista previa se abre en el navegador y no en un panel

Falta `gir1.2-webkit-6.0`:

```bash
sudo apt install gir1.2-webkit-6.0
```

Sin él, la aplicación funciona igual: la vista previa se abre como una página en el navegador predeterminado.

## Al cargar un artículo desaparecen mis retornos de carro

Telegra.ph no guarda las líneas en blanco del artículo original: un párrafo separado por una línea en blanco y
otro pegado son idénticos en sus nodos. El editor reconstruye el Markdown separando los bloques con una sola
línea en blanco; no es un fallo, es una limitación del formato que usa Telegra.ph. Ver [Especificaciones
técnicas](es-01-3-especificaciones-tecnicas).

## El tema no cambia en la ventana que ya tenía abierta

Es esperado: GTK no repinta una ventana ya presentada en Cinnamon/Mint al cambiar `gtk-theme-name` en caliente,
así que la aplicación reinicia el proceso para aplicar el tema. El borrador sin guardar se recupera solo al
volver a arrancar.

## El idioma no cambia o vuelve a «Sistema» con otro idioma

El idioma se aplica al reiniciar: tras guardar en **Ajustes**, la aplicación se cierra y se vuelve a abrir sola,
conservando el borrador sin guardar. Con «Sistema» se usa el idioma del escritorio o `$LANGUAGE`; si tienes
`$LANGUAGE` definido en tu entorno, ese valor manda sobre el del escritorio.

## Icono genérico en el lanzador

`telegraph-writer.svg` debe estar en `src/telegraph_writer/assets/` cuando se ejecuta desde el código fuente (en
el paquete instalado el icono se registra en el tema de iconos del sistema, en `/usr/share/icons/hicolor/scalable/apps`).

## Otras limitaciones conocidas

- No hay tablas ni encabezados anidados más allá de dos niveles: son limitaciones del formato de nodos de
  Telegra.ph, no del editor.
- Un artículo que tenga contenido que Markdown no pueda expresar (por ejemplo un `iframe` insertado desde otro
  editor) lo pierde al **Actualizar** desde Telegraph Writer.
- Las peticiones a Telegra.ph y Catbox son síncronas: mientras se espera la respuesta, la interfaz no responde.

Ver también: [Especificaciones técnicas](es-01-3-especificaciones-tecnicas), [Glosario](es-01-8-glosario).
