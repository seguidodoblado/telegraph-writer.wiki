# Interfaz de usuario

## Menús

- **Archivo**: Nuevo, Abrir y Guardar (también en la barra de herramientas).
- **Telegra.ph**: Publicar, Actualizar y Abrir artículo en navegador.
- **Tema**: Sistema, Claro y Oscuro (ver [Tema claro y oscuro](#tema-claro-y-oscuro)).
- **Ayuda**: Acerca de.

## Barra de herramientas

Nuevo, Abrir, Guardar, Insertar imagen y Ajustes, con icono y etiqueta.

## Barra lateral: Mis artículos

- Un buscador filtra en memoria los artículos de tu cuenta por título.
- Cada fila muestra el título y su número de vistas; al hacer clic se carga en el editor (con aviso si hay
  cambios sin guardar).
- Un indicador de conexión (punto de color + texto) muestra «Sin configurar» (sin access token), «Sin conexión»
  (token inválido, con el motivo en la barra de estado) o el nombre de la cuenta conectada.
- El número total de artículos de la cuenta aparece debajo de la lista.

## Editor

- Campo de **título** y editor de texto para el Markdown, con ajuste de línea.
- Una barra de formato sobre el editor: negrita, cursiva, tachado, subrayado, título (alterna H1/H2/normal),
  lista con viñetas, lista numerada, cita, código y enlace. Cada botón aplica la sintaxis Markdown
  correspondiente al texto seleccionado (o la inserta en el cursor).
- Tres botones bajo el editor: **Vista previa**, **Publicar** (verde) y **Actualizar** (azul, deshabilitado hasta
  que el artículo esté publicado).

## Panel de vista previa

Al activar **Vista previa** se abre un panel a la derecha del editor (separado por un divisor arrastrable) con el
artículo tal como quedará en Telegra.ph: mismo tipo de letra, mismos encabezados, negritas, listas, citas,
imágenes y enlaces. Se actualiza poco después de cada pulsación de tecla o de cambiar el título, sin perder la
posición de desplazamiento. Los enlaces del panel se abren en el navegador; el panel en sí no navega. Si
`gir1.2-webkit-6.0` no está instalado, el botón abre la misma vista previa en el navegador predeterminado en su
lugar.

## Diálogo Ajustes

Access token de Telegra.ph, botón **Comprobar conexión**, la carpeta donde se guardan los borradores locales
(por defecto `~/Telegra.ph`) y el **idioma** de la interfaz (Sistema, Español o English). El idioma se aplica
reiniciando la aplicación, que conserva el borrador sin guardar; «Sistema» sigue el idioma del escritorio o
`$LANGUAGE`.

## Diálogo Acerca de

La ventana estándar de GNOME: nombre, versión, descripción, enlace al repositorio, autor, copyright, los
servicios de terceros que usa la aplicación (Telegra.ph y Catbox) y la licencia GPL-3.0 o posterior (la predefinida de GTK, con el autor como enlace al correo).

## Tema claro y oscuro

El menú **Tema** ofrece **Sistema**, **Claro** y **Oscuro**. «Claro» y «Oscuro» cambian al tema GTK hermano del que
tenga el sistema, conservando el color de acento; «Sistema» sigue el tema del escritorio. La elección se guarda en
`config.json` (`dark_mode`) y se aplica al arrancar, antes de crear la ventana. Como GTK no repinta una ventana ya
presentada en Cinnamon/Mint, cambiar de tema reinicia el proceso de la aplicación: el título, el texto sin guardar
y si el panel de vista previa estaba abierto se recuperan solos al volver a arrancar.

En modo oscuro, los botones y menús usan los iconos simbólicos monocromos del tema de iconos (los que terminan en
`-symbolic`); en modo claro se conservan los iconos de color de siempre.

Ver también: [Guía de uso](es-01-5-guia-uso).
