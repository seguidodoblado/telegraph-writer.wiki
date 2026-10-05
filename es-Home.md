# Telegraph Writer

Aplicación de escritorio (GTK 4 + PyGObject, interfaz en español e inglés) para crear, editar y publicar artículos en
[Telegra.ph](https://telegra.ph/) escribiendo Markdown.

---

## 🚀 Visión general

**Telegraph Writer** es un editor Markdown para Telegra.ph: escribes con una sintaxis sencilla, ves el resultado
en un panel junto al editor tal como quedará publicado, y publicas o actualizas el artículo con un botón. Guarda
además una copia local en Markdown de cada borrador. Es una herramienta personal, sin servidor propio ni cuenta
más allá de tu propio access token de Telegra.ph: todo vive en tu equipo salvo el propio artículo, que vive en
Telegra.ph.

---

## 🌟 Características principales

- **Publicar y actualizar**: crea artículos nuevos en tu cuenta de Telegra.ph o aplica cambios a uno ya publicado,
  sin arriesgarte a duplicarlo.
- **Vista previa en vivo**: un panel junto al editor (WebKit) muestra el artículo tal como quedará en Telegra.ph,
  y se actualiza mientras escribes.
- **Markdown con lo esencial**: encabezados, negrita, cursiva, tachado, subrayado, enlaces, imágenes, listas,
  citas, código y líneas horizontales, con una barra de formato sobre el editor.
- **Borradores locales**: cada artículo se puede guardar como un `.md` en tu equipo, además de en Telegra.ph.
- **Imágenes**: sube una imagen local a [Catbox](https://catbox.moe/) y la inserta en el artículo, porque
  Telegra.ph tiene deshabilitadas las subidas nuevas.
- **Tema claro y oscuro**, con los iconos del sistema en cada uno.
- **Disponible en español e inglés**: se elige en Ajustes (Sistema, Español o English) o sigue el idioma del sistema (o `$LANGUAGE`); ver [Instalación y
  configuración](es-01-4-instalacion-configuracion).

---

## 📘 Documentación

1. [Descripción del producto](es-01-1-descripcion-producto)
2. [Interfaz de usuario](es-01-2-interfaz-usuario)
3. [Especificaciones técnicas](es-01-3-especificaciones-tecnicas)
4. [Instalación y configuración](es-01-4-instalacion-configuracion)
5. [Guía de uso](es-01-5-guia-uso)
6. [Estructura de archivos](es-01-6-estructura-archivos)
7. [Solución de problemas](es-01-7-solucion-problemas)
8. [Glosario](es-01-8-glosario)
9. [Historial de versiones](es-01-9-historial-versiones)

---

## 🛠️ Primeros pasos

1. **Instalación**: consulta [Instalación y configuración](es-01-4-instalacion-configuracion).
2. **Uso básico**: consulta la [Guía de uso](es-01-5-guia-uso).
3. **Detalle técnico**: consulta las [Especificaciones técnicas](es-01-3-especificaciones-tecnicas) para la
   conversión Markdown ↔ Telegra.ph y el panel de vista previa.

---

## 🤝 Contribuir

El proyecto es personal, pero el código es público. Los informes de fallos y las propuestas pueden abrirse como
[issues en GitHub](https://github.com/seguidodoblado/telegraph-writer/issues); el código se acepta como *pull
requests*. Consulta `CONTRIBUTING.md` en el repositorio y la [política de privacidad](https://github.com/seguidodoblado/telegraph-writer/blob/main/PRIVACY.md).

---

## 📄 Licencia

Este proyecto se distribuye bajo la GNU General Public License, versión 3 o posterior (`COPYING` en el repositorio).

---

## ❓ ¿Necesitas ayuda?

1. Consulta [Solución de problemas](es-01-7-solucion-problemas).
2. Revisa el [Glosario](es-01-8-glosario) para los términos técnicos.
3. Abre un issue en el repositorio si no encuentras respuesta.

---

## 📅 Historial de versiones

Consulta [Historial de versiones](es-01-9-historial-versiones) o `debian/changelog` en el repositorio.

---

**Última actualización**: 2026-10-05
