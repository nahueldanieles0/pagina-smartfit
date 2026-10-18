---
type: "query"
date: "2026-10-18T00:38:05.457938+00:00"
question: "¿Por qué index.html es el puente que conecta la auditoría con el producto, el header, las imágenes, los planes y el QR?"
contributor: "graphify"
outcome: "useful"
source_nodes: ["index.html — Smart Fit landing page replica", "Hero promo banner (#inicio)", "Pricing section planes (#planes)", "Clases exclusivas section (#clases)", "Smart Fit App section (#app)", "Critique 2026-10-17T23:01:19Z of index.html (dual-agent)"]
---

# Q: ¿Por qué index.html es el puente que conecta la auditoría con el producto, el header, las imágenes, los planes y el QR?

## Answer

Expandido desde el vocabulario del grafo: [index, html, audit, product, header, planes, promo, qrcode, musculaci, app, banner, critique]. Recorrido BFS + analisis del nodo 'index.html - Smart Fit landing page replica' (grado 16, betweenness 0.237, el maximo del grafo). El nodo pertenece a la comunidad 'Auditoria de diseno y contenido' pero sus 16 vecinos directos caen en 6 comunidades distintas: 9 en Auditoria (los 2 informes de critica, el footer, la galeria 'Vivi la Experiencia', la seccion Coach #contacto, los CTA href='#', la medida 65ch), 3 en Producto/header/accesibilidad (README.md, header sticky, prefers-reduced-motion), y 1 en cada una de Planes y precios (#planes), Promo Dia de la Madre (Hero promo banner #inicio), Musculacion y fuerza (Clases exclusivas #clases) y QR/descarga de la app (App #app). Razon estructural: la critica audita el mismo archivo que define cada seccion de la pagina; index.html es a la vez el objeto auditado y el contenedor de todas las secciones, por eso es el unico nodo que une la capa de auditoria con la capa de producto. A 2 saltos alcanza 7 comunidades: suma 'Banner promocional (escritorio)' via Hero promo banner (#inicio) --references--> img/hero-desktop.jpg. A 3 saltos toca 87 de 159 nodos. La mayoria de las aristas son EXTRACTED 1.0 (referencias explicitas), lo que confirma que el puente es real y no inferido.

## Outcome

- Signal: useful

## Source Nodes

- index.html — Smart Fit landing page replica
- Hero promo banner (#inicio)
- Pricing section planes (#planes)
- Clases exclusivas section (#clases)
- Smart Fit App section (#app)
- Critique 2026-10-17T23:01:19Z of index.html (dual-agent)