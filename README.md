# Shopify Smart Video Block (Pro Version) 🚀

Un bloque de sección personalizado para Shopify (Online Store 2.0) diseñado para maximizar el rendimiento y la experiencia de usuario. A diferencia de las soluciones estándar que solo ocultan elementos con CSS, este bloque utiliza **inyección condicional de recursos**, evitando que el navegador descargue archivos de video innecesarios según el dispositivo del usuario.

## ✨ Características Principales

* **Carga Inteligente (Zero-Waste):** Si el usuario está en móvil, el video de escritorio no se descarga (y viceversa), ahorrando megabytes de datos y mejorando el LCP (*Largest Contentful Paint*).
* **Contenido Diferenciado:** Permite configurar un video y una imagen de precarga (poster) para **Desktop** (16:9) y otros específicos para **Mobile** (9:16).
* **Imagen de Precarga (Poster):** Soporte para imágenes de poster independientes, eliminando el "hueco en blanco" mientras el video se procesa.
* **Selector de Visibilidad:** Elige si el bloque debe existir solo en PC, solo en Móvil o en ambos con archivos distintos.
* **Sin Dependencias:** Escrito en JavaScript nativo (Vanilla JS) y Liquid. No requiere jQuery ni librerías externas.

## 🛠️ Instalación

1.  En tu panel de Shopify, ve a **Tienda Online > Temas**.
2.  Haz clic en el botón de tres puntos **(...) > Editar código**.
3.  En la carpeta **Sections**, haz clic en *Añadir una nueva sección*.
4.  Nómbrala exactamente: `video-inteligente-pro.liquid`.
5.  Pega el código proporcionado en este repositorio y haz clic en **Guardar**.

## 🚀 Configuración en el Editor

Una vez instalado, puedes añadir el bloque desde el personalizador de Shopify:

1.  Haz clic en **Añadir sección** y selecciona **"Video Inteligente Pro"**.
2.  **Preparación de archivos:**
    * Sube tus videos `.mp4` en `Contenido > Archivos`.
    * Copia los enlaces de los archivos.
3.  **Ajustes del bloque:**
    * **Desktop:** Pega la URL del video horizontal y selecciona su imagen de poster.
    * **Mobile:** Pega la URL del video vertical y selecciona su imagen de poster.
    * **Estilos:** Ajusta el ancho porcentual y los márgenes verticales para que encaje con tu diseño.

## 📄 Especificaciones Técnicas

| Característica | Detalle |
| :--- | :--- |
| **Punto de ruptura (Breakpoint)** | 768px (configurable en el código) |
| **Formato de Video** | .mp4 (H.264 recomendado) |
| **Compatibilidad** | Shopify Online Store 2.0 (Temas como Dawn, Sense, Mode, etc.) |
| **Metodología** | Inyección dinámica vía `innerHTML` tras validación de `window.innerWidth`. |

## 💡 ¿Por qué usar este bloque?

Muchos temas de Shopify incluyen secciones de video que simplemente usan `display: none` en móvil. Esto es un error de performance, ya que el navegador detecta la etiqueta `<source>` en el HTML y comienza la descarga del video aunque el usuario no pueda verlo. 

Este bloque mantiene el contenedor vacío y solo inyecta la etiqueta `<video>` mediante JavaScript después de comprobar el ancho de la pantalla, asegurando que **solo se consuman los datos estrictamente necesarios**.

---

## Licencia

Este proyecto es de código abierto. Puedes usarlo, modificarlo y distribuirlo libremente en tus proyectos de Shopify.

---
*Optimizado para tiendas de alto rendimiento y SEO-friendly.*
