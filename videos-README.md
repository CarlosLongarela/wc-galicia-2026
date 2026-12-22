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

Borradores ya creados: «Vídeos» en gallego (ID 10197) y en castellano (ID 10202, hija de
Home_ES), con las plantillas `page-gl` y `page-es`.

> **Ojo con el CSS:** el saneador de Remote CSS de WordCamp elimina las variables CSS propias
> (`--loquesea`), `scroll-snap-type` y `scrollbar-*`. Usa valores fijos.

## Cómo funciona

A la derecha hay una lista de miniaturas con scroll propio (`wcgal-videos-nav`); en tableta y
móvil pasa a ser una fila horizontal encima del vídeo. Al pulsar una miniatura se ve esa charla
en grande con sus reels. Sin elegir ninguna, se ve la primera. En el editor se ven todas seguidas.

- La miniatura de cada charla lleva el ancla corta (`rss`) y enlaza a `?charla=rss#rss`. La
  tarjeta de la charla lleva el ancla `charla-rss`.
- El CSS muestra la tarjeta que corresponde al ancla. `?charla=` no lo lee nadie: está para que
  la página se recargue al cambiar de charla. Sin esa recarga, el vídeo anterior seguiría sonando
  oculto, porque el CSS no puede pausarlo.
- Para enlazar una charla concreta: `…/videos/?charla=rss#rss`.
- En los borradores los enlaces no se pueden probar: su dirección de vista previa no es la
  definitiva. Para probar una charla, añade `#rss` al final de la dirección de la vista previa y recarga.

Para añadir una charla nueva hacen falta tres cosas: su miniatura en `wcgal-videos-nav-list`, su
tarjeta en `wcgal-videos-main` y su línea en el CSS
(`.wcgal-videos-stage:has(#ancla:target) #charla-ancla`). Sin esa línea, al pulsar la miniatura no
se ve ninguna charla.

Cada charla es un grupo `wcgal-video` con: fecha, hora, sala e idioma; el título enlazado a
su sesión del programa; los ponentes; el vídeo de WordPress.tv, y un bloque de reels vacío.
Ese bloque no se ve en la web hasta que tenga al menos un reel.

## Añadir reels a una charla

1. En la Vista de lista, despliega `wcgal-videos-main` → la charla → «Reels de la charla» y
   selecciona el grupo interior `wcgal-reels-list`.
2. Añade dentro un bloque **Insertar** (Embed) con la URL del reel: VideoPress
   (`https://videopress.com/v/…`), WordPress.tv o YouTube Shorts. También sirve un bloque
   **Vídeo** con un archivo subido a la mediateca.
3. Opcional: escribe el pie del bloque; lo que pongas en **negrita** sale como título del reel.

Hasta 4 reels caben en una fila en escritorio (3 en tableta y 2 en móvil). A partir de ahí,
el siguiente asoma por el borde y la fila se desplaza en horizontal.

Los reels se muestran en vertical 9:16. Si son 3:4, añade la clase `wcgal-reels--3x4` al
grupo `wcgal-reels-list` (Avanzado → Clases CSS adicionales).

Marcado de un reel de VideoPress, para pegarlo en el Editor de código dentro de
`<div class="wp-block-group wcgal-reels-list">…</div>`:

```html
<!-- wp:embed {"url":"https://videopress.com/v/XXXXXXXX","type":"video","providerNameSlug":"videopress","responsive":true,"className":"wp-embed-aspect-9-16 wp-has-aspect-ratio"} -->
<figure class="wp-block-embed is-type-video is-provider-videopress wp-block-embed-videopress wp-embed-aspect-9-16 wp-has-aspect-ratio"><div class="wp-block-embed__wrapper">
https://videopress.com/v/XXXXXXXX
</div><figcaption class="wp-element-caption"><strong>Título del reel</strong> Ponente</figcaption></figure>
<!-- /wp:embed -->
```
