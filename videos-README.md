# Página de vídeos (WordPress.tv) con reels

Los 19 vídeos de WordPress.tv de la WordCamp Galicia 2026, en el orden del programa.
Toda la funcionalidad son bloques nativos más el CSS de `public-css-gal-2026.css`
(sección «Página de vídeos»): no hace falta ningún plugin ni JavaScript.

## Montar la página

1. Crea la página «Vídeos» en gallego (`/2026/videos/`) y otra en castellano (`/2026/es/videos/`).
2. En el editor, abre el **Editor de código** (⋮ → Editor de código), pega el contenido
   de `videos-blocks-gl.txt` o de `videos-blocks-es.txt` y vuelve al editor visual.
3. El CSS llega con Remote CSS al publicar los cambios de este repositorio. Si tras el push
   no se actualiza, pulsa **Apariencia → CSS remoto → Actualizar**.

Páginas ya publicadas: «Vídeos» en gallego (ID 10197) y en castellano (ID 10202, hija de
Home_ES), con las plantillas `page-gl` y `page-es`.

> **Antes de pegar los `.txt`,** comprueba si alguien ha editado la página en la web: pegarlos
> sustituye todo el contenido.

> **Ojo con el CSS:** el saneador de Remote CSS de WordCamp elimina las variables CSS propias
> (`--loquesea`), `scroll-snap-type` y `scrollbar-*`. Usa valores fijos.

## Cómo funciona

A la derecha hay una lista de miniaturas con scroll propio (`wcgal-videos-nav`); en tableta y
móvil pasa a ser una fila horizontal encima del vídeo. Al pulsar una miniatura se ve esa charla
en grande. Sin elegir ninguna, se ve la primera. En el editor se ven todas seguidas.

- La miniatura de cada charla lleva el ancla corta (`rss`) y enlaza a `?charla=rss#rss`. La
  tarjeta de la charla lleva el ancla `charla-rss`.
- El CSS muestra la tarjeta que corresponde al ancla. `?charla=` no lo lee nadie: está para que
  la página se recargue al cambiar de charla. Sin esa recarga, el vídeo anterior seguiría sonando
  oculto, porque el CSS no puede pausarlo.
- Para enlazar una charla concreta: `…/videos/?charla=rss#rss`.
- En una vista previa los enlaces no se pueden probar: su dirección no es la definitiva. Para probar una charla, añade `#rss` al final de la dirección de la vista previa y recarga.

Para añadir una charla nueva hacen falta tres cosas: su miniatura en `wcgal-videos-nav-list`, su
tarjeta en `wcgal-videos-main` y su línea en el CSS
(`.wcgal-videos-stage:has(#ancla:target) #charla-ancla`). Sin esa línea, al pulsar la miniatura no
se ve ninguna charla.

Cada charla es un grupo `wcgal-video` con: fecha, hora, sala e idioma; el título enlazado a
su sesión del programa; los ponentes, y el vídeo de WordPress.tv.

## Añadir reels al carrusel

Debajo de los vídeos hay una franja a ancho completo (`wcgal-reels`) con los reels de toda la
WordCamp. Mientras esté vacía no se ve en la web.

1. Sube el vídeo vertical (9:16, unos 640 px de ancho, 5 MB como mucho) y su imagen de portada a la mediateca.
2. En la Vista de lista, abre `wcgal-reels` → `wcgal-reels-list` y añade dentro un bloque **Vídeo**.
3. En los ajustes del bloque pon la portada, **Precarga: Ninguna** y «Reproducir en línea». Así
   el vídeo no se descarga hasta que alguien lo reproduce.
4. Escribe el pie: título en **negrita**, ponente y, si es de una charla, el enlace
   `?charla=ancla#ancla`, que la abre arriba en grande.

También sirve un bloque **Insertar** con una URL de VideoPress, WordPress.tv o YouTube Shorts.
LinkedIn no vale: hay que subir el archivo.

En escritorio caben 4 reels. Desde el quinto, el siguiente asoma por el borde y la fila se
desplaza en horizontal; en tableta y móvil se desplaza antes. El CSS no puede parar un reel al
reproducir otro.

Marcado de un reel, para el Editor de código:

```html
<!-- wp:video {"id":ID,"poster":"URL-PORTADA","preload":"none"} -->
<figure class="wp-block-video"><video controls poster="URL-PORTADA" preload="none" src="URL-VIDEO" playsinline></video><figcaption class="wp-element-caption"><strong>Título del reel</strong>Ponente<br><a href="?charla=rss#rss">Ver la charla</a></figcaption></figure>
<!-- /wp:video -->
```
