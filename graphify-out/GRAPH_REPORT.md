# Graph Report - pagina  (2026-10-17)

## Corpus Check
- Corpus is ~36,106 words - fits in a single context window. You may not need a graph.

## Summary
- 159 nodes · 282 edges · 14 communities (13 shown, 1 thin omitted)
- Extraction: 62% EXTRACTED · 38% INFERRED · 0% AMBIGUOUS · INFERRED: 106 edges (avg confidence: 0.83)
- Token cost: 0 input · 0 output

## Community Hubs (Navigation)
- Auditoria de diseno y contenido
- Producto, header y accesibilidad
- App Smart Fit Go (pantallas)
- Musculacion y fuerza
- Promo Dia de la Madre (celular)
- Banner promocional (escritorio)
- Planes y precios
- QR y descarga de la app
- Recepcion del gimnasio
- Sala de cardio
- Clase Smart Abs
- Smart Fit Coach
- Clase Fit Dance
- Banda de titulo (sedes)

## God Nodes (most connected - your core abstractions)
1. `index.html — Smart Fit landing page replica` - 16 edges
2. `PRODUCT.md — product definition` - 12 edges
3. `Critique 2026-10-17T23:01:19Z of index.html (dual-agent)` - 11 edges
4. `Pricing section planes (#planes)` - 10 edges
5. `img/hero-mobile.jpg (1080×1789 vertical poster)` - 10 edges
6. `Critique 2026-10-17T21:56:43Z of index.html (degraded single-context)` - 10 edges
7. `Exercise card (swipeable step in the workout flow)` - 9 edges
8. `Plan Black` - 8 edges
9. `Plan Fit` - 8 edges
10. `«Todos los planes incluyen» shared benefits block` - 8 edges

## Surprising Connections (you probably didn't know these)
- `Cable Resistance Training Station` --conceptually_related_to--> `Smart Cross class`  [INFERRED]
  img/smart-cross.webp → index.html
- `Effort and Determination as Brand Emotion` --rationale_for--> `Smart Cross class`  [INFERRED]
  img/smart-cross.webp → index.html
- `Female Athlete Performing Cable Pull` --conceptually_related_to--> `Smart Cross class`  [INFERRED]
  img/smart-cross.webp → index.html
- `Magic numbers repeated across unrelated rules` --conceptually_related_to--> `CSS-only hamburger menu`  [INFERRED]
  .impeccable/critique/2026-10-17T21-56-43Z__index-html.md → index.html
- `Shared «Todos los planes incluyen» block praised as a win` --rationale_for--> `«Todos los planes incluyen» shared benefits block`  [INFERRED]
  .impeccable/critique/2026-10-17T23-01-19Z__index-html.md → index.html

