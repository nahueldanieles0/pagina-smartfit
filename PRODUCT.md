# Product

<!-- impeccable:product-schema 1 -->

## Platform

web

## Users

Quien evalúa y califica el trabajo es un **profesor** de la materia: revisa la página contra una consigna y una nota. El segundo usuario es **el propio autor** (estudiante), que usa el proyecto para practicar y demostrar maquetación HTML/CSS.

La situación de uso del evaluador es una corrección y probablemente una defensa oral: abre el archivo, mira la página en PC y la prueba en tamaño celular, y revisa que se cumplan los requisitos técnicos de la consigna.

## Product Purpose

Es una **copia de la página principal de Smart Fit (smartfit.com.ar)** hecha como Trabajo Práctico con HTML y CSS, sin JavaScript. Existe para demostrar dominio de maquetación: estructura semántica, variables CSS, Flexbox, CSS Grid, responsive y un menú hamburguesa resuelto solo con CSS.

Éxito significa una interfaz **limpia, ordenada y bien resuelta** que se vea profesional en PC, tablet y celular, y que muestre oficio de UI/UX. La funcionalidad real (enlaces que naveguen, backend, pagos) **no es un objetivo**: los enlaces pueden quedar como placeholder.

## Positioning

Lo que la distingue de cualquier plantilla copiada es que **reproduce una marca real y reconocible sin JavaScript y sin conexión a internet**, con la artesanía como argumento: tipografía local, tokens de color, grillas, y un menú hamburguesa hecho con un checkbox y el selector `:checked`.

## Operating Context

- Entrega escolar con consigna y corrección; puede incluir defensa oral donde se explica cómo está hecho.
- Se abre haciendo doble clic en `index.html` (funciona desde `file://` y sin internet).
- Se revisa en tres anchos: PC (escritorio), tablet (~980 px) y celular (~700 px).
- Sin build, sin bundler, sin dependencias: solo HTML y CSS.

## Capabilities and Constraints

- **Solo HTML + CSS.** No se permite JavaScript, ni frameworks, ni librerías.
- **Debe funcionar sin conexión:** fuentes (Poppins en `fonts/`) e imágenes (`img/`) están descargadas en el proyecto.
- **Responsive obligatorio**, con dos cortes: `max-width: 980px` (tablet) y `max-width: 700px` (celular).
- **Fidelidad a la marca:** se puede mejorar la estética, los espaciados y los detalles, pero sin traicionar la identidad de Smart Fit.
- **La funcionalidad no es un requisito.** El objetivo es calidad de UI/UX; los enlaces y acciones pueden ser decorativos.
- Requisitos técnicos que la consigna espera ver: variables CSS en `:root`, Flexbox y Grid, y menú hamburguesa solo con CSS.

## Brand Commitments

- Marca **Smart Fit**: nombre, paleta (amarillo `--amarillo: #ffd100` y negro `--negro: #0a0a0a`) y estructura del sitio original.
- Tipografía **Poppins** (servida localmente, pesos 400–800).
- Logotipo reconstruido con CSS (cuadro amarillo + texto), no un archivo de imagen.
- La marca, los textos y las imágenes **pertenecen a Smart Fit**; el uso es exclusivamente educativo y así se declara en el footer.

## Evidence on Hand

- `index.html`: página completa en una sola hoja (header, hero, planes, galería, clases, app, coach, footer).
- `css/styles.css`: estilos comentados por secciones, con tokens y media queries.
- `img/`: imágenes reales descargadas del sitio (`hero-desktop.jpg`, `hero-mobile.jpg`, `recepcion.webp`, `cardio.webp`, `musculacion.webp`, `fitdance.webp`, `smart-abs.webp`, `smart-cross.webp`, `qrcode.png`, `app.webp`, `coach.jpg`).
- `fonts/`: Poppins 400/500/600/700/800 en `.woff2`.
- `README.md`: describe secciones, decisiones técnicas y la aclaración de uso educativo.

**Ausencias que no hay que inventar:** no hay testimonios de clientes, casos de éxito, datos de contacto reales, ni métricas verificadas. Los precios y promos son los del sitio original y se mantienen como referencia visual, no como dato de negocio.

## Product Principles

1. **La artesanía es el entregable.** Cada detalle (jerarquía, espaciado, contraste) se defiende; el "cómo está hecho" vale tanto como el resultado.
2. **Sin JavaScript, sin excusas.** Toda interacción se resuelve con HTML y CSS; agregar JS rompe la consigna.
3. **Fiel a Smart Fit, no fotocopia.** Se reconoce la marca al instante, pero la página puede y debe verse mejor resuelta que un copy-paste.
4. **Responsive de verdad.** PC, tablet y celular se diseñan, no se "arreglan" al final.
5. **Sin trampas de contenido.** No se inventan datos, testimonios ni marcas para llenar huecos.

## Accessibility & Inclusion

Requisito de producto no establecido por el momento (la consigna no especifica un estándar de accesibilidad). Se aplican buenas prácticas: `lang="es"`, `alt` en imágenes, `aria-label` en el logo y el menú, y HTML semántico.
