# Smart Fit — Trabajo Práctico

Copia de la página principal de **Smart Fit (smartfit.com.ar)** hecha con **HTML + CSS**, sin JavaScript,
responsive (se ve bien en PC, tablet y celular).

## Cómo verlo

1. Abrí la carpeta `pagina`.
2. Hacé doble clic en **`index.html`** (se abre en el navegador).
3. Para probar el celular: apretá `F12` → botón de ícono de celular (o `Ctrl + Shift + M`).

## Estructura

```
pagina/
├─ index.html          → toda la página (una sola hoja)
├─ css/
│  └─ styles.css       → todos los estilos, comentados por secciones
├─ fonts/              → Poppins local (3 pesos en uso: 400, 700 y 800)
└─ img/                → todas las imágenes descargadas
```

**La página no depende de internet:** imágenes y tipografía están descargadas en `img/` y `fonts/`.

## Secciones de la página

1. **Header** fijo con el menú. En pantallas de hasta 900 px se convierte en menú hamburguesa
   **hecho solo con CSS** (no usa JavaScript).
2. **Banner (hero)** de promoción: el póster de la campaña y, debajo, la misma oferta **en texto
   real** (`1er mes $ 10.000` + inscripción gratis) con las condiciones de la promo, porque la letra
   chica horneada en la imagen no se lee en celular.
3. **Banda de título**: "Encontrá la sede más cercana a vos".
4. **Planes**: tarjetas Plan Smart, Fit y Black (destacado), de menor a mayor acceso.
5. **Cómo inscribirte**: destino de todo lo que dice "Inscríbete" (el póster, el header, las tarjetas y
   la galería): 3 pasos y la letra chica de la promo.
6. **Galería**: equipamiento, cardio y musculación.
7. **Clases exclusivas**: Fit Dance, Smart Abs y Smart Cross.
8. **Smart Fit App**: con código QR y botones de descarga.
9. **Smart Fit Coach**.
10. **Footer** con los enlaces del sitio original.

## Cosas para la defensa del TP

- **Variables CSS** (`:root`) para los colores: `--amarillo`, `--negro`, etc. Se cambia un color en un
  solo lugar y se actualiza toda la página.
- **Flexbox** en el header y **CSS Grid** en las tarjetas, la galería y el footer.
- **Responsive** con 3 cortes y un bloque de movimiento reducido:
  - `max-width: 980px` → planes a 1 columna centrada; clases y galería a 2.
  - `max-width: 900px` → aparece el menú hamburguesa (antes de que el header se rompa).
  - `max-width: 700px` → celulares (todo a 1 columna y el banner pasa a la versión vertical).
  - `prefers-reduced-motion: reduce` → apaga el scroll suave y las animaciones de posición.
- **Menú hamburguesa sin JavaScript**: se usa un `<input type="checkbox">` oculto y el selector
  `:checked` de CSS para abrir y cerrar el menú. El checkbox sigue siendo **enfocable**, así que el
  menú también se abre con el teclado (Tab + Espacio), y los enlaces cerrados quedan fuera del tab order.
  Detrás del panel hay una **capa oscura** que también es un `<label>` del mismo checkbox: tocar
  afuera cierra el menú, cosa que sin JS no se puede resolver de otra forma.
  *Limitación conocida:* al tocar un enlace el panel no se cierra solo (la navegación por ancla no
  recarga la página), así que queda encima de la sección hasta que se toca la capa o la cruz.
- **Planes comparables**: lo que comparten los tres planes va en un único bloque
  ("Todos los planes incluyen") y cada tarjeta muestra solo sus diferenciales.
- **Lo que decide la compra, a la vista**: las tres tarjetas tienen los mismos campos en el mismo
  orden debajo del precio (**Permanencia**, **Inscripción** y **Total del 1er año**), así se comparan
  de un vistazo. Antes el compromiso de 12 meses vivía en la letra más chica y más gris de la página,
  a 20 px del botón, y el orden de las tarjetas no coincidía con el del footer.
- **Textos sin jerga**: "unidad" → "sede", "gimnasio" → "sede", "12 meses de fidelidad" →
  "Permanencia: 12 meses", y el botón del header ya no cambia de forma verbal entre breakpoints.
- **El banner no se recorta**: el póster tiene texto y legales horneados en la imagen, así que en vez
  de recortarlo con `object-fit: cover` cada versión conserva su proporción con `aspect-ratio`.
  La versión vertical se sirve **solo en celular** (`≤ 700 px`) y la horizontal en tablet y
  escritorio. Dos alternativas medidas y descartadas: servir el vertical hasta 980 px (a 768 px de
  ancho mide **1272 px de alto**, más que la pantalla de una tablet) y elegirlo por la proporción de
  la ventana con `max-aspect-ratio` (Chromium **ignora `aspect-ratio` en el `media` de un
  `<source>`** y cargaba el póster vertical también en escritorio).
- **Ningún enlace muerto**: los `href` del sitio apuntan siempre a un `id` que existe en la página
  (`#planes`, `#clases`, `#app`, `#coach`, `#inscripcion`). Los enlaces que no tienen sección en este
  TP ("Quiénes somos", "Privacidad", etc.) se muestran como **texto**, no como enlaces: un
  `href="#"` con scroll suave devolvía al tope de la página y parecía un error.
- **Un texto, un destino**: todo lo que dice "Inscríbete ya" (el póster, el header, las tres tarjetas
  y la galería) lleva al mismo bloque, y lo que dice "planes" lleva a la grilla de precios. El póster
  promete "INSCRÍBETE YA" en la imagen, así que su enlace va a los pasos de inscripción y no a los
  precios.
- Las imágenes y la tipografía están **descargadas en `img/` y `fonts/`**, así la página se ve
  igual **sin conexión a internet**.
- El **tilde ✓** de las listas de beneficios es un **SVG embebido usado como máscara**
  (`--tilde` + `mask`). Así el ícono se dibuja con el color que le pongas en `background-color`,
  sin depender de imágenes externas.
- **Ancho de línea legible:** los párrafos se limitan a `65ch` (~75-80 caracteres por línea),
  que es lo que recomiendan las guías de tipografía para leer cómodo.

## Aclaración

Trabajo práctico con fines **educativos**. La marca, los textos y las imágenes pertenecen a Smart Fit.