## Hyperedges (group relationships)
- **Plan comparison block (Black / Fit / Smart + shared inclusions + loyalty note)** — index_plan_black, index_plan_fit, index_plan_smart, index_todos_los_planes_incluyen, index_fidelidad_12_meses [INFERRED 0.85]
- **Mobile hero offer flow (poster, mobile source, first-month promo)** — index_hero_section, index_hero_poster, img_hero_mobile, index_promo_primer_mes [INFERRED 0.85]
- **CSS-only hamburger menu flow** — index_header_nav, index_menu_hamburguesa, readme_menu_hamburguesa, product_sin_js [INFERRED 0.85]
- **Guided workout tracking flow (ENTRENAMIENTO C)** — img_app_progress_counter, img_app_exercise_card, img_app_series_reps_controls, img_app_rest_timer, img_app_weight_selector, img_app_listo_toggle [INFERRED 0.85]
- **Smart Fit Go content browsing screen (filters + category grid + video library)** — img_app_smart_fit_go, img_app_todos_favoritos_tabs, img_app_category_grid, img_app_offline_video_library [EXTRACTED 1.00]
- **Escena de la sala de cardio (equipamiento, usuarios y ambiente)** — img_cardio, img_cardio_sala_de_cardio, img_cardio_fila_de_cintas, img_cardio_corredores, img_cardio_pantalla_mural, img_cardio_iluminacion_led_azul, img_cardio_piso_de_madera [EXTRACTED 1.00]
- **Smart Fit Coach Brand Lockup Composition** — img_coach_logo, img_coach_logo_mark, img_coach_coach_figure, img_coach_desk_video_setup [EXTRACTED 1.00]
- **Fit Dance Class Visual Composition** — img_fitdance, img_fitdance_group_dance_class, img_fitdance_studio_led_lighting, img_fitdance_synchronized_choreography [INFERRED 0.85]
- **Día de la Madre Promotional Campaign** — img_hero_desktop_precio_especial_dia_de_la_madre, img_hero_desktop_promo_pricing_offer, img_hero_desktop_plan_black_y_fit, img_hero_desktop_promo_validity_window, img_hero_desktop_cta_inscribete_ya, img_hero_desktop_target_audience_mothers [EXTRACTED 1.00]
- **Hero Banner Visual Composition** — img_hero_desktop_smart_fit_brand, img_hero_desktop_gym_interior_setting, img_hero_desktop_lifestyle_model_imagery, img_hero_desktop_hero_banner_layout [INFERRED 0.95]
- **Smart Fit Día de la Madre Acquisition Campaign** — img_hero_mobile_dia_de_la_madre_promotion, img_hero_mobile_plan_black, img_hero_mobile_plan_fit, img_hero_mobile_free_enrollment, img_hero_mobile_inscribite_ya_cta, img_hero_mobile_terms_disclaimer [INFERRED 0.85]
- **Smart Fit Membership Plan Tiers** — img_hero_mobile_smart_fit_brand, img_hero_mobile_plan_black, img_hero_mobile_plan_fit [INFERRED 0.85]
- **Equipamiento que compone la zona de musculación** — img_musculacion_maquinas_selectorizadas, img_musculacion_pila_de_pesas_150_lbs, img_musculacion_press_inclinado_con_barra [INFERRED 0.75]
- **Scan-to-Download App Acquisition Flow** — img_qrcode, img_qrcode_qr_symbol, img_qrcode_onelink_payload, img_qrcode_onelink_smart_link, img_qrcode_scan_to_download_cta [INFERRED 0.85]
- **QR Scan-Reliability Risk Cluster** — img_qrcode, img_qrcode_low_dpi_raster, img_qrcode_retina_scan_failure_risk [INFERRED 0.85]
- **Conjunto espacial recepción + pasillo + batería de cardio** — img_recepcion_mostrador_recepcion, img_recepcion_zona_cardio, img_recepcion_panel_divisorio, img_recepcion_pasillo_central, img_recepcion_planta_abierta [INFERRED 0.85]
- **Smart Abs Thumbnail: One Coherent Core-Training Scene** — img_smart_abs, img_smart_abs_class, img_smart_abs_crunch_pose, img_smart_abs_mat_floor_training, img_smart_abs_gym_environment [INFERRED 0.85]
- **Image Built to Sell the Outcome, Not the Facility** — img_smart_abs_aspirational_marketing, img_smart_abs_athletic_apparel, img_smart_abs_class [INFERRED 0.75]
- **Smart Cross Class Card Visual** — img_smart_cross, img_smart_cross_woman_athlete, img_smart_cross_cable_machine, img_smart_cross_gym_interior, index_smart_cross [INFERRED 0.85]

## Communities (14 total, 1 thin omitted)

### Community 0 - "Auditoria de diseno y contenido"
Cohesion: 0.14
Nodes (17): Audit health score 11/20, Deterministic scan false positives (synthetic hover merge), Critique 2026-10-17T21:56:43Z of index.html (degraded single-context), Magic numbers repeated across unrelated rules, P2: navigation labels do not match their destinations, Critique 2026-10-17T23:01:19Z of index.html (dual-agent), :where(...):focus-visible outline rule (currentColor), P1: href="#" CTAs smooth-scroll back to the top (+9 more)

