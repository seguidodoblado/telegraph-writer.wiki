# Descripción del producto

## ¿Qué es?

Telegraph Writer es una aplicación de escritorio para Linux (GTK 4 + PyGObject) que crea, edita y publica
artículos en [Telegra.ph](https://telegra.ph/), la plataforma de publicación minimalista de Telegram. Está pensada
para un uso personal: no tiene servidor propio, no crea cuentas (usa tu access token de Telegra.ph) y los
borradores locales viven en tu equipo.

## Público objetivo

Personas que publican en Telegra.ph y quieren:

- Escribir con Markdown en lugar del editor web de Telegra.ph.
- Ver el resultado antes de publicar, tal como quedará.
- Guardar una copia local de cada artículo, en texto plano.
- Gestionar varios artículos de su cuenta desde un único sitio, sin abrir el navegador.

## Problema que resuelve

El editor web de Telegra.ph no permite escribir Markdown ni guardar un borrador fuera de la plataforma. Telegraph
Writer resuelve ambas cosas:

- **Editor Markdown local**, con una sintaxis reducida pero suficiente para un artículo (encabezados, énfasis,
  enlaces, imágenes, listas, citas, código y líneas horizontales).
- **Vista previa fiel**: el Markdown se convierte a los mismos nodos que recibe la API de Telegra.ph, así que el
  panel de vista previa muestra exactamente lo que se va a publicar, no una aproximación.
- **Publicar y actualizar** sin salir de la aplicación, con protección explícita contra crear un artículo
  duplicado por error.

## Qué NO hace

- No es un editor Markdown genérico: solo admite lo que Telegra.ph puede representar en sus nodos (por ejemplo,
  no hay tablas ni encabezados anidados más allá de dos niveles).
- No crea cuentas de Telegra.ph ni gestiona varias cuentas a la vez: usa un único access token.
- No sube imágenes a Telegra.ph directamente, porque el propio servicio tiene esa función deshabilitada; las sube
  a Catbox.
- No sincroniza automáticamente los borradores locales con los artículos remotos: cargar uno reconstruye el
  Markdown a partir de lo publicado, no al revés.

Ver también: [Especificaciones técnicas](es-01-3-especificaciones-tecnicas), [Glosario](es-01-8-glosario).
