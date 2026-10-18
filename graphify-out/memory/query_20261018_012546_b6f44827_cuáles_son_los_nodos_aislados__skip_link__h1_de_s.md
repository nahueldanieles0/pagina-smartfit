---
type: "query"
date: "2026-10-18T01:25:46.019933+00:00"
question: "¿Cuáles son los nodos aislados (skip link, H1 de sedes, galería, Fit Dance, Smart Abs) y son un hueco del grafo o de la documentación?"
contributor: "graphify"
outcome: "useful"
source_nodes: ["H1 «Encontrá la sede más cercana a vos»", "Fit Dance class", "Smart Abs class", "Saltar al contenido skip link", "«Viví la Experiencia Smart Fit» gallery", "index.html — Smart Fit landing page replica", "Fit Dance Class Photo (img/fitdance.webp)", "Smart Abs Class Photo (img/smart-abs.webp)"]
---

# Q: ¿Cuáles son los nodos aislados (skip link, H1 de sedes, galería, Fit Dance, Smart Abs) y son un hueco del grafo o de la documentación?

## Answer

Expandido desde el vocabulario del grafo: [skip, link, saltar, contenido, sede, cercana, gallery, experiencia, dance, abs, fitdance, workout]. Analisis estructural de grado: 18 de 159 nodos tienen grado <=1 (14 concept, 2 rationale, 2 image). El informe dice 16 porque cuenta solo simbolos (14 concept + 2 rationale) y excluye los 2 nodos image. Solo 1 esta realmente aislado (grado 0): el H1 'Encontra la sede mas cercana a vos', que forma su propia componente de 1 nodo. El hallazgo grande son las 8 componentes conexas: la principal tiene 105 nodos e incluye index.html, y hay 6 componentes enteras formadas por UNA sola imagen cada una, sin ninguna conexion con la pagina: img/app.webp (18 nodos), img/recepcion.webp (9), img/cardio.webp (8), img/smart-abs.webp (7), img/coach.jpg (6) e img/fitdance.webp (5) = 53 nodos desconectados. En cambio 5 imagenes SI quedaron cableadas a index.html: hero-mobile (7 aristas cruzadas), smart-cross (4), hero-desktop (4), qrcode (2) y musculacion (via smart-cross). Las 81 aristas inter-archivo muestran el patron: las 6 imagenes isla tienen CERO aristas hacia index.html. Diagnostico: es un hueco de EXTRACCION, no de documentacion - verifique con grep que las 6 imagenes si estan referenciadas en index.html con etiquetas img reales (lineas 260, 265, 295, 309, 366, 380). Los subagentes que extrajeron esas imagenes describieron su contenido interno (equipamiento, poses, paleta, UI de la app) pero nunca emitieron la arista de vuelta a la pagina. El grafo sub-representa el TP; el TP esta correcto.

## Outcome

- Signal: useful

## Source Nodes

- H1 «Encontrá la sede más cercana a vos»
- Fit Dance class
- Smart Abs class
- Saltar al contenido skip link
- «Viví la Experiencia Smart Fit» gallery
- index.html — Smart Fit landing page replica
- Fit Dance Class Photo (img/fitdance.webp)
- Smart Abs Class Photo (img/smart-abs.webp)