### Community 1 - "Producto, header y accesibilidad"
Cohesion: 0.14
Nodes (17): P1: mobile menu unreachable by keyboard, P1: mobile menu stays open after choosing a destination, Sticky header navigation, CSS-reconstructed smartfit logotype, CSS-only hamburger menu, Saltar al contenido skip link, PRODUCT.md — product definition, Smart Fit brand commitments (#ffd100 / #0a0a0a, Poppins, CSS logotype) (+9 more)

### Community 2 - "App Smart Fit Go (pantallas)"
Cohesion: 0.16
Nodes (16): app.webp - Fitness app product screenshot (two overlapping phone mockups), Anotaciones (per-exercise notes and load logging), Training category grid (photo tiles with video counts), ENTRENAMIENTO C (guided workout session / routine), Exercise card (swipeable step in the workout flow), "cambiar" (swap exercise) control, Exercise demo video with play overlay, "LISTO?" completion toggle badge (+8 more)

### Community 3 - "Musculacion y fuerza"
Cohesion: 0.17
Nodes (14): Foto: Zona de musculación (Smart Fit), Máquinas selectorizadas de peso (weight stack), Pila de pesas marcada 150 lbs, Press inclinado con barra guiada, Zona de musculación, Smart Cross Class Photo (smart-cross.webp), Smart Fit Yellow-Black Brand Palette, Cable Resistance Training Station (+6 more)

### Community 4 - "Promo Dia de la Madre (celular)"
Cohesion: 0.28
Nodes (11): P1: no proposition or CTA above the fold on mobile, P1: value proposition is a JPEG, illegible on mobile, img/hero-mobile.jpg (1080×1789 vertical poster), Senior Woman Weight-Training Imagery, Free Enrollment Offer (Inscripción Gratis), 'Inscribite Ya' Call to Action, Plan Black Membership, Plan Fit Membership (+3 more)

### Community 5 - "Banner promocional (escritorio)"
Cohesion: 0.35
Nodes (10): img/hero-desktop.jpg (1920×850 campaign poster), Inscríbete Ya Call To Action, Gym Interior Background Setting, Lifestyle Model Imagery (Two Women with Towel and Bottle), Plan Black y Fit, 1er Mes a $10.000 + Inscripción Gratis, Promo Validity: 15 al 18 de Octubre, Smart Fit Brand Identity (+2 more)

### Community 6 - "Planes y precios"
Cohesion: 0.60
Nodes (10): P1: three plans indistinguishable (21 duplicate bullets), P1: pricing block misleads and contradicts itself, P2: plan architecture inverts the hierarchy, 12-month loyalty commitment (card__nota), Plan Black, Plan Fit, Plan Smart, Pricing section planes (#planes) (+2 more)

### Community 7 - "QR y descarga de la app"
Cohesion: 0.24
Nodes (9): img/qrcode.png (113×113 app QR), Missing Desktop Fallback URL on the Smart Link, Encoded Payload: http://onelink.to/nppfgn, Onelink.to Smart App-Download Short Link, QR Code Symbol (Version 2, 25×25, EC Level L, Mask 0), High-DPI Scan Failure Risk, Scan-to-Download Call to Action (App Install Funnel), App download QR code (+1 more)

### Community 8 - "Recepcion del gimnasio"
Cohesion: 0.42
Nodes (8): Recepción del gimnasio (vista general del acceso y zona de cardio), Mostrador de recepción, Paneles divisorios azules entre filas de máquinas, Pasillo central de circulación y supervisión, Pavimento continuo azul con la misma paleta corporativa, Muro de taquillas y casilleros de guardado, Techo registrable con luminarias suspendidas, Zona de cardio (filas de cintas de correr)

### Community 9 - "Sala de cardio"
Cohesion: 0.46
Nodes (8): Sala de cardio (cardio.webp), Ambiente urbano-industrial del gimnasio, Usuarios corriendo sobre las cintas, Fila de cintas de correr / maquinas de cardio, Iluminacion LED azul de techo, Pantalla / TV mural (contenido no legible), Suelo de tarima / madera, Sala de cardio (instalacion / cardio training area)

### Community 10 - "Clase Smart Abs"
Cohesion: 0.57
Nodes (6): Smart Abs Class Photo (img/smart-abs.webp), Brand-Neutral Athletic Apparel (black top, blue sneakers), Smart Abs (exclusive class), Abdominal Crunch Pose (hands behind head, knees bent), Gym Interior Background (curved wall, equipment racks), Mat-Based Floor Training Setup

### Community 11 - "Smart Fit Coach"
Cohesion: 0.47
Nodes (6): Coach Portrait (Yellow Polo, Headset), Desk Video-Call Setup (Phone on Tripod, Yellow Props), Smart Fit Coach Logo Lockup, Smart Fit Logo Mark (Yellow Droplet Glyph), Smart Fit Coach Online Coaching (Periodic Video Calls with Trainer/Nutritionist), Tiled Watermark Background

### Community 12 - "Clase Fit Dance"
Cohesion: 0.60
Nodes (4): Fit Dance Class Photo (img/fitdance.webp), Group Dance Fitness Class, Pink Studio with Ring LED Ceiling Lights, Mirrored One-Leg-Raised Dance Pose

## Ambiguous Edges - Review These
- `Smart Fit Coach Logo Lockup` → `Tiled Watermark Background`  [AMBIGUOUS]
  img/coach.jpg · relation: references

## Knowledge Gaps
- **16 isolated node(s):** `Saltar al contenido skip link`, `H1 «Encontrá la sede más cercana a vos»`, `«Viví la Experiencia Smart Fit» gallery`, `Fit Dance class`, `Smart Abs class` (+11 more)
  These have ≤1 connection - possible missing edges or undocumented components. (Counts symbols only; 18 node(s) total have ≤1 connection when file, concept and rationale nodes are included.)
- **1 thin communities (<3 nodes) omitted from report** — run `graphify query` to explore isolated nodes.

## Suggested Questions
_Questions this graph is uniquely positioned to answer:_

- **Why does `index.html — Smart Fit landing page replica` connect `Auditoria de diseno y contenido` to `Producto, header y accesibilidad`, `Musculacion y fuerza`, `Promo Dia de la Madre (celular)`, `Planes y precios`, `QR y descarga de la app`?**
  _High betweenness centrality (0.237) - this node is a cross-community bridge._
- **Are the 3 inferred relationships involving `index.html — Smart Fit landing page replica` (e.g. with `Placeholder href="#" CTA links` and `65ch reading measure on paragraphs`) actually correct?**
  _`index.html — Smart Fit landing page replica` has 3 INFERRED edges - model-reasoned connections that need verification._
- **What connects `Saltar al contenido skip link`, `H1 «Encontrá la sede más cercana a vos»`, `«Viví la Experiencia Smart Fit» gallery` to the rest of the system?**
  _16 weakly-connected nodes found - possible documentation gaps or missing edges._
- **Should `Auditoria de diseno y contenido` be split into smaller, more focused modules?**
  _Cohesion score 0.14285714285714285 - nodes in this community are weakly interconnected._
- **Why does `Hero promo banner (#inicio)` connect `Promo Dia de la Madre (celular)` to `Auditoria de diseno y contenido`, `Banner promocional (escritorio)`?**
  _High betweenness centrality (0.111) - this node is a cross-community bridge._
- **Are the 2 inferred relationships involving `PRODUCT.md — product definition` (e.g. with `Educational-use-only disclaimer` and `README.md — Smart Fit TP documentation`) actually correct?**
  _`PRODUCT.md — product definition` has 2 INFERRED edges - model-reasoned connections that need verification._

### Low-confidence Hints
_AMBIGUOUS edges — the extractor was unsure. Verify before acting on these._

- **What is the exact relationship between `Smart Fit Coach Logo Lockup` and `Tiled Watermark Background`?**
  _Edge tagged AMBIGUOUS (relation: references) - confidence is low._