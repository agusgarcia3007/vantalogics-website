# SEO / GEO log — vantalogics.com

Propiedad GSC: `sc-domain:vantalogics.com`. Deploy: push a `main` → GitHub Actions → Cloudflare (wrangler) → IndexNow.
Reglas de contenido vigentes: sin precios de Vantalogics, sin mencionar LearnBase, nunca recomendar competidores, EN espeja a ES.

---

## 2026-10-05 — Corrida 1 (línea de base)

### Métricas generales (GSC, datos hasta ~2026-10-04)

| Ventana | Clics | Impresiones | CTR | Posición |
|---|---|---|---|---|
| 90 días (07-07 → 10-05) | 6 | 183 | 3,3 % | 29,5 |
| Últimos 28 días (09-07 → 10-05) | 4 | ~85 | ~4,7 % | ~7 |

- La primera impresión es del 2026-08-13. El sitio tiene menos de 2 meses en el índice.
- Desde el 2026-09-22 (pivot a EdTech y redirects de los sectores retirados) la posición media pasó de 30–80 a 3–12: Google ya posiciona el sitio por el tema correcto, pero con volumen mínimo.
- Solo 16 queries visibles; el resto está anonimizado. Casi todas las visibles son de páginas retiradas (inmobiliarias, clínicas AR), que ya redirigen con 301.
- Países: USA desktop (48 imp, pos 31), Arabia Saudita (15, todas de la página AR retirada), Argentina (18 imp, 5 de los 6 clics), España, México, Colombia.
- Páginas con impresiones en posiciones buenas y 0 clics (28 d): `/soluciones/edtech-y-plataformas-educativas/busqueda-semantica/` (10 imp, pos 3,4), `/casos/academia-sied/` (8, pos 8,9), `/blog/` (7, pos 3), `/en/solutions/edtech-and-learning-platforms/assessment-generation/` (7, pos 8,1), `/plataformas-educativas/` (5, pos 4,6), `/plataformas-educativas/migracion/` (4, pos 7,2).
- Query con más impresiones: "cuánto cuesta automatizar procesos" → `/blog/cuanto-cuesta-automatizar-un-proceso-con-ia/` (15 imp, pos 45,5; último rastreo 2026-08-17).

### Indexación

- Sitemap `https://vantalogics.com/sitemap.xml`: 46 URLs, 0 errores, último download 2026-10-01.
- URL Inspection sobre 20 URLs clave: todas "Submitted and indexed" salvo `/en/privacy/` ("URL is unknown to Google", publicada el 2026-10-04). Rich results detectados: solo Breadcrumbs (FAQPage ya no da rich result a sitios no gubernamentales/salud; el schema queda para motores de IA).

### Auditoría técnica (crawl del sitio en producción)

- 46/46 URLs del sitemap con 200, canonical self, `index, follow`, hreflang es/en/x-default correcto. Árabe en noindex y fuera del sitemap.
- robots.txt permite GPTBot, OAI-SearchBot, ChatGPT-User, ClaudeBot, Claude-User, PerplexityBot, Google-Extended, Applebot-Extended. llms.txt generado en build y al día con plataformas, casos, soluciones y notas.
- Blog y plataformas: BlogPosting/Service + FAQPage + Speakable + `answer` como respuesta directa en las primeras líneas. Bien.
- Problemas encontrados:
  1. **Bing / motores de IA**: una búsqueda de "vantalogics" en un buscador que no es Google no devuelve el sitio. No había IndexNow ni señal a Bing (ChatGPT search y Copilot dependen de ese índice).
  2. **Organization**: `audienceType` tenía el eyebrow de la marca en vez de la audiencia real; sin `knowsAbout`; `logo` como string. Los casos declaraban un `Organization` creador sin `@id`, desconectado de la entidad.
  3. **Casos**: title genérico "Cliente — Caso de producto" y meta description de 80–107 caracteres sin datos. Son páginas que ya aparecen en posiciones 1–9 sin clics.
  4. Dos notas solo en ES (`agente-de-ia-para-whatsapp-que-carga-pedidos`, `n8n-make-o-agente-a-medida`) sin gemelo EN. No se tocan hoy: no tienen impresiones y son temas fuera del foco EdTech.
  5. **Conflicto con una regla del negocio**: `/blog/cuanto-cuesta-automatizar-un-proceso-con-ia/` (y su EN) publica rangos en USD. Es la página con más impresiones visibles. No se toca sin decisión del dueño (ver Pendientes).

### Cambios

| # | URL | Qué cambió | Por qué (dato) | Hipótesis | Métrica a mirar | Revisión |
|---|---|---|---|---|---|---|
| 1 | Todo el sitio | IndexNow: clave `public/cac0d560eacf83ba4cdfa6a63b810e9d.txt`, `scripts/indexnow.mjs` (envía todas las `<loc>` de `dist/sitemap.xml`) y un paso al final del deploy en CI (`continue-on-error`). | La marca no aparece en un buscador no-Google; no había ninguna señal a Bing. | En 1–3 semanas Bing indexa las 46 URLs y la marca aparece en Bing/ChatGPT search. | `site:vantalogics.com` en Bing; búsqueda de "vantalogics" vía web search; respuesta 200/202 del paso IndexNow en Actions. | 2026-10-19 |
| 2 | `/` y `/en/` | Organization: `@type` `["Organization","ProfessionalService"]`, `logo` como ImageObject, `audienceType` real (academias online, instituciones, empresas de educación), `knowsAbout` con los temas del sitio. | Entidad débil y con un dato erróneo; el sitio depende de ser reconocido como entidad para que lo citen. | Entidad más clara para Google (Knowledge Graph) y para LLMs; sin efecto visible en GSC a corto plazo. | Validación en Rich Results Test / schema.org validator; aparición de un panel o descripción de marca en búsquedas de "vantalogics". | 2026-10-19 |
| 3 | `/casos/*` y `/en/cases/*` (8 URLs) | Title `Cliente: qué es | Vantalogics` (p. ej. "Academia SIED: plataforma de educación médica continua | Vantalogics"); meta = resultado + estudiantes + qué construimos; `creator` enlazado a `#organization`. Nuevo campo `kind` en `src/data/cases.ts`. | 28 d: SIED 8 imp pos 8,9, Dr. La Rosa 4 imp pos 3,2, Apoyo Escolar RV 2 imp pos 1, Lu Apuntes 2 imp pos 5, todas con 0 clics. | Más CTR en búsquedas de marca de cliente y relevancia temática ("plataforma educativa", "academia online") para empujar al hub. | CTR e impresiones por URL de `/casos/` (28 d vs línea de base de arriba). | 2026-10-19 |

### Envíos
- Sitemap reenviado a GSC después del deploy.
- IndexNow enviado con las 46 URLs (desde CI).

### Pendientes / hipótesis para próximas corridas
- **Decisión del dueño**: la nota de costos de automatización publica rangos en USD, y la regla del 2026-09-23 es no publicar precios. Opciones: (a) dejarla como referencia de mercado, (b) sacar los números y orientarla a "qué mueve el costo". Hasta que haya decisión no se toca.
- Mirar la query "cuánto cuesta automatizar procesos" (pos 45). Si la nota se queda, conviene un refresh real (fecha `updated` + contenido) para que Google la vuelva a rastrear (último rastreo 2026-08-17).
- `/soluciones/` (índice) y `/soluciones/edtech-y-plataformas-educativas/` cubren casi lo mismo desde que el índice tiene una sola solución. Riesgo de canibalización: revisar cuando haya queries visibles para las dos.
- Traducir al EN las dos notas que solo están en ES si empiezan a recibir impresiones o si el dueño lo prioriza (regla EN = ES).
- Con más volumen, buscar queries en posición 4–20 para el hub `/plataformas-educativas/` y la guía de migración. Hoy no hay ninguna query visible para esas URLs.
- Autor/Person: las notas no tienen autor con nombre. Para E-E-A-T conviene un autor real con perfil (falta confirmar con el dueño quién firma y qué perfiles públicos usar).

---

## 2026-10-06 — Corrida 2

La MCP de GSC no conectó (timeout). Los datos salieron directo de la API de Search Console con la misma cuenta de servicio (`/root/.config/mcp-gsc/service_account.json`), así que no se perdió señal.

### Métricas generales (GSC, datos hasta 2026-10-04)

| Ventana | Clics | Impresiones | CTR | Posición |
|---|---|---|---|---|
| Últimos 7 d (09-29 → 10-05) | 0 | 22 | 0 % | 15,0 |
| 7 d anteriores (09-22 → 09-28) | 2 | 29 | 6,9 % | 7,8 |
| Últimos 28 d (09-08 → 10-05) | 4 | 77 | 5,2 % | 15,1 |
| 28 d anteriores (08-11 → 09-07) | 2 | 106 | 1,9 % | 39,9 |

- Volumen todavía mínimo: de 2 a 13 impresiones por día. Las variaciones semana a semana son ruido; la tendencia de 28 d sigue siendo buena (posición 39,9 → 15,1).
- Solo 5 queries visibles en 28 d. Dos son de la página inmobiliaria retirada (pos 81–95, ya redirige con 301) y una es "luapuntes" → `/en/cases/lu-apuntes/` (pos 8).
- Por página (28 d): `/en/` 22 imp, pos 5,1, 2 clics; `/` 8 imp, pos 3,2, 2 clics. El cluster de plataformas sigue en primera página sin clics: `/plataformas-educativas/` 5 imp, pos 4,6; `/plataformas-educativas/migracion/` 4 imp, pos 7,2; `/en/education-platforms/` 2 imp, pos 3,5.
- `/soluciones/real-estate-developers/` y `/soluciones/clinicas-y-consultorios/` siguen sumando impresiones, pero URL Inspection ya las da como "Page with redirect" → `/soluciones/`. Se van a ir solas.
- Países: USA 24 imp (pos 27), Argentina 8 (3 clics), Colombia 8, México 5 (pos 3,2), España 5.

### Indexación

- Sitemap: 46 URLs, 0 errores, último download 2026-10-05 12:33 (después del deploy de ayer). La API devuelve `indexed: 0`, que es un campo que Google ya no completa; no es un error.
- URL Inspection: `/en/privacy/` pasó de "unknown" a "Submitted and indexed" (rastreada el 2026-10-06). Home, `/en/`, hub de plataformas, EN de plataformas, caso SIED y las dos notas solo-ES están indexadas. Los casos todavía no se volvieron a rastrear desde el cambio de títulos (SIED: último rastreo 2026-09-16).

### Evaluación de cambios anteriores

- Los cambios 1–3 de la corrida 1 tienen 1 día. No hay nada que evaluar todavía: la revisión sigue en 2026-10-19.
- IndexNow: el archivo de la clave responde 200. No se pudo leer el log del paso en Actions (timeout de la API de logs). Se envió de nuevo a mano después del deploy de hoy (ver Envíos).
- Bing / motores de IA: "vantalogics" en un buscador no-Google sigue sin devolver el sitio (devuelve Vantage Logistics, Virage Logic, etc.). Era esperable con IndexNow de 1 día.

### Auditoría técnica (crawl de producción)

- 46/46 URLs con 200, canonical self, un solo H1, JSON-LD válido en todas, 0 links internos rotos ni redirigidos (55 destinos chequeados).
- Detalles menores, sin cambios: algunas descriptions pasan 160 caracteres (casos, 230–307) y unas pocas imágenes sin `alt` (2 en home, 2 en hubs de plataformas, 1 en casos con logo). No se tocan los casos hasta el 2026-10-19 para no pisar el cambio de títulos.

### GEO / SERP

- "desarrollo de plataformas educativas a medida": citados appmaster, cleveroad, dataart, innowise y PDFs académicos. Contenido genérico de agencias grandes, ninguno con casos reales en LatAm. Nosotros no aparecemos (el buscador usado no es Google).
- "cómo proteger los videos de mis cursos online para que no los descarguen": la SERP la dominan vendedores de DRM (vdocipher con 6 de 9 resultados, SendPulse, HeroSpark, Red Points). Nadie publica datos de una academia real ni dice qué no funciona. Es un hueco que podemos cubrir con evidencia propia.
- "migrar academia online de Hotmart a plataforma propia": resultados débiles (Workana, Capterra, comparadores). La guía de migración ya cubre la intención; hay que esperar indexación y autoridad.

### Cambios

| # | URL | Qué cambió | Por qué (dato) | Hipótesis | Métrica a mirar | Revisión |
|---|---|---|---|---|---|---|
| 4 | `/plataformas-educativas/proteccion-de-contenido/` + `/en/education-platforms/content-protection/` (nuevas) | Página del cluster de plataformas: respuesta directa arriba, tabla "qué frena / qué no / costo para el alumno", tres pruebas de auditoría con ventana de incógnito, video con enlaces que vencen, sesión única vs reproducción simultánea, PDFs con marca personal, por qué no marca en el video, cuándo DRM, qué no hacer. 6 FAQ. Todos los datos salen del repo de Apoyo Escolar RV (`docs/proteccion-contenido.md`, commits de ago–sep 2026) y del caso Lu Apuntes: TTL del enlace de 6 h a 30 min; 6 de cada 10 errores de carga eran enlaces vencidos; 1.248 alertas en 60 días con 7 + 21 falsos positivos; 23 de 2.239 PDFs cifrados; la marca en el video duró un día. Sin precios, sin LearnBase, sin recomendar competidores. | El hub ya rankea en pos 4,6 y toca el tema en un párrafo y una FAQ. La SERP del tema la dominan vendedores de DRM sin datos de casos reales. Es la objeción típica de una academia antes de dejar Hotmart/Tiendup. No hay dato de GSC propio (no tenemos página), así que es una hipótesis basada en la SERP. | Indexación en 1–2 semanas; impresiones para queries de protección de cursos, compartir cuenta y marca de agua en PDF; cita en motores de IA por los datos concretos. | Estado en URL Inspection; impresiones y queries de las 2 URLs nuevas; búsqueda con web search de "cómo proteger los videos de un curso online" y "evitar que compartan la cuenta curso online". | 2026-10-20 |
| 5 | `/plataformas-educativas/` y `/en/education-platforms/` | Una oración con link contextual al final de la sección "Protección de contenido" hacia la página nueva. Sin cambio de `updated` (no cambia el contenido del hub). | Darle a la página nueva el link interno más fuerte del cluster desde la página que ya rankea en primera página. | La página nueva se descubre y rastrea rápido; el hub queda como pilar del subtema. | Rastreo de la página nueva; posición del hub sin cambios (no debería moverse). | 2026-10-20 |

### Envíos
- Deploy por push a `main`.
- Sitemap reenviado a GSC y URL Inspection de las URLs nuevas.
- IndexNow a mano: `200 for 48 URLs` (confirma que la clave y el endpoint funcionan).
- Sitemap reenviado (48 URLs). URL Inspection de las dos URLs nuevas: "URL is unknown to Google" a minutos del deploy, como era de esperar. La API no permite pedir indexación de páginas comunes: queda en manos del sitemap y del link desde el hub.
- Validación con la MCP de GSC (mismo servidor, levantado a mano por stdio porque la sesión no la reconectó): Google bajó el sitemap a las 12:39, media hora después del deploy, con 48 URLs válidas y 0 errores. Las dos páginas nuevas pasaron a "Discovered - currently not indexed": ya están en la cola de rastreo. Hub ES/EN, home, `/en/` y caso SIED siguen indexados con Breadcrumbs válidos. Las métricas de 28 d coinciden con las de la API (4 clics, 77 impresiones, posición 15,1).
- El timeout de la MCP al iniciar la sesión era `uvx` resolviendo el paquete. Con el caché caliente arranca en ~3 s.

### Pendientes / hipótesis para próximas corridas
- Siguen abiertos los pendientes de la corrida 1: decisión del dueño sobre la nota de costos con rangos en USD, autor con nombre para E-E-A-T y las dos notas solo en ES.
- **Las dos notas solo-ES** (`agente-de-ia-para-whatsapp-que-carga-pedidos`, `n8n-make-o-agente-a-medida`) están indexadas y sin impresiones en 28 d. Son temas fuera del foco EdTech y violan la regla EN = ES. Opciones a decidir con el dueño: traducirlas o despublicarlas con 301 a `/blog/`. No se tocan sin esa decisión.
- Próximos huecos del cluster de plataformas con evidencia propia: cobro y acceso (Mercado Pago, transferencias vía Talo y acceso por permisos, en el repo de `luapuntes`) y certificados/evaluaciones. Solo hacerlos si la página de protección indexa y muestra impresiones.
- 2026-10-19: revisar CTR de casos, entidad y Bing (`site:vantalogics.com`).

---

## 2026-10-07 — Corrida 3

### Métricas generales (GSC, datos hasta 2026-10-05)

| Ventana | Clics | Impresiones | Posición |
|---|---|---|---|
| Últimos 28 d (09-10 → 10-07) por página | 3 | ~85 | — |
| Días 10-01 → 10-05 | 0 | 13 | 1,7–11,6 por día |

- Sin datos nuevos relevantes respecto de ayer: el último día con datos es el 10-05 y el 10-06 sale en 0. Volumen de 0 a 6 impresiones por día.
- Por página (28 d vs 28 d anteriores): `/en/` 20 imp, pos 11,6 → 5,2, 2 clics. `/` 7 imp, pos 3,6, 1 clic. El blog sigue en primera página sin clics: `/blog/` 6 imp, pos 3,3; `/en/blog/` 4 imp, pos 4,8. `/soluciones/.../busqueda-semantica/` 10 imp, pos 3,4, 0 clics.
- Las notas de automatización genérica (`por-que-fallan-los-agentes...`, `cuanto-cuesta-automatizar...`) pasaron de 15–16 imp a 0: Google ya no las muestra para esas queries desde el pivot. Las notas EdTech empiezan a sumar (RAG educativo 4 imp, pos 7,2; tutor o búsqueda 4 imp, pos 7,2; tutor por alumno 2 imp, pos 6,5).
- Query nueva: "how much does it cost to add ai tutoring to our university?" → `/en/blog/how-much-does-an-ai-tutor-cost-per-student/` (1 imp, pos 10). Una sola impresión: se anota, no se actúa.

### Indexación

- **Las dos páginas de protección de contenido ya están indexadas** ("Submitted and indexed"; ES rastreada el 10-07, EN el 10-06). Pasaron de "Discovered" a indexadas en ~1 día.
- `/casos/academia-dr-la-rosa/` se volvió a rastrear el 10-07 (ya con el título nuevo). SIED sigue con último rastreo del 09-16.
- Sitemap: 48 URLs, 0 errores. Reenviado hoy a las 12:03.

### Evaluación de cambios anteriores

- Cambios 1–5 con 1–2 días: sin evaluación todavía (revisiones 10-19 y 10-20).
- IndexNow en CI confirmado: el paso del deploy de hoy devolvió `IndexNow: 200 for 48 URLs`.
- Bing / motores de IA: "vantalogics plataformas educativas" en un buscador no-Google sigue sin devolver el sitio. "Cómo proteger los videos de mis cursos online" sigue dominada por vdocipher (6 de 9), SendPulse y Red Points; nuestra página todavía no aparece (tiene 1 día).

### Auditoría técnica

- Producción: home, `/en/`, blog ES/EN, casos y hub con 200, JSON-LD válido.
- **El logo de Apoyo Escolar RV era un SVG de 609 KB** (un PNG de 4096×1411 embebido en base64) que se cargaba en home, `/en/`, hubs de plataformas y páginas que listan casos. Tres de los cuatro logos de clientes venían de dominios externos, y dos de `cdn.uselearnbase.com`, lo que dejaba el nombre de LearnBase en el HTML de cada página con casos (regla: no mencionar LearnBase).
- Las `img` sin `alt` que marcó la corrida 2 son logos decorativos con el nombre del cliente al lado (`alt=""`): es lo correcto, no se cambian.

### Cambios

| # | URL | Qué cambió | Por qué (dato) | Hipótesis | Métrica a mirar | Revisión |
|---|---|---|---|---|---|---|
| 6 | Home, `/en/`, hubs de plataformas, casos, protección de contenido | Logos de clientes servidos desde `/clients/` en el propio dominio. Apoyo Escolar RV pasa de SVG de 609 KB a WebP de 610×210 de 27 KB. Ningún HTML del sitio referencia ya `uselearnbase`. | 609 KB de imagen en la home y en el hub que rankea en pos 4,6; dependencia de 3 hosts externos; nombre de LearnBase visible para crawlers y LLMs. | Menos peso y menos conexiones externas en las páginas clave; sin efecto directo en ranking a corto plazo, pero mejor LCP/peso en mobile. | Peso de la home; Core Web Vitals en GSC cuando haya datos de CrUX (hoy no hay volumen). | 2026-10-21 |
| 7 | `/blog/` y `/en/blog/` | Title "Notas — Vantalogics" → "Notas sobre IA en educación y agentes en producción — Vantalogics" (EN: "Notes on AI in education and agents in production — Vantalogics"). Meta con los cuatro temas reales (costo de tutor por alumno, evaluar antes de abrir, RAG sobre un curso, agentes en producción). H1 "Lo que aprendimos poniendo IA en productos educativos" e intro alineada al foco EdTech. Afecta también la descripción del RSS y el schema `Blog`. | `/blog/` 6 imp pos 3,3 y `/en/blog/` 4 imp pos 4,8, 0 clics en 28 d. El title no decía nada del contenido y la meta hablaba de "automatización con IA", que es el foco anterior al pivot (las notas de ese tema ya no reciben impresiones). | Más CTR del índice del blog cuando aparece en primera página y señal temática coherente con la entidad (IA para educación). | CTR e impresiones de `/blog/` y `/en/blog/` (28 d). | 2026-10-21 |

### Envíos
- Deploy por push a `main` (run 37618241954, ok). IndexNow desde CI: 200 para 48 URLs.
- Sitemap reenviado a GSC.

### Pendientes / hipótesis para próximas corridas
- Siguen abiertos: decisión del dueño sobre la nota de costos con rangos en USD, autor con nombre para E-E-A-T y las dos notas solo en ES. Dato nuevo para esa decisión: la nota de costos de automatización bajó de 15 imp (pos 45) a 0 en los últimos 28 d, igual que "por qué fallan los agentes"; el sitio ya no rankea para automatización genérica.
- `/soluciones/edtech-y-plataformas-educativas/busqueda-semantica/`: 10 imp, pos 3,4, 0 clics, pero las queries están anonimizadas. Con 10 impresiones, 0 clics en pos 3 no es concluyente. Si llega a ~30 imp sin clics, reescribir title/meta.
- Página de protección de contenido indexada: mirar impresiones y queries desde el 10-10. Si aparecen, encarar el siguiente hueco del cluster (cobro y acceso).
- No tocar casos (10-19), hub y protección (10-20) ni blog index (10-21) antes de su revisión.

---

## 2026-10-08 — Corrida 4

### Métricas generales (GSC, datos hasta 2026-10-06)

| Ventana | Clics | Impresiones | Posición |
|---|---|---|---|
| Últimos 28 d (09-10 → 10-08) por página | 4 | ~150 sumadas por URL | — |
| Día 10-06 | 1 | 3 | 7,0 |

- Volumen sigue en 0–6 impresiones por día. Entró el clic del 10-06 (`/en/`, que ya suma 3 clics en 28 d, pos 5,1).
- Solo 5 queries visibles. La única que crece es **"how much does it cost to add ai tutoring to our university?"** → `/en/blog/how-much-does-an-ai-tutor-cost-per-student/`: pasó de 1 a 3 imp (2 de ellas el 10-06), pos 9,7. Es una pregunta conversacional típica de un decisor de una institución.
- Países (28 d): USA desktop 24 imp pos 27,5; Colombia 7 (pos 5,3); Argentina 7 (2 clics); México 5 (pos 3,8); Brasil 4.
- `/ar/*` sigue sumando alguna impresión suelta (`/ar/`, `/ar/blog/...`): responde con `noindex, follow` y `/ar/solutions/ecommerce/` hace 301. Se van a caer solas; no hay nada que hacer.

### Indexación
- Protección de contenido ES/EN, blog ES/EN, hub de plataformas y las dos notas de costo de tutor: "Submitted and indexed", Breadcrumbs válidos.
- `/blog/` y `/en/blog/` no se volvieron a rastrear desde el cambio de title de ayer (último rastreo 10-03).
- SIED sigue con último rastreo 09-16.

### Evaluación de cambios anteriores
- Cambios 1–7 tienen entre 1 y 3 días: sin evaluación (revisiones 10-19, 10-20 y 10-21).
- IndexNow desde CI: `200 for 48 URLs` en el deploy de hoy.
- Bing / motores de IA: "vantalogics" en un buscador no-Google sigue sin devolver el sitio (Vantage Logistics, Vanteon, Virage Logic).

### GEO / SERP
- "how much does it cost to add AI tutoring to a university per student": la respuesta la arman ibl.ai (vendedor de plataforma self-hosted, con supuestos de 1.000 tokens de entrada + 1.500 de salida por sesión y Sonnet 4.6), openeducat (calculadora de ROI) y liveinthefuture. Todos dan una cifra. Nuestra nota no tenía ningún número, solo el método: por eso no compite para la intención "cuánto cuesta" ni es citable.

### Cambios

| # | URL | Qué cambió | Por qué (dato) | Hipótesis | Métrica a mirar | Revisión |
|---|---|---|---|---|---|---|
| 8 | `/blog/cuanto-cuesta-un-tutor-de-ia-por-alumno/` + `/en/blog/how-much-does-an-ai-tutor-cost-per-student/` | Nueva sección "Un ejemplo con números" con tabla de 4 arquitecturas (unidad entera + historial completo con modelo grande → recuperación acotada + historial resumido → ruteo 80/20 → todo en modelo chico): costo por mensaje, por alumno activo al mes y para 3.000 alumnos activos (US$ 9.984 → US$ 79 al mes; 126 veces de diferencia). Supuestos explícitos (40 mensajes/alumno/mes, tokens por mensaje) y precios públicos de la API de Anthropic verificados en claude.com/pricing el 2026-10-08 (Haiku 5.5 US$ 0,10/0,50; Sonnet 5.5 US$ 2/10 por MTok). Aclaración de que es costo de modelo, no de proyecto. `answer` con la cifra de referencia; FAQ nueva "¿Cuánto cuesta sumar un tutor de IA a una universidad?"; title "¿Cuánto cuesta un tutor de IA por alumno? Ejemplo con números"; meta con el rango; `updated: 2026-10-08`. Sin precios de Vantalogics. | Query "how much does it cost to add ai tutoring to our university?" 3 imp pos 9,7, creciendo; la página 5 imp pos 8,8 y 0 clics en 28 d. La SERP la ganan páginas con cifras y la nuestra no tenía ninguna. | La página pasa de pos ~10 a primera mitad de la página 1 para queries de costo de tutor IA (EN/ES) y empieza a ser citada por motores de IA por la tabla. | Posición e impresiones de las 2 URLs y de queries con "cost"/"cuesta" + "tutor"; CTR; aparición en web search para "AI tutor cost per student". | 2026-10-22 |

La versión árabe de la nota (`/ar/blog/...`) no se tocó: está en noindex.

### Envíos
- Deploy por push a `main` (run 37774307053, ok). IndexNow desde CI: 200 para 48 URLs.
- Sitemap reenviado a GSC (12:05).
- Verificado en producción: title nuevo y tabla en ES y EN, `dateModified` y `lastmod` 2026-10-08.

### Pendientes / hipótesis para próximas corridas
- Siguen abiertos: decisión del dueño sobre la nota de costos de automatización con rangos en USD, autor con nombre para E-E-A-T y las dos notas solo en ES.
- **Links internos hacia la nota de costo**: las páginas de solución (`/soluciones/edtech-y-plataformas-educativas/tutor-de-ia/`, 4 imp pos 9) no enlazan a ninguna nota del blog; `UseCasePage.astro` solo lista otros casos de uso. Sumar un bloque de "notas relacionadas" por caso de uso (campo nuevo en `src/data/use-cases.ts`) es el próximo cambio de enlazado si la nota de costo empieza a subir.
- Revisar cada 2–3 meses los precios de modelos citados en la nota de costo: si cambian, actualizar la tabla y `updated`.
- Protección de contenido indexada: mirar queries desde el 10-10.
- No tocar casos (10-19), hub y protección (10-20), blog index (10-21) ni la nota de costo de tutor (10-22) antes de su revisión.

---

## 2026-10-09 — Corrida 5

### Métricas generales (GSC, datos hasta 2026-10-08)

| Ventana | Clics | Impresiones | CTR | Posición |
|---|---|---|---|---|
| Últimos 28 d (09-11 → 10-09) | 4 | 82 | 4,9 % | 14,7 |
| 10-01 → 10-08 | 1 | 20 | 5 % | — |

- Volumen igual que ayer: de 1 a 3 impresiones por día. Entraron el 10-07 (3 imp, pos 2,3) y el 10-08 (1 imp, pos 10).
- Queries visibles en 28 d: las mismas 5. "how much does it cost to add ai tutoring to our university?" sigue en 3 imp, pos 9,7 (sin datos nuevos desde el cambio #8).
- **Primera impresión de la página de protección de contenido**: `/en/education-platforms/content-protection/` 1 imp, pos 10, entre el 10-01 y el 10-08. La ES todavía no tiene impresiones.
- 7 d vs 7 d anteriores por página: sin movimientos fuera del ruido (ninguna URL pasa de 4 impresiones por semana).
- Países (28 d): USA desktop 27 imp pos 24,7; Colombia 7 (pos 5,3); Argentina 7 (2 clics); México 5 (pos 3,8); Brasil 4.

### Indexación
- Protección de contenido ES (rastreada 10-07) y EN (10-06), hub y migración (09-30), nota de costo de tutor EN (10-06), Dr. La Rosa (10-07): "Submitted and indexed", Breadcrumbs válidos.
- SIED sigue con último rastreo 09-16 (todavía sin el título nuevo).
- `/en/solutions/accounting-firms/` figura "Submitted and indexed" con último rastreo 08-19, pero en producción responde 301 a `/en/solutions/`. Google todavía no lo volvió a rastrear; no hay nada que corregir. `/ar/solutions/ecommerce/` ya figura como excluida por noindex.

### Evaluación de cambios anteriores
- Cambios 1–8 tienen entre 1 y 4 días: sin evaluación (revisiones 10-19 a 10-22).
- **Bing (cambio #1)**: primera señal positiva. Una búsqueda `site:vantalogics.com` en DuckDuckGo (usa el índice de Bing) devolvió URLs del sitio: `/`, `/en/`, `/en/blog/`, `/en/solutions/`, la solución EdTech EN, `ai-tutor` y `assessment-generation` en EN, el caso Apoyo Escolar RV y una URL vieja de real estate (ya con 301). La búsqueda de marca "vantalogics" en web search todavía no devuelve el sitio.

### Error de proceso de esta corrida
- Arranqué con la copia local atrasada 4 commits (sin las corridas del 10-07 y del 10-08) y llegué a rehacer el cambio #8 en la nota de costo de tutor. Lo detecté al ir a pushear, descarté esos cambios y la nota queda como la dejó la corrida 4. **Antes de leer el log: `git fetch` y `git merge --ff-only origin/main`.**

### Cambios

| # | URL | Qué cambió | Por qué (dato) | Hipótesis | Métrica a mirar | Revisión |
|---|---|---|---|---|---|---|
| 9 | `/soluciones/edtech-y-plataformas-educativas/tutor-de-ia/`, `/busqueda-semantica/` y sus EN (`ai-tutor`, `semantic-search`); AR también, pero en noindex | Bloque "Seguí por acá" / "Keep reading" en `UseCasePage.astro` con las notas relacionadas de cada caso de uso (campo nuevo `reading` en `src/data/use-cases.ts`, con los slugs ES; el idioma se resuelve por `translationOf`). Tutor de IA → costo por alumno, evaluar antes de abrir, por qué falla el RAG. Búsqueda semántica → tutor o búsqueda, por qué falla el RAG. Corrección asistida y generación de evaluaciones quedan sin bloque: no hay notas que les correspondan. | Pendiente que dejó la corrida 4. Las páginas de caso de uso no enlazaban a ninguna nota: búsqueda semántica tiene 10 imp en pos 3,4 y tutor de IA 4 imp en pos 9, y la nota de costo actualizada el 10-08 (query de universidad en pos 9,7) solo recibía links desde el hub de plataformas y el blog. | Las notas se rastrean y se reevalúan antes, y Google y los LLMs ven el cluster tutor → costo → evaluación → RAG como una unidad temática. Se mezcla con el cambio #8 en la nota de costo: con 3 impresiones por semana no se puede separar el efecto de cada uno, y no vale la pena esperar para eso. | Último rastreo de las 5 notas enlazadas; impresiones y posición de la nota de costo y de las notas de evaluación y RAG; clics internos si alguna vez hay analytics. | 2026-10-22 |

### Cambio pedido por el dueño durante la corrida: fuera todos los precios

El dueño pidió sacar los precios ("SÁCALE ESOS PRECIOS"). Se resuelve así el pendiente abierto desde la corrida 1 y se revierte la parte en dólares del cambio #8.

| # | URL | Qué cambió | Por qué | Hipótesis | Métrica a mirar | Revisión |
|---|---|---|---|---|---|---|
| 10 | `/blog/cuanto-cuesta-un-tutor-de-ia-por-alumno/` + EN | Se sacaron todos los montos en dólares y los precios de la API de Anthropic. La tabla del ejemplo queda con los mismos supuestos en tokens y una columna de **costo relativo por alumno** (126×, 20×, 4,8×, 1×); el modelo grande se describe como "token unas 20 veces más caro que el chico". `answer`, FAQ de universidad, title ("Cómo calcularlo") y meta sin cifras de moneda. `updated: 2026-10-09`. | Decisión del dueño: el sitio no publica precios, tampoco de terceros ni estimaciones en dólares. | La nota pierde la cifra puntual que buscaba la query de universidad, pero conserva el método, los supuestos y la proporción de 126 veces, que también es citable. | Posición e impresiones de "how much does it cost to add ai tutoring to our university?" y de queries de costo de tutor. | 2026-10-22 |
| 11 | `/blog/cuanto-cuesta-automatizar-un-proceso-con-ia/` + EN + AR (noindex) | Fuera todos los rangos en USD (inversión, operación mensual, costo hora, ejemplo de repago). La tabla de tres cajones pasa a "qué es / qué define el costo / operación mensual" en términos cualitativos; el ejemplo de repago queda en horas (22 h/semana, 70 % automatizable ≈ 800 h/año). Se mantienen los porcentajes (30–50 % más barato con API y sandbox, 20–40 % de horas extra por guardrails, 15–25 % anual de mantenimiento, 60–80 % de casos resueltos, repago a 18 meses). Title "qué mueve el costo". `updated: 2026-10-09`. | Pendiente de la corrida 1 resuelto por el dueño. La nota ya no tenía impresiones (bajó de 15 imp en pos 45 a 0 desde el pivot), así que el riesgo de perder tráfico es nulo. | Sin efecto medible en tráfico; elimina el conflicto con la regla de no publicar precios. | Impresiones de la nota (esperado: siguen en ~0). | 2026-10-23 |
| 12 | `/blog/n8n-make-o-agente-a-medida/` | Fuera "USD 500 al mes" y "USD 20–500/mes" de Make/Zapier; queda "crece con cada operación". | Misma decisión. | Ninguna sobre tráfico. | — | — |

Queda una sola mención de montos en todo el sitio: la comparativa de comisiones de Hotmart en el pilar `/plataformas-educativas/` y su EN (9,9 % + USD 0,50 por venta; ejemplo de USD 12.480 por año). La memoria del proyecto dice que comparar lo que cobra la competencia está permitido, y el pilar está bloqueado hasta su revisión del 10-20, así que no se tocó. **Confirmar con el dueño si eso también sale.**

### Envíos
- Dos deploys por push a `main` (runs 37940474824 y el de `d0bfce7`, ambos ok). IndexNow desde CI: `200 for 48 URLs`.
- Verificado en producción: 0 montos en las notas de tutor, automatización (ES/EN) y n8n; bloque de notas relacionadas visible en el caso de uso tutor de IA.
- Sitemap reenviado a GSC (14:00).

### Cambio pedido por el dueño: fuera las notas de automatización genérica

El dueño mostró cómo describe a Vantalogics una herramienta de investigación de empresas: "AI automation agency building production-ready chatbots… WhatsApp and CRMs… transparent execution logs", con keywords ai automation, chatbot development, whatsapp bot, crm integration, erp automation, document processing. Ese texto coincide con la portada EN anterior al 2026-09-16 (commit `ed3f8c7`): la herramienta usa una foto vieja del sitio. El sitio en vivo estaba bien (title, meta, Organization, `knowsAbout` y llms.txt dicen IA para educación), pero seguían publicadas 4 notas sin una sola mención de educación y con ~30 menciones de WhatsApp, ERP y CRM. El dueño eligió despublicarlas con 301.

| # | URL | Qué cambió | Por qué (dato) | Hipótesis | Métrica a mirar | Revisión |
|---|---|---|---|---|---|---|
| 13 | `/blog/agente-de-ia-para-whatsapp-que-carga-pedidos/`, `/blog/n8n-make-o-agente-a-medida/` | Borradas. 301 a `/blog/`. | Solo en ES (violaban EN = ES), 0 impresiones en 28 d, temas del posicionamiento anterior. | Menos señales de "agencia de chatbots" para crawlers y LLMs. | Que Google y Bing pasen las URLs a "Page with redirect". | 2026-10-23 |
| 14 | `/blog/cuanto-cuesta-automatizar-un-proceso-con-ia/` + EN + AR | Borradas (anula los cambios #11). 301 a la nota de costo de tutor de IA en cada idioma. | 0 impresiones desde el pivot (antes 15 en pos 45); fuente de "erp automation" y "document processing". | Lo poco que quede de señal pasa a la nota de costo EdTech. | Ídem; impresiones de la nota de tutor. | 2026-10-23 |
| 15 | `/blog/por-que-fallan-los-agentes-de-ia-en-produccion/` + EN + AR | Borradas. 301 a la nota de evals en cada idioma (mismo cluster de confiabilidad). | 0 impresiones en 28 d; ejemplos de pedidos, ERP y CRM. | Ídem. | Ídem. | 2026-10-23 |
| 16 | `/blog/`, `/en/blog/`, `/ar/blog/`, páginas de solución, llms.txt | Title y meta del índice del blog sin "agentes en producción" (la nota ya no existe): "Notas sobre IA en educación: costos, evaluación y RAG". AR: meta, título e intro del índice sin "proyectos de automatización". Etiqueta de solución "Qué automatizamos primero" → "Qué construimos primero" (ES/EN/AR). llms.txt: "qué se construye primero". | El índice del blog citaba una nota borrada; los textos de "automatizar" refuerzan el posicionamiento viejo. Se toca el índice del blog antes de su revisión del 10-21 porque nombraba contenido que ya no existe. | Entidad coherente en todas las páginas. | CTR de `/blog/` (se mezcla con el cambio #7). | 2026-10-21 |

El blog queda con 5 notas por idioma, todas de educación o evaluación, y ES = EN = AR. Sitemap: 42 URLs.

Envíos: deploy `2e76804` ok, IndexNow desde CI con las 42 URLs del sitemap. Además se mandaron a IndexNow una sola vez las 77 URLs que redirigen según `worker/index.ts` (sectores retirados, real estate y las notas de hoy): `200`, para que Bing pase de la copia vieja al 301. Sitemap reenviado a GSC (14:38).

Lo que no se puede arreglar desde el repo: herramientas que usan una foto vieja del sitio (Common Crawl, cachés propios) y perfiles externos (LinkedIn, Instagram, directorios) que todavía digan "automatización". Esos los tiene que revisar el dueño.

### Pendientes / hipótesis para próximas corridas
- Siguen abiertos: autor con nombre para E-E-A-T. Las dos notas solo en ES ya no existen (cambio #13).
- Protección de contenido: ya tiene su primera impresión (EN, pos 10). Mirar queries desde el 10-10 y, si aparecen, encarar el siguiente hueco del cluster (cobro y acceso).
- Bing: confirmar la marca en web search y `site:` el 10-19.
- No tocar casos (10-19), hub y protección (10-20), blog index (10-21), nota de costo de tutor y bloques de notas relacionadas (10-22) antes de su revisión.

---

## 2026-10-12 — Corrida 6

### Métricas generales (GSC, datos hasta 2026-10-11)

| Ventana | Clics | Impresiones | CTR | Posición |
|---|---|---|---|---|
| Últimos 28 d (09-14 → 10-11) | 5 | 89 | 5,6 % | 12,3 |
| 28 d anteriores (08-17 → 09-13, suma diaria) | 2 | ~88 | ~2,3 % | ~45 |
| Últimos 7 d (10-05 → 10-11) | 2 | 21 | 9,5 % | ~5,6 |
| 7 d anteriores (09-28 → 10-04) | 0 | 22 | 0 % | ~15 |

- Mismo volumen que hace 28 d, pero con posición 45 → 12,3 y el doble de clics: Google ya ubica al sitio en el tema correcto. Los dos clics de la semana son de marca (`/` pos 1 y `/en/` pos 2,5).
- Queries visibles en 28 d: 6. La única que crece es **"how much does it cost to add ai tutoring to our university?"** → nota de costo EN: 3 → 5 imp, pos 9,7 → 9,0. La nota EN suma 7 imp en 28 d, pos 8,6 (4 de ellas en los últimos 7 d).
- Protección de contenido: ES 1 imp en pos 1, EN 2 imp en pos 5,5 (los primeros 5 días indexada). Queries anonimizadas.
- `/en/solutions/` 8 imp pos 4,4 y `/soluciones/.../busqueda-semantica/` 8 imp pos 3,2, ambas sin clics; todavía lejos del umbral de ~30 imp para reescribir metadata.
- Países (28 d): USA desktop 26 imp pos 18,9; Argentina 11 imp (3 clics); Colombia 8; Brasil 4; México 4. Clics sueltos desde Países Bajos y Sudáfrica (marca).

### Indexación
- Sitemap: 42 URLs, 0 errores, último download 10-09 14:38. Reenviado hoy 12:06.
- URL Inspection (20 URLs): todas "Submitted and indexed". **Lo importante: Google no volvió a rastrear las páginas que cambiamos.** Nota de costo ES último rastreo 09-29 y EN 10-06, o sea que todavía indexa la versión anterior a los cambios #8 y #10; páginas de caso de uso tutor (09-26) y búsqueda semántica (09-22), sin el bloque de notas del cambio #9; blog index 10-03; SIED 09-16. La home es la URL con el rastreo más reciente (10-11).
- Las notas despublicadas el 10-09 (`cuanto-cuesta-automatizar...` último rastreo 08-17, `n8n-make...` 09-29) y `/en/blog/how-much-does-an-ai-agent-for-a-real-estate-developer-cost/` (08-18) siguen "indexed" porque Google no las volvió a pedir. Las tres responden 301 al destino correcto.

### Evaluación de cambios anteriores
- Cambios 1–16 tienen entre 3 y 7 días. Nada llega a su fecha de revisión (10-19 a 10-23).
- Cambio #8/#10 (nota de costo): la query de universidad sube de impresiones, pero Google todavía no rastreó la versión nueva, así que el aumento no se le puede atribuir.
- Bing / IA (#1): la búsqueda de marca "vantalogics" en web search sigue sin devolver el sitio (Racelogic, Vantage Logistics, Vanteon). IndexNow desde CI: `200 for 42 URLs` hoy.

### Auditoría técnica (crawl de producción)
- 42/42 URLs del sitemap con 200, canonical self, un H1, JSON-LD presente. robots.txt con los crawlers de IA permitidos, llms.txt al día. Redirects de las notas y sectores retirados con 301 al destino correcto.
- **Hueco de enlazado**: la home, que es la página que Google rastrea más seguido, no enlazaba a ninguna nota del blog ni a protección de contenido. Las notas solo se alcanzaban vía `/blog/` (sin rastrear desde el 10-03) y protección solo desde el hub (sin rastrear desde el 09-30).
- **Restos del posicionamiento anterior**: el saludo del agente de chat decía "Contame qué proceso te está comiendo el mes y vemos si tiene sentido automatizarlo" (ES/EN/AR). Se renderiza del lado del cliente, así que no lo ven los crawlers, pero sí cada visitante que abre el chat. Además quedan strings sin uso en el diccionario (`blog.ctaBody`, "qué conviene automatizar primero") que no se renderizan en ningún lado; no se tocaron.

### GEO / SERP
- "how much does it cost to add AI tutoring to a university": la siguen armando ibl.ai (3 notas de costo para universidades: per-seat vs usage, "cost math CFOs love"), quadc.io y liveinthefuture. Todas con montos. Nosotros no publicamos montos (decisión del dueño); la carta que nos queda es la proporción de 126× y el método.
- "cómo cobrar cursos online con Mercado Pago y dar acceso automático": la SERP es débil (ayuda de Tiendanube y páginas programáticas de openeducat). Hueco real para el cluster de plataformas, con evidencia propia (Lu Apuntes, Apoyo Escolar RV). El hub ya lo cubre en dos subsecciones, así que una página dedicada se decide después de la revisión del hub (10-20) para no canibalizarlo.

### Cambios

| # | URL | Qué cambió | Por qué (dato) | Hipótesis | Métrica a mirar | Revisión |
|---|---|---|---|---|---|---|
| 17 | `/` y `/en/` (también `/ar/`, en noindex) | Sección "Notas para decidir antes de construir" antes del footer, con las 4 notas actualizadas más recientemente (costo de tutor, evaluar antes de abrir, tutor o búsqueda, RAG) y link a todas las notas. Reusa `PostCard` y los estilos de `.posts`. | La home es la URL con el rastreo más reciente (10-11) y no enlazaba a ninguna nota. La nota de costo tiene la única query que crece (5 imp, pos 9) y Google no la volvió a rastrear desde el 09-29 (ES) y el 10-06 (EN), antes de los cambios #8 y #10. | Google rastrea las notas en los próximos días (en particular la de costo con la versión nueva) y les pasa más autoridad interna. Se mezcla con el cambio #9; no hay volumen para separar los efectos. | Último rastreo de las 4 notas en URL Inspection (esperado: antes del 10-19); impresiones y posición de la nota de costo y de la query de universidad. | 2026-10-19 |
| 18 | Footer de todo el sitio (ES/EN) | Link "Proteger tus cursos" / "Protect your courses" a la página de protección de contenido, en la columna Estudio. AR no tiene páginas de plataformas. | La página tiene sus primeras impresiones (ES pos 1, EN pos 5,5) y solo la enlazaba el hub, que Google no rastrea desde el 09-30. | Más señal interna para la página nueva desde las 42 URLs. | Impresiones y queries de las 2 URLs de protección. | 2026-10-20 |
| 19 | Agente de chat (todas las páginas, ES/EN/AR) | Saludo nuevo: "Contame qué querés construir para tu plataforma o academia y vemos por dónde conviene empezar". | Era el último texto visible con el posicionamiento de automatización de procesos (ver corrida 5, cambio #16). | Coherencia de marca para quien abre el chat; sin efecto en buscadores (render del cliente). | — | — |

### Envíos
- Deploy por push a `main` (commit `592341f`, run 38246838758, ok). IndexNow desde CI: `200 for 42 URLs`.
- Verificado en producción: `id="notas"` en `/` y `/en/`, link a protección en el footer de una nota del blog.
- Sitemap reenviado a GSC (12:06).

### Pendientes / hipótesis para próximas corridas
- **10-19**: revisar casos (#3), entidad (#2), Bing (#1) y si Google rastreó las notas desde la home (#17). Si la nota de costo se rastreó, ver si la query de universidad sube de la pos 9.
- **10-20**: hub y protección (#4, #5, #18). Si la protección sigue sumando impresiones, decidir la página de cobro y acceso (Mercado Pago, PayPal, Talo, permisos) sabiendo que el hub ya cubre el tema en dos subsecciones: la página nueva tiene que ir más hondo (webhooks, pagos repetidos, transferencias que se acreditan solas) y el hub tiene que quedar como resumen con link.
- Para el dueño: Bing sigue sin devolver la marca. Conviene verificar el sitio en Bing Webmaster Tools (se puede importar desde GSC) para ver cobertura y errores; IndexNow solo no da visibilidad. También sumar a `sameAs` los perfiles reales que existan (LinkedIn de la empresa, perfil del fundador): hoy solo están GitHub e Instagram.
- Siguen abiertos: autor con nombre para E-E-A-T y la confirmación del dueño sobre los montos de comisión de Hotmart en el pilar.
- No tocar casos (10-19), hub y protección (10-20), blog index (10-21), nota de costo y bloques de notas relacionadas (10-22) antes de su revisión.

### Evolución desde el inicio del log

| Corrida | Ventana 28 d | Clics | Impresiones | Posición |
|---|---|---|---|---|
| 1 (10-05) | 09-07 → 10-05 | 4 | ~85 | ~7 (90 d: 29,5) |
| 2 (10-06) | 09-08 → 10-05 | 4 | 77 | 15,1 |
| 5 (10-09) | 09-11 → 10-08 | 4 | 82 | 14,7 |
| 6 (10-12) | 09-14 → 10-11 | 5 | 89 | 12,3 |

---

## 2026-10-13 — Corrida 7

### Métricas generales (GSC, datos hasta 2026-10-12)

| Ventana | Clics | Impresiones | CTR | Posición |
|---|---|---|---|---|
| Últimos 28 d (09-15 → 10-12) | 5 | 90 | 5,6 % | 12,2 |
| Últimos 7 d (10-06 → 10-12) | 2 | 20 | 10 % | ~5,8 |
| 7 d anteriores (09-29 → 10-05) | 0 | 24 | 0 % | ~15 |

- Sin cambios fuera del ruido respecto de ayer: entró un solo día nuevo (10-12, 1 impresión en pos 6).
- Queries visibles en 28 d: las mismas 6. "how much does it cost to add ai tutoring to our university?" sigue en 5 imp, pos 9. Las impresiones de la semana en la nota de costo EN vienen de Rusia, Brasil y Alemania, todas desktop.
- Por página (7 d): `/en/` 5 imp pos 3,2 (1 clic), nota de costo EN 4 imp pos 8,8, `/en/blog/` 3 imp, `/en/solutions/` 3 imp pos 4,3, RAG EN 2 imp pos 3, protección EN 2 imp pos 5,5 y ES 1 imp pos 1.

### Indexación
- URL Inspection (20 URLs): todas "Submitted and indexed", Breadcrumbs válidos. **Google sigue sin volver a rastrear lo que cambiamos**: nota de costo ES 09-29 y EN 10-06, notas de evaluación, tutor o búsqueda y RAG 09-16, `/blog/` y `/en/blog/` 10-03, `/en/` 09-30, SIED 09-16, caso de uso tutor 09-26 y búsqueda semántica 09-22. La home (10-11) se rastreó antes del cambio #17 (10-12).
- Causa probable que sí podemos corregir: **22 de las 42 URLs del sitemap no tenían `<lastmod>`**, justo las que más cambiamos (home ES/EN, índices del blog y de soluciones, 8 casos, solución EdTech y sus 8 casos de uso). Google no tenía forma de saber que esas páginas cambiaron.

### Evaluación de cambios anteriores
- Cambios 1–19 con 1–8 días: ninguno llega a su fecha de revisión (10-19 a 10-23). Sin rastreo de las páginas cambiadas no hay nada que atribuir.
- Bing / IA (#1): "vantalogics" en web search sigue sin devolver el sitio (Racelogic, Vantage Logistics, Vanteon). IndexNow desde CI: `200 for 42 URLs`.

### GEO / SERP
- "how much does it cost to add AI tutoring to a university per student": igual que ayer (ibl.ai con 3 notas, quadc.io, liveinthefuture, getmonetizely). Todas con montos.
- "cómo evitar que compartan la cuenta de un curso online": cside, vdocipher, learnybox y rupt.dev (vendedores de anti-sharing, en inglés o traducidos). Ninguno con datos de una academia real. Nuestra página de protección cubre el tema (sesión única, reproducción simultánea, 1.248 alertas en 60 días) pero todavía no aparece; tiene 7 días.

### Cambios

| # | URL | Qué cambió | Por qué (dato) | Hipótesis | Métrica a mirar | Revisión |
|---|---|---|---|---|---|---|
| 20 | `sitemap.xml` (42 URLs) y `/casos/*` + `/en/cases/*` | `<lastmod>` en todas las URLs con la fecha real del último cambio de contenido: home = máx(2026-10-12, nota más reciente del idioma); índice del blog = máx(2026-10-09, nota más reciente); casos 2026-10-05; solución EdTech e índice de soluciones 2026-10-09; casos de uso tutor y búsqueda semántica 2026-10-09, corrección asistida y generación de evaluaciones 2026-08-16 (fechas sacadas de `git blame`). Campo `updated` nuevo en `src/data/{cases,solutions,use-cases}.ts` y constantes `HOME_UPDATED` / `BLOG_INDEX_UPDATED` en `src/site.ts`. Los casos publican `dateModified` en su `CreativeWork`. **Cada vez que se cambie el contenido de una de esas páginas hay que actualizar su fecha**, si no el `lastmod` deja de ser confiable y Google lo ignora. | 22/42 URLs sin `lastmod`; las páginas cambiadas entre el 10-05 y el 10-12 siguen con rastreos del 09-16 al 10-06. | Google usa `lastmod` cuando es consistente: rastrea home, `/en/`, índices, casos y casos de uso en los próximos 3–7 días, y con eso entran en el índice los cambios #3, #7, #9, #16 y #17. | `last_crawled` en URL Inspection de `/en/`, `/blog/`, SIED, caso de uso tutor y nota de costo ES (esperado: posterior al 10-13 antes del 10-19). | 2026-10-19 |

### Envíos
- Deploy por push a `main` (commit `50362b1`, run 38394514320, ok). IndexNow desde CI: `200 for 42 URLs`.
- Verificado en producción: 42 `<lastmod>` en el sitemap, `dateModified` en el caso SIED, 200 en las URLs clave, 301 en la nota despublicada.
- Sitemap reenviado a GSC (12:04).

### Pendientes / hipótesis para próximas corridas
- **10-19**: además de lo ya agendado (casos #3, entidad #2, Bing #1, notas desde la home #17), mirar si el `lastmod` (#20) destrabó el rastreo. Si las páginas siguen sin rastrearse, el cuello es la demanda de rastreo de un dominio nuevo con poco volumen, y la palanca pasa a ser externa (links y menciones), no técnica.
- **10-20**: hub y protección (#4, #5, #18) y decisión sobre la página de cobro y acceso.
- Para el dueño: verificar el sitio en Bing Webmaster Tools (importando desde GSC) y sumar a `sameAs` los perfiles reales (LinkedIn de la empresa, perfil del fundador). La marca sigue sin aparecer en Bing a 8 días de IndexNow. Siguen abiertos el autor con nombre para E-E-A-T y los montos de comisión de Hotmart en el pilar.
- No tocar casos (10-19), hub y protección (10-20), blog index (10-21), nota de costo y bloques de notas relacionadas (10-22) antes de su revisión.

### Evolución desde el inicio del log

| Corrida | Ventana 28 d | Clics | Impresiones | Posición |
|---|---|---|---|---|
| 1 (10-05) | 09-07 → 10-05 | 4 | ~85 | ~7 (90 d: 29,5) |
| 2 (10-06) | 09-08 → 10-05 | 4 | 77 | 15,1 |
| 5 (10-09) | 09-11 → 10-08 | 4 | 82 | 14,7 |
| 6 (10-12) | 09-14 → 10-11 | 5 | 89 | 12,3 |
| 7 (10-13) | 09-15 → 10-12 | 5 | 90 | 12,2 |

---

## 2026-10-14 — Corrida 8

### Métricas generales (GSC, datos hasta 2026-10-13)

| Ventana | Clics | Impresiones | CTR | Posición |
|---|---|---|---|---|
| Últimos 28 d (09-16 → 10-13) | 5 | 93 | 5,4 % | 12,1 |
| Últimos 7 d (10-07 → 10-13) | 2 | 24 | 8,3 % | ~5,7 |
| 7 d anteriores (09-30 → 10-06) | 1 | 21 | 4,8 % | ~15,8 |

- El 10-13 es el mejor día desde el pivot: 7 impresiones, 1 clic (marca, `/` en pos 1). Dr. La Rosa sumó 5 impresiones ese día (ES 3 en pos 8,3, EN 2 en pos 4), `/soluciones/` 1 en pos 1, protección ES 1 en pos 1.
- Queries visibles en 28 d: 6, las mismas. "how much does it cost to add ai tutoring to our university?" sigue en 5 imp, pos 9; no hay impresiones nuevas desde el 10-11.
- Casos de uso de evaluación, sin clics y sin links desde ninguna nota: generación de evaluaciones EN 6 imp pos 8,8 y ES 5 imp pos 6,8; corrección asistida EN 5 imp pos 6. Sumados, son el grupo de casos de uso con más impresiones después de búsqueda semántica (8 imp, pos 3,2).

### Indexación
- URL Inspection (20 URLs): todas "Submitted and indexed", Breadcrumbs válidos. **El `lastmod` del 10-13 (#20) todavía no destrabó el rastreo**: Google bajó el sitemap el 10-13 a las 12:04, pero las páginas cambiadas siguen con los rastreos de antes (home 10-11, `/en/` 09-30, `/blog/` 10-03, nota de costo ES 09-29 y EN 10-06, SIED 09-16, casos de uso tutor 09-26 y búsqueda 09-22). La única URL rastreada después es `/en/solutions/` (10-14). Es pronto: el plazo que se fijó para ver el efecto es el 10-19.
- Sitemap: 42 URLs, 0 errores. Las notas despublicadas el 10-09 siguen "indexed" con rastreos de agosto y septiembre; responden 301.

### Evaluación de cambios anteriores
- Cambios 1–20 con 1–9 días: ninguno llega a su fecha de revisión (10-19 a 10-23).
- **Bing (#1): primera vez que la marca devuelve el sitio.** La búsqueda "vantalogics" en DuckDuckGo (índice de Bing) devuelve `vantalogics.com`, `/en/`, `/en/blog/`, `/en/solutions/` y la solución EdTech EN. El web search de la sesión (otro índice) sigue sin devolverlo (Racelogic, Vantage Logistics, Vanteon). IndexNow desde CI: `200 for 42 URLs`.

### Auditoría técnica (crawl de producción)
- 42/42 URLs del sitemap con 200, canonical self, un H1, JSON-LD presente. robots.txt con los crawlers de IA permitidos y llms.txt con 200.
- **Hueco de enlazado**: las 5 notas tenían **0 links dentro del contenido** y ninguna enlazaba a la página de caso de uso que corresponde a lo que explica. Solo enlazaban a la solución EdTech en general (en la línea de metadatos). Las páginas de servicio recibían links solo desde el índice de soluciones, la solución EdTech y el hub. El cambio #9 había hecho solo la mitad del camino (caso de uso → nota).
- **Último resto del posicionamiento anterior en el blog**: la nota de evals (`/blog/evals-para-agentes-de-ia/` + EN + AR) tenía 0 menciones de educación y todos sus ejemplos eran de pedidos, clientes y facturación ("¿me llegó el pedido de las cajas?", "estado de pedido", "pedido de descuento fuera de política"). Es el mismo problema que llevó a despublicar 4 notas el 10-09, pero esta sí recibe tráfico (2 imp pos 4 en 28 d) y es destino del 301 de "por qué fallan los agentes", así que se reorienta en vez de borrarla.
- **EN ≠ ES**: la versión EN de la nota de evals no tenía la sección "El juez, cuando hace falta" que sí tiene la ES (calibrar el juez contra juicio humano). La AR tampoco.

### GEO / SERP
- "generar preguntas de evaluación con IA a partir del material del curso": educaciontrespuntocero, smallpdf, memberpress, guías de universidades (UV, UChile, UCA). Listas de herramientas y tutoriales de prompts; nadie habla de objetivos de aprendizaje, distractores sacados de errores reales ni calibración por estadística de ítem, que es lo que cubre nuestra página de generación de evaluaciones.
- "AI assisted grading with rubrics": papers (arXiv, ASEE), UZH, Gradescope y 8allocate. Coinciden con nuestra página de corrección asistida (rúbrica explícita, borrador con evidencia, docente que firma); a ninguno lo publica un estudio que construye el sistema.

### Cambios

| # | URL | Qué cambió | Por qué (dato) | Hipótesis | Métrica a mirar | Revisión |
|---|---|---|---|---|---|---|
| 21 | Las 5 notas × ES/EN/AR (15 URLs, 10 indexables) | Bloque "Dónde lo construimos" / "Where we build this" antes del autor, con las páginas de caso de uso que corresponden a la nota (campo nuevo `useCases` en el frontmatter, se valida en build). Costo y evaluar tutor → tutor de IA; tutor o búsqueda y RAG → búsqueda semántica + tutor; evals → corrección asistida + tutor. El `BlogPosting` suma `mentions` con el `@id` del `Service` de cada caso de uso. No cambia el texto de las notas, así que su `updated` no se toca (salvo evals, ver #22). | Las notas rankean en pos 2–9 (evaluar tutor 4 imp pos 2, RAG EN 2 imp pos 3, nota de costo EN 7 imp pos 8,6) y no pasaban ningún link a las páginas de servicio, que tienen impresiones en pos 3–9 sin clics. Era la mitad que faltaba del cambio #9. | Cluster nota ↔ caso de uso cerrado en los dos sentidos: Google y los LLMs asocian cada nota con el servicio que la respalda, y los casos de uso ganan autoridad interna. Efecto visible recién cuando Google rastree las notas (hoy: rastreos del 09-16 al 10-06). | Último rastreo de las notas y de los casos de uso tutor, búsqueda y corrección asistida; impresiones y posición de esos 3 casos de uso (28 d). | 2026-10-28 |
| 22 | `/blog/evals-para-agentes-de-ia/` + `/en/blog/evals-for-ai-agents/` (+ AR, noindex) | Reorientada a educación sin cambiar estructura, cifras ni FAQ: ejemplos de alumnos, tutor y docente en lugar de pedidos y clientes ("derivar al docente" en vez de "escalar a una persona", casos ambiguos de alumnos inscriptos en varios cursos, casos hostiles de alumnos que piden la respuesta de la evaluación). Title "Evals para agentes de IA en educación…" (la URL no cambia). Dos links en el contenido: a "cómo evaluar un tutor antes de abrirlo" (los 5 tipos de caso) y a corrección asistida (el juez calibrado contra el docente es el mismo problema). EN y AR suman la sección del juez que solo tenía la ES. `industry: edtech`, `updated: 2026-10-14`. | 0 menciones de educación y 6 de "pedido" en una nota que aparece en pos 4 y es destino de un 301; EN sin una sección de la ES. | Entidad coherente en todo el blog (las 5 notas pasan a hablar de educación) y la nota pasa a competir por "evals para IA en educación" en vez de "evals para agentes" genérico. Riesgo bajo: tenía 2 impresiones en 28 d. | Impresiones, queries y posición de la nota ES/EN; clics internos a corrección asistida si alguna vez hay analytics. | 2026-10-28 |
| 23 | `/soluciones/edtech-y-plataformas-educativas/correccion-asistida/` + EN (`assisted-grading`) + AR | Bloque "Seguí por acá" con la nota de evals (campo `reading`); `updated: 2026-10-14`. | Corrección asistida EN 5 imp pos 6, sin links desde notas; la nota de evals ahora explica la calibración del corrector. | Ídem #21. | Ídem #21. | 2026-10-28 |
| 24 | `/` y `/en/` (también `/ar/`) | La sección de notas de la home muestra las 5 notas en lugar de las 4 más recientes (la primera, destacada, para que la grilla cierre). `HOME_UPDATED = 2026-10-14`. | Con la nota de evals actualizada hoy, la home iba a dejar de enlazar a la de RAG (ES 4 imp pos 7,2, EN 2 imp pos 3), en medio de la prueba del cambio #17. El blog tiene solo 5 notas. | Ninguna nota pierde el link desde la página más rastreada. | Ídem #17. | 2026-10-19 |

Generación de evaluaciones queda sin bloque de notas: ninguna nota le corresponde y escribir una ahora canibalizaría la propia página de caso de uso.

### Envíos
- Deploy por push a `main` (commit `8372f07`, run 38561517912, ok). IndexNow desde CI: `200 for 42 URLs`.
- Verificado en producción: bloque "Dónde lo construimos" en las notas de evals y de costo, bloque de notas en corrección asistida, 5 notas en `/` y `/en/`, 8 URLs con `lastmod` 2026-10-14 en el sitemap, 0 links rotos en la nota de evals. `astro check` sin errores.
- Sitemap reenviado a GSC (12:09).

### Pendientes / hipótesis para próximas corridas
- **10-19**: casos (#3), entidad (#2), Bing (#1, hoy con primera señal en el buscador que usa su índice), notas desde la home (#17, #24) y si el `lastmod` (#20) destrabó el rastreo. Si para el 10-19 Google sigue sin rastrear las páginas cambiadas, el cuello es la demanda de rastreo de un dominio nuevo y la palanca es externa: links y menciones, perfiles con `sameAs`, Bing Webmaster Tools.
- **10-20**: hub y protección (#4, #5, #18) y decisión sobre la página de cobro y acceso.
- **Regla nueva para notas futuras**: toda nota declara `useCases` (el build falla si el slug no existe) y, si corresponde, el caso de uso la suma en `reading`.
- Para el dueño, siguen abiertos: Bing Webmaster Tools, `sameAs` con perfiles reales, autor con nombre para E-E-A-T y los montos de comisión de Hotmart en el pilar.
- No tocar casos (10-19), hub y protección (10-20), blog index (10-21), nota de costo y bloques de notas relacionadas (10-22) ni las notas y casos de uso de hoy (10-28) antes de su revisión.

### Evolución desde el inicio del log

| Corrida | Ventana 28 d | Clics | Impresiones | Posición |
|---|---|---|---|---|
| 1 (10-05) | 09-07 → 10-05 | 4 | ~85 | ~7 (90 d: 29,5) |
| 2 (10-06) | 09-08 → 10-05 | 4 | 77 | 15,1 |
| 5 (10-09) | 09-11 → 10-08 | 4 | 82 | 14,7 |
| 6 (10-12) | 09-14 → 10-11 | 5 | 89 | 12,3 |
| 7 (10-13) | 09-15 → 10-12 | 5 | 90 | 12,2 |
| 8 (10-14) | 09-16 → 10-13 | 5 | 93 | 12,1 |

---

## 2026-10-15 — Corrida 9

### Métricas generales (GSC, datos hasta 2026-10-14)

| Ventana | Clics | Impresiones | CTR | Posición |
|---|---|---|---|---|
| Últimos 28 d (09-17 → 10-14) | 5 | 90 | 5,6 % | 12,3 |
| Últimos 7 d (10-08 → 10-14) | 2 | 23 | 8,7 % | 5,8 |
| 7 d anteriores (10-01 → 10-07) | 1 | 19 | 5,3 % | 14,7 |

- Entró un solo día nuevo (10-14: 2 imp, pos 2). Los últimos tres días suman impresiones en páginas del cluster que antes no aparecían juntas: migración EN 3 imp (pos 6–8), Dr. La Rosa ES/EN 5, `/en/blog/` 2 (pos 4), búsqueda semántica EN 1 (pos 2).
- Queries visibles en 28 d: las mismas 6. "how much does it cost to add ai tutoring to our university?" sigue en 5 imp, pos 9, sin impresiones nuevas desde el 10-11.
- Países (28 d): Argentina desktop 7 imp, 3 clics (pos 4,4); Colombia 7 (pos 5,3); Argentina mobile 5 (1 clic); Brasil 4. Sin movimientos fuera del ruido.

### Indexación
- **El `lastmod` (#20) empezó a destrabar el rastreo.** Google rastreó después de los cambios `/en/` (10-15, antes 09-30), `/blog/` (10-14, antes 10-03), `/en/blog/` (10-15), el hub `/plataformas-educativas/` (10-15, antes 09-30) y `/en/solutions/` (10-14). Todavía sin rastreo nuevo: home ES (10-11), nota de costo ES 09-29 y EN 10-06, notas de evals ES 10-01 y EN 09-27, RAG y evaluar tutor 09-16, SIED 09-16, casos de uso tutor 09-26, búsqueda semántica 09-22 y generación de evaluaciones 09-25. Primero entran los índices; las páginas hoja vienen detrás.
- Sitemap: 42 URLs válidas, último download 10-14 12:09. Reenviado hoy (12:09) con 44.

### Evaluación de cambios anteriores
- Cambios 1–24 con 1–10 días: ninguno llega a su fecha de revisión (10-19 a 10-28).
- **Bing (#1): confirmado.** "vantalogics" en DuckDuckGo (índice de Bing) devuelve `/en/` y `/` como primeros resultados, más el GitHub de la empresa. IndexNow desde CI: `200 for 44 URLs`.

### Auditoría técnica (crawl de producción)
- 42/42 URLs con 200, canonical self, un H1, JSON-LD que parsea en todas. 51 destinos de links internos, 0 rotos ni redirigidos. robots.txt con los crawlers de IA permitidos, llms.txt 200, clave de IndexNow 200.
- Pendientes menores ya conocidos y bloqueados por revisión: descriptions de casos de 232–307 caracteres (revisión 10-19) y title de la nota de costo EN de 77 caracteres (10-22).

### GEO / SERP
- "corrección automática de cuestionarios con IA": vendedores de herramientas (OpExams, Corrector Web), PDFs de universidades españolas y un material de CATEDU sobre corrección automática vs asistida. Nadie publica mediciones de un caso real.
- "LLM grading inconsistency same answer different grade": papers (Grade Guard en arXiv, BMC Medical Education, "Grade Like a Human"). Describen la inconsistencia en general. Ninguno la cuantifica sobre las respuestas de una academia en producción ni propone sacar a la IA del veredicto.
- "migrate online academy from Hotmart to own platform": LearnWorlds, Mentortools, Academy of Mine, Scenes, ayuda de Hotmart. Todos venden su plataforma. Nuestra guía de migración no aparece en el buscador que usa la sesión, aunque en Google suma 9 imp en pos 6–8. No se toca: no hay dato que justifique reescribirla.

### Evidencia nueva encontrada
El repo de Apoyo Escolar RV tiene `docs/propuestas/correccion-automatica.md`, un documento de diseño con mediciones propias de ago/2026: 5.563 respuestas de desarrollo pendientes (97,8 % del total), 99,4 % corregibles sin juicio humano, la IA como juez sobre 185 respuestas reales (se contradice en 9 de 12 ejercicios, 43 % de alumnos afectados, resuelve bien 24 de 25 veces), consenso de alumnos en 581 preguntas de opción múltiple (97,8 %; en al menos 4 de 13 desacuerdos la clave estaba mal), validación del motor contra 115 correcciones manuales (110/110 donde decide) y el hallazgo del orden de campos en la salida. Además, el commit `73327ade` (2026-09-28) suma el botón «No lo sé» y el rechazo de respuestas de relleno.

### Cambios

| # | URL | Qué cambió | Por qué (dato) | Hipótesis | Métrica a mirar | Revisión |
|---|---|---|---|---|---|---|
| 25 | `/blog/correccion-automatica-de-cuestionarios-con-ia/` + `/en/blog/automatic-quiz-grading-with-ai/` (nuevas) | Nota del cluster `casos`, answer-first. Arranca con el dato (99,4 % sin IA al corregir; 43 % de alumnos con veredicto opuesto cuando la IA dictaminaba) y sigue con tabla de forma de las respuestas, tabla de la IA como juez, "95 claves en vez de 5.563 correcciones", motor de comparación (unidades, fracciones, multiparte, abstención), validación contra 115 correcciones, construcción de la clave con fuentes independientes, experimento de las 581 preguntas, orden de campos, unidades aprendidas (7 de 8), tabla "quién hace qué" y red de seguridad. 4 FAQ. Links en el contenido al caso Apoyo Escolar RV, a generación de evaluaciones, a corrección asistida y a la nota de evals. `useCases`: corrección asistida + generación de evaluaciones. Sin nombres de personas, sin nombres internos de herramientas o modelos, sin montos, sin LearnBase. AR no se creó (noindex). | Los casos de uso de evaluación son el grupo con más impresiones sin clics después de búsqueda semántica (generación de evaluaciones ES 4 imp pos 7,8 y EN 5 imp pos 9,4; corrección asistida EN 4 imp pos 6,8) y generación de evaluaciones no tenía ninguna nota que la respaldara. La SERP del tema son vendedores y papers, sin datos de un caso real. Sin dato de GSC propio para la query (no había página): hipótesis basada en la SERP, como el cambio #4. | Indexación en 1–2 semanas (las hojas tardan más que los índices, ver Indexación). Impresiones para "corrección automática", "AI grading", "LLM as grader". Cita en motores de IA por las cifras (43 %, 99,4 %, 24 de 25, orden de campos). Más señal para los dos casos de uso. | Estado en URL Inspection; impresiones y queries de las 2 URLs; impresiones y posición de generación de evaluaciones y corrección asistida (28 d); web search de "corrección automática de cuestionarios con IA" y "LLM grading inconsistency". | 2026-10-29 |
| 26 | `/soluciones/edtech-y-plataformas-educativas/generacion-de-evaluaciones/` + EN (`assessment-generation`) | Primer bloque "Seguí por acá" (campo `reading`) con la nota nueva; `updated: 2026-10-15`. | Página con 9 imp en 28 d (pos 7,8–9,4), sin links desde ninguna nota y sin rastreo desde el 09-25. Corrida 8: "Generación de evaluaciones queda sin bloque de notas: ninguna nota le corresponde". Ahora sí hay una, y no canibaliza: la nota es un caso de corrección y la página es el servicio de generación. | El `lastmod` nuevo provoca el rastreo y el cluster evaluación queda cerrado nota ↔ caso de uso. | Último rastreo; impresiones y posición (28 d). | 2026-10-29 |
| 27 | `/soluciones/edtech-y-plataformas-educativas/correccion-asistida/` + EN | La nota nueva se suma primera al bloque de lecturas, antes de la de evals; `updated: 2026-10-15`. | Es la página de servicio que más se parece al tema de la nota. Cambio aditivo sobre el #23 (bloque de lecturas, revisión 10-28): no cambia el texto de la página. | Ídem #26. Se mezcla con el #23. | Ídem #26. | 2026-10-28 |
| 28 | `/` y `/en/` | La sección de notas muestra hasta 6 (antes 5): con 6 notas la grilla cierra sin destacada. | Con `slice(0, 5)`, la nota nueva hubiera sacado de la home a la de RAG, que es justo lo que el #24 evitó. | Ninguna nota pierde el link desde la home. Las fechas de la home y de los índices del blog pasan solas a 10-15 por la nota nueva. | Ídem #17. | 2026-10-19 |

### Envíos
- Deploy por push a `main` (commit `6ce459f`, run 38732446452, ok). IndexNow desde CI: `200 for 44 URLs`.
- Verificado en producción: las 2 notas responden 200 con BlogPosting + BreadcrumbList + FAQPage válidos, hreflang es/en/x-default, canonical self, 0 links internos rotos, bloque "Dónde lo construimos" presente. Generación de evaluaciones, `/` y `/en/` ya enlazan a la nota. `astro check`: 0 errores. Sitemap con 44 URLs y `lastmod` 2026-10-15 en las páginas tocadas.
- Sitemap reenviado a GSC (12:09).

### Error de proceso
- El commit `6ce459f` salió con una línea `Co-Authored-By` de atribución, y la regla global del dueño lo prohíbe. Está pusheado a `main`. No se reescribió el historial con force push sin confirmación del dueño. En los commits siguientes, nada de atribución.

### Pendientes / hipótesis para próximas corridas
- **10-19**: casos (#3), entidad (#2), Bing (#1, confirmado hoy), notas desde la home (#17, #24, #28) y cuánto avanzó el rastreo de las páginas hoja después del `lastmod` (#20). Si la home ES y las notas siguen sin rastreo nuevo para el 10-19, la palanca pasa a ser externa.
- **10-20**: hub y protección (#4, #5, #18) y decisión sobre la página de cobro y acceso.
- La evidencia de corrección automática da para más: el motor de unidades, el modo sombra y la reversión en bloque. No escribir otra nota del tema hasta ver si la #25 indexa y recibe impresiones.
- Para el dueño, siguen abiertos: Bing Webmaster Tools, `sameAs` con perfiles reales, autor con nombre para E-E-A-T, los montos de comisión de Hotmart en el pilar y si quiere reescribir el commit `6ce459f` para sacarle la atribución.
- No tocar casos (10-19), hub y protección (10-20), blog index (10-21), nota de costo y bloques de notas relacionadas (10-22), notas, evals y corrección asistida (10-28) ni la nota nueva y generación de evaluaciones (10-29) antes de su revisión.

### Evolución desde el inicio del log

| Corrida | Ventana 28 d | Clics | Impresiones | Posición |
|---|---|---|---|---|
| 1 (10-05) | 09-07 → 10-05 | 4 | ~85 | ~7 (90 d: 29,5) |
| 2 (10-06) | 09-08 → 10-05 | 4 | 77 | 15,1 |
| 5 (10-09) | 09-11 → 10-08 | 4 | 82 | 14,7 |
| 6 (10-12) | 09-14 → 10-11 | 5 | 89 | 12,3 |
| 7 (10-13) | 09-15 → 10-12 | 5 | 90 | 12,2 |
| 8 (10-14) | 09-16 → 10-13 | 5 | 93 | 12,1 |
| 9 (10-15) | 09-17 → 10-14 | 5 | 90 | 12,3 |

---

## 2026-10-16 — Corrida 10

### Métricas generales (GSC, datos hasta 2026-10-15)

| Ventana | Clics | Impresiones | CTR | Posición |
|---|---|---|---|---|
| Últimos 28 d (09-18 → 10-15) | 5 | 95 | 5,3 % | 11,9 |
| Últimos 7 d (10-09 → 10-15) | 2 | 23 | 8,7 % | 5,3 |
| 7 d anteriores (10-02 → 10-08) | 1 | 21 | 4,8 % | 13,8 |

- Entró el 10-15: 5 impresiones en pos 3,8. La nota de RAG ES sumó 2 en pos 2 (rastreada por última vez el 09-16), el hub `/plataformas-educativas/` 2 en pos 7 y `/en/` 1 en pos 1.
- Queries visibles en 28 d: las mismas 6. "how much does it cost to add ai tutoring to our university?" sigue en 5 imp, pos 9, sin impresiones nuevas desde el 10-11.
- Por página (28 d), las que tienen impresiones en primera página sin clics: `/en/solutions/` 8 imp pos 3,9; búsqueda semántica 8 pos 3,2; hub 8 pos 4,9; SIED 8 pos 8,9; Dr. La Rosa ES 7 pos 5,4 + EN 2 pos 4; nota de costo EN 7 pos 8,6; RAG ES 6 pos 5,5. Los 4 casos suman 25 impresiones y 0 clics.

### Indexación
- **Las dos notas de corrección automática (#25) ya están indexadas**, rastreadas el 10-15, un día después de publicarlas. Como la protección de contenido (#4): lo que se enlaza desde la home y el índice del blog entra en 1 día.
- **Se rastrearon páginas que esperaban**: home ES 10-16 (antes 10-11; ya con la sección de notas #17/#24/#28), `/en/` 10-15 y **nota de costo EN 10-16** (antes 10-06): Google ya indexa la versión de los cambios #8/#10.
- Siguen sin rastreo nuevo: nota de costo ES (09-29), evals ES 10-01 y EN 09-27, RAG y evaluar tutor 09-16, SIED 09-16, casos de uso tutor 09-26, búsqueda semántica 09-22, generación de evaluaciones 09-25, migración ES/EN 09-30. Lo que tarda son las páginas hoja que solo se enlazan desde otras hojas.
- Sitemap: 44 URLs, todas con `lastmod`. Reenviado 12:05.

### Evaluación de cambios anteriores
- Cambios 1–28 con 1–11 días: ninguno llega a su fecha de revisión (10-19 a 10-29).
- `lastmod` (#20): confirmado que funciona para índices y home; las hojas siguen lentas.
- Bing / IA (#1): el web search de la sesión (otro índice) sigue sin devolver la marca. En el índice de Bing ya aparecía desde el 10-14. IndexNow desde CI: `200 for 44 URLs`.

### Auditoría técnica (crawl de producción)
- 44/44 URLs del sitemap con 200, canonical self, un H1, JSON-LD que parsea, hreflang es/en/x-default en todas. 53 destinos de links internos, 0 rotos ni redirigidos.
- **Hueco de enlazado y de contenido en los casos**: las 4 páginas de caso tenían solo métricas y dos párrafos, y ninguna enlazaba a las notas y guías que usan sus datos. Apoyo Escolar RV es la fuente de la guía de migración, de la de protección de contenido y de la nota de corrección automática, y Lu Apuntes de la parte de sesión única. Solo existía el link a migración, cableado en el componente para Apoyo Escolar RV.

### GEO / SERP
- "por qué falla el RAG sobre contenido educativo": papers en arXiv (EduGuard, RAG en CS), un survey y un newsletter de educative.io. Nadie lo cuenta desde un producto en producción. La nota ES ya aparece en pos 2 en Google con 2 impresiones del 10-15.
- "corrección automática de respuestas abiertas con IA": papers académicos (UMA con ChatGPT, G-Rubric de la UNED, Tecnura). Ninguno con datos de una academia en producción. La nota nueva tiene 1 día indexada.
- "migrar cursos de Hotmart a plataforma propia": Hotmart (blog y ayuda), guiadesoftware, Capterra y Scribd. Una de las respuestas recomienda pasarse a Teachable/Thinkific. La guía de migración no aparece en este índice.

### Cambios

| # | URL | Qué cambió | Por qué (dato) | Hipótesis | Métrica a mirar | Revisión |
|---|---|---|---|---|---|---|
| 29 | `/casos/apoyo-escolar-rv/`, `/casos/lu-apuntes/` y sus EN (AR sin bloque: no tiene guías ni la nota nueva) | Bloque "Lo que aprendimos en este proyecto" / "What we learned on this project" con tarjetas (título + descripción) hacia las guías y notas que usan los datos del caso. Apoyo Escolar RV → migración, protección de contenido y corrección automática. Lu Apuntes → protección de contenido. Campos nuevos `guides` y `reading` en `src/data/cases.ts` (el build falla si un slug no existe en ES/EN). El `CreativeWork` del caso suma `subjectOf` con el `@id` de cada página. Sale el link a migración cableado para un solo caso y el string `migrationLink`, que queda sin uso. `updated: 2026-10-16` en los dos casos. **No cambian title ni meta**, así que la prueba del #3 (CTR de casos, revisión 10-19) no se contamina. SIED y Dr. La Rosa quedan sin bloque: ninguna nota usa sus datos todavía. | Los 4 casos suman 25 impresiones en pos 4–9 y 0 clics en 28 d, y eran páginas finas sin salida hacia el contenido que respaldan. La nota #25 y las guías de migración y protección solo recibían links desde notas, hubs y footer, y migración no se rastrea desde el 09-30. | Evidencia conectada en los dos sentidos (nota → caso ya existía, ahora caso → nota): Google y los LLMs ven el caso como fuente de las cifras que citan las notas, y las guías ganan un link contextual más. El `lastmod` nuevo hace que Google rastree los dos casos (Apoyo Escolar RV y Lu Apuntes no tienen rastreo desde el 10-05). | Último rastreo de los 2 casos y de migración ES/EN; impresiones y posición de migración, protección y corrección automática (28 d). | 2026-10-30 |

### Envíos
- Deploy por push a `main` (commit `c08f255`, run 38897993514, ok). IndexNow desde CI: `200 for 44 URLs`.
- Verificado en producción: bloque presente en `/casos/apoyo-escolar-rv/` y `/en/cases/lu-apuntes/`, `subjectOf` en el JSON-LD, `lastmod` 2026-10-16 en los dos casos, 0 links rotos en el crawl posterior. `astro check`: 0 errores.
- Sitemap reenviado a GSC (12:05).

### Pendientes / hipótesis para próximas corridas
- **10-19**: casos (#3: CTR por title/meta; el #29 no los toca), entidad (#2), Bing (#1), notas desde la home (#17, #24, #28; la home ES ya se rastreó con la sección) y cuánto avanzó el rastreo de hojas. Si la nota de costo EN (rastreada hoy) mueve la query de universidad, se ve desde el 10-19.
- **10-20**: hub y protección (#4, #5, #18) y decisión sobre la página de cobro y acceso.
- Las hojas que solo reciben links desde otras hojas (migración, evals, RAG, evaluar tutor, SIED) siguen sin rastrearse. Si el 10-19 siguen igual, considerar que la home o el índice del blog enlacen también a las guías de plataformas (hoy solo el footer enlaza a protección).
- Para el dueño, siguen abiertos: Bing Webmaster Tools, `sameAs` con perfiles reales, autor con nombre para E-E-A-T, los montos de comisión de Hotmart en el pilar y el commit `6ce459f` con atribución.
- No tocar casos (title/meta hasta 10-19; bloque nuevo hasta 10-30), hub y protección (10-20), blog index (10-21), nota de costo y bloques de notas relacionadas (10-22), notas, evals y corrección asistida (10-28) ni la nota de corrección y generación de evaluaciones (10-29).

### Evolución desde el inicio del log

| Corrida | Ventana 28 d | Clics | Impresiones | Posición |
|---|---|---|---|---|
| 1 (10-05) | 09-07 → 10-05 | 4 | ~85 | ~7 (90 d: 29,5) |
| 2 (10-06) | 09-08 → 10-05 | 4 | 77 | 15,1 |
| 5 (10-09) | 09-11 → 10-08 | 4 | 82 | 14,7 |
| 6 (10-12) | 09-14 → 10-11 | 5 | 89 | 12,3 |
| 7 (10-13) | 09-15 → 10-12 | 5 | 90 | 12,2 |
| 8 (10-14) | 09-16 → 10-13 | 5 | 93 | 12,1 |
| 9 (10-15) | 09-17 → 10-14 | 5 | 90 | 12,3 |
| 10 (10-16) | 09-18 → 10-15 | 5 | 95 | 11,9 |

---

## 2026-10-19 — Corrida 11

### Métricas generales (GSC, datos hasta 2026-10-18)

| Ventana | Clics | Impresiones | CTR | Posición |
|---|---|---|---|---|
| Últimos 28 d (09-21 → 10-18) | 6 | 103 | 5,8 % | 8,6 |
| Últimos 7 d (10-12 → 10-18) | 2 | 28 | 7,1 % | 6,6 |
| 7 d anteriores (10-05 → 10-11) | 2 | 21 | 9,5 % | 6,0 |

- Primera vez que el sitio pasa las 100 impresiones en 28 d y la posición media baja de 10 (11,9 → 8,6). Parte de la mejora es que el 09-20 (pos 175) salió de la ventana.
- **Primer clic no de marca**: `/plataformas-educativas/proteccion-de-contenido/` el 10-17 en pos 1. La página suma 5 imp en pos 1,4 y 1 clic en 28 d (la EN 2 imp, pos 5,5).
- **La nota de costo EN sube después del rastreo del 10-16**: 10 imp en 28 d (antes 7), pos 7,3. Los días 10-17 y 10-18 aparece en pos 4–4,5 (antes promediaba 8,6). La query "how much does it cost to add ai tutoring to our university?" pasa de 5 imp en pos 9 a 6 imp en pos 7,7.
- Corrección automática (#25), primeras impresiones: ES 1 en pos 9 y EN 2 en pos 6 y 21.
- Query nueva visible: "apoyo escolar rv" → `/casos/apoyo-escolar-rv/`, 4 imp, pos 18,8 (24 el 10-17 y el 10-18). Es la marca del cliente, con intención de ir a su sitio. Que su producto quede arriba es lo esperable. No se actúa.
- Países (28 d vs 28 d anteriores): Argentina 18 imp y 5 clics (antes 2 imp y 1 clic), con la posición de 50 a 7,6. México 4 imp en pos 3. USA ya no aparece entre los primeros: casi todas sus impresiones eran de páginas retiradas.

### Indexación
- URL Inspection (20 URLs): todas "Submitted and indexed", Breadcrumbs válidos.
- Rastreadas desde la corrida anterior: home ES 10-16, nota de costo ES y EN 10-16, Apoyo Escolar RV y Lu Apuntes 10-17 (un día después del `updated` del #29), `/blog/` 10-18, RAG ES 10-19 y migración ES 10-19.
- Siguen sin rastreo nuevo: **SIED ES 09-16** (EN 09-30), evaluar tutor 09-16, casos de uso tutor 09-26, búsqueda semántica 09-22 y generación de evaluaciones 09-25, evals ES 10-01, migración EN 09-30 y protección ES 10-07.
- Crawl de links internos: SIED y Dr. La Rosa tenían 4 páginas de origen cada uno, el mínimo del sitio (los casos no se enlazaban entre sí y `/casos/` no existe). Apoyo Escolar RV tenía 7 y Lu Apuntes 5, y son los que se rastrearon.

### Evaluación de cambios anteriores (revisión 10-19)
- **#1 IndexNow / Bing: funcionó, se consolida.** "vantalogics" en DuckDuckGo (índice de Bing) devuelve `/en/`, `/`, GitHub, Instagram, `/en/solutions/`, la solución EdTech EN y `/en/blog/`. El web search de la sesión usa otro índice y todavía no devuelve la marca. IndexNow desde CI: `200 for 44 URLs` en cada deploy.
- **#2 Organization: correcto, se mantiene.** El JSON-LD parsea y tiene `audience`, `knowsAbout`, logo ImageObject y `@id` enlazado desde casos y notas. No hay panel de marca en Google ni queries de marca visibles (están anonimizadas). El límite es externo: `sameAs` solo tiene GitHub e Instagram.
- **#3 Títulos de casos: no concluyente.** Del 10-06 al 10-18 los casos tuvieron 11 impresiones (Dr. La Rosa 5, Apoyo Escolar RV 5, Lu Apuntes 1) y 0 clics. Antes habían sido 18 impresiones y 0 clics. SIED, el caso con más impresiones, nunca se volvió a rastrear, así que su título nuevo no llegó al índice. Los títulos se quedan. Lo que sí se corrige es la meta description: medía 232–307 caracteres y Google la cortaba (ver #30).
- **#17/#24/#28 Notas en la home: funcionó en parte.** La home se rastreó el 10-16 con la sección, y ese mismo día entraron la nota de costo ES y EN, y el 10-19 la de RAG. Evaluar tutor (09-16) y evals (10-01) siguen sin rastreo nuevo, aunque también están enlazadas desde la home. La única señal en ranking es la nota de costo EN (pos 4–4,5 los días 10-17 y 10-18).
- **#20 `lastmod`: funcionó, se consolida.** Las páginas con `updated` nuevo y más de 5 links internos se rastrean en 1–3 días: casos #29 (1 día), notas #25 (1 día), índices. Las hojas con pocos links entrantes siguen sin rastreo nuevo. El cuello ahora es el enlazado interno, no la señal de cambio.

### GEO / SERP
- "how much does it cost to add AI tutoring to a university per student": quadc.io, ibl.ai (3 notas), fabric.so y liveinthefuture. Todos con montos. Nuestra nota sube en Google sin montos (ver Métricas). No se toca hasta el 10-22.
- "vantalogics" en el web search de la sesión: sigue sin devolver el sitio (Racelogic, Vantage Logistics, Vanteon).

### Cambios

| # | URL | Qué cambió | Por qué (dato) | Hipótesis | Métrica a mirar | Revisión |
|---|---|---|---|---|---|---|
| 30 | `/casos/*` y `/en/cases/*` (8 URLs; AR usa el texto EN y está en noindex) | Meta description propia por caso (campo nuevo `summary` en `src/data/cases.ts`), de 122 a 155 caracteres, que arranca por lo que es y sigue con los datos del caso. Ej.: "Educación médica continua para endoscopistas de Latinoamérica: 850+ alumnos, 51 clases, 33 h de formación y certificados oficiales. Caso de Vantalogics." Antes se armaba con título + alumnos + "lo que construimos" (232–307 caracteres). llms.txt usa el mismo `summary` debajo del título de cada caso. Títulos sin cambios. | Revisión del #3: 0 clics en 28 d con 29 impresiones de casos en pos 4–9, y descriptions de casi el doble de lo que muestra Google. | El snippet completo y con cifras mejora el CTR de los casos cuando aparecen en primera página, y los LLMs tienen un resumen citable por caso. | CTR e impresiones de los 8 casos (28 d); que el snippet muestre la description nueva. | 2026-11-02 |
| 31 | Los 4 casos × ES/EN/AR | Bloque "Otros casos" / "Other cases" al final, con los otros 3 casos (título `Cliente: tipo` + `summary`). Reusa `LinkCard` y la grilla `.posts`. `updated: 2026-10-19` en los 4 casos, así que el sitemap pasa a `lastmod` 2026-10-19 en las 8 URLs. | SIED ES sin rastreo desde el 09-16 y Dr. La Rosa con solo 4 páginas de origen. Los dos casos que tienen más links y `updated` nuevo (Apoyo Escolar RV, Lu Apuntes) se rastrearon al día siguiente. | Google llega a SIED y a Dr. La Rosa desde los casos que ya rastrea seguido, y por fin indexa el título del #3 para SIED. Cada caso pasa de 4–7 a 7–10 páginas de origen. | Último rastreo de SIED ES/EN y Dr. La Rosa ES/EN (esperado: antes del 10-23); impresiones de SIED. | 2026-10-26 |

### Envíos
- Deploy por push a `main` (commit `22acd78`, ok). IndexNow desde CI: `200 for 44 URLs`.
- Verificado en producción: description nueva y bloque `#otros-casos` en `/casos/academia-sied/`. Crawl posterior: 44/44 con 200, 53 destinos internos, 0 rotos, 0 issues. `astro check` sin errores.
- Sitemap reenviado a GSC (12:05).

### Pendientes / hipótesis para próximas corridas
- **10-20**: hub y protección (#4, #5, #18). Protección ya tiene el primer clic no de marca (pos 1–2), y con eso está la señal que se pedía para decidir la página de cobro y acceso. Antes de escribirla, mirar qué queries tiene el hub y escribir la página para que vaya más hondo que el hub sin canibalizarlo.
- **Hojas que no se rastrean** (evaluar tutor, casos de uso tutor, búsqueda semántica, generación de evaluaciones, migración EN): si el 10-23 siguen igual, sumarles links desde páginas que Google rastrea seguido (índice del blog, home, casos).
- **10-22**: nota de costo. Si la posición 4–5 se sostiene, no tocar nada. Corregir el title EN de 77 caracteres solo si hace falta.
- Para el dueño, siguen abiertos: Bing Webmaster Tools, `sameAs` con perfiles reales (LinkedIn de la empresa, perfil del fundador), autor con nombre para E-E-A-T, los montos de comisión de Hotmart en el pilar y el commit `6ce459f` con atribución.
- No tocar hub y protección (10-20), blog index (10-21), nota de costo y bloques de notas relacionadas (10-22), bloque "Otros casos" (10-26), notas, evals y corrección asistida (10-28), nota de corrección y generación de evaluaciones (10-29), bloque de aprendizajes de casos (10-30) ni metas de casos (11-02) antes de su revisión.

### Evolución desde el inicio del log

| Corrida | Ventana 28 d | Clics | Impresiones | Posición |
|---|---|---|---|---|
| 1 (10-05) | 09-07 → 10-05 | 4 | ~85 | ~7 (90 d: 29,5) |
| 2 (10-06) | 09-08 → 10-05 | 4 | 77 | 15,1 |
| 5 (10-09) | 09-11 → 10-08 | 4 | 82 | 14,7 |
| 6 (10-12) | 09-14 → 10-11 | 5 | 89 | 12,3 |
| 7 (10-13) | 09-15 → 10-12 | 5 | 90 | 12,2 |
| 8 (10-14) | 09-16 → 10-13 | 5 | 93 | 12,1 |
| 9 (10-15) | 09-17 → 10-14 | 5 | 90 | 12,3 |
| 10 (10-16) | 09-18 → 10-15 | 5 | 95 | 11,9 |
| 11 (10-19) | 09-21 → 10-18 | 6 | 103 | 8,6 |

---

## 2026-10-20 — Corrida 12

### Métricas generales (GSC, datos hasta 2026-10-19)

| Ventana | Clics | Impresiones | CTR | Posición |
|---|---|---|---|---|
| Últimos 28 d (09-22 → 10-19) | 6 | 103 | 5,8 % | 8,5 |
| Últimos 7 d (10-13 → 10-19) | 2 | 30 | 6,7 % | ~6,6 |
| 7 d anteriores (10-06 → 10-12) | 2 | 20 | 10 % | ~5,8 |

- La semana tuvo 30 impresiones, un 50 % más que la anterior. Es la mejor semana desde el pivot, aunque el volumen sigue siendo chico. El 10-19 entró con 3 impresiones en pos 4,3.
- **Migración ES apareció en pos 1 el 10-19**, el mismo día que Google la volvió a rastrear. Suma 6 imp en pos 6,2 en 28 d, y la EN 5 en pos 7,2.
- Nota de costo EN: 11 imp en pos 7,3 en 28 d. En 7 d pasó de pos 8,8 a pos 5 con las mismas 4 imp. Se sostiene desde el rastreo del 10-16.
- Queries visibles: las mismas 6. "how much does it cost to add ai tutoring to our university?" tiene 6 imp en pos 7,7.
- Países (28 d): Argentina desktop 12 imp y 4 clics (pos 6,5); Colombia desktop 9 (pos 4,6); Argentina mobile 6 (1 clic); Brasil 5; Uruguay mobile 4.

### Indexación
- URL Inspection (20 URLs): todas "Submitted and indexed", Breadcrumbs válidos.
- Rastreos nuevos: **SIED EN 10-20** (el bloque "Otros casos" #31 se publicó ayer), `/en/` 10-20, migración ES 10-19, `/blog/` 10-18, Dr. La Rosa ES 10-15, hub 10-15.
- Siguen sin rastreo nuevo: SIED ES 09-16, evaluar tutor 09-16, casos de uso tutor 09-26, búsqueda semántica 09-22 y generación de evaluaciones 09-25, evals ES 10-01, migración EN 09-30, hub EN 09-29 y protección ES 10-07 y EN 10-06.

### Evaluación de cambios anteriores (revisión 10-20)
- **#4 Protección de contenido: funcionó, se consolida.** Se indexó en 1 día. La ES suma 5 imp en pos 1,4 y 1 clic (10-17), que es el **primer clic no de marca del sitio**; la EN suma 2 imp en pos 5,5. Las queries están anonimizadas. La SERP del tema siguen siendo vendedores de DRM. No se toca.
- **#5 Link desde el hub: cumplió su objetivo** (la página se descubrió y se indexó en 1 día). El hub no se movió: 8 imp, pos 4,9. Era lo esperado.
- **#18 Link en el footer: sin efecto medible.** Protección no se volvió a rastrear desde el 10-07, a pesar de tener el link en las 44 páginas. Se deja, porque no cuesta nada.
- **Decisión pendiente desde la corrida 6: página de cobro y acceso.** La condición era que protección sumara impresiones y clics, y se cumplió. Ver #32.
- Bing (#1): "vantalogics" en DuckDuckGo devuelve `/en/` y `/` primero. El web search de la sesión sigue sin devolver la marca.

### Auditoría técnica (crawl de producción)
- 44/44 URLs con 200, canonical self, un H1, JSON-LD que parsea y 0 links internos rotos (45 destinos). robots.txt con los crawlers de IA permitidos y llms.txt con 200.
- Hay titles de 66–84 caracteres y descriptions de 164–206 en notas y casos de uso. No se tocan: las notas están bloqueadas hasta el 10-22/10-28 y no hay dato de CTR que lo justifique.

### GEO / SERP
- "cómo cobrar cursos online con Mercado Pago y dar acceso automático": ayuda de Tiendanube sobre pagos recurrentes y 7 páginas programáticas de openeducat. Nadie explica qué pasa después del pago.
- "vender cursos online transferencia bancaria acreditación automática": FAQs de academias que dicen que la transferencia tarda de 1 a 3 días y pide comprobante, y SendPulse con "marcá el pago a mano".
- "webhook Mercado Pago pago aprobado habilitar acceso curso idempotencia": la documentación de Mercado Pago, un proyecto en mintlify y un blog de desarrollo. Hablan de buenas prácticas sin datos de producción.

### Evidencia nueva
Repos de Apoyo Escolar RV y Lu Apuntes, verificada contra los commits:
- `2ede3b51` (2026-06-17): 16 de 205 pagos aprobados de MP en 4 días sin compra; conciliación cada 10 min sobre los últimos 180 min.
- `1b389781` (2026-07-27): MP vuelve a notificar al liberar los fondos (~35 días) y eso generó 358 compras duplicadas desde mayo.
- `5f09f78a` (2026-09-08): las bajas ya no borran la compra y no se acreditan solos los pagos de más de 24 h.
- `a6dd9fb3` (2026-10-13): devolución automática del pago doble y ventana de renovación de 15 días.
- Talo desde abril de 2026, con un CVU por orden. Estados UNDERPAID, OVERPAID y EXPIRED en Lu Apuntes. La pantalla de la orden consulta cada 3 s y la reconciliación corre como mucho cada 15 s.
- `5ad288f` (2026-08-12): el formulario de comprobantes de Lu Apuntes se borró al día siguiente con 0 solicitudes.
- PayPal manual desde `0492adb0` (2026-06-04).

**Criterio aplicado**: no se publican huecos de seguridad de los sistemas de los clientes (verificación de firma de webhooks, chequeos que faltan), solo errores ya resueltos. Tampoco se publica la comisión del proveedor de transferencias, porque es un precio.

### Cambios

| # | URL | Qué cambió | Por qué (dato) | Hipótesis | Métrica a mirar | Revisión |
|---|---|---|---|---|---|---|
| 32 | `/plataformas-educativas/cobros-y-acceso/` + `/en/education-platforms/payments-and-access/` (nuevas, `order: 3`) | Página del cluster de plataformas, answer-first con el dato de 16 de 205. Tabla "del pago al acceso" (momento / qué hace / qué no hacer). Secciones: webhook y no pantalla de gracias; conciliación; avisos repetidos (358 duplicados y las 4 reglas que lo resolvieron); pago doble; transferencias con CVU por orden y tabla de estados; tabla de medios de pago; acceso como permiso (migrados, manual, upgrade, contenido con fecha de baja); vencimientos y renovaciones; 6 pruebas antes de abrir la venta. 6 FAQ. Service + WebPage + BreadcrumbList + FAQPage. Sin montos, sin LearnBase, sin nombres de personas, sin recomendar competidores. | Condición fijada en la corrida 6 y cumplida: protección (#4) tiene 5 imp en pos 1,4 y el primer clic no de marca. La SERP del tema son ayudas de SaaS y páginas programáticas sin datos de producción. El hub cubre el tema en dos párrafos, y la página nueva va más hondo (conciliación, duplicados, estados de transferencia, renovaciones) sin repetirlo. Sin dato de GSC propio para la query: hipótesis basada en la SERP, como #4 y #25. | Indexación en 1–2 días (como #4 y #25, que entraron por el link desde el hub). Impresiones para "cobrar cursos online", "acceso automático", "Mercado Pago webhook curso" y "transferencia acreditación automática". Que los motores de IA citen el 16 de 205 y los 358 duplicados. | Estado en URL Inspection; impresiones, queries y posición de las 2 URLs (28 d); web search de "cómo cobrar cursos online con Mercado Pago y dar acceso automático". | 2026-11-03 |
| 33 | `/plataformas-educativas/` + `/en/education-platforms/` | Una oración con link contextual al final de "El pago lo confirma el proveedor". La sección de páginas relacionadas suma sola la página nueva (también en migración y protección). `updated: 2026-10-20` en el hub, porque cambia su contenido. | El mismo patrón que #5, que hizo indexar protección en 1 día. El hub EN no se rastrea desde el 09-29, y el `lastmod` nuevo es la palanca que funcionó con los índices (#20). | La página nueva se descubre rápido y el hub EN se vuelve a rastrear. El hub no debería moverse de pos ~5. | Último rastreo del hub ES/EN y de las 2 URLs nuevas; posición del hub. | 2026-11-03 |

La AR no se creó: no tiene páginas de plataformas y está en noindex.

### Envíos
- Deploy por push a `main` (commit `90ef42a`, run 39420202805, ok). IndexNow desde CI: `200 for 46 URLs`.
- Verificado en producción: las 2 páginas responden 200 con canonical self, hreflang es/en/x-default y JSON-LD válido. El hub y migración ya enlazan a la página nueva. El crawl posterior da 46 URLs en el sitemap, 47 destinos internos y 0 rotos. `astro check`: 0 errores.
- Sitemap reenviado a GSC (12:11). URL Inspection de las 2 URLs nuevas: "URL is unknown to Google", lo esperable a minutos del deploy.

### Pendientes / hipótesis para próximas corridas
- **10-21**: índice del blog (#7, #16).
- **10-22**: nota de costo (#8, #10) y bloques de notas en los casos de uso (#9). Si la nota EN sigue en pos 4–5, no tocar nada. Corregir el title EN de 77 caracteres solo si el CTR sigue en 0 con más impresiones.
- **10-23**: hojas sin rastreo (evaluar tutor, casos de uso tutor, búsqueda semántica, generación de evaluaciones, migración EN, SIED ES). Si siguen igual, sumarles links desde páginas que se rastrean seguido.
- **10-30** (revisión del bloque de aprendizajes de casos, #29): sumar `cobros-y-acceso` a `guides` de Apoyo Escolar RV y Lu Apuntes. Hoy no se hizo para no tocar los casos por tercera vez en 5 días.
- La evidencia de pagos todavía da para más: el motor de vencimientos y el registro de auditoría. No escribir otra página del tema hasta ver si la #32 recibe impresiones.
- Para el dueño, siguen abiertos: Bing Webmaster Tools, `sameAs` con perfiles reales, autor con nombre para E-E-A-T y el commit `6ce459f` con atribución. **Los montos de comisión de Hotmart en el pilar** (9,9 % + USD 0,50; ejemplo de USD 12.480 por año) siguen ahí. La regla de "ningún monto en moneda" del 10-09 choca con eso, y hace falta la decisión del dueño.
- No tocar blog index (10-21), nota de costo y bloques de notas (10-22), "Otros casos" (10-26), notas, evals y corrección asistida (10-28), nota de corrección y generación de evaluaciones (10-29), bloque de aprendizajes de casos (10-30), metas de casos (11-02) ni cobros y acceso con el hub (11-03).

### Evolución desde el inicio del log

| Corrida | Ventana 28 d | Clics | Impresiones | Posición |
|---|---|---|---|---|
| 1 (10-05) | 09-07 → 10-05 | 4 | ~85 | ~7 (90 d: 29,5) |
| 2 (10-06) | 09-08 → 10-05 | 4 | 77 | 15,1 |
| 5 (10-09) | 09-11 → 10-08 | 4 | 82 | 14,7 |
| 6 (10-12) | 09-14 → 10-11 | 5 | 89 | 12,3 |
| 7 (10-13) | 09-15 → 10-12 | 5 | 90 | 12,2 |
| 8 (10-14) | 09-16 → 10-13 | 5 | 93 | 12,1 |
| 9 (10-15) | 09-17 → 10-14 | 5 | 90 | 12,3 |
| 10 (10-16) | 09-18 → 10-15 | 5 | 95 | 11,9 |
| 11 (10-19) | 09-21 → 10-18 | 6 | 103 | 8,6 |
| 12 (10-20) | 09-22 → 10-19 | 6 | 103 | 8,5 |

---

## 2026-10-21 — Corrida 13

### Métricas generales (GSC, datos hasta 2026-10-20)

| Ventana | Clics | Impresiones | CTR | Posición |
|---|---|---|---|---|
| Últimos 28 d (09-23 → 10-20) | 8 | 107 | 7,5 % | 8,8 |
| Últimos 7 d (10-14 → 10-20) | 3 | 34 | 8,8 % | ~7,1 |
| 7 d anteriores (10-07 → 10-13) | 2 | 24 | 8,3 % | ~5,7 |

- El 10-20 es el mejor día desde el pivot: 9 impresiones y 2 clics (los dos en `/`, pos 1, de marca). La semana suma 34 impresiones, un 40 % más que la anterior. La posición media empeora porque entran impresiones de la nota de corrección EN en pos 21–43 para "automatic grading", que es un término genérico.
- **Corrección automática EN (#25) es la nota que más crece**: 6 imp en 5 días, y el 10-20 sumó 3 en pos 5,3. Query visible: "automatic grading" en pos 43.
- **Cobros y acceso (#32) tuvo su primera impresión el mismo día que se publicó** (10-20, pos 2).
- Nota de costo EN: 12 imp en pos 7,1 en 28 d. "how much does it cost to add ai tutoring to our university?" tiene 6 imp en pos 7,7.
- Por país (28 d): Argentina desktop tiene 14 imp y 6 de los 8 clics. Le siguen Colombia desktop (9, pos 4,7), Argentina mobile (5, 1 clic), Brasil (5) y España (4).

### Indexación
- URL Inspection (20 URLs): todas "Submitted and indexed", con Breadcrumbs válidos.
- **Cobros y acceso ES/EN se indexó el mismo día del deploy** (rastreada el 10-20). Es la tercera página del cluster que entra en ≤1 día por el link desde el hub.
- Rastreos nuevos: los casos de uso **tutor de IA y búsqueda semántica el 10-21** (antes 09-26 y 09-22; ya con el bloque de notas #9) y Dr. La Rosa ES el 10-21.
- Siguen sin rastreo nuevo: SIED ES (09-16), evaluar tutor (09-16), generación de evaluaciones (09-25), hub EN (09-29), migración EN y Dr. La Rosa EN (09-30), evals ES (10-01) y protección ES (10-07).

### Evaluación de cambios anteriores (revisión 10-21)
- **#7/#16, índice del blog: no concluyente, se mantiene.** Antes del cambio (09-10 → 10-07) `/blog/` tuvo 6 imp en pos 2–9 y `/en/blog/` 5 en pos 2–6. Después (10-08 → 10-20) `/blog/` tuvo 1 imp (pos 4) y `/en/blog/` 5 (pos 4–7,5). En los dos períodos hubo 0 clics. Con 1–5 impresiones por período no se puede medir CTR. El title nuevo describe lo que hay en el índice y está alineado con la entidad, así que no hay motivo para revertirlo. Los índices se rastrearon el 10-17 y el 10-18.
- **#6, logos locales: funcionó, se consolida.** La home pesa 36 KB de HTML y los 4 logos se sirven desde `/clients/` (entre 0,6 y 41 KB). Ningún HTML referencia `uselearnbase`.
- Bing (#1): el web search de la sesión sigue sin devolver la marca (Racelogic, Vantage Logistics, Vanteon). En el índice de Bing (DuckDuckGo) aparece desde el 10-14.

### Auditoría técnica (crawl de producción)
- 46/46 URLs del sitemap con 200, canonical self, un H1 y JSON-LD que parsea. 47 destinos de links internos, 0 rotos ni redirigidos. robots.txt sigue permitiendo los crawlers de IA y llms.txt ya incluye cobros y acceso.
- **Las páginas con menos links entrantes del sitio son cobros y acceso ES/EN: 3 páginas de origen cada una** (el hub, migración y protección). Migración y protección están en el footer de las 46 URLs y cobros no.

### GEO / SERP
- "cómo cobrar cursos online con Mercado Pago y dar acceso automático": siguen la ayuda de Tiendanube, 4 páginas programáticas de openeducat, yo-facturo y global66. La respuesta generada dice que "los detalles de cómo configurar el acceso automático requerirían información adicional". Es justo lo que cubre la página #32, que tiene 1 día.
- "automatic quiz grading with AI real case": todo son papers (GAOKAO-Eval, Grade Guard, Texas A&M con GPT-4o, Fobizz). No aparece ningún caso en producción. La nota #25 ya aparece en Google en pos 5 en algunos días.

### Cambios

| # | URL | Qué cambió | Por qué (dato) | Hipótesis | Métrica a mirar | Revisión |
|---|---|---|---|---|---|---|
| 34 | Footer de todo el sitio (ES/EN; AR no tiene páginas de plataformas) | Link "Cobrar y dar acceso" / "Payments and access" a la guía de cobros, en la columna Estudio, después de "Proteger tus cursos". No cambia el contenido de ninguna página, así que no se toca ningún `updated`. | Cobros y acceso ES/EN tiene 3 páginas de origen, el mínimo del sitio. Tuvo impresión en pos 2 el día que se publicó. Migración y protección ya están en el footer. | La guía pasa de 3 a 46 páginas de origen y se consolida como parte del cluster. El #18 no aceleró el rastreo de protección, pero esta página ya está indexada y lo que se busca es autoridad interna, no descubrimiento. | Impresiones y posición de las 2 URLs de cobros (28 d). | 2026-11-03 (junto con #32) |

No se hizo nada más a propósito. El resto de las páginas con señal está bloqueado hasta su revisión: la nota de corrección hasta el 10-29, la nota de costo hasta el 10-22, los casos hasta el 10-26/10-30/11-02 y el hub y cobros hasta el 11-03. Busqué evidencia nueva en el repo de Apoyo Escolar RV para otra guía (foro por módulo, gamificación, portal del curso), pero son planes sin implementar ni medir, así que no alcanzan para una página con datos propios.

### Envíos
- Deploy por push a `main` (commit `96a93de`, ok). IndexNow desde CI: `200 for 46 URLs`.
- Verificado en producción: el link a cobros aparece en el footer de `/blog/`. `astro check` sin errores.
- Sitemap reenviado a GSC (12:05).

### Pendientes / hipótesis para próximas corridas
- **10-22**: nota de costo (#8, #10) y bloques de notas en casos de uso (#9). Tutor de IA y búsqueda semántica se rastrearon el 10-21 con el bloque, así que el efecto se puede empezar a ver desde el 10-24. Si la nota EN se sostiene en pos 4–7, no tocar nada. El title EN de 77 caracteres se corrige solo si el CTR sigue en 0 con más impresiones.
- **10-23**: hojas sin rastreo (SIED ES, evaluar tutor, generación de evaluaciones, hub EN, migración EN, Dr. La Rosa EN).
- **10-29**: si la nota de corrección EN sigue sumando impresiones en "automatic grading", evaluar si conviene darle más peso al ángulo "AI grading" en EN (title, H2) sin perder la intención de caso real.
- Para el dueño, siguen abiertos: Bing Webmaster Tools, `sameAs` con perfiles reales, autor con nombre para E-E-A-T, el commit `6ce459f` con atribución y **los montos de comisión de Hotmart en el pilar** (9,9 % + USD 0,50; USD 12.480 por año), que chocan con la regla de ningún monto en moneda.
- No tocar la nota de costo y los bloques de notas (10-22), "Otros casos" (10-26), las notas, evals y corrección asistida (10-28), la nota de corrección y generación de evaluaciones (10-29), el bloque de aprendizajes de casos (10-30), las metas de casos (11-02) ni cobros, el hub y el footer de cobros (11-03).

### Evolución desde el inicio del log

| Corrida | Ventana 28 d | Clics | Impresiones | Posición |
|---|---|---|---|---|
| 1 (10-05) | 09-07 → 10-05 | 4 | ~85 | ~7 (90 d: 29,5) |
| 2 (10-06) | 09-08 → 10-05 | 4 | 77 | 15,1 |
| 5 (10-09) | 09-11 → 10-08 | 4 | 82 | 14,7 |
| 6 (10-12) | 09-14 → 10-11 | 5 | 89 | 12,3 |
| 7 (10-13) | 09-15 → 10-12 | 5 | 90 | 12,2 |
| 8 (10-14) | 09-16 → 10-13 | 5 | 93 | 12,1 |
| 9 (10-15) | 09-17 → 10-14 | 5 | 90 | 12,3 |
| 10 (10-16) | 09-18 → 10-15 | 5 | 95 | 11,9 |
| 11 (10-19) | 09-21 → 10-18 | 6 | 103 | 8,6 |
| 12 (10-20) | 09-22 → 10-19 | 6 | 103 | 8,5 |
| 13 (10-21) | 09-23 → 10-20 | 8 | 107 | 8,8 |

---

## 2026-10-22 — Corrida 14

### Métricas generales (GSC, datos hasta 2026-10-21)

| Ventana | Clics | Impresiones | CTR | Posición |
|---|---|---|---|---|
| Últimos 28 d (09-24 → 10-21) | 7 | 100 | 7 % | ~9,8 |
| Últimos 7 d (10-15 → 10-21) | 3 | 38 | 7,9 % | ~8,4 |
| 7 d anteriores (10-08 → 10-14) | 2 | 23 | 8,7 % | ~5,8 |

- **La semana tuvo 38 impresiones, un 65 % más que la anterior** y la mejor desde el pivot. La posición media empeora porque entran impresiones genéricas de la nota de corrección EN ("automatic grading", pos 43–48 los días 10-19 y 10-21). Sin esas, la semana queda en pos ~6.
- La ventana de 28 d pierde el 09-23 (1 clic), por eso baja de 8 a 7 clics aunque la semana creció.
- Por página (28 d): `/en/` 17 imp y 2 clics; nota de costo EN 11 imp en pos 6,8; hub 9 imp en pos 4,6; `/` 8 imp y 4 clics; corrección EN 7 imp en pos 19,1; protección ES 6 imp en pos 2,5 con 1 clic; migración ES 6 en pos 5,5.
- Queries visibles: las mismas de siempre. "how much does it cost to add ai tutoring to our university?" tiene 6 imp en pos 7,7 en 28 d, y **el 10-17 apareció en pos 1**.

### Indexación
- URL Inspection (30 URLs): todas las del sitemap "Submitted and indexed" con Breadcrumbs válidos.
- Rastreos nuevos: tutor de IA y búsqueda semántica ES el 10-21, cobros ES/EN el 10-20, `/en/` el 10-20, tutor o búsqueda y RAG ES el 10-19, evaluar tutor EN el 10-17.
- Sin rastreo desde cambios que Google todavía no vio: SIED ES (09-16; títulos #3, meta #30, "Otros casos" #31), evaluar tutor ES (09-16; bloque #21), generación de evaluaciones ES (09-25; #26), hub EN (09-29; #33), migración EN y Dr. La Rosa EN (09-30), evals ES (10-01; **la reorientación a educación #22 sigue sin llegar al índice**), tutor de IA EN (10-06; #9) y protección ES (10-07).
- Notas borradas (#13–#15): `cuanto-cuesta-automatizar` y la nota inmobiliaria EN ya figuran como "Page with redirect". `n8n-make-o-agente-a-medida` sigue "Submitted and indexed" con último rastreo 09-29 (antes del 301 del 10-09), y tuvo 1 imp el 10-08. Se va a resolver sola cuando Google la vuelva a rastrear. El 301 responde bien.

### Evaluación de cambios anteriores (revisión 10-22)
- **#8/#10, nota de costo: funcionó, se consolida.** Google la rastreó el 10-16 (ES y EN). Antes del rastreo la EN tenía 6 imp en pos 5–10 (promedio ~8,3). Después tuvo 5 imp en pos 4–6 (promedio ~4,9), y la query de universidad salió en pos 1 el 10-17. Sacar los montos (#10) no le hizo perder posición: el método, los supuestos y la proporción de 126 veces alcanzaron. La SERP de la query sigue siendo ibl.ai, quadc y liveinthefuture con montos en dólares, que nosotros no vamos a publicar.
- **Title EN de 77 caracteres: no se toca.** Tiene 0 clics, pero son 5 impresiones desde que mejoró la posición, y con eso no se puede medir CTR. Cambiar el title ahora mezclaría dos variables justo cuando la página está subiendo. Se vuelve a mirar el 11-05.
- **#9, bloques de notas en los casos de uso: no concluyente, se mantiene.** Tutor de IA y búsqueda semántica ES se rastrearon con el bloque recién el 10-21. Las notas que enlazan ya se habían rastreado por la home (#17). No hay forma de separar el efecto y no cuesta nada dejarlo.

### Auditoría técnica (crawl de producción)
- 46/46 URLs con 200, canonical self, un H1, JSON-LD que parsea, 0 links internos rotos. robots.txt y llms.txt sin cambios.
- **La nota de costo era la menos enlazada del sitio entre las notas: 5 páginas de origen por idioma, y ninguna era otra nota.** El bloque "Notas relacionadas" muestra 3 notas: elige primero las de la misma industria (las 6 lo son) y después las del mismo cluster, y desempata por fecha de publicación. La nota de costo es la única del cluster `costos` y es de las más viejas, así que no salía en el bloque de ninguna otra nota. Encima, ninguna nota la enlazaba en el texto. Es la única página con una query no de marca que llegó a pos 1.
- Cuatro notas por idioma no tienen ningún link en el cuerpo del texto (costo, evaluar tutor, RAG, tutor o búsqueda).

### GEO / SERP
- "how much does it cost to add AI tutoring to a university per student": ibl.ai (3 notas), quadc, liveinthefuture y getmonetizely, todos con montos por alumno. No cambió desde el 10-19.
- "cuánto cuesta un tutor de IA por alumno": no hay ningún resultado en español que responda la pregunta. Aparecen vendedores de tutores en inglés, TechCrunch y un hackathon. La respuesta generada dice que "no hay detalles de precios". Nuestra nota ES responde exactamente esto, pero tiene 1 impresión en 28 d. Falta autoridad, no contenido.
- "vantalogics" en el web search de la sesión: sigue sin devolver el sitio.

### Cambios

| # | URL | Qué cambió | Por qué (dato) | Hipótesis | Métrica a mirar | Revisión |
|---|---|---|---|---|---|---|
| 35 | Las 6 notas ES/EN y las 5 AR (`getRelated` en `src/lib/blog.ts`) | "Notas relacionadas" muestra 4 notas en vez de 3. No cambia el criterio de orden. La grilla es de 2 columnas, así que pasa de una fila de 2 más una tarjeta suelta a 2×2. Ninguna nota pierde links. La de costo pasa de 0 a 2 notas que la enlazan en cada idioma (corrección y tutor o búsqueda). No se toca ningún `updated`, porque no cambia el texto de ninguna nota (mismo criterio que #21). | La nota de costo EN llegó a pos 1 en su query el 10-17, pero tenía 5 páginas de origen y ninguna era otra nota. | Más autoridad interna para la única página que rankea por una query no de marca. Ayuda a sostener el top 5 y a subir la ES, que hoy tiene 1 impresión. | Posición e impresiones de la nota de costo ES/EN y de la query de universidad (28 d). | 2026-11-05 |
| 36 | `/blog/tutor-de-ia-o-busqueda-semantica/` + `/en/blog/ai-tutor-or-semantic-search/` | Link contextual en el tercer argumento ("de eso depende todo el **cálculo de costo por alumno**"), hacia la nota de costo. Es la oración donde la nota ya hablaba del costo. Sin `updated`, porque es un link, no contenido nuevo (mismo criterio que #5). AR no se tocó (noindex). | Igual que #35. Un link dentro del texto, con anchor descriptivo, pesa más que una tarjeta. La nota de tutor o búsqueda se rastrea seguido (última vez el 10-19). | Igual que #35. Se mezcla con #35 a propósito: con 1–2 impresiones por día no se pueden separar los efectos. | Igual que #35. | 2026-11-05 |

No se tocó la nota de costo: está subiendo y no hay que pisar el cambio.

### Envíos
- Deploy por push a `main` (commit `55c3f3f`, ok). IndexNow desde CI: `200 for 46 URLs`.
- Verificado en producción: tutor o búsqueda ES/EN enlaza 2 veces a la nota de costo (texto + tarjeta) y corrección ES una vez (tarjeta). `astro check` sin errores; el crawl previo dio 46/46 con 200 y 0 links rotos.
- Sitemap reenviado a GSC (12:06).

### Pendientes / hipótesis para próximas corridas
- **10-23**: hojas sin rastreo con cambios que Google no vio (lista en Indexación). La prioridad es evals ES (#22) y SIED ES (#3/#30/#31). Si siguen igual, sumarles links desde las páginas que Google rastrea seguido (casos de uso tutor/búsqueda ES, migración ES, tutor o búsqueda y RAG ES, `/en/`). Las notas borradas (#13–#15) se revisan el mismo día; solo falta n8n.
- **10-29**: nota de corrección EN. "automatic grading" sigue en pos 43–48 y tira para abajo la posición media. Si no se acerca a la página 1, no perseguir el término genérico.
- **11-05**: nota de costo (title EN de 77 caracteres, CTR) y los cambios #35/#36.
- Para el dueño, siguen abiertos: Bing Webmaster Tools, `sameAs` con perfiles reales, autor con nombre para E-E-A-T, el commit `6ce459f` con atribución y los montos de comisión de Hotmart en el pilar.
- No tocar: "Otros casos" (10-26), notas, evals y corrección asistida (10-28), nota de corrección y generación de evaluaciones (10-29), aprendizajes de casos (10-30), metas de casos (11-02), cobros, hub y footer de cobros (11-03), ni la nota de costo y las notas relacionadas (11-05).

### Evolución desde el inicio del log

| Corrida | Ventana 28 d | Clics | Impresiones | Posición |
|---|---|---|---|---|
| 1 (10-05) | 09-07 → 10-05 | 4 | ~85 | ~7 (90 d: 29,5) |
| 2 (10-06) | 09-08 → 10-05 | 4 | 77 | 15,1 |
| 5 (10-09) | 09-11 → 10-08 | 4 | 82 | 14,7 |
| 6 (10-12) | 09-14 → 10-11 | 5 | 89 | 12,3 |
| 7 (10-13) | 09-15 → 10-12 | 5 | 90 | 12,2 |
| 8 (10-14) | 09-16 → 10-13 | 5 | 93 | 12,1 |
| 9 (10-15) | 09-17 → 10-14 | 5 | 90 | 12,3 |
| 10 (10-16) | 09-18 → 10-15 | 5 | 95 | 11,9 |
| 11 (10-19) | 09-21 → 10-18 | 6 | 103 | 8,6 |
| 12 (10-20) | 09-22 → 10-19 | 6 | 103 | 8,5 |
| 13 (10-21) | 09-23 → 10-20 | 8 | 107 | 8,8 |
| 14 (10-22) | 09-24 → 10-21 | 7 | 100 | ~9,8 |

---

## 2026-10-23 — Corrida 15

### Métricas generales (GSC, datos hasta 2026-10-22)

| Ventana | Clics | Impresiones | CTR | Posición |
|---|---|---|---|---|
| Últimos 28 d (09-25 → 10-22) | 7 | 108 | 6,5 % | 10,0 |
| Últimos 7 d (10-16 → 10-22) | 3 | 40 | 7,5 % | ~9,7 |
| 7 d anteriores (10-09 → 10-15) | 2 | 24 | 8,3 % | ~5,5 |

- **Segunda semana seguida de récord: 40 impresiones, un 67 % más que la anterior.** El 10-22 sumó 8. La posición media empeora por el mismo motivo que ayer: entran impresiones de páginas nuevas en posiciones bajas, como "automatic grading" (pos 45–48) y protección ES en pos 30 el 10-22.
- Nota de costo EN: 14 imp en 28 d, pos 7,7. En 7 d pasó de 2 a 8 imp, pero el 10-22 salió 3 veces en pos 11, cuando el promedio venía en 4–6. Es un solo día. Se revisa el 11-05, como estaba previsto.
- Corrección automática ES: el 10-22 tuvo 2 imp en pos 9, el mismo día que Google la volvió a rastrear. La EN suma 7 imp en pos 19,1.
- Queries visibles: las mismas 7. "how much does it cost to add ai tutoring to our university?" sigue con 6 imp en pos 7,7, y "apoyo escolar rv" con 5 imp en pos 16,6.
- Los casos suman 20 de las 108 impresiones (18 %) y 0 clics: Apoyo Escolar RV 6, Dr. La Rosa ES 4 y EN 2, Lu Apuntes ES 4 y EN 1, SIED ES 3 y EN 1.
- Por país (28 d): Argentina desktop tiene 15 imp y 5 clics (pos 6,1). Le siguen Colombia desktop (7, pos 4,9), Brasil (5), España desktop y mobile (4 + 4) y Argentina mobile (4, 1 clic).

### Indexación
- URL Inspection (32 URLs): todas las del sitemap siguen "Submitted and indexed" con Breadcrumbs válidos.
- Rastreos nuevos: generación de evaluaciones ES y corrección automática ES el 10-22, Dr. La Rosa ES el 10-21 y SIED EN el 10-20.
- **Siguen sin rastreo nuevo:** corrección asistida ES (**08-18**, la más vieja del sitio), SIED ES y evaluar tutor ES (09-16), evals EN (09-27), hub EN (09-29), migración EN y Dr. La Rosa EN (09-30), evals ES (10-01), generación de evaluaciones EN (10-02), tutor de IA EN (10-06) y protección ES (10-07) y EN (10-06).
- n8n (#13): sigue "Submitted and indexed" con último rastreo 09-29 y 1 imp el 10-08. El 301 a `/blog/` responde bien. La nota inmobiliaria EN figura "Page with redirect" (rastreada el 10-17).

### Evaluación de cambios anteriores (revisión 10-23)
- **Hojas sin rastreo: más links internos no las destraban.** Conté las páginas de origen en producción. Todas tienen entre 6 y 12, y las enlazan páginas que Google rastreó esta semana: la nota de corrección ES (10-22) enlaza a evals ES y a corrección asistida ES, y Dr. La Rosa ES (10-21) enlaza a SIED ES. El hub EN tiene 23 páginas de origen (está en el footer) y tampoco se rastrea desde el 09-29. El cuello es la demanda de rastreo de un dominio chico y nuevo. Más enlazado interno sería ruido. **No se suman links a las hojas.** La palanca que queda es autoridad externa (Bing Webmaster Tools, perfiles y menciones), que depende del dueño.
- **#13–#15 notas borradas: funcionó.** Costo de automatización, la nota inmobiliaria EN y agentes en producción ya figuran "Page with redirect". n8n se va a resolver sola en el próximo rastreo: no tiene sentido tocarla.

### Auditoría técnica (crawl de producción antes del cambio)
- 46/46 URLs con 200, canonical self, un H1 y JSON-LD que parsea. 0 links internos rotos.
- **`/casos/` y `/en/cases/` daban 404.** El breadcrumb visible de cada caso decía "Casos" y llevaba a `/#casos`, y el BreadcrumbList saltaba de Vantalogics al cliente. No había ninguna página que juntara los cuatro casos, cuando son el 18 % de las impresiones.
- **Lu Apuntes EN mostraba "1.147 pages"** con el separador de miles del español.

### GEO / SERP
- "casos de éxito plataforma educativa a medida academia online Latinoamérica": un PDF de beecrowd, una presentación de Zalvadora, notas de prensa sobre Platzi y un informe del BID. Nadie presenta casos de academias con cifras comparables una al lado de la otra.
- "custom online academy platform case study migrated from Hotmart students results": un caso de Academy of Mine (ahorro de costos, sin cifras de alumnos), FreshLearn y comparadores. La respuesta generada dice que "no hay un caso de migración de Hotmart a una plataforma propia con resultados de alumnos".
- "vantalogics" en el web search de la sesión sigue sin devolver el sitio.

### Cambios

| # | URL | Qué cambió | Por qué (dato) | Hipótesis | Métrica a mirar | Revisión |
|---|---|---|---|---|---|---|
| 37 | `/casos/` + `/en/cases/` (nuevas). También el breadcrumb y el footer de todo el sitio | Índice de casos, answer-first: "Vantalogics tiene 4 plataformas educativas a medida en producción, con más de 24.000 estudiantes en total: …" con cada caso, su cantidad de alumnos y qué es. Después vienen las tarjetas de los 4 casos, la tabla "Los casos, uno al lado del otro" (caso, estudiantes y alcance) y "Qué resolvimos en cada caso": un párrafo por caso (campo nuevo `highlight` en `src/data/cases.ts`, con datos ya publicados en las guías y notas, sin cifras nuevas) y sus guías y notas. Schema `CollectionPage` + `ItemList` que apunta al `#case-study` de cada caso + `BreadcrumbList`. El BreadcrumbList de los 8 casos pasa a tres niveles (Vantalogics › Casos › cliente). El breadcrumb visible, el link "Ver todos los casos" y "Casos" en el footer ahora llevan al índice, no a `/#casos`. La resolución de guías y notas de cada caso pasó a `src/lib/cases.ts`, sin cambiar el HTML de los casos. llms.txt suma el índice y el `highlight` de cada caso. Sitemap: 48 URLs. Sin `updated` nuevo en los casos. AR no tiene índice (noindex) y su breadcrumb sigue igual. | Los casos son el 18 % de las impresiones (20 de 108) y tienen 0 clics. La URL madre daba 404. En la SERP de casos no hay ninguna página que compare casos de academias con cifras. | El índice se indexa en 1–3 días, como las páginas del cluster de plataformas que se enlazan desde el footer. Recibe impresiones para búsquedas de casos y portfolio ("casos plataformas educativas", "custom education platform case studies"). Los motores de IA tienen una sola página citable con los 4 casos y sus cifras. | Estado en URL Inspection; impresiones y queries de las 2 URLs (28 d); que el snippet de los casos muestre "Casos" en el breadcrumb; impresiones de los 8 casos. | 2026-11-06 |
| 38 | `/en/cases/lu-apuntes/` y `/en/cases/` | "1.147 pages" → "1,147 pages" (el valor de la métrica ahora se traduce). | Era un error de formato en la versión EN. | Ninguna sobre tráfico. Es una corrección. | — | — |

No se tocó ninguna página bloqueada. El texto de los casos no cambió (salvo el #38), así que no se mezcla con "Otros casos" (#31, 10-26), los aprendizajes (#29, 10-30) ni las metas (#30, 11-02).

### Envíos
- Deploy por push a `main` (commit `384902a`, run 39951452749, ok). IndexNow desde CI: `200 for 48 URLs`.
- Antes del push se verificó el build local: 48/48 URLs con 200, canonical self, un H1, JSON-LD válido, 57 destinos internos y 0 rotos. `astro check` sin errores. `bun run lint` tiene los mismos 5 errores que antes, en `agent/` y `ui/`, ningún archivo tocado hoy. La página se revisó renderizada en desktop y mobile (en mobile la tabla scrollea horizontal, igual que las demás del sitio).
- Verificado en producción: `/casos/` y `/en/cases/` responden 200, SIED tiene el BreadcrumbList de tres niveles, el footer de `/blog/` enlaza a `/casos/` y llms.txt incluye el índice.
- Sitemap reenviado a GSC (12:12). URL Inspection de las 2 URLs nuevas: "URL is unknown to Google", lo esperable a minutos del deploy.

### Pendientes / hipótesis para próximas corridas
- **10-24/10-25**: ver si el índice de casos se indexó. Si después de 3 días sigue "unknown", es otra señal de que el problema es la demanda de rastreo y no la estructura.
- **10-26**: "Otros casos" (#31). Con el índice publicado, el criterio pasa a ser si SIED ES se rastrea. Ya no hace falta sumarle más links.
- **10-29**: nota de corrección EN. Si "automatic grading" no se acerca a la página 1, no perseguir el término genérico.
- **10-30**: sumar `cobros-y-acceso` a `guides` de Apoyo Escolar RV y Lu Apuntes. Va a aparecer también en el índice de casos.
- **11-05**: nota de costo (title EN de 77 caracteres, CTR, la caída a pos 11 del 10-22) y los cambios #35/#36.
- **Para el dueño (es la palanca que queda para el rastreo):** dar de alta Bing Webmaster Tools, sumar a `sameAs` perfiles reales (LinkedIn de la empresa, perfil del fundador) y conseguir menciones o links desde los sitios de los clientes (por ejemplo, un "desarrollado por Vantalogics" en el footer de las 4 plataformas). Siguen abiertos el autor con nombre para E-E-A-T, el commit `6ce459f` con atribución y los montos de comisión de Hotmart en el pilar.
- No tocar: "Otros casos" (10-26), notas, evals y corrección asistida (10-28), nota de corrección y generación de evaluaciones (10-29), aprendizajes de casos (10-30), metas de casos (11-02), cobros, hub y footer de cobros (11-03), nota de costo y notas relacionadas (11-05) ni el índice de casos (11-06).

### Evolución desde el inicio del log

| Corrida | Ventana 28 d | Clics | Impresiones | Posición |
|---|---|---|---|---|
| 1 (10-05) | 09-07 → 10-05 | 4 | ~85 | ~7 (90 d: 29,5) |
| 2 (10-06) | 09-08 → 10-05 | 4 | 77 | 15,1 |
| 5 (10-09) | 09-11 → 10-08 | 4 | 82 | 14,7 |
| 6 (10-12) | 09-14 → 10-11 | 5 | 89 | 12,3 |
| 7 (10-13) | 09-15 → 10-12 | 5 | 90 | 12,2 |
| 8 (10-14) | 09-16 → 10-13 | 5 | 93 | 12,1 |
| 9 (10-15) | 09-17 → 10-14 | 5 | 90 | 12,3 |
| 10 (10-16) | 09-18 → 10-15 | 5 | 95 | 11,9 |
| 11 (10-19) | 09-21 → 10-18 | 6 | 103 | 8,6 |
| 12 (10-20) | 09-22 → 10-19 | 6 | 103 | 8,5 |
| 13 (10-21) | 09-23 → 10-20 | 8 | 107 | 8,8 |
| 14 (10-22) | 09-24 → 10-21 | 7 | 100 | ~9,8 |
| 15 (10-23) | 09-25 → 10-22 | 7 | 108 | 10,0 |

---

## 2026-10-26 — Corrida 16

### Métricas generales (GSC, datos hasta 2026-10-25)

| Ventana | Clics | Impresiones | CTR | Posición |
|---|---|---|---|---|
| Últimos 28 d (09-28 → 10-25) | 6 | 119 | 5 % | 9,3 |
| Últimos 7 d (10-19 → 10-25) | 2 | 48 | 4,2 % | 9,7 |
| 7 d anteriores (10-12 → 10-18) | 2 | 28 | 7,1 % | 6,6 |

- **Tercera semana seguida de récord: 48 impresiones, un 71 % más que la anterior.** Es también el máximo de 28 d (119). La posición media empeora por lo mismo que en las corridas 14 y 15: entran páginas nuevas en posiciones bajas ("automatic grading" en pos 43–48 y protección ES en pos 30 el 10-22).
- **Corrección automática ES es la página que más sube.** Tuvo 7 impresiones en 4 días (10-22 → 10-25), en pos 8,7–11, desde el rastreo del 10-22. Está en la parte de abajo de la página 1, pero bloqueada hasta el 10-29.
- Nota de costo EN: 14 imp en pos 6,9 en 28 d. El 10-25 tuvo 2 imp en pos 2. La caída a pos 11 del 10-22 fue un solo día. Queda bloqueada hasta el 11-05.
- Migración ES: 9 imp en pos 6,7, con 5 días seguidos de impresiones en pos 1–11. La EN suma 6 en pos 6,2 y el 10-25 salió en pos 1. Son 15 impresiones sin clics: con ese volumen, el CTR todavía no dice nada.
- Queries visibles (9): "apoyo escolar rv" tiene 8 imp en pos 17,1 hacia el caso ES. Es la marca del cliente y su propio sitio va primero, así que no se persigue. La de universidad sigue con 6 imp en pos 6,2.
- Por país (28 d vs 28 d anteriores): Argentina desktop pasa de 4 a 20 imp y de 2 a 5 clics, y su posición mejora de 25,5 a 8,1. España mobile tiene 4 imp en pos 5,5 y antes no tenía ninguna.

### Indexación
- URL Inspection (20 URLs): todas "Submitted and indexed" con Breadcrumbs válidos.
- **El índice de casos (#37) se indexó el mismo día que se publicó.** `/casos/` y `/en/cases/` figuran rastreadas el 10-23. Es la página que más rápido entró de todo el sitio.
- Casos: Apoyo Escolar RV ES 10-22 y EN 10-21, Lu Apuntes ES 10-20 y EN 10-23, Dr. La Rosa ES 10-21 y SIED EN 10-20. **SIED ES sigue en 09-16.** La inspección detallada no muestra nada raro: canonical de Google = el declarado, fetch ok, robots ok. Como única página de referencia muestra el hub.
- Sin rastreo nuevo desde la corrida 15: corrección asistida ES (08-18), hub EN (09-29), evals ES (10-01) y Dr. La Rosa EN (09-30). n8n sigue indexada con el rastreo del 09-29, y el 301 responde bien.

### Evaluación de cambios anteriores
- **#31 "Otros casos" (revisión 10-26): funcionó a medias y se consolida sin cambios.** En la semana siguiente se volvieron a rastrear 7 de los 8 casos: Dr. La Rosa ES por primera vez desde el cambio (10-21), los dos de Apoyo Escolar RV, los dos de Lu Apuntes y SIED EN. El que quedó afuera es SIED ES, justo el que buscaba destrabar. Los 8 casos sumaron 22 impresiones en 28 d (antes 20). No se le suman más links a SIED ES: ya la enlazan el índice de casos, los otros 3 casos y el hub, y el criterio del 10-23 era que el cuello está en la demanda de rastreo.
- **#37 índice de casos:** se indexó en 0 días. No tiene impresiones todavía. La revisión sigue en el 11-06.

### Auditoría técnica (crawl de producción)
- 48/48 URLs con 200, canonical self, un H1 y JSON-LD que parsea. 57 destinos internos, 0 rotos y 0 redirigidos. robots.txt sin cambios (permite los 8 bots de IA). llms.txt responde 200 e incluye los casos.
- Detalle conocido sin tocar: el title de Apoyo Escolar RV ES tiene 84 caracteres. Los títulos de los casos no cambian mientras corran el #29 y el #30.

### GEO / Bing
- **Bing ya indexa el sitio, pero solo una foto vieja.** Por primera vez desde el 10-05, `site:vantalogics.com` en DuckDuckGo (usa el índice de Bing) devuelve 10 URLs: `/`, `/en/`, `/soluciones/`, `/en/solutions/`, la solución EdTech EN, los 4 casos de uso EN, `/en/blog/` y Lu Apuntes EN. Los títulos tienen el formato viejo ("— Vantalogics"), y el índice del blog EN muestra la descripción anterior al pivot ("AI automation projects"). **No figura ninguna página del cluster de plataformas, ninguna nota ni el índice de casos.** El buscador de la sesión tampoco encuentra la guía de migración para "cómo migrar una academia online de Hotmart a plataforma propia". Su respuesta dice que nadie explica cómo exportar alumnos y accesos, que es justo lo que cubre nuestra guía.
- **Causa probable (inferida):** cada deploy le mandaba a IndexNow las 48 URLs, cambiaran o no. Eso pasaba unas 2 veces por día, porque el commit del log también desplegaba: alrededor de 40 envíos completos desde el 10-05, casi todos de URLs sin cambios. La guía de IndexNow pide avisar solo URLs agregadas, cambiadas o borradas.
- "corrección automática de cuestionarios con IA en una academia online": tesis y material docente (CATEDU, UB, Ecuador). La respuesta generada cierra con "si necesitás casos de academias privadas, esta búsqueda no los cubrió". Es el hueco que llena nuestra nota, pero solo si Bing la indexa.

### Cambios

| # | URL | Qué cambió | Por qué (dato) | Hipótesis | Métrica a mirar | Revisión |
|---|---|---|---|---|---|---|
| 39 | Todo el sitio (CI: `scripts/indexnow.mjs`, `.github/workflows/deploy.yml`) | Antes del deploy, CI baja el sitemap en producción. Después compara `<loc>` + `<lastmod>` con el del build y le avisa a IndexNow solo las URLs nuevas, las que cambiaron de `lastmod` y las borradas. Si no hay sitemap anterior, manda todas, como antes. Si nada cambió, no manda nada. Además, un push que solo toca `SEO_LOG.md` ya no dispara un deploy (`paths-ignore`). Probado en local (1 cambio → 1 URL; una URL borrada → se avisa; sin archivo anterior → 48) y en CI: "no URL changed, nothing sent". | Bing indexó 10 URLs de una foto vieja y ninguna de las páginas que más impresiones tienen en Google (cluster de plataformas, notas, casos), después de ~40 envíos completos de 46–48 URLs. ChatGPT search y Copilot dependen de ese índice. | Cada aviso a Bing pasa a ser una señal real de cambio. En 2–4 semanas, Bing indexa las páginas nuevas o actualizadas que se publiquen de acá en adelante, y refresca los títulos viejos cuando esas URLs cambien. | `site:vantalogics.com` vía DuckDuckGo (cantidad de URLs, si aparecen plataformas o notas, títulos actualizados); salida del paso IndexNow en cada deploy. | 2026-11-09 |

No se tocó contenido: todas las páginas con señal están bloqueadas por revisiones en curso, y la única libre con impresiones (migración) entró en página 1 hace una semana.

### Envíos
- Deploy por push a `main` (commit `18a793b`, run 40319883582, ok). IndexNow: "no URL changed, nothing sent", lo correcto porque no cambió ninguna página. El sitemap no se reenvió, por el mismo motivo.

### Pendientes / hipótesis para próximas corridas
- **10-28**: notas, evals y corrección asistida (#21–#23, #27).
- **10-29**: nota de corrección EN ("automatic grading" sigue en pos 43–48, así que no conviene perseguirla) y **corrección ES, la que más sube** (pos 9–11). Si se sostiene en página 1, es la candidata a recibir un link contextual desde la nota de evals o desde corrección asistida.
- **Migración (sin bloqueo, sin tocar desde el 09-23):** si sigue en pos 5–7 con más de 25 impresiones y 0 clics al 11-02, probar el title y la meta. Hueco de contenido posible: la migración por etapas (seguir vendiendo en la plataforma anterior mientras la nueva entrega el acceso), que las respuestas generadas mencionan y nuestra guía solo trata en el paso 7. Solo con evidencia del caso, sin recomendar quedarse en Hotmart.
- **11-09**: Bing (#39). Si a esa fecha sigue sin aparecer ninguna página del cluster, la palanca que queda es Bing Webmaster Tools (lo tiene que hacer el dueño), con envío manual de URLs y del sitemap.
- Para el dueño, siguen abiertos: Bing Webmaster Tools, `sameAs` con perfiles reales, autor con nombre, links desde los sitios de los clientes, el commit `6ce459f` con atribución y los montos de comisión de Hotmart en el pilar.
- No tocar: notas, evals y corrección asistida (10-28), nota de corrección y generación de evaluaciones (10-29), aprendizajes de casos (10-30), metas de casos (11-02), cobros, hub y footer de cobros (11-03), nota de costo y notas relacionadas (11-05), índice de casos (11-06) ni IndexNow (11-09).

### Evolución desde el inicio del log

| Corrida | Ventana 28 d | Clics | Impresiones | Posición |
|---|---|---|---|---|
| 1 (10-05) | 09-07 → 10-05 | 4 | ~85 | ~7 (90 d: 29,5) |
| 2 (10-06) | 09-08 → 10-05 | 4 | 77 | 15,1 |
| 5 (10-09) | 09-11 → 10-08 | 4 | 82 | 14,7 |
| 6 (10-12) | 09-14 → 10-11 | 5 | 89 | 12,3 |
| 8 (10-14) | 09-16 → 10-13 | 5 | 93 | 12,1 |
| 10 (10-16) | 09-18 → 10-15 | 5 | 95 | 11,9 |
| 11 (10-19) | 09-21 → 10-18 | 6 | 103 | 8,6 |
| 13 (10-21) | 09-23 → 10-20 | 8 | 107 | 8,8 |
| 14 (10-22) | 09-24 → 10-21 | 7 | 100 | ~9,8 |
| 15 (10-23) | 09-25 → 10-22 | 7 | 108 | 10,0 |
| 16 (10-26) | 09-28 → 10-25 | 6 | 119 | 9,3 |

---

## 2026-10-27 — Corrida 17

### Métricas generales (GSC, datos hasta 2026-10-26)

| Ventana | Clics | Impresiones | CTR | Posición |
|---|---|---|---|---|
| Últimos 28 d (09-29 → 10-26) | 7 | 125 | 5,6 % | ~9,2 |
| Últimos 7 d (10-20 → 10-26) | 3 | 49 | 6,1 % | ~9,1 |
| 7 d anteriores (10-13 → 10-19) | 2 | 32 | 6,3 % | ~7,5 |

- **Cuarta semana seguida de récord: 49 impresiones, un 53 % más que la anterior.** Los 28 d también son máximo (125). La posición sigue en ~9 por el mismo motivo que en las corridas 14 a 16: entran páginas nuevas en posiciones bajas ("automatic grading" en pos 45, el caso Apoyo Escolar RV en pos 15–22 por la marca del cliente).
- **Segundo clic no de marca del sitio: migración ES el 10-26, en pos 4.** La guía suma 10 imp en pos 6,4 y 1 clic. La EN suma 7 imp en pos 5,9, y salió en pos 1 el 10-25 y en pos 4 el 10-26. Entre las dos son 17 impresiones en 28 d.
- Corrección automática ES: 10 imp en pos 9,2 en 28 d. Tuvo impresiones 5 días seguidos (10-22 → 10-26), siempre en pos 8,7–11. Se sostiene en la parte de abajo de la página 1.
- Nota de costo EN: 14 imp en pos 6,9. "how much does it cost to add ai tutoring to our university?" tiene 6 imp en pos 6,2.
- Queries visibles (9): aparecen "sied" (2 imp en pos 22 hacia el caso EN) y "proviamo" (1 imp en pos 3, sin relación con el sitio). Las demás son las de siempre.
- Por país (28 d): Argentina desktop tiene 20 imp y 5 de los 7 clics (pos 8,1). Le siguen Colombia desktop (7, pos 4,9), España desktop (7, pos 8,1), Brasil (6) y España mobile (4, pos 5,5).

### Indexación
- URL Inspection (20 URLs): todas "Submitted and indexed" con Breadcrumbs válidos.
- Rastreos nuevos desde la corrida 16: **migración EN 10-24** (antes 09-30), **protección ES 10-24** (antes 10-07) y corrección automática EN 10-23.
- Siguen sin rastreo nuevo: corrección asistida ES (08-18), SIED ES (09-16), evals EN (09-27), hub EN (09-29), Dr. La Rosa EN (09-30) y evals ES (10-01). La inspección detallada de corrección asistida ES no muestra nada raro: fetch ok, canonical de Google = el declarado, robots ok. Es demanda de rastreo, como se concluyó el 10-23.
- n8n (#13) sigue "indexed" con el rastreo del 09-29. El 301 responde bien.

### Evaluación de cambios anteriores
- Ningún cambio llega hoy a su fecha de revisión. La próxima es mañana (10-28: #21–#23, #27).
- Migración no tiene bloqueo, pero no se toca. El criterio de la corrida 16 era probar title y meta si al 11-02 seguía con más de 25 impresiones y 0 clics. Ya tuvo su primer clic con el title actual y está subiendo. Cambiarla ahora mezclaría variables justo cuando empieza a rendir.

### Auditoría técnica (crawl de producción)
- 48/48 URLs del sitemap con 200 y `lastmod`, canonical self, un H1, JSON-LD que parsea y sin `noindex`. 49 destinos de links internos, 0 rotos y 0 redirigidos.
- robots.txt sin cambios (permite los 8 bots de IA). llms.txt responde 200 e incluye el índice de casos, migración y cobros.
- Titles largos ya conocidos y bloqueados: Apoyo Escolar RV ES (84 caracteres, metas de casos hasta el 11-02) y la nota de costo EN (77 caracteres, hasta el 11-05).

### GEO / Bing
- `site:vantalogics.com` en DuckDuckGo (índice de Bing): la misma foto vieja del 10-26, con 9 URLs (home EN, índices, solución EdTech y 3 casos de uso EN, `/soluciones/` y una URL de real estate retirada). No aparece nada del cluster de plataformas, ninguna nota ni los casos. Es lo esperable: el #39 tiene 1 día y desde entonces no se publicó ninguna página nueva que IndexNow pudiera avisar.
- "vantalogics" en el web search de la sesión sigue sin devolver el sitio (Virage Logic, Vanteon, Vantage Logistics).
- "migrar academia online de Hotmart a plataforma propia alumnos y accesos": aparecen la ayuda de Hotmart (que explica la migración inversa, hacia Hotmart Club), guiadesoftware, Capterra y b2bstack. La respuesta generada dice que "no hubo resultados sobre el proceso concreto de trasladar alumnos y sus accesos (cuentas, contraseñas, progreso y certificados)". Eso es justo lo que cubre nuestra guía, que ya gana clics en Google. El hueco no es de contenido sino de índice: ese buscador no tiene la página.
- "migrate online course students from Tiendup WooCommerce to own platform": servicios de migración de carritos (Thinkific/Teachable → WooCommerce), Tutor LMS y LearnDash. No aparece nadie que hable de Tiendup ni un caso real.

### Cambios
Ninguno. Todas las páginas con señal están bloqueadas por revisiones en curso. La única libre con impresiones, migración, acaba de dar su primer clic y no se toca. Las hojas que no se rastrean tienen entre 6 y 23 páginas de origen: sumarles links no las destrabó el 10-23 y no hay dato nuevo que cambie esa conclusión. Hacer un cambio solo para tener algo que deployar iría contra la regla de darle tiempo a Google.

### Envíos
- No hubo deploy ni cambio de URLs, así que no se mandó nada a IndexNow ni se reenvió el sitemap.

### Pendientes / hipótesis para próximas corridas
- **10-28**: notas, evals y corrección asistida (#21–#23, #27). Evals ES/EN y corrección asistida ES nunca se volvieron a rastrear después de sus cambios, así que lo más probable es que la revisión dé "no concluyente por falta de rastreo".
- **10-29**: nota de corrección. La ES se sostiene en pos 9–11 hace 5 días. Si sigue así, es la candidata a un empujón en la propia página (title o el H2 que coincida con la query, cuando aparezca una visible). La EN no persigue "automatic grading".
- **Migración**: si al 11-02 suma otro clic o sube a pos 1–3, se consolida y no se toca. Si se estanca en pos 5–7, primero el title EN y después el hueco de la migración por etapas, siempre con evidencia del caso.
- **11-09**: Bing (#39). Si a esa fecha sigue sin aparecer nada del cluster, la palanca es Bing Webmaster Tools (lo tiene que hacer el dueño).
- Para el dueño, siguen abiertos: Bing Webmaster Tools, `sameAs` con perfiles reales, autor con nombre, links desde los sitios de los clientes, el commit `6ce459f` con atribución y los montos de comisión de Hotmart en el pilar.
- No tocar: notas, evals y corrección asistida (10-28), nota de corrección y generación de evaluaciones (10-29), aprendizajes de casos (10-30), metas de casos (11-02), cobros, hub y footer de cobros (11-03), nota de costo y notas relacionadas (11-05), índice de casos (11-06) ni IndexNow (11-09).

### Evolución desde el inicio del log

| Corrida | Ventana 28 d | Clics | Impresiones | Posición |
|---|---|---|---|---|
| 1 (10-05) | 09-07 → 10-05 | 4 | ~85 | ~7 (90 d: 29,5) |
| 2 (10-06) | 09-08 → 10-05 | 4 | 77 | 15,1 |
| 5 (10-09) | 09-11 → 10-08 | 4 | 82 | 14,7 |
| 6 (10-12) | 09-14 → 10-11 | 5 | 89 | 12,3 |
| 8 (10-14) | 09-16 → 10-13 | 5 | 93 | 12,1 |
| 10 (10-16) | 09-18 → 10-15 | 5 | 95 | 11,9 |
| 11 (10-19) | 09-21 → 10-18 | 6 | 103 | 8,6 |
| 13 (10-21) | 09-23 → 10-20 | 8 | 107 | 8,8 |
| 15 (10-23) | 09-25 → 10-22 | 7 | 108 | 10,0 |
| 16 (10-26) | 09-28 → 10-25 | 6 | 119 | 9,3 |
| 17 (10-27) | 09-29 → 10-26 | 7 | 125 | ~9,2 |

---

## 2026-10-28 — Corrida 18

### Métricas generales (GSC, datos hasta 2026-10-27; el 10-27 es preliminar)

| Ventana | Clics | Impresiones | CTR | Posición |
|---|---|---|---|---|
| Últimos 28 d (09-30 → 10-27) | 7 | 137 | 5,1 % | 8,6 |
| Últimos 7 d (10-21 → 10-27) | 1 | 58 | 1,7 % | 8,2 |
| 7 d anteriores (10-14 → 10-20) | 3 | 34 | 8,8 % | 7,0 |

- **Quinta semana seguida de récord: 58 impresiones, un 71 % más que la anterior.** Los 28 d también son máximo (137). La posición media de 28 d mejora de ~9,2 a 8,6.
- **El 10-27 es el mejor día del sitio: 18 impresiones en pos 3,8**, pero el dato es preliminar (por página/país/dispositivo solo devuelve una fila). Por página: `/en/` 9 imp en pos 3,6, `/en/privacy/` 6 en pos 1,7, `/privacidad/` 3, `/en/solutions/` 3. Home más privacidad y soluciones juntas, en pos 1–5, es el patrón de sitelinks en una búsqueda de marca. Se confirma cuando el dato quede firme.
- Corrección automática ES: 12 imp en pos 8,5 en 28 d (11 en los últimos 7 d). El 10-27 salió en pos 5. La EN tuvo 2 imp en pos 2,5 ese día, la primera vez que sale en página 1 (en 28 d sigue en pos 14,5 por "automatic grading").
- Nota de costo EN: 16 imp en pos 6,5. La query de universidad sube a 7 imp en pos 5,4 (antes 6 en pos 6,2). Google la volvió a rastrear hoy.
- Migración: ES 10 imp en pos 6,6 con 1 clic. EN 9 imp en pos 5,4 (4 en los últimos 7 d, en pos 3,2).
- **Protección ES baja:** del 10-10 al 10-18 salió 5 veces en pos 1–2 (1 clic). Desde el 10-21, 4 veces en pos 8–30. Google la rastreó el 10-24. Con una impresión por día y las queries ocultas, puede ser otra query y no una caída. No se toca. Se vigila hasta el 11-04.
- Por país (28 d): USA desktop 29 imp, pos 12,1. Argentina desktop 20, pos 8,1, con 5 de los 7 clics. Brasil 7, Colombia 6 (pos 4,5) y España desktop 6. Sudáfrica tuvo 1 clic.

### Indexación
- URL Inspection (20 URLs): todas "Submitted and indexed" con Breadcrumbs válidos.
- Rastreos nuevos: nota de costo EN 10-28, tutor de IA EN 10-24, migración EN 10-24, corrección asistida EN 10-23, corrección automática ES 10-22 y EN 10-23, RAG ES 10-22, tutor de IA ES 10-21 y búsqueda semántica ES 10-21.
- Siguen sin rastreo nuevo: corrección asistida ES (08-18), evaluar tutor ES (09-16), RAG EN (09-26), evals EN (09-27), tutor o búsqueda EN (09-28) y evals ES (10-01).

### Evaluación de cambios anteriores (revisión 10-28)
- **#21 (bloque "Dónde lo construimos" en las notas): no movió los casos de uso. Se deja como está.** Desde el 10-14 Google rastreó 5 de las 10 notas indexables y 5 de los 6 casos de uso de destino, así que los links ya los vio. Aun así, los 8 casos de uso suman 5 impresiones en 28 d (assisted grading EN 3, semantic search EN 1, assessment generation EN 1). Los 4 ES tienen 0 desde el 09-23. En el período anterior parecían tener ~30, pero 17 eran de un pico de dos días (09-22 y 09-23, el día del pivot). La señal de fondo era de ~13 y ahora es 5. Las notas se quedan con esos temas: corrección automática ES suma 12 imp, mientras que corrección asistida ES no tiene ninguna. **Aprendizaje:** el link interno no genera demanda. Los casos de uso son páginas de servicio sin datos propios, y la página que tiene evidencia es la que gana. No se revierte nada: los links sirven para el usuario y para los LLMs, y no hacen daño.
- **#22 (nota de evals reorientada a educación): no concluyente.** Google no volvió a rastrear ninguna de las dos (ES 10-01, EN 09-27), así que todavía indexa la versión anterior. Tuvo 1 impresión en 28 d (ES, pos 3). Se vuelve a mirar cuando se rastree.
- **#23 y #27 (lecturas en corrección asistida): no concluyente en ES y neutral en EN.** La ES no se rastrea desde el 08-18. La EN se rastreó el 10-23 y tiene 3 imp en pos 7,3 (antes 4 en pos 5). No hay efecto medible.
- **Consecuencia para próximas corridas:** si se quiere que los casos de uso rankeen, la palanca es la evidencia y no más links. Corrección asistida y generación de evaluaciones pueden apoyarse en el caso Apoyo Escolar RV. Tutor de IA y búsqueda semántica no tienen ningún caso en producción que los respalde. No se hace hoy: los casos están bloqueados hasta el 10-30 y el 11-02, y el tema se cruza con la nota de corrección, que se revisa mañana.

### Auditoría técnica (crawl de producción)
- 48/48 URLs del sitemap con 200, canonical self, `index, follow`, un H1 y JSON-LD que parsea. robots.txt permite los 8 bots de IA y llms.txt responde 200.
- **Error encontrado: el H1 de la home pegaba dos palabras en el HTML.** Las dos líneas del titular son `<span>` que el CSS pasa a bloque, y Astro no dejaba espacio entre ellas. En el HTML crudo, que es lo que leen GPTBot, ClaudeBot, PerplexityBot y cualquier parser que no aplica CSS, quedaba "Construimos la inteligencia **detrásde** los productos educativos" y "We build the intelligence **behindeducation** products". Es la frase principal de la entidad, en la página más rastreada. Se revisaron los H1 y H2 de las 66 páginas del build y no hay otro caso.

### GEO / Bing
- No hubo lectura del índice de Bing. DuckDuckGo pidió captcha, y Bing en headless devolvió resultados que no tenían nada que ver con la búsqueda (anti-bot). No se puede comparar con el 10-27. El #39 se sigue revisando el 11-09.
- **Primer aviso real del #39:** el deploy de hoy le mandó a IndexNow solo las 2 URLs que cambiaron (`IndexNow: 200 for 2 URLs`: `/` y `/en/`). Las dos son de la foto vieja que Bing tiene del sitio, así que es la primera prueba de si un aviso puntual hace que Bing refresque una URL.

### Cambios

| # | URL | Qué cambió | Por qué (dato) | Hipótesis | Métrica a mirar | Revisión |
|---|---|---|---|---|---|---|
| 40 | `/` y `/en/` (también `/ar/`, en noindex) | Espacio entre las dos líneas del H1 en `src/components/home/Portada.astro`. El texto visible no cambia. `HOME_UPDATED = 2026-10-28`, porque cambia el texto que ven los crawlers que no renderizan. Por eso el sitemap y el aviso a IndexNow incluyen las dos homes. | El H1 crudo decía "detrásde" y "behindeducation". La home EN es la página con más impresiones del sitio (26 en 28 d) y la que Bing tiene con un título viejo. | Los LLMs y Bing leen bien la frase de la entidad. Bing vuelve a rastrear la home por el aviso puntual y actualiza el título y la descripción. En Google no debería verse nada (renderiza con CSS). | Título y descripción de la home en Bing (`site:vantalogics.com`, cuando se pueda leer sin captcha); la salida de IndexNow ya dio 200. | 2026-11-09 (junto con #39) |

### Envíos
- Deploy por push a `main` (commit `94e6640`, run 40684965397, ok). En producción, los dos H1 ya salen con espacio.
- IndexNow: 200 para 2 URLs (`/`, `/en/`).
- Sitemap reenviado a GSC (12:06).

### Pendientes / hipótesis para próximas corridas
- **10-29**: nota de corrección (#25) y generación de evaluaciones (#26). La ES suma 12 imp en pos 8,5 y salió en pos 5 el 10-27. Si se sostiene en página 1, el siguiente paso es la propia página (title o el H2 de la query visible). Por ahora el link desde corrección asistida ES no sirve, porque esa página no se rastrea desde el 08-18.
- **Confirmar el 10-27** cuando el dato quede firme: si las 18 impresiones de home, privacidad y soluciones son sitelinks de una búsqueda de marca.
- **Protección ES**: si al 11-04 sigue en pos 8–30, mirar las queries con impresiones de la página y si cobros y acceso (publicada el 10-20) le está sacando alguna.
- **Migración**: mismo criterio del 10-27 (decisión el 11-02).
- **11-09**: Bing (#39 y #40). Si a esa fecha sigue sin aparecer nada del cluster, la palanca es Bing Webmaster Tools (lo tiene que hacer el dueño).
- Para el dueño, siguen abiertos: Bing Webmaster Tools, `sameAs` con perfiles reales, autor con nombre, links desde los sitios de los clientes, el commit `6ce459f` con atribución y los montos de comisión de Hotmart en el pilar.
- No tocar: nota de corrección y generación de evaluaciones (10-29), aprendizajes de casos (10-30), metas de casos (11-02), cobros, hub y footer de cobros (11-03), nota de costo y notas relacionadas (11-05), índice de casos (11-06), IndexNow y H1 de la home (11-09).

### Evolución desde el inicio del log

| Corrida | Ventana 28 d | Clics | Impresiones | Posición |
|---|---|---|---|---|
| 1 (10-05) | 09-07 → 10-05 | 4 | ~85 | ~7 (90 d: 29,5) |
| 2 (10-06) | 09-08 → 10-05 | 4 | 77 | 15,1 |
| 5 (10-09) | 09-11 → 10-08 | 4 | 82 | 14,7 |
| 6 (10-12) | 09-14 → 10-11 | 5 | 89 | 12,3 |
| 8 (10-14) | 09-16 → 10-13 | 5 | 93 | 12,1 |
| 10 (10-16) | 09-18 → 10-15 | 5 | 95 | 11,9 |
| 11 (10-19) | 09-21 → 10-18 | 6 | 103 | 8,6 |
| 13 (10-21) | 09-23 → 10-20 | 8 | 107 | 8,8 |
| 15 (10-23) | 09-25 → 10-22 | 7 | 108 | 10,0 |
| 16 (10-26) | 09-28 → 10-25 | 6 | 119 | 9,3 |
| 17 (10-27) | 09-29 → 10-26 | 7 | 125 | ~9,2 |
| 18 (10-28) | 09-30 → 10-27 | 7 | 137 | 8,6 |

---

## 2026-10-29 — Corrida 19

### Métricas generales (GSC, datos hasta 2026-10-28; el 10-28 es preliminar)

| Ventana | Clics | Impresiones | CTR | Posición |
|---|---|---|---|---|
| Últimos 28 d (10-01 → 10-28) | 7 | 142 | 4,9 % | 8,3 |
| Últimos 7 d (10-22 → 10-28) | 1 | 62 | 1,6 % | 7,1 |
| 7 d anteriores (10-15 → 10-21) | 3 | 38 | 7,9 % | 8,4 |

- **Sexta semana seguida de récord: 62 impresiones, un 63 % más que la anterior**, y con mejor posición (7,1 contra 8,4). Los 28 d también son máximo (142). El 10-28 trae 10 impresiones en pos 5,1 aunque todavía es preliminar.
- **Los clics no acompañan: 1 en la última semana.** Las impresiones nuevas son de páginas en pos 5–10 con 1–3 impresiones por día. Con un CTR esperable de 2–5 % en esas posiciones, 62 impresiones dan 1–3 clics. Todavía no es una señal de CTR bajo.
- **El 10-27 quedó firme en 18 impresiones.** Por página suman ~45 (`/en/` 9, `/en/privacy/` 6, `/privacidad/` 3, `/en/solutions/` 3 y 15 URLs más con 1–2 cada una). Muchas URLs propias sobre pocas búsquedas es un patrón de búsqueda de marca. La privacidad EN en pos 1,7, por encima de la home en pos 3,6, apunta a alguien que buscó la política de privacidad del sitio, por ejemplo una revisión de app de Meta o Google. Sin clics. No pide ninguna acción.
- Por página (28 d): `/en/` 28 imp en pos 4,2. Nota de costo EN 17 en pos 6,3. **Corrección ES 13 en pos 8,4 y corrección EN 13 en pos 12,8.** Protección ES 12 en pos 6,5. `/` 11 con 4 clics. Migración EN 10 en pos 5,6 y ES 9 en pos 6,6 con 1 clic.
- Queries visibles (7): "apoyo escolar rv" 8 imp en pos 17 hacia el caso ES (es la marca del cliente, y su propio sitio va primero). La query de universidad tiene 7 imp en pos 5,4. "automatic grading" 2 en pos 45,5 y "sied" 2 en pos 22.
- Por país (28 d): USA desktop 27 imp en pos 12,7. Argentina desktop 22 en pos 7,7, con 5 de los 7 clics. Brasil 7, Colombia 6 (pos 4,5), España 10 entre desktop y mobile.

### Indexación
- URL Inspection (20 URLs): todas "Submitted and indexed" con Breadcrumbs válidos.
- Rastreos nuevos: **home ES el 10-28**, el mismo día del arreglo del H1 (#40). **Generación de evaluaciones ES el 10-22** (antes 09-25), por el `lastmod` del #26.
- Siguen sin rastreo nuevo: corrección asistida ES (08-18), generación de evaluaciones EN (10-02), evals ES (10-01) y hub EN (09-29).

### Evaluación de cambios anteriores (revisión 10-29)
- **#25 (nota de corrección automática ES/EN): funcionó. Se consolida.** Las dos indexaron en 1–2 días y suman 26 impresiones en 28 d. Es el segundo grupo de impresiones no de marca, detrás de la nota de costo. La ES tuvo impresiones 7 días seguidos (10-22 → 10-28) en pos 5–11 y viene mejorando: pos 9 el 10-22, pos 5 el 10-27, pos 7 el 10-28. La EN cae a pos 12,8 por "automatic grading" (2 imp en pos 45). Sin esa query, sus otras 11 impresiones promedian pos ~6,9, con pos 2,5 el 10-27. Tiene 0 clics, que con 26 impresiones en pos 7–8 todavía no es una señal (lo esperable es 0,5–1 clic).
- **#26 (bloque de lecturas en generación de evaluaciones): no movió la página.** El `lastmod` provocó el rastreo de la ES (10-22), pero la página tiene 0 impresiones en ES y 1 en EN (pos 20) en 28 d. Antes tenía 9. Confirma el aprendizaje del 10-28: un link no crea demanda, y la página de servicio no tenía ningún dato propio. Se itera con evidencia (#41).
- GEO: "corrección automática de cuestionarios con IA academia online" en el buscador de la sesión sigue devolviendo material académico (UC3M, CATEDU, UMA, UOC). La respuesta generada cierra con "no encontré datos sobre precisión de la calificación de respuestas de desarrollo en entornos reales ni sobre academias online concretas". Es exactamente lo que publica nuestra nota, pero ese índice no tiene el sitio (`site:vantalogics.com` devuelve Vantage Logistics). En la query de costo de tutor IA para universidades, los citados siguen siendo ibl.ai, quadc y liveinthefuture, todos vendedores con cifras.

### Auditoría técnica (crawl de producción)
- 48/48 URLs del sitemap con 200 y `lastmod`, canonical self, un H1, JSON-LD que parsea y sin `noindex`. 49 destinos de links internos, 0 rotos y 0 redirigidos. robots.txt permite los 8 bots de IA. llms.txt y la clave de IndexNow responden 200.
- Ya conocidos, sin cambio hoy: titles de casos de 71–84 caracteres (bloqueados hasta el 11-02), nota de costo EN de 77 (hasta el 11-05) y descriptions de 166–206 caracteres en 9 páginas (notas, solución EdTech y generación de evaluaciones). Se van a corregir cuando cada página se toque por otro motivo, no como cambio aislado.

### Cambios

| # | URL | Qué cambió | Por qué (dato) | Hipótesis | Métrica a mirar | Revisión |
|---|---|---|---|---|---|---|
| 41 | `/soluciones/edtech-y-plataformas-educativas/generacion-de-evaluaciones/` y `/correccion-asistida/` + EN (AR también, en noindex) | Una FAQ nueva en cada página, con datos del caso Apoyo Escolar RV ya publicados en la nota #25 (sin cifras nuevas). Generación: "¿Cómo se detecta una pregunta con la respuesta correcta mal cargada?", con 581 preguntas, 97,8 % de coincidencia y al menos 4 de 13 desacuerdos con la clave mal. Corrección asistida: "¿Y si las respuestas de desarrollo son números o fórmulas?", con el 99,4 % de 5.563 que se corrige contra una clave y el 0,6 % que queda para la docente. Esta segunda FAQ además delimita para qué sirve la rúbrica, sin competir con la nota. El texto entra al FAQPage. `updated: 2026-10-29` en las dos. | Revisión de #26: generación tiene 1 imp en 28 d (antes 9) aunque la ES se rastreó. Corrección asistida tiene 3 imp (EN, pos 7,3) y la ES no se rastrea desde el 08-18. Aprendizaje del 10-28: ganan las páginas que tienen evidencia propia, no las que tienen más links. Eran las dos páginas de servicio sin un solo dato. | El `lastmod` hace que Google rastree las 4 URLs (sobre todo corrección asistida ES y generación EN, que llevan semanas sin rastreo). Las páginas pasan a tener un dato citable y vuelven a recibir impresiones en temas de evaluación. La nota no debería perder posición, porque las FAQ responden a otra pregunta. | Último rastreo de las 4 URLs; impresiones y posición de las dos páginas de servicio y de la nota de corrección ES/EN (28 d). | 2026-11-12 |
| 42 | `/blog/correccion-automatica-de-cuestionarios-con-ia/` + EN | Solo la meta description. Antes no tenía cifras ("Medimos dónde se equivoca la IA…"). Ahora: "5.563 respuestas reales: el 99,4 % se corrige contra una clave verificada. Cuando la IA ponía la nota, el 43 % de los alumnos tuvo un veredicto inconsistente." (158 caracteres; EN 159). No cambian title, contenido ni `lastmod`, porque el texto de la nota es el mismo y Google la rastrea cada semana (10-22 y 10-23). | 26 impresiones en pos 7–8 y 0 clics en 28 d. Era la única página con impresiones cuya meta no tenía ningún dato, después del #30 en casos. Es la variable más liviana: el title, que pesa en el ranking, no se toca mientras la ES sube. | Más CTR cuando la nota aparece en página 1, y un snippet citable para motores de IA. | CTR e impresiones de la nota ES/EN; que el snippet de Google muestre la meta nueva. | 2026-11-12 |

### Envíos
- Deploy por push a `main` (commit `cfac7c5`, run 40870487918, ok). En producción ya salen las dos FAQ y las metas nuevas.
- IndexNow: 200 para 4 URLs (las 4 páginas de servicio). La nota no se avisó porque su `lastmod` no cambió.
- Sitemap reenviado a GSC (12:06).

### Pendientes / hipótesis para próximas corridas
- **10-30**: aprendizajes de casos (#29).
- **11-02**: metas de casos (#30) y migración. Mismo criterio que el 10-27: si suma otro clic o sube a pos 1–3, se consolida y no se toca. Si se estanca en pos 5–7, primero el title EN.
- **11-04**: protección ES. Si sigue en pos 8–30, mirar sus queries y si cobros le saca alguna.
- **Nota de corrección**: si la ES llega a pos 1–5 sostenida y aparece una query visible, el siguiente paso es el title o el H2 de esa query. La EN no persigue "automatic grading".
- **11-09**: Bing (#39 y #40). Si a esa fecha sigue sin aparecer nada del cluster, la palanca es Bing Webmaster Tools, y lo tiene que hacer el dueño. Hoy el bloqueo de GEO es claramente de índice: el buscador de la sesión no tiene el sitio, y su respuesta dice que falta justo lo que publicamos.
- Para el dueño, siguen abiertos: Bing Webmaster Tools, `sameAs` con perfiles reales, autor con nombre, links desde los sitios de los clientes, el commit `6ce459f` con atribución y los montos de comisión de Hotmart en el pilar.
- No tocar: aprendizajes de casos (10-30), metas de casos (11-02), cobros, hub y footer de cobros (11-03), nota de costo y notas relacionadas (11-05), índice de casos (11-06), IndexNow y H1 de la home (11-09), páginas de servicio de evaluación y meta de la nota de corrección (11-12).

### Evolución desde el inicio del log

| Corrida | Ventana 28 d | Clics | Impresiones | Posición |
|---|---|---|---|---|
| 1 (10-05) | 09-07 → 10-05 | 4 | ~85 | ~7 (90 d: 29,5) |
| 2 (10-06) | 09-08 → 10-05 | 4 | 77 | 15,1 |
| 5 (10-09) | 09-11 → 10-08 | 4 | 82 | 14,7 |
| 6 (10-12) | 09-14 → 10-11 | 5 | 89 | 12,3 |
| 8 (10-14) | 09-16 → 10-13 | 5 | 93 | 12,1 |
| 10 (10-16) | 09-18 → 10-15 | 5 | 95 | 11,9 |
| 11 (10-19) | 09-21 → 10-18 | 6 | 103 | 8,6 |
| 13 (10-21) | 09-23 → 10-20 | 8 | 107 | 8,8 |
| 15 (10-23) | 09-25 → 10-22 | 7 | 108 | 10,0 |
| 16 (10-26) | 09-28 → 10-25 | 6 | 119 | 9,3 |
| 17 (10-27) | 09-29 → 10-26 | 7 | 125 | ~9,2 |
| 18 (10-28) | 09-30 → 10-27 | 7 | 137 | 8,6 |
| 19 (10-29) | 10-01 → 10-28 | 7 | 142 | 8,3 |

---

## 2026-10-30 — Corrida 20

### Métricas generales (GSC, datos hasta 2026-10-29; el 10-29 es preliminar)

| Ventana | Clics | Impresiones | CTR | Posición |
|---|---|---|---|---|
| Últimos 28 d (10-02 → 10-29) | 7 | 158 | 4,4 % | 7,9 |
| Últimos 7 d (10-23 → 10-29) | 1 | 72 | 1,4 % | ~6,1 |
| 7 d anteriores (10-16 → 10-22) | 3 | 41 | 7,3 % | ~9,5 |

- **Séptima semana seguida de récord: 72 impresiones, un 76 % más que la anterior, y la posición mejora de ~9,5 a ~6,1.** Los 28 d también son máximo (158, posición 7,9). El 10-29 trae 19 impresiones en pos 5,1, el mejor día junto con el 10-27, aunque todavía es preliminar.
- **La nota de costo EN es la página que más crece.** Suma 25 impresiones en 28 d (antes 17) en pos 5,1. En la última semana tuvo 13 en pos 2,6, contra 8 en pos 7,2 la semana anterior, y el 10-29 sacó 8 en pos 2,5. La query de universidad ("how much does it cost to add ai tutoring to our university?") llega a 9 impresiones en pos 4,7, y salió en pos 1–2 el 10-25, 10-27 y 10-29. **0 clics.** Con 13 impresiones en pos ~2,6, lo esperable es 1–2 clics, y la probabilidad de que salgan 0 por azar es de ~20 %. Hay que mirarlo, pero todavía no alcanza para afirmar que el CTR es bajo. Sigue bloqueada hasta el 11-05 (ver Decisiones).
- Corrección automática: ES 17 imp en pos 8,5 y EN 17 en pos 11,6. El 10-29 tuvieron 4 cada una, en pos 8,8 y 7,8. Sin "automatic grading" (2 imp en pos 45,5), la EN promedia pos ~8,1.
- Migración: ES 9 imp en pos 6,3 con 1 clic. EN 10 en pos 5,6 (5 en la última semana, en pos 4). Protección ES: 12 imp en pos 6,5. En la última semana tuvo 5 en pos 6,6, mejor que la anterior (8,6). Los 3 días del 10-28 salieron en pos 4,7.
- Queries visibles (8): universidad 9 imp, "apoyo escolar rv" 8 hacia el caso ES en pos 17,1 (y 1 hacia el EN en pos 6), "automatic grading" 2, "sied" 2 en pos 22. El resto tiene 1 cada una.
- Países (28 d): USA 32 imp en pos 11,6 y sin clics. Argentina 25 en pos 8,2, con 6 de los 7 clics. Brasil 7, Sudáfrica 5 (1 clic), Canadá 4 y Chile 4. Dispositivos: desktop 109 imp con 6 clics, mobile 45 con 1 clic (pos 6,2).

### Indexación
- URL Inspection (20 URLs): todas "Submitted and indexed" con Breadcrumbs válidos. Sitemap: 48 URLs, 0 errores, descargado el 10-29 a las 12:06.
- Rastreos nuevos: **caso Apoyo Escolar RV ES el 10-29 y EN el 10-30** (#29), **home EN el 10-30**, nota de costo ES el 10-29.
- **Corrección asistida ES no se rastrea desde el 08-18.** Tuvo dos cambios de `lastmod` (10-15 y 10-29) y 8 links internos desde páginas que Google sí rastrea (nota de corrección, hub, solución EdTech, otras 3 páginas de servicio). Inspección detallada: el canonical de Google es el propio, el fetch es "SUCCESSFUL", y `referring_urls` está vacío. No es un problema técnico, es la prioridad de rastreo que Google le da a una página sin impresiones desde el 09-23. Siguen sin rastrear su versión actual, además: generación de evaluaciones EN (10-02), hub EN (09-29, actualizado el 10-20) y protección EN (10-06, esta sí está al día).
- La API no permite pedir indexación. La única palanca que queda es "Solicitar indexación" desde la UI de GSC, y no hay sesión de Google en `playwright-cli`: pasa al dueño (ver Pendientes).

### Evaluación de cambios anteriores (revisión 10-30)
- **#29 (bloque "Lo que aprendimos en este proyecto" en Apoyo Escolar RV y Lu Apuntes): cumplió la parte de rastreo. Se consolida.** Google rastreó los 4 casos después del cambio (Lu Apuntes ES el 10-20 y EN el 10-23, Apoyo Escolar RV ES el 10-29 y EN el 10-30), cuando antes ninguno se rastreaba desde el 10-05. Migración ES se rastreó el 10-19 y la EN el 10-24 (antes, el 09-30). Las guías de destino suben o se sostienen: migración EN de ~6 a 10 imp en 28 d, migración ES estable en 9 con 1 clic, protección ES estable en 12 con mejor posición en la última semana, y corrección ES/EN de 13 a 17 cada una. No se puede atribuir la suba solo al bloque, porque cada página tiene sus propios cambios (#25, #41, #42), pero no hay ninguna señal negativa. El bloque queda. Que SIED y Dr. La Rosa sigan sin bloque es correcto: no hay ninguna nota con datos suyos.

### Auditoría técnica (crawl de producción)
- 48/48 URLs del sitemap con 200, canonical self, un H1, JSON-LD que parsea y sin `noindex`. 57 destinos de links internos, 0 rotos y 0 redirigidos. Ninguna URL indexable tiene menos de 6 links internos de entrada. robots.txt permite los 8 bots de IA y llms.txt responde 200.
- Sin cambios respecto del 10-29: titles de casos de 71–84 caracteres (bloqueados hasta el 11-02), nota de costo EN de 77 (hasta el 11-05) y descriptions de 164–206 caracteres en 12 páginas, casi todas con 0–3 impresiones. Mismo criterio: se corrigen cuando la página se toque por otra razón.

### GEO
- "how much does it cost to add AI tutoring to our university per student" (buscador de la sesión): citan a ibl.ai (3 posts: "what AI tutoring actually costs", "per seat vs usage"), quadc, liveinthefuture, callsphere y la Western University. La respuesta generada se apoya en dos ideas que nuestra nota ya trabaja: usuarios activos contra matriculados ("solo el 10–15 % usa la tutoría") y costo por uso contra licencia por asiento. Todos los citados publican precios en USD, que es justo lo que este sitio no hace (regla del dueño). Nuestra ventaja es el método y el ratio de 126×. Ese índice todavía no tiene el sitio (`site:vantalogics.com` vuelve a dar Vantage Logistics y similares). Es el mismo bloqueo de índice del 10-29, y se revisa el 11-09.
- Para el 11-05, la nota EN puede sumar una sección "active vs enrolled" y "per seat vs usage", explicadas con ratios y sin montos. Es lo que la respuesta generada cita de otros y la query de universidad pide.

### Cambios
- **Ninguno en el sitio.** Las páginas con señal están bloqueadas por revisiones en curso: nota de costo (11-05), casos (11-02), hub y cobros (11-03), páginas de evaluación y nota de corrección (11-12). La auditoría no encontró errores. Las páginas sin bloqueo tienen 0–3 impresiones, así que cualquier cambio sería una suposición, no un dato. Cambiar el title de la nota de costo hoy mezclaría esa variable con #35/#36 justo cuando la página pasó de pos 7 a pos 2–3.

### Decisiones para la nota de costo EN (11-05)
- Si llega a 20 o más impresiones en pos ≤ 3 sin clics, se cambia el title a uno de ≤ 60 caracteres que hable de la query de universidad (hoy tiene 77 y Google lo corta) y la meta a ≤ 155. Mismo cambio en la ES, que debe espejar.
- Si suma un clic o más, se deja el title y se evalúa la sección de activos contra matriculados (ver GEO).
- En los dos casos, el cambio de contenido va con `updated` nuevo y el de title/meta solo, sin `updated`.

### Envíos
- Sin deploy (no hubo cambios en el sitio). No se mandó IndexNow ni se reenvió el sitemap: Google ya lo bajó el 10-29 y no cambió nada.

### Pendientes / hipótesis para próximas corridas
- **11-02**: metas de casos (#30) y migración. Si migración suma otro clic o sube a pos 1–3, se consolida. Si se estanca en pos 5–7, primero el title EN.
- **11-03**: cobros, hub y footer de cobros.
- **11-04**: protección ES. En la última semana mejoró (pos 6,6). Si se sostiene, no se toca.
- **11-05**: nota de costo y #35/#36, con los criterios de arriba.
- **11-09**: Bing (#39 y #40).
- **Para el dueño (nuevo)**: en GSC → Inspección de URLs → "Solicitar indexación" de `/soluciones/edtech-y-plataformas-educativas/correccion-asistida/` (sin rastreo desde el 08-18 a pesar de dos `lastmod`), `/en/solutions/edtech-and-learning-platforms/assessment-generation/` y `/en/education-platforms/`. Así Google ve las FAQ del #41 y el link a cobros del hub EN. Son 2 minutos, y la API no lo permite.
- Para el dueño, siguen abiertos: Bing Webmaster Tools, `sameAs` con perfiles reales, autor con nombre, links desde los sitios de los clientes, el commit `6ce459f` con atribución y los montos de comisión de Hotmart en el pilar.
- No tocar: metas de casos (11-02), cobros, hub y footer de cobros (11-03), nota de costo y notas relacionadas (11-05), índice de casos (11-06), IndexNow y H1 de la home (11-09), páginas de servicio de evaluación y meta de la nota de corrección (11-12).

### Evolución desde el inicio del log

| Corrida | Ventana 28 d | Clics | Impresiones | Posición |
|---|---|---|---|---|
| 1 (10-05) | 09-07 → 10-05 | 4 | ~85 | ~7 (90 d: 29,5) |
| 2 (10-06) | 09-08 → 10-05 | 4 | 77 | 15,1 |
| 5 (10-09) | 09-11 → 10-08 | 4 | 82 | 14,7 |
| 6 (10-12) | 09-14 → 10-11 | 5 | 89 | 12,3 |
| 8 (10-14) | 09-16 → 10-13 | 5 | 93 | 12,1 |
| 10 (10-16) | 09-18 → 10-15 | 5 | 95 | 11,9 |
| 11 (10-19) | 09-21 → 10-18 | 6 | 103 | 8,6 |
| 13 (10-21) | 09-23 → 10-20 | 8 | 107 | 8,8 |
| 15 (10-23) | 09-25 → 10-22 | 7 | 108 | 10,0 |
| 16 (10-26) | 09-28 → 10-25 | 6 | 119 | 9,3 |
| 17 (10-27) | 09-29 → 10-26 | 7 | 125 | ~9,2 |
| 18 (10-28) | 09-30 → 10-27 | 7 | 137 | 8,6 |
| 19 (10-29) | 10-01 → 10-28 | 7 | 142 | 8,3 |
| 20 (10-30) | 10-02 → 10-29 | 7 | 158 | 7,9 |

---

## 2026-11-02 — Corrida 21

### Métricas generales (GSC, datos hasta 2026-11-01; el 11-01 es preliminar)

| Ventana | Clics | Impresiones | CTR | Posición |
|---|---|---|---|---|
| Últimos 28 d (10-05 → 11-01) | 7 | 167 | 4,2 % | ~6,9 |
| Últimos 7 d (10-26 → 11-01) | 1 | 70 | 1,4 % | ~5,3 |
| 7 d anteriores (10-19 → 10-25) | 2 | 48 | 4,2 % | ~9,7 |

- **Octava semana seguida de récord en 28 d (167 impresiones, posición ~6,9).** La semana es casi igual a la del 10-23 → 10-29 (72), con mejor posición. Los últimos tres días bajan a 6, 8 y 3 impresiones (fin de semana, y el 11-01 todavía es preliminar). No se lee como caída hasta ver el dato firme.
- **Clics planos: 7 en 28 d, igual que en las últimas 5 corridas, y 1 en la última semana.** Las impresiones crecen en páginas en pos 4–8 con 1–3 impresiones por día, sobre todo en EN y en desktop USA, que no ha dado un clic desde el inicio del log.
- **Nota de costo EN: 31 imp en pos 4,8, 0 clics** (25 hace 3 días). La query de universidad tiene 11 imp en pos 4,1. Se decide el 11-05 con el criterio de la corrida 20.
- Corrección automática ES 21 imp en pos 8,4, EN 17 en pos 11,6, las dos sin clics. Protección ES 12 en pos 6,5 con 1 clic. Hub ES 9 en pos 4,4.
- Queries visibles (7): universidad 11, "apoyo escolar rv" 8 hacia el caso ES en pos 17,1, "automatic grading" 2 en pos 45,5, "sied" 2 en pos 22 y tres con 1 impresión ("graded quiz: model development", "proviamo").

### Indexación
- URL Inspection (20 URLs): todas "Submitted and indexed" con Breadcrumbs válidos. Sitemap: 48 URLs, todas con `lastmod`.
- Rastreos nuevos: **generación de evaluaciones EN el 10-31** (sin rastreo desde el 10-02; ya incluye la FAQ del #41), caso SIED EN el 10-31, home ES el 10-31, home EN y hub ES el 10-30, nota de costo EN el 10-30.
- Siguen sin rastreo de su versión actual: **corrección asistida ES (08-18)**, **SIED ES (09-16)** y hub EN (09-29). Las tres siguen en la lista para que el dueño pida indexación desde la UI.

### Evaluación de cambios anteriores (revisión 11-02)
- **#30 (meta propia por caso): neutral. Se consolida, sin más cambios.** Desde el 10-19 los casos suman ~18 impresiones en 14 días (antes ~11 en los 14 anteriores), pero con 0 clics. Casi todas son búsquedas de la marca del cliente: "apoyo escolar rv" en pos 15–24, donde el sitio propio del cliente va primero, y "sied" en pos 22. Para una búsqueda de navegación en pos 15–22 no hay snippet que dé clics, así que el CTR de los casos no sirve para medir la meta. La meta queda porque es la que leen llms.txt y los LLMs. **Aprendizaje:** los casos no van a traer clics desde Google por sí solos. Su papel es dar evidencia a las guías y a las notas (#29), que es donde están las impresiones no de marca.
- **Migración: estancada, se aplica el criterio del 10-27.** No sumó otro clic desde el del 10-26 ni llegó a pos 1–3. En 28 d, ES tiene 11 imp en pos 7,9 con 1 clic (la última semana bajó a pos ~9,8, con 2 imp en pos 15 el 10-31) y EN 11 imp en pos 5,4 con 0 clics (la última semana, 5 en pos ~4,4). El paso fijado era "primero el title EN" (#43).

### Auditoría técnica (crawl de producción)
- 48/48 URLs del sitemap con 200, canonical self, un H1, JSON-LD que parsea y sin `noindex`. 57 destinos de links internos, 0 rotos y 0 redirigidos. robots.txt permite los 8 bots de IA y llms.txt responde 200.
- El commit `c09e201` (Astro 7.3.8, sharp, zod por CVE) entró hoy en producción sin cambios en el HTML: el build da las mismas 66 páginas.

### GEO / SERP
- "how to migrate online courses from Hotmart to your own platform without losing students" (buscador de la sesión): el resultado lo dominan las ayudas de Hotmart para migrar **hacia** Hotmart Club, Fiverr, y guías de migración de vendedores (Teachery, Ruzuku, Circle, SchoolMaker, Heights) entre plataformas SaaS. La respuesta generada cierra con que no encontró "un método para exportar desde Hotmart ni si los datos de ventas se pueden exportar". La ES ("migrar academia online de Hotmart a plataforma propia") dice lo mismo: "no encontré guías sobre cómo exportar alumnos o contenido desde Hotmart". Es justo la primera sección de nuestra guía ("Qué se puede sacar de cada plataforma"), pero ese índice no tiene el sitio. Se sigue el 11-09 con Bing.
- Las dos respuestas citan el "solapamiento de 2 a 4 semanas" entre plataformas. Nuestra guía lo trata en el paso 7 y en el punto 10 del checklist, sin un nombre propio. Es el hueco que ya anotó la corrida 16 (migración por etapas). Queda para después de medir el #43.

### Cambios

| # | URL | Qué cambió | Por qué (dato) | Hipótesis | Métrica a mirar | Revisión |
|---|---|---|---|---|---|---|
| 43 | `/en/education-platforms/migration/` | Solo title y meta. Title: "Migrate your academy from Hotmart, Tiendup or WordPress \| Vantalogics" (70 caracteres, Google lo corta) → "Migrate your academy off Hotmart or WordPress \| Vantalogics" (59). Tiendup sale del title EN porque es una plataforma argentina que el público en inglés no busca. Sigue en el H1, la meta y el cuerpo. Meta sin ningún dato → "What Hotmart, Tiendup and WooCommerce let you export, how purchases become course access, and the 7 steps we used with an academy of 22,000+ students." (150). El dato es el que ya está publicado en el caso. Sin `updated`, porque el contenido no cambia (mismo criterio que #42). **La ES no se toca:** tiene el único clic de la guía con el title actual, y el criterio del 10-27 era probar primero en EN para no mezclar variables. Si el EN mejora, se espeja el 11-16. | EN: 11 imp en pos 5,4 y 0 clics en 28 d, estancada en pos 4–7 desde el 10-08. El title superaba el ancho que muestra Google y la meta era la única del cluster de plataformas sin una cifra (protección y cobros tienen). | Title completo en el snippet y meta con un dato concreto: el CTR de la guía EN pasa de 0 a algún clic cuando sale en pos 3–5. La posición no debería moverse, porque el title conserva "migrate", "academy", "Hotmart" y "WordPress". | CTR, impresiones y posición de la guía EN (28 d); que el snippet muestre el title nuevo. | 2026-11-16 |

### Envíos
- Deploy por push a `main` (commit `cf613ee`, run 41441741069, ok). En producción ya salen el title y la meta nuevos.
- IndexNow desde CI: "no URL changed, nothing sent", como se esperaba, porque el `lastmod` no cambió. Se mandó a mano la URL de la guía EN: 200.
- Sitemap reenviado a GSC (12:05).
- **Error de proceso:** el primer commit de la corrida (`da35d17`) llevaba la línea `Co-Authored-By`, que las reglas globales del dueño prohíben. Se corrigió con `--amend` y `--force-with-lease` a los segundos de pushearlo, antes de que nadie lo bajara. El deploy de ese commit quedó cancelado. Ningún commit de esta corrida lleva atribución.

### Pendientes / hipótesis para próximas corridas
- **11-03**: cobros, hub y footer de cobros (#32–#34). Cobros ES tiene 2 imp en pos 6 y EN 1 en pos 2 en 28 d, y el hub EN no se rastrea desde el 09-29.
- **11-04**: protección ES. Sigue en 12 imp en pos 6,5 con 1 clic. Si se sostiene, no se toca.
- **11-05**: nota de costo (#35/#36), con los criterios de la corrida 20. Ya pasó las 20 impresiones (31), pero en pos 4,8. Hay que mirar cuántas salieron en pos ≤ 3.
- **11-09**: Bing (#39 y #40).
- **11-12**: páginas de servicio de evaluación (#41) y meta de la nota de corrección (#42). Generación de evaluaciones EN ya se rastreó (10-31).
- **11-16**: title y meta de migración EN (#43). Si mejora, se espeja en la ES. Si no, la siguiente palanca es la sección de migración por etapas (ver GEO).
- **Indexación pedida (11-02, después de la corrida):** el MCP `gsc` ahora tiene `request_indexing`, que maneja el botón "Solicitar indexación" de GSC desde el Chrome del VPS. Se pidió para corrección asistida ES (sin rastreo desde el 08-18), SIED ES (desde el 09-16) y el hub EN (desde el 09-29; ya tenía un pedido anterior). Las tres respondieron "Indexing requested". **Revisar el 11-05 si se rastrearon.** Desde ahora la indexación la pide cada corrida, con un cupo de ~10 por día, y deja de ser tarea del dueño.
- Para el dueño, siguen abiertos: Bing Webmaster Tools; `sameAs` con perfiles reales; autor con nombre; links desde los sitios de los clientes; el commit `6ce459f` con atribución, y los montos de comisión de Hotmart en el pilar.
- No tocar: cobros, hub y footer de cobros (11-03), nota de costo y notas relacionadas (11-05), índice de casos (11-06), IndexNow y H1 de la home (11-09), páginas de servicio de evaluación y meta de la nota de corrección (11-12), migración EN (11-16).

### Evolución desde el inicio del log

| Corrida | Ventana 28 d | Clics | Impresiones | Posición |
|---|---|---|---|---|
| 1 (10-05) | 09-07 → 10-05 | 4 | ~85 | ~7 (90 d: 29,5) |
| 2 (10-06) | 09-08 → 10-05 | 4 | 77 | 15,1 |
| 5 (10-09) | 09-11 → 10-08 | 4 | 82 | 14,7 |
| 6 (10-12) | 09-14 → 10-11 | 5 | 89 | 12,3 |
| 8 (10-14) | 09-16 → 10-13 | 5 | 93 | 12,1 |
| 10 (10-16) | 09-18 → 10-15 | 5 | 95 | 11,9 |
| 11 (10-19) | 09-21 → 10-18 | 6 | 103 | 8,6 |
| 13 (10-21) | 09-23 → 10-20 | 8 | 107 | 8,8 |
| 15 (10-23) | 09-25 → 10-22 | 7 | 108 | 10,0 |
| 16 (10-26) | 09-28 → 10-25 | 6 | 119 | 9,3 |
| 17 (10-27) | 09-29 → 10-26 | 7 | 125 | ~9,2 |
| 18 (10-28) | 09-30 → 10-27 | 7 | 137 | 8,6 |
| 19 (10-29) | 10-01 → 10-28 | 7 | 142 | 8,3 |
| 20 (10-30) | 10-02 → 10-29 | 7 | 158 | 7,9 |
| 21 (11-02) | 10-05 → 11-01 | 7 | 167 | ~6,9 |

---

## 2026-11-03 — Corrida 22

### Métricas generales (GSC, datos hasta 2026-11-02; el 11-02 es preliminar)

| Ventana | Clics | Impresiones | CTR | Posición |
|---|---|---|---|---|
| Últimos 28 d (10-06 → 11-02) | 7 | 182 | 3,8 % | ~7,0 |
| Últimos 7 d (10-27 → 11-02) | 0 | 81 | 0 % | ~5,7 |
| 7 d anteriores (10-20 → 10-26) | 3 | 49 | 6,1 % | ~9,1 |

- **Novena semana seguida de récord en 28 d: 182 impresiones (167 ayer).** La semana suma 81 impresiones, un 65 % más que la anterior, con mejor posición (9,1 → 5,7). El 11-02 trae 17 impresiones aunque es preliminar: la baja del fin de semana (6, 8 y 3) no era una caída.
- **0 clics en la última semana, por primera vez desde que hay volumen.** Los 7 clics de 28 d son los mismos de siempre: 6 de Argentina y 1 de Sudáfrica, casi todos a la home ES (4 de 9 impresiones, pos 1,8). Las impresiones nuevas son EN, desktop y fuera de LatAm: USA ya tiene 37 en pos 7,4 y **ningún clic desde el inicio del log**.
- **Nota de costo EN: 37 imp en pos 5,3 (23 en la última semana, en pos 4,3), 0 clics.** Por día: pos 2,5 el 10-29 (8 imp), 3 el 10-31 (4) y 8 el 11-02 (6). La query de universidad está en 11 imp en pos 4,1. Se decide el 11-05.
- Corrección automática: **la EN mejora** (20 imp en 28 d; en la última semana 12 en pos 6,5, antes promediaba 11,6) y la ES está en 21 en pos 8,4 (11 en pos 7,7 la última semana). Sin clics.
- Migración ES sube a 15 imp en pos 8 (11 hace un día), con 4 el 11-02 en pos 8,2. EN 11 en pos 5,4.
- Queries visibles (9): universidad 11, "apoyo escolar rv" 8 + 1, "automatic grading" 2, "sied" 2 y cuatro con 1 ("graded quiz: model development", "lu apuntes", "luapuntes", "proviamo").
- Dispositivos (28 d): desktop 123 imp con 6 clics, mobile 54 con 1, tablet 5.
- Nota técnica: `get_advanced_search_analytics` ordena por impresiones solo dentro de la página que devuelve, así que con `row_limit` bajo un país grande (USA) puede no salir primero. Hay que pedir todas las filas.

### Indexación
- URL Inspection (20 URLs): todas "Submitted and indexed" con Breadcrumbs válidos. La API cortó por timeouts y errores SSL varias veces; se completó reintentando de a una.
- **Los tres pedidos de indexación del 11-02 funcionaron:** corrección asistida ES se rastreó el 11-02 (no se rastreaba desde el 08-18, a pesar de dos `lastmod` y 8 links internos), SIED ES el 11-02 (desde el 09-16) y el hub EN el 11-03 (desde el 09-29). **Aprendizaje:** para páginas sin impresiones que Google no prioriza, "Solicitar indexación" logra en 1 día lo que `lastmod` + links no lograron en 2 meses. Desde ahora es la primera palanca cuando una página cambiada no se rastrea en una semana.
- Otros rastreos nuevos: generación de evaluaciones ES el 11-01, corrección asistida EN el 11-03, nota de evaluar un tutor EN el 11-01.
- Cambiaron y Google todavía no los releyó: **migración EN** (title y meta del #43, 11-02; último rastreo 10-24) y **nota de corrección ES/EN** (meta del #42, 10-29; últimos rastreos 10-22 y 10-23). Se pidió indexación y respondió `quota_exceeded` en la cuenta `/u/0` (la `/u/1` no tiene acceso a la propiedad). El cupo de ayer todavía no se liberó. Se reintenta mañana.
- Cobros ES/EN: indexadas desde el 10-20 (día de publicación) y sin rastreo nuevo, que es correcto porque el contenido no cambió.

### Evaluación de cambios anteriores (revisión 11-03)
- **#32 (guía de cobros y acceso ES/EN): indexó, pero todavía no tiene demanda. Se consolida sin cambios.** Las dos URLs se indexaron el mismo día de la publicación (10-20), como #4 y #25. En 14 días tienen 3 impresiones: ES 2 en pos 6 (una en pos 10 la última semana) y EN 1 en pos 2 (10-27). La guía de migración y la de protección tardaron 3–4 semanas en pasar de 1–2 impresiones a 10 o más, así que 3 impresiones a los 14 días están dentro de lo esperable. El contenido ya responde lo que la SERP no responde (ver GEO). Cambiarlo ahora sería mover una página sin ningún dato. Se vuelve a mirar el 11-17.
- **#33 (link desde el hub ES/EN): cumplió.** La guía nueva se descubrió en el día. El hub EN no se rastreó por el `lastmod` (lo logró el pedido de indexación del 11-02, ver arriba). El hub ES sigue en pos ~5 (7 imp en 28 d, antes 9 en pos 4,4): no se movió, que era la hipótesis.
- **#34 (cobros en el footer): neutral.** Ninguna señal medible con 3 impresiones. Queda, porque es coherente con migración y protección, que también están en el footer.

### Auditoría técnica (crawl de producción)
- 48/48 URLs del sitemap con 200, canonical self, un H1, JSON-LD que parsea y sin `noindex`. 48 destinos de links internos, 0 rotos y 0 redirigidos. La página con menos links internos de entrada tiene 6. robots.txt permite los 8 bots de IA y llms.txt responde 200.
- Sin cambios: titles de 66–84 caracteres y descriptions de 164–206 en las páginas ya conocidas. Mismo criterio: se corrigen cuando la página se toque por otra razón.

### GEO
- "cómo cobrar cursos online con Mercado Pago y dar acceso automático al alumno" (buscador de la sesión): la SERP la llenan ~12 páginas programáticas de OpenEduCat ("integrations/mercado-pago/boarding-school", "high-school", etc.), el plugin de Moodle `enrol_mpcheckoutpro`, un post de Shopify sobre medios de pago y un reglamento de la UTN. La respuesta generada abre con "no encontró una guía paso a paso específica para vender cursos con Mercado Pago y dar acceso automático" y termina recomendando "una plataforma que reciba la notificación de pago (webhook/IPN)". Es justo el centro de nuestra guía (webhook, conciliación, avisos repetidos). Es el mismo patrón de migración y corrección: el hueco existe y lo cubrimos, pero ese índice no tiene el sitio.
- "vantalogics plataformas educativas": 0 resultados del sitio. El bloqueo sigue siendo de índice (Bing), y se revisa el 11-09.
- IndexNow manual de la nota de corrección ES/EN (el cambio de meta del #42 no se había avisado porque el `lastmod` no cambió): 200.

### Cambios
- **Ninguno en el sitio.** La revisión de hoy (cobros) pide esperar, no cambiar. Las páginas con señal están bloqueadas por revisiones en curso: nota de costo (11-05), páginas de evaluación y meta de la nota de corrección (11-12), migración EN (11-16). Las páginas sin bloqueo tienen 0–9 impresiones, casi todas de marca. Lo útil de hoy era de índice: confirmar que el pedido de indexación funciona y avisar a Bing del cambio de meta.

### Envíos
- Sin deploy. IndexNow: 200 para las 2 URLs de la nota de corrección.
- Pedido de indexación de migración EN y nota de corrección ES/EN: `quota_exceeded`. Pasa a mañana.

### Pendientes / hipótesis para próximas corridas
- **11-04**: reintentar el pedido de indexación de migración EN y nota de corrección ES/EN, primero. Después, protección ES: sigue en 12 imp en pos 6,5 con 1 clic (4 en pos 5,8 la última semana). Si se sostiene, no se toca.
- **11-05**: nota de costo (#35/#36). Criterio de la corrida 20. En la última semana salió 23 veces en pos 4,3; hay que contar cuántas impresiones salieron en pos ≤ 3 (por día: 10-27 2 en 3,5; 10-28 1 en 3; 10-29 8 en 2,5; 10-31 4 en 3, o sea ~15) y si sigue sin clics.
- **11-09**: Bing (#39 y #40).
- **11-12**: páginas de servicio de evaluación (#41) y meta de la nota de corrección (#42). La meta solo cuenta desde que Google relea la nota.
- **11-16**: migración EN (#43). Igual: cuenta desde el rastreo.
- **11-17**: cobros ES/EN (#32). Si sigue con menos de 5 impresiones, mirar si el title ES compite con el hub por "cobrar cursos online" y si conviene un link desde la nota o el caso con más rastreo.
- **USA, 37 impresiones y 0 clics desde el inicio**: no es una página sino un público. Si el 11-05 la nota de costo EN pasa a title nuevo y sigue en 0, es la próxima línea de análisis (intención informacional pura de universidades que no buscan proveedor).
- Para el dueño, siguen abiertos: Bing Webmaster Tools; `sameAs` con perfiles reales; autor con nombre; links desde los sitios de los clientes; el commit `6ce459f` con atribución, y los montos de comisión de Hotmart en el pilar.
- No tocar: nota de costo y notas relacionadas (11-05), índice de casos (11-06), IndexNow y H1 de la home (11-09), páginas de servicio de evaluación y meta de la nota de corrección (11-12), migración EN (11-16), cobros (11-17).

### Evolución desde el inicio del log

| Corrida | Ventana 28 d | Clics | Impresiones | Posición |
|---|---|---|---|---|
| 1 (10-05) | 09-07 → 10-05 | 4 | ~85 | ~7 (90 d: 29,5) |
| 2 (10-06) | 09-08 → 10-05 | 4 | 77 | 15,1 |
| 5 (10-09) | 09-11 → 10-08 | 4 | 82 | 14,7 |
| 6 (10-12) | 09-14 → 10-11 | 5 | 89 | 12,3 |
| 8 (10-14) | 09-16 → 10-13 | 5 | 93 | 12,1 |
| 10 (10-16) | 09-18 → 10-15 | 5 | 95 | 11,9 |
| 11 (10-19) | 09-21 → 10-18 | 6 | 103 | 8,6 |
| 13 (10-21) | 09-23 → 10-20 | 8 | 107 | 8,8 |
| 15 (10-23) | 09-25 → 10-22 | 7 | 108 | 10,0 |
| 16 (10-26) | 09-28 → 10-25 | 6 | 119 | 9,3 |
| 17 (10-27) | 09-29 → 10-26 | 7 | 125 | ~9,2 |
| 18 (10-28) | 09-30 → 10-27 | 7 | 137 | 8,6 |
| 19 (10-29) | 10-01 → 10-28 | 7 | 142 | 8,3 |
| 20 (10-30) | 10-02 → 10-29 | 7 | 158 | 7,9 |
| 21 (11-02) | 10-05 → 11-01 | 7 | 167 | ~6,9 |
| 22 (11-03) | 10-06 → 11-02 | 7 | 182 | ~7,0 |

---

## 2026-11-04 — Corrida 23

### Métricas generales (GSC, datos hasta 2026-11-03; el 11-03 es preliminar)

| Ventana | Clics | Impresiones | CTR | Posición |
|---|---|---|---|---|
| Últimos 28 d (10-07 → 11-03) | 6 | 195 | 3,1 % | ~6,8 |
| Últimos 7 d (10-28 → 11-03) | 0 | 79 | 0 % | ~6,1 |
| 7 d anteriores (10-21 → 10-27) | 1 | 58 | 1,7 % | ~8,2 |

- **Décima semana seguida de récord en 28 d: 195 impresiones (182 ayer).** El 11-02 cerró en 18 y el 11-03 ya trae 15 siendo preliminar. La posición de la semana mejora de 8,2 a 6,1.
- **Clics: 6 en 28 d, uno menos que ayer, solo porque el clic del 10-06 salió de la ventana.** Van 8 días seguidos sin clics (el último fue migración ES el 10-26). Los 6 clics son de Argentina (5 desktop y 1 mobile), y 4 son de la home ES (9 imp, pos 1,8).
- **Nota de costo EN: 40 imp en pos 5,0, 0 clics** (26 en la última semana, en pos 4,5). La query de universidad tiene 9 imp en pos 2,9 en esta ventana.
- Corrección automática ES 23 imp en pos 8,0, EN 21 en pos 10,9 (en la última semana, 11 en pos 7,6, antes 4 en pos 14,8). Migración ES 16 en pos 7,6 con 1 clic, EN 11 en pos 5,4. Protección ES 15 en pos 6,4 con 1 clic. `/en/` 26 en pos 3,8 sin clics.
- Queries visibles (9), las mismas de ayer: universidad 9, "apoyo escolar rv" 8 + 1, "automatic grading" 2 (pos 45,5), "sied" 2 y cuatro con 1.
- Países (28 d): USA desktop 34 imp en pos 7,5 y USA mobile 6, los dos sin clics. Argentina desktop 24 con 5 clics, Argentina mobile 10 con 1. Después vienen España (14), Colombia (8) y Canadá (6).

### Indexación
- **Pedidos de indexación reintentados, los tres con respuesta "requested":** migración EN (title y meta del #43, último rastreo 10-24), nota de corrección ES (ya era un pedido repetido) y nota de corrección EN. El cupo de `/u/0` se había liberado.
- **La nota de corrección ya se releyó con la meta del #42:** ES el 11-03 y EN el 11-02. La revisión del 11-12 cuenta desde esas fechas.
- Otros rastreos nuevos: corrección asistida EN el 11-03, caso SIED ES y `/casos/` el 11-02, corrección asistida ES el 11-02 (por el pedido del 11-02).
- Sin rastreo nuevo y sin cambios pendientes: protección ES (10-24), protección EN (10-06), cobros EN (10-20) y nota de costo EN (10-30). Todas tienen la versión actual indexada.
- URL Inspection: las 16 URLs que respondieron están "Submitted and indexed" con Breadcrumbs válidos. Home ES/EN, hub EN, migración ES y cobros ES no respondieron por timeouts de la API. No cambiaron desde su último rastreo, así que no se reintentó.
- Sitemap: 48 URLs válidas, 0 errores, último download 11-02.

### Evaluación de cambios anteriores (revisión 11-04)
- **Protección ES: se sostiene y mejora. Se consolida sin cambios.** En 28 d tiene 15 imp en pos 6,4 y 1 clic (12 en pos 6,5 el 11-02). En la última semana tuvo 6 imp en pos 5,3, contra 4 en pos 14,2 la semana anterior. Las impresiones son de 1 a 3 por día, con posiciones de 1 a 10 y una suelta en 30. El criterio era "si se sostiene, no se toca".
- **Protección EN: 2 imp en 28 d (pos 5,5) contra 15 de la ES**, sin rastreo desde el 10-06. El contenido indexado es el actual, así que un pedido de indexación no cambiaría nada. La SERP en inglés (ver GEO) la ocupan universidades, LMS y vendedores de DRM, con más autoridad que este sitio. No es algo que se arregle con title o meta: hace falta que Bing y los LLMs tengan el sitio (11-09).

### Auditoría técnica (crawl de producción)
- 48/48 URLs del sitemap con 200, todas con `lastmod`, canonical self, un H1, JSON-LD que parsea y sin `noindex`. 49 destinos de links internos, 0 rotos y 0 redirigidos. robots.txt permite los 8 bots de IA y llms.txt responde 200.
- `/en/solutions/` (índice con una sola solución) tiene 9 imp en pos 4,2. La página de la solución, `/en/solutions/edtech-and-learning-platforms/`, tiene 1. Es el riesgo de canibalización que anotó la corrida 1, pero las queries están anonimizadas y son 9 impresiones. No se fusiona sin ver la query. Si llega a 20 impresiones, o si aparece una query visible compartida, se evalúa un 301 del índice a la solución o un índice con contenido propio.

### GEO
- "cómo evitar que compartan la cuenta de un curso online y descarguen los videos" (buscador de la sesión): vdocipher (2 resultados), SendPulse, VideoShield, foros de HP Academy y el Brightspace de Vanderbilt. La respuesta generada propone sesión única, streaming sin URL directa y marca de agua con el nombre del alumno. Ninguna fuente da datos de una academia real. Nuestra página es la única con cifras (1.248 alertas, falsos positivos, PDFs cifrados), pero ese índice no tiene el sitio.
- La misma búsqueda en inglés trae Vanderbilt, Knorish, Learnyst, Inkrypt, foros de Moodle y Canvas y una patente. Es el mismo patrón, y explica por qué la EN no despega en Google.

### Cambios
- **Ninguno en el sitio.** La revisión de hoy (protección ES) pedía consolidar. Las páginas con más señal tienen revisión pendiente: nota de costo (mañana), evaluación y nota de corrección (11-12), migración EN (11-16), cobros (11-17). Las páginas sin bloqueo tienen menos de 10 impresiones y queries anonimizadas. Hoy no se gastó cupo de indexación en páginas sin cambios, para guardarlo para el cambio de la nota de costo.

### Envíos
- Sin deploy, sin IndexNow y sin reenvío del sitemap (no cambió nada).
- Pedido de indexación: migración EN y nota de corrección ES/EN, las tres "requested".

### Pendientes / hipótesis para próximas corridas
- **11-05: nota de costo EN (#35/#36), con el criterio de la corrida 20.** Dato para la decisión: con datos hasta el 11-03, las impresiones en pos ≤ 3 son ~15 (10-25 2 en pos 2, 10-28 1 en 3, 10-29 8 en 2,5 y 10-31 4 en 3, más 10-27 con 2 en 3,5, en el límite), todas sin clics. El umbral es 20. Las últimas tres fechas salieron en pos 5, 8 y 4,6. Si no llega a 20, hay que decidir si el criterio de "pos ≤ 3" sigue siendo el correcto con 40 impresiones en pos 5 y 0 clics, o si alcanza con eso para probar el title de ≤ 60 caracteres (hoy tiene 77 y Google lo corta).
- **11-05**: confirmar que migración EN y la nota de corrección EN se rastrearon por el pedido de hoy.
- **11-09**: Bing (#39 y #40). Protección, migración, cobros y costo dependen de ese índice para GEO.
- **11-12**: páginas de servicio de evaluación (#41) y meta de la nota de corrección (#42), que ya está releída.
- **11-16**: migración EN (#43). **11-17**: cobros ES/EN (#32).
- `/en/solutions/` vs la página de la solución EdTech: mirar cuando pase 20 impresiones.
- Para el dueño, siguen abiertos: Bing Webmaster Tools; `sameAs` con perfiles reales; autor con nombre; links desde los sitios de los clientes; el commit `6ce459f` con atribución, y los montos de comisión de Hotmart en el pilar.
- No tocar: nota de costo y notas relacionadas (11-05), índice de casos (11-06), IndexNow y H1 de la home (11-09), páginas de servicio de evaluación y meta de la nota de corrección (11-12), migración EN (11-16), cobros (11-17), protección (consolidada; no se reabre sin un dato nuevo).

### Evolución desde el inicio del log

| Corrida | Ventana 28 d | Clics | Impresiones | Posición |
|---|---|---|---|---|
| 1 (10-05) | 09-07 → 10-05 | 4 | ~85 | ~7 (90 d: 29,5) |
| 2 (10-06) | 09-08 → 10-05 | 4 | 77 | 15,1 |
| 5 (10-09) | 09-11 → 10-08 | 4 | 82 | 14,7 |
| 6 (10-12) | 09-14 → 10-11 | 5 | 89 | 12,3 |
| 8 (10-14) | 09-16 → 10-13 | 5 | 93 | 12,1 |
| 10 (10-16) | 09-18 → 10-15 | 5 | 95 | 11,9 |
| 11 (10-19) | 09-21 → 10-18 | 6 | 103 | 8,6 |
| 13 (10-21) | 09-23 → 10-20 | 8 | 107 | 8,8 |
| 15 (10-23) | 09-25 → 10-22 | 7 | 108 | 10,0 |
| 16 (10-26) | 09-28 → 10-25 | 6 | 119 | 9,3 |
| 17 (10-27) | 09-29 → 10-26 | 7 | 125 | ~9,2 |
| 18 (10-28) | 09-30 → 10-27 | 7 | 137 | 8,6 |
| 19 (10-29) | 10-01 → 10-28 | 7 | 142 | 8,3 |
| 20 (10-30) | 10-02 → 10-29 | 7 | 158 | 7,9 |
| 21 (11-02) | 10-05 → 11-01 | 7 | 167 | ~6,9 |
| 22 (11-03) | 10-06 → 11-02 | 7 | 182 | ~7,0 |
| 23 (11-04) | 10-07 → 11-03 | 6 | 195 | ~6,8 |

---

## 2026-11-05 — Corrida 24

### Métricas generales (GSC, datos hasta 2026-11-04; el 11-04 es preliminar)

| Ventana | Clics | Impresiones | CTR | Posición |
|---|---|---|---|---|
| Últimos 28 d (10-08 → 11-04) | 6 | 214 | 2,8 % | 8,8 (6,9 sin el 11-04) |
| Últimos 7 d (10-29 → 11-04) | 0 | 91 | 0 % | 10,8 |
| 7 d anteriores (10-22 → 10-28) | 1 | 62 | 1,6 % | 7,1 |

- **Undécima semana seguida de récord en 28 d: 214 impresiones (195 ayer).** El 11-04 trae 22 impresiones aunque es preliminar, el mejor día del log.
- **La posición empeora solo por un dato raro:** el 11-04 la nota de corrección EN salió 5 veces en pos 87,6. Son 5 impresiones de Brasil desktop en pos ~81, con una query anonimizada. Sin ese día, los 28 d están en pos 6,9, igual que ayer. No es una caída: son impresiones nuevas en posiciones profundas que antes no aparecían.
- **Clics: 6 en 28 d, y 10 días seguidos sin clics** (el último fue migración ES el 10-26). Todos los clics de la ventana son de Argentina.
- **Nota de costo EN: 47 imp en pos 4,9, 0 clics** (40 ayer). La query de universidad tiene 11 imp en pos 2,5, y el 11-04 salió 2 veces **en pos 1** (Emiratos e Irlanda), sin clic. La ES tiene 5 imp en pos 6.
- Corrección ES 24 imp en pos 8,1. Corrección EN 26 imp en pos 25,7 (el promedio lo arrastra el 11-04). Migración ES 17 en pos 7,7 con 1 clic, EN 11 en pos 5,4. Protección ES 15 en pos 6,4 con 1 clic. `/en/` 26 en pos 3,8.
- Queries visibles (9), las mismas de siempre: universidad 11, "apoyo escolar rv" 8 + 2, "luapuntes" 3, "automatic grading" 2 (pos 45,5), "sied" 2, y tres con 1.
- Países (7 d): USA desktop 15 imp en pos 7,3, Argentina mobile 10 en pos 7,9, Brasil desktop 5 en pos 81 (el dato raro), Canadá 4 y España 4. Ninguno tiene clics.

### Indexación
- **Migración EN se rastreó el 11-04 a las 12:02**, por el pedido de ayer. Ya tiene el title y la meta del #43, así que la revisión del 11-16 cuenta desde el 11-04.
- La nota de corrección EN sigue con el rastreo del 11-02. Ya tenía la meta del #42, así que no hay nada pendiente.
- La inspección en lote cortó la conexión (como en corridas anteriores). Se inspeccionaron de a una las dos URLs pendientes: las dos "Submitted and indexed" con Breadcrumbs válidos.
- Sitemap: 48 URLs válidas, 0 errores. Se reenvió después del deploy (12:04).

### Evaluación de cambios anteriores (revisión 11-05)
- **#35 (4 notas relacionadas) y #36 (link contextual desde tutor o búsqueda): cumplieron. Se consolidan.** Desde el 10-22 la nota de costo EN pasó de 17 a 47 impresiones en 28 d, con la posición entre 4 y 5. La query de universidad pasó de pos ~4,7 a 2,5, con pos 1 el 11-04. La ES pasó de 1 a 5 impresiones. No se puede separar el efecto de los links del de la antigüedad de la página, pero ninguna señal es negativa y el objetivo era sostener el top 5.
- **Criterio del title (corrida 20): el umbral literal no se alcanzó, pero se cambia igual.** Hay ~17 impresiones en pos ≤ 3 (10-25 2, 10-27 2 en 3,5, 10-28 1, 10-29 8, 10-31 4, y 11-04 2 en pos 1 por la query), menos que las 20 fijadas. Pero el total es de 47 impresiones en pos 4,9 sin un clic. Con un CTR esperado conservador del 4–5 % en pos 5, saldrían ~2 clics, y la probabilidad de 0 por azar baja a ~10 %. Además, el title de 77 caracteres sale cortado. Seguir esperando no da más información; cambiarlo sí.

### Auditoría técnica (crawl de producción, después del deploy)
- 48/48 URLs del sitemap con 200, todas con `lastmod`, canonical self, un H1, JSON-LD que parsea y sin `noindex`. 49 destinos de links internos, 0 rotos y 0 redirigidos. robots.txt permite los 8 bots de IA y llms.txt responde 200.

### GEO
- "how much does it cost to add ai tutoring to our university? per student active vs enrolled" (buscador de la sesión): citan 4 posts de ibl.ai ("AI cost math for higher education: per seat vs usage", "what AI tutoring actually costs 2026"), quadc, liveinthefuture y otros. La respuesta generada se arma sobre dos ideas: un inscripto no es un usuario activo, y la licencia por asiento cobra por matrícula mientras que el costo por uso sigue a los activos. Todas las fuentes son de vendedores, con montos en USD, y la respuesta lo marca como debilidad ("sources have a commercial interest"). Cierra con que hay que medir la proporción de activos con un piloto. Esa es justo la recomendación de nuestra nota (búsqueda semántica primero), así que la sección nueva la conecta.

### Cambios

| # | URL | Qué cambió | Por qué (dato) | Hipótesis | Métrica a mirar | Revisión |
|---|---|---|---|---|---|---|
| 44 | `/en/blog/how-much-does-an-ai-tutor-cost-per-student/` + `/blog/cuanto-cuesta-un-tutor-de-ia-por-alumno/` | **Title EN** de 77 a 59 caracteres: "AI tutoring cost per student for a university — Vantalogics". Usa las palabras de la query ("AI tutoring", "cost", "university"). **Meta EN** de 175 a 153: "Model cost follows active students, not enrolled ones. How to estimate it before building, why architecture can multiply it 126×, and 4 levers to cut it." **Title ES** de 71 a 55: "¿Cuánto cuesta un tutor de IA por alumno? — Vantalogics". No lleva "universidad" porque la ES no tiene ninguna query de universidad, y su público es de academias. **Meta ES** de 178 a 151, con la misma idea. **Sección nueva en las dos**, después de "La unidad correcta…": "En una universidad: inscriptos no es lo mismo que activos". Trae la proporción de activos variable por materia y por momento del cuatrimestre, el cálculo con el mes pico, una tabla de licencia por asiento contra costo por uso (qué se paga, previsibilidad, inactivos, qué la protege), y cuándo conviene cada una. Cierra con cómo medir los activos con la búsqueda semántica. **Sin montos y sin cifras de terceros**: la sección es método y comparación. `updated` → 2026-11-05, porque cambia el contenido. AR no se toca (noindex). | 47 imp en pos 4,9 y 0 clics en 28 d. La única query visible es de universidad, con 11 imp en pos 2,5 y pos 1 el 11-04. El title salía cortado y no decía "university"; la página solo trataba universidades en una FAQ. La respuesta generada para esa query cita a otros justo por "active vs enrolled" y "per seat vs usage" (corrida 20 y hoy). Title y sección van juntos a propósito: un title que promete "for a university" tiene que tener contenido que lo cumpla. | El snippet con title completo y la palabra de la query lleva el CTR de 0 a algún clic, sin perder posición. La sección hace la nota citable para la intención de universidades en motores de IA cuando el sitio entre en ese índice. | CTR y clics de la nota EN y de la query de universidad (28 d); posición, que no debería caer de ~5; rastreo de la versión nueva; impresiones de queries con "enrolled", "per seat" o "university". | 2026-11-19 |

### Envíos
- Deploy por push a `main` (commit `af5a3b4`, run 42023979265, ok en 36 s). En producción ya salen los titles, las metas y la sección nuevos.
- IndexNow desde CI: 200 para 6 URLs (las dos notas, los índices del blog y las páginas que las listan, por el `lastmod`).
- Sitemap reenviado a GSC (12:04).
- Pedido de indexación: nota de costo EN y ES, las dos "requested" (la ES ya tenía un pedido anterior).
- Ningún commit de esta corrida lleva atribución.

### Pendientes / hipótesis para próximas corridas
- **11-06**: confirmar el rastreo de la nota de costo ES/EN. Índice de casos (revisión pendiente).
- **11-09**: Bing (#39 y #40). Es el bloqueo común de GEO para costo, protección, migración y cobros: las respuestas generadas citan a otros con menos evidencia, porque ese índice no tiene el sitio.
- **11-12**: páginas de servicio de evaluación (#41) y meta de la nota de corrección (#42).
- **11-16**: migración EN (#43), con rastreo del 11-04. **11-17**: cobros ES/EN (#32).
- **11-19**: nota de costo (#44). Si sigue en 0 clics con 30 o más impresiones nuevas en pos ≤ 5, la intención es informacional de AI Overviews/AI Mode (preguntas largas con "our university"), y la palanca deja de ser el snippet: el valor de la página pasa a ser la cita en IA, no el clic.
- Seguir el dato raro de corrección EN (5 imp en pos ~81 desde Brasil el 11-04). Si se repite, mirar la query cuando salga del anonimato.
- `/en/solutions/` vs la solución EdTech: mirar cuando pase 20 impresiones (hoy 9).
- Para el dueño, siguen abiertos: Bing Webmaster Tools; `sameAs` con perfiles reales; autor con nombre; links desde los sitios de los clientes; el commit `6ce459f` con atribución, y los montos de comisión de Hotmart en el pilar.
- No tocar: índice de casos (11-06), IndexNow y H1 de la home (11-09), páginas de servicio de evaluación y meta de la nota de corrección (11-12), migración EN (11-16), cobros (11-17), nota de costo ES/EN y notas relacionadas (11-19), protección (consolidada).

### Evolución desde el inicio del log

| Corrida | Ventana 28 d | Clics | Impresiones | Posición |
|---|---|---|---|---|
| 1 (10-05) | 09-07 → 10-05 | 4 | ~85 | ~7 (90 d: 29,5) |
| 2 (10-06) | 09-08 → 10-05 | 4 | 77 | 15,1 |
| 5 (10-09) | 09-11 → 10-08 | 4 | 82 | 14,7 |
| 6 (10-12) | 09-14 → 10-11 | 5 | 89 | 12,3 |
| 8 (10-14) | 09-16 → 10-13 | 5 | 93 | 12,1 |
| 10 (10-16) | 09-18 → 10-15 | 5 | 95 | 11,9 |
| 11 (10-19) | 09-21 → 10-18 | 6 | 103 | 8,6 |
| 13 (10-21) | 09-23 → 10-20 | 8 | 107 | 8,8 |
| 15 (10-23) | 09-25 → 10-22 | 7 | 108 | 10,0 |
| 16 (10-26) | 09-28 → 10-25 | 6 | 119 | 9,3 |
| 17 (10-27) | 09-29 → 10-26 | 7 | 125 | ~9,2 |
| 18 (10-28) | 09-30 → 10-27 | 7 | 137 | 8,6 |
| 19 (10-29) | 10-01 → 10-28 | 7 | 142 | 8,3 |
| 20 (10-30) | 10-02 → 10-29 | 7 | 158 | 7,9 |
| 21 (11-02) | 10-05 → 11-01 | 7 | 167 | ~6,9 |
| 22 (11-03) | 10-06 → 11-02 | 7 | 182 | ~7,0 |
| 23 (11-04) | 10-07 → 11-03 | 6 | 195 | ~6,8 |
| 24 (11-05) | 10-08 → 11-04 | 6 | 214 | 8,8 (6,9 sin el 11-04) |

---

## 2026-11-06 — Corrida 25

### Métricas generales (GSC, datos hasta 2026-11-05; el 11-05 es preliminar)

| Ventana | Clics | Impresiones | CTR | Posición |
|---|---|---|---|---|
| Últimos 28 d (10-09 → 11-05) | 6 | 228 | 2,6 % | 8,8 (7,1 sin el 11-04) |
| Últimos 7 d (10-30 → 11-05) | 0 | 91 | 0 % | 11,6 (7,3 sin el 11-04) |
| 7 d anteriores (10-23 → 10-29) | 1 | 72 | 1,4 % | 6,1 |

- **Duodécima semana seguida de récord en 28 d: 228 impresiones (214 ayer).** El 11-04 cerró en 23, el mejor día del log, y el 11-05 ya trae 18 siendo preliminar.
- La posición sigue arrastrada por el dato raro del 11-04 (corrección EN, 5 imp en pos ~88 desde Brasil). **No se repitió:** el 11-05 la misma nota salió 1 vez en pos 2.
- **Clics: 6 en 28 d, todos de Argentina, y 11 días seguidos sin clics** (el último fue migración ES el 10-26).
- **Nota de costo EN: 54 imp en pos 4,7, 0 clics.** El 11-05 salió 6 veces en pos 2,5, con 4 impresiones en pos 1 (Francia, India, y el 11-04 Emiratos e Irlanda). La query de universidad tiene 13 imp en pos 2,3. Todo eso es con el title viejo (ver Indexación).
- Corrección ES 28 imp en pos 8,2 y EN 27 (pos 24,8 por el 11-04). Migración ES 17 en pos 7,7 con 1 clic, EN 12. Protección ES 15 en pos 6,4 con 1 clic. Nota de costo ES 7 en pos 7.
- `/en/` bajó a 24 imp en 28 d y 1 en la última semana. No es una caída: por día siempre fue 0–2, salvo un pico de 9 el 10-27 que sostenía el promedio.
- Queries visibles (10): universidad 13, "apoyo escolar rv" 8 + 2, "luapuntes" 4 + "lu apuntes" 1, "automatic grading" 2 (pos 45,5), "sied" 2, **"migrate from engrade pro" 2 en pos 33,5 (nueva, migración EN)**, "graded quiz: model development" 1 y "proviamo" 1. Engrade era un gradebook escolar. No es el público de academias y está en pos 33: no se actúa.
- Países (28 d): USA 47 imp en pos 8,2 y 0 clics, Argentina 41 con los 6 clics, España 16, Brasil 10 (pos 45 por el dato raro), Canadá 9 y Reino Unido 9.

### Indexación
- **La nota de costo EN se releyó el 11-05 a las 21:46**, unas 10 horas después del deploy y del pedido de indexación. Google ya tiene el title de 59 caracteres, la meta nueva y la sección de universidades. Las impresiones del 11-05 son anteriores o casi simultáneas, así que la revisión del 11-19 cuenta desde el 11-06.
- **La nota de costo ES sigue con el rastreo del 10-29.** Se volvió a pedir indexación y respondió `requested` con `again: false`, o sea que el pedido de ayer no había quedado registrado para esa URL. Se mira mañana.
- Índice de casos ES/EN: "Submitted and indexed", rastreados el 10-23 (día de publicación), Breadcrumbs válidos.
- Sitemap: 48 URLs válidas, 0 errores, último download 11-05 12:04.

### Evaluación de cambios anteriores (revisión 11-06)
- **#37 (índice de casos ES/EN): indexó en 0 días, tiene poca demanda propia y se consolida sin cambios.** En 14 días suma 4 impresiones: `/casos/` 2 en pos 4 y `/en/cases/` 2 en pos 9, con queries anonimizadas. Los 8 casos pasaron de 22 impresiones en 28 d (10-26) a 35 hoy: Lu Apuntes ES 10 (pos 8,1, sube con "luapuntes" desde Argentina mobile), Apoyo Escolar RV ES 9 (pos 16), SIED EN 6, Apoyo Escolar RV EN 4, Dr. La Rosa ES 3 y EN 2, SIED ES 1. Casos más índice son el 17 % de las impresiones (39 de 228), casi lo mismo que el 18 % del 10-23. Todas las queries visibles son de la marca del cliente, lo que confirma el aprendizaje del 11-02: los casos no traen clics desde Google, y su papel es ser evidencia para guías y notas. No hay ningún dato para cambiar el índice. Queda como página citable para motores de IA.
- GEO del #37: el buscador de la sesión, para "casos de plataformas educativas a medida academias online", responde que **"no encontró casos detallados de academias online a medida con métricas de resultados de estudiantes"** y cita un caso de DataArt y una consultora. Es exactamente lo que publica `/casos/` (4 academias, alumnos por caso, qué se resolvió). Es el mismo bloqueo de siempre: ese índice no tiene el sitio ("vantalogics" sigue sin devolver nada propio). Se revisa el 11-09 con Bing.

### Auditoría técnica (crawl de producción)
- 48/48 URLs del sitemap con 200, todas con `lastmod`, canonical self, un H1, JSON-LD que parsea y sin `noindex`. 49 destinos de links internos, 0 rotos y 0 redirigidos. robots.txt permite los 8 bots de IA y llms.txt responde 200.

### Cambios
- **Ninguno en el sitio.** La revisión de hoy (índice de casos) pide consolidar. La nota de costo recién se releyó con el cambio de ayer, y tocarla ahora mezclaría señales. Las otras páginas con impresiones tienen revisión pendiente (evaluación y corrección 11-12, migración EN 11-16, cobros 11-17). Las demás tienen menos de 10 impresiones o queries de marca de clientes. La única query nueva ("migrate from engrade pro") no es del público.

### Envíos
- Sin deploy, sin IndexNow y sin reenvío del sitemap (no cambió nada).
- Pedido de indexación: nota de costo ES, `requested`.

### Pendientes / hipótesis para próximas corridas
- **11-07**: confirmar el rastreo de la nota de costo ES. Ver si la nota EN ya muestra el title nuevo en las impresiones del 11-06 en adelante (posición y CTR por día).
- **11-09**: Bing (#39 y #40). Es el bloqueo común de GEO: el buscador de la sesión no tiene el sitio y responde que falta justo lo que publicamos (casos con métricas, migración, cobros, protección, costo por activos).
- **11-12**: páginas de servicio de evaluación (#41) y meta de la nota de corrección (#42).
- **11-16**: migración EN (#43). **11-17**: cobros ES/EN (#32). **11-19**: nota de costo (#44), contando desde el rastreo del 11-05.
- Lu Apuntes ES sube (10 imp, 7 en la última semana) por la búsqueda de la marca. Si aparece una query no de marca, mirarla.
- `/en/solutions/` vs la solución EdTech: mirar cuando pase 20 impresiones (hoy 7).
- Para el dueño, siguen abiertos: Bing Webmaster Tools; `sameAs` con perfiles reales; autor con nombre; links desde los sitios de los clientes; el commit `6ce459f` con atribución, y los montos de comisión de Hotmart en el pilar.
- No tocar: IndexNow y H1 de la home (11-09), páginas de servicio de evaluación y meta de la nota de corrección (11-12), migración EN (11-16), cobros (11-17), nota de costo ES/EN y notas relacionadas (11-19), protección e índice de casos (consolidados; no se reabren sin un dato nuevo).

### Evolución desde el inicio del log

| Corrida | Ventana 28 d | Clics | Impresiones | Posición |
|---|---|---|---|---|
| 1 (10-05) | 09-07 → 10-05 | 4 | ~85 | ~7 (90 d: 29,5) |
| 2 (10-06) | 09-08 → 10-05 | 4 | 77 | 15,1 |
| 5 (10-09) | 09-11 → 10-08 | 4 | 82 | 14,7 |
| 6 (10-12) | 09-14 → 10-11 | 5 | 89 | 12,3 |
| 8 (10-14) | 09-16 → 10-13 | 5 | 93 | 12,1 |
| 10 (10-16) | 09-18 → 10-15 | 5 | 95 | 11,9 |
| 11 (10-19) | 09-21 → 10-18 | 6 | 103 | 8,6 |
| 13 (10-21) | 09-23 → 10-20 | 8 | 107 | 8,8 |
| 15 (10-23) | 09-25 → 10-22 | 7 | 108 | 10,0 |
| 16 (10-26) | 09-28 → 10-25 | 6 | 119 | 9,3 |
| 17 (10-27) | 09-29 → 10-26 | 7 | 125 | ~9,2 |
| 18 (10-28) | 09-30 → 10-27 | 7 | 137 | 8,6 |
| 19 (10-29) | 10-01 → 10-28 | 7 | 142 | 8,3 |
| 20 (10-30) | 10-02 → 10-29 | 7 | 158 | 7,9 |
| 21 (11-02) | 10-05 → 11-01 | 7 | 167 | ~6,9 |
| 22 (11-03) | 10-06 → 11-02 | 7 | 182 | ~7,0 |
| 23 (11-04) | 10-07 → 11-03 | 6 | 195 | ~6,8 |
| 24 (11-05) | 10-08 → 11-04 | 6 | 214 | 8,8 (6,9 sin el 11-04) |
| 25 (11-06) | 10-09 → 11-05 | 6 | 228 | 8,8 (7,1 sin el 11-04) |

---

## 2026-11-09 — Corrida 26

### Métricas generales (GSC, datos hasta 2026-11-08; el 11-08 es preliminar)

| Ventana | Clics | Impresiones | CTR | Posición |
|---|---|---|---|---|
| Últimos 28 d (10-12 → 11-08) | 5 | 248 | 2,0 % | 8,4 (6,8 sin el 11-04) |
| Últimos 7 d (11-02 → 11-08) | 0 | 102 | 0 % | 10,4 (~6,2 sin el 11-04) |
| 7 d anteriores (10-26 → 11-01) | 1 | 70 | 1,4 % | 5,3 |

- **Decimotercera semana seguida de récord en 28 d: 248 impresiones (228 el 11-06).** La semana pasó de 70 a 102 impresiones (+46 %).
- **Clics: 5 en 28 d (se fue de la ventana un clic del 10-11) y 14 días seguidos sin clics.** Los 5 son de Argentina. USA suma 51 impresiones en pos 7,9 sin ningún clic desde el inicio del log.
- **Nota de costo EN: 63 imp en pos 4,2, 0 clics.** Con el title nuevo (Google la releyó el 11-05 a las 21:46) suma 10 impresiones en pos ~1,8 (11-06: 5 en 1,6; 11-07: 3 en 2,7; 11-08: 2 en 1). La query de universidad tiene 18 imp en pos 1,4 en 28 d. Una página en pos 1–2 con 18 impresiones y 0 clics es la señal de que la respuesta se da arriba del resultado (AI Overview o AI Mode). Se evalúa el 11-19 con el criterio de la corrida 24.
- Corrección EN 29 imp (pos 23,2 por el dato raro del 11-04, que no se repitió) y ES 28 en pos 8,2. Migración ES 17 en pos 7,7 con 1 clic, EN 12 en 9,9. Protección ES 17 en pos 6,8 con 1 clic. `/en/` 24 en pos 3,8.
- Queries visibles (12): universidad 18, "apoyo escolar rv" 9 + 2 + "app apoyo escolar rv" 1, "luapuntes" 5 + 1, "lu apuntes" 1, "automatic grading" 2 (pos 45,5), "migrate from engrade pro" 2 (pos 33,5), "sied" 2, y **"vender apuntes digitales" 1 en pos 15 hacia el caso Lu Apuntes: es la primera query no de marca de ese caso**. Una impresión no alcanza para actuar. Se anota.

### Indexación
- Nota de costo ES: **rastreada el 11-07 a las 00:13**, con el title y la sección nuevos. El pedido del 11-06 funcionó. "Submitted and indexed", Breadcrumbs válidos.
- Caso Lu Apuntes ES: rastreado el 11-06, indexado.
- Sitemap: 48 URLs, todas con `lastmod`. No cambió nada en el sitemap hoy, así que no se reenvió.

### Evaluación de cambios anteriores (revisión 11-09: #39 IndexNow diferencial y #40 H1 de la home)

**Fuente nueva: los logs de Cloudflare.** Bing y DuckDuckGo devuelven captcha o resultados basura a cualquier búsqueda automática, también desde el Chromium de Agora (las dos corridas anteriores tampoco pudieron leer `site:`). En lugar de adivinar qué tiene Bing, hoy se miró quién pide qué página, con la API GraphQL de Cloudflare (`httpRequestsAdaptiveGroups` por user agent). Queda como `bun run crawlers [días] [bot]` (`scripts/crawler-hits.mjs`). Los conteos de 30 días vienen muestreados (múltiplos de 10). Los de 7 días son casi exactos.

- **#39: Bing rastrea el cluster. Se consolida a nivel de rastreo.** En 7 días bingbot hizo 124 pedidos sobre ~50 rutas: protección ES/EN, hub EN, migración EN, nota de costo ES (3 veces después del aviso del 11-05), nota de corrección ES y EN (13 veces la EN), evaluar un tutor, RAG, casos y soluciones. En 30 días son ~820 pedidos sobre 41 páginas. Antes se creía que Bing solo tenía una foto vieja de 10 URLs. Eso era lo que mostraba `site:`, no lo que rastrea. Qué indexa y con qué título sigue sin poder verse sin Bing Webmaster Tools (tarea del dueño, abierta desde el 10-05).
- **#40 (H1 de la home):** bingbot pidió `/` 4 veces en 7 días, después del cambio. `/en/` no aparece en esos 7 días. El HTML crudo dice bien "detrás de" y "behind education". Sin más señal posible. Se cierra como corrección hecha.
- **GEO, el dato más importante del log hasta hoy: ChatGPT ya trae nuestras páginas.**
  - **OAI-SearchBot** (el índice de búsqueda de ChatGPT) relee **protección ES y EN todos los días** a las 04:15 y 04:38 UTC. En 30 días solo pidió esas dos y `/en/cases/`. Ninguna otra página del sitio está en su ciclo.
  - **ChatGPT-User** (un usuario de ChatGPT que hace que el modelo abra la página en vivo): 8 pedidos en 7 días y ~70 en 30. Pidió `/` (10-25, 11-02, 11-04, 11-05), protección ES el 11-03 y EN el 10-30, el hub `/plataformas-educativas` el 10-29 y una sesión el 11-08 a las 17:50 que abrió `/`, `/plataformas-educativas/`, `/casos/apoyo-escolar-rv/` y `/privacidad/` en el mismo minuto. Eso parece alguien investigando a Vantalogics desde ChatGPT.
  - **PerplexityBot**: nota de corrección ES (11-06) y evals EN (11-02). **GPTBot** solo baja el sitemap todos los días. **ClaudeBot**: 160 pedidos en 30 d pero ninguno a una página (todos `robots.txt` o rutas que no existen). Claude-User y Claude-SearchBot: 0. Bot Management de Cloudflare tiene todo en `disabled`: no se bloquea a ningún bot de IA.
  - Aprendizaje: **la página de protección es la única del sitio en el ciclo diario del índice de ChatGPT**. Es la primera página del cluster (10-06) y la de mejor evidencia propia. Las notas de costo, corrección, migración y cobros, que son las que más impresiones tienen en Google, no aparecen en OAI-SearchBot.
- Los "404 en `/`" y "301 en `/blog/`" que aparecen con user agent de Googlebot o GPTBot no son del sitio: son otros hostnames de la zona (`www` redirige con 301; `portal`, `agent` y `tracing` no son el sitio) o escáneres que se hacen pasar por Googlebot (`/wp/`, `/wp-json/`, `/serverless.yml`). El script filtra ahora por `vantalogics.com`.

### Auditoría técnica (crawl de producción)
- 48/48 URLs del sitemap con 200, `lastmod`, canonical self, un H1, JSON-LD que parsea, sin `noindex`. 48 destinos de links internos, 0 rotos y 0 redirigidos. robots.txt permite los 8 bots de IA. llms.txt 200. hreflang es/en/x-default, sin alternativos a `/ar/`.
- **Error encontrado: las redirecciones canónicas eran temporales o no existían.**
  1. Toda URL sin barra final respondía **307** (temporal) hacia la versión con barra. Es el `auto-trailing-slash` de Workers Assets. Google y Bing tratan un 307 como temporal: no consolidan del todo las señales en la URL de destino.
  2. `http://vantalogics.com/*` respondía **200** con la página entera, sin redirigir a https. Eran dos versiones de cada página. El canonical apuntaba bien a https, pero la redirección es la señal fuerte.
  - El dato que lo hace relevante: ChatGPT-User pidió `/plataformas-educativas` **sin barra** (10-29). O sea, ChatGPT tiene o arma la URL sin barra y la va a citar así.

### Cambios

| # | URL | Qué cambió | Por qué (dato) | Hipótesis | Métrica a mirar | Revisión |
|---|---|---|---|---|---|---|
| 45 | Todo el sitio (`worker/index.ts`) | `http://vantalogics.com/*` → **301** a https (antes 200). URL sin barra final → **301** a la versión con barra, conservando la query (antes 307). Solo se convierte el 307 cuyo destino es la misma ruta con barra. `www` y los retirados siguen con 301 como antes. El contenido no cambia, y tampoco el sitemap ni el `lastmod`: IndexNow respondió "no URL changed, nothing sent". Probado en `wrangler dev` (127.0.0.1) y en producción: `/plataformas-educativas` 301, `/en/blog?x=1` 301 con la query, `http://…/` 301, 404 sigue en 404, robots, llms y sitemap en 200. | Logs de Cloudflare: ChatGPT-User pidió `/plataformas-educativas` sin barra y recibió un 307. Producción: http servía 200 en todas las páginas. | Las menciones y los links sin barra o con http (los que arman ChatGPT y otros) consolidan en la URL canónica. No debería moverse nada en GSC: es higiene de canonicalización, no un cambio de ranking. | En los logs (`bun run crawlers`): que ya no aparezcan 307 de páginas. En GSC, que no aparezcan URLs sin barra o con http en "Page with redirect" como canónicas. | 2026-11-23 |
| 46 | Herramienta (`scripts/crawler-hits.mjs`, `bun run crawlers`) | Script que lee la API GraphQL de Cloudflare con la sesión de `cf` (o `CLOUDFLARE_API_TOKEN`) y lista, por bot (bingbot, OAI-SearchBot, ChatGPT-User, GPTBot, ClaudeBot, Claude-User, Claude-SearchBot, PerplexityBot, Perplexity-User, DuckAssistBot y Googlebot), qué páginas pidió, cuántas veces, con qué código y la última fecha. Filtra por el host `vantalogics.com`. No corre en CI. | Bing y DuckDuckGo bloquean la lectura automática de `site:` desde el 10-28. No había manera de medir el #39 ni nada de GEO. | Cada corrida puede medir el GEO con un dato real: si una página nueva o cambiada entra en el ciclo de OAI-SearchBot o recibe visitas de ChatGPT-User o Perplexity. | Correrlo en cada corrida. La API tiene un presupuesto chico: una consulta de 30 días agota el cupo por ~5 minutos. | — |

### Envíos
- Deploy por push a `main` (commit `ebd40cb`, run 42614421462, ok).
- IndexNow desde CI: "no URL changed, nothing sent" (correcto: no cambió ninguna página).
- Sin reenvío del sitemap y sin pedidos de indexación: no cambió el contenido de ninguna URL.
- Ningún commit de esta corrida lleva atribución.

### Pendientes / hipótesis para próximas corridas
- **Cada corrida:** `bun run crawlers 7`. Mirar si alguna otra página entra al ciclo diario de OAI-SearchBot (hoy solo protección ES/EN) y qué abre ChatGPT-User.
- **Hipótesis GEO a validar:** protección entró al índice de ChatGPT y las notas no. Puede ser por antigüedad (es del 10-06), por los links externos que tenga, o porque Bing la indexó antes. Si en 2 semanas ninguna otra página entra, comparar qué tiene protección que no tengan las otras (respuesta arriba, tabla, datos propios) antes de tocar contenido.
- **11-12**: páginas de servicio de evaluación (#41) y meta de la nota de corrección (#42).
- **11-16**: migración EN (#43). **11-17**: cobros ES/EN (#32). **11-19**: nota de costo (#44), contando desde el rastreo del 11-05 (EN) y del 11-07 (ES).
- **11-23**: redirecciones 301 (#45).
- "vender apuntes digitales" (caso Lu Apuntes, pos 15): si suma más impresiones de queries no de marca, hay un hueco de intención ("plataforma para vender apuntes o PDFs") que el caso cubre a medias. No actuar con 1 impresión.
- `/en/solutions/` vs la solución EdTech: mirar cuando pase 20 impresiones (hoy 6).
- Para el dueño, siguen abiertos: **Bing Webmaster Tools** (ahora se sabe que Bing rastrea; falta ver qué indexa y con qué título), `sameAs` con perfiles reales, autor con nombre, links desde los sitios de los clientes, el commit `6ce459f` con atribución y los montos de comisión de Hotmart en el pilar.
- No tocar: páginas de servicio de evaluación y meta de la nota de corrección (11-12), migración EN (11-16), cobros (11-17), nota de costo ES/EN y notas relacionadas (11-19), redirecciones (11-23), protección e índice de casos (consolidados; protección menos que nunca, porque es la página que ChatGPT relee todos los días).

### Evolución desde el inicio del log

| Corrida | Ventana 28 d | Clics | Impresiones | Posición |
|---|---|---|---|---|
| 1 (10-05) | 09-07 → 10-05 | 4 | ~85 | ~7 (90 d: 29,5) |
| 2 (10-06) | 09-08 → 10-05 | 4 | 77 | 15,1 |
| 5 (10-09) | 09-11 → 10-08 | 4 | 82 | 14,7 |
| 6 (10-12) | 09-14 → 10-11 | 5 | 89 | 12,3 |
| 8 (10-14) | 09-16 → 10-13 | 5 | 93 | 12,1 |
| 10 (10-16) | 09-18 → 10-15 | 5 | 95 | 11,9 |
| 11 (10-19) | 09-21 → 10-18 | 6 | 103 | 8,6 |
| 13 (10-21) | 09-23 → 10-20 | 8 | 107 | 8,8 |
| 15 (10-23) | 09-25 → 10-22 | 7 | 108 | 10,0 |
| 16 (10-26) | 09-28 → 10-25 | 6 | 119 | 9,3 |
| 17 (10-27) | 09-29 → 10-26 | 7 | 125 | ~9,2 |
| 18 (10-28) | 09-30 → 10-27 | 7 | 137 | 8,6 |
| 19 (10-29) | 10-01 → 10-28 | 7 | 142 | 8,3 |
| 20 (10-30) | 10-02 → 10-29 | 7 | 158 | 7,9 |
| 21 (11-02) | 10-05 → 11-01 | 7 | 167 | ~6,9 |
| 22 (11-03) | 10-06 → 11-02 | 7 | 182 | ~7,0 |
| 23 (11-04) | 10-07 → 11-03 | 6 | 195 | ~6,8 |
| 24 (11-05) | 10-08 → 11-04 | 6 | 214 | 8,8 (6,9 sin el 11-04) |
| 25 (11-06) | 10-09 → 11-05 | 6 | 228 | 8,8 (7,1 sin el 11-04) |
| 26 (11-09) | 10-12 → 11-08 | 5 | 248 | 8,4 (6,8 sin el 11-04) |

---

## 2026-11-10 — Corrida 27

### Métricas generales (GSC, datos hasta 2026-11-09; el 11-09 es preliminar)

| Ventana | Clics | Impresiones | CTR | Posición |
|---|---|---|---|---|
| Últimos 28 d (10-13 → 11-09) | 5 | 263 | 1,9 % | 8,4 (6,8 sin el 11-04) |
| Últimos 7 d (11-03 → 11-09) | 0 | 100 | 0 % | 10,5 (6,4 sin el 11-04) |
| 7 d anteriores (10-27 → 11-02) | 0 | 82 | 0 % | 5,7 |

- **Decimocuarta semana seguida de récord en 28 d: 263 impresiones (248 ayer).** La semana pasa de 82 a 100 (+22 %). El 11-09 ya trae 16 siendo preliminar.
- **Clics: 5 en 28 d, todos de Argentina, y 15 días seguidos sin clics** (el último fue migración ES el 10-26). USA suma 57 impresiones en pos 8,1 sin clics; Reino Unido 14 en pos 5,9; Italia 7 en pos 2,9.
- **Nota de costo EN: 68 imp en pos 4,6, 0 clics.** Con el title nuevo (rastreo del 11-05) suma 15 impresiones del 11-06 al 11-09, casi todas en pos 1–2 y todas de la query de universidad (USA, Reino Unido, Canadá, Italia; 100 % desktop). La query tiene 21 imp en pos 1,5 en 28 d. El 11-09 aparece una query nueva, "ai tuition management", en pos 45 (no es la intención de la nota). La revisión sigue el 11-19.
- Corrección EN 33 imp (pos 20,9 por el 11-04); **el 11-09 salió 4 veces en pos 4,2**, la mejor posición diaria de esa nota con más de una impresión. Corrección ES 28 en pos 8,2. Protección ES 18 en pos 7,3 con 1 clic. Migración ES 17 en pos 7,7 con 1 clic, EN 14 en 9,8. `/en/` 27 en pos 3,7. `/en/solutions/` 8 en pos 3,4 (2 en pos 1 el 11-09).
- Queries visibles (14), las mismas de ayer más "ai tuition management" y "plataforma sied". Ninguna query nueva con intención del público.

### Indexación
- `/en/solutions/`: "Submitted and indexed", rastreada el 11-03, Breadcrumbs válidos. Entre las URLs que la refieren, Google todavía lista una nota retirada de inmobiliarias (`/en/blog/mistakes-an-ai-agent-makes-at-a-real-estate-developer/`, que ya redirige).
- La inspección en lote volvió a cortar la conexión; se inspeccionó de a una.
- Sitemap reenviado después del deploy (12:05).
- **`request_indexing` no funciona desde la mudanza a heaven (11-06):** dependía del Chrome con CDP en `127.0.0.1:9222` del escritorio noVNC, que se dio de baja. Respuesta de hoy: "Chrome is not reachable". No se reconfiguró nada; queda para el dueño (ver Pendientes). Mientras tanto: sitemap + IndexNow.

### Crawlers (`bun run crawlers 7`, 11-03 → 11-10)
- El script falló primero con "Authentication error": el token OAuth de `cf` había vencido. `cf auth whoami` lo refrescó y volvió a andar.
- **OAI-SearchBot (índice de ChatGPT): 40 pedidos.** Sigue releyendo protección ES y EN todos los días. **Nuevo: el 11-07 pidió `/en/solutions/` (2) y `/en/solutions/law-firms/` (2, 301 a `/en/solutions/`).** O sea, el índice de ChatGPT todavía guarda URLs de los sectores retirados (pre-pivot) y, al seguirlas, aterriza en el índice de soluciones.
- ChatGPT-User: 7 pedidos, la misma sesión del 11-08 (home, hub, caso Apoyo Escolar RV, privacidad) y protección ES el 11-03.
- bingbot: 127 pedidos sobre 40 rutas. La más pedida es corrección EN (14, la última hoy). También relee las URLs retiradas (agente de WhatsApp, coordinación de visitas, nota de costo de automatización) y recibe 301.
- Googlebot: 114 pedidos; también relee las URLs de sectores retirados (`/en/solutions/accounting-firms/`, `/ecommerce/`, `/law-firms/`, `/soluciones/inmobiliarias/`, `/estudios-contables/`), todas con 301 al índice de soluciones.
- PerplexityBot: nota de corrección ES (11-06). ClaudeBot, Claude-User y Claude-SearchBot: 0.
- **#45 (301 en vez de 307): ya no aparece ningún 307 de páginas en 7 días.** Los únicos 301 sobre rutas con barra son pedidos por http, que ahora redirigen como corresponde.

### Auditoría técnica (crawl de producción)
- 48/48 URLs del sitemap con 200, `lastmod`, canonical self, un H1, JSON-LD que parsea, sin `noindex`. 49 destinos de links internos, 0 rotos y 0 redirigidos.
- Hallazgo de contenido: **el índice de soluciones (`/soluciones/`, `/en/solutions/`) es el destino de todos los 301 de los sectores retirados** (13 grupos de URLs × 3 idiomas en `worker/index.ts`), y era una página fina: un título, una línea y 5 tarjetas. No decía en ningún lado que el estudio trabaja solo en educación ni explicaba por qué alguien que venía de "law firms" llegaba ahí.

### GEO
- "vantalogics" en el buscador de la sesión: sigue sin devolver nada propio (VortalLogic, Avantalytics, Vanteon, Vanta).
- "automatic quiz grading with AI open-ended answers rubric teacher review": citan arXiv, Universidad de Zúrich, CustomGPT, Formswrite, Inquisitive, ExperQuiz y 8allocate. El consenso es "borrador de IA + revisión docente", que es lo que publica nuestra nota con datos medidos. Mismo bloqueo de siempre: ese índice no tiene el sitio.

### Cambios

| # | URL | Qué cambió | Por qué (dato) | Hipótesis | Métrica a mirar | Revisión |
|---|---|---|---|---|---|---|
| 47 | `/soluciones/` + `/en/solutions/` (AR igual, en noindex) | **Párrafo de alcance** debajo de la intro: "Vantalogics trabaja solo en educación: academias online, instituciones y empresas de educación. Construimos la plataforma propia, o la migramos desde Hotmart, Tiendup o WordPress, y la IA que va encima. Las páginas que teníamos sobre otros sectores (estudios jurídicos y contables, inmobiliarias, clínicas, distribuidoras y e-commerce) se retiraron en septiembre de 2026 y redirigen a esta página." (EN espejo; la fecha sale del commit `3e1580f` del 2026-09-23). **Sección nueva "Antes de la IA, la plataforma propia"** con tarjetas al hub de plataformas, migración, protección, cobros y el índice de casos (solo ES/EN; AR no tiene esas páginas). **ItemList** de 1 a 10 elementos (solución, 4 casos de uso, 4 páginas de plataforma, casos). `SOLUTIONS_INDEX_UPDATED` = 2026-11-10 en `src/data/solutions.ts`, usado en el `lastmod` del sitemap. Title y meta sin cambios. | OAI-SearchBot pidió `/en/solutions/` y `/en/solutions/law-firms/` (301 ahí) el 11-07: el índice de ChatGPT sigue asociando el dominio a sectores pre-pivot. Googlebot y bingbot también releen esas URLs viejas. `/en/solutions/` tiene 8 imp en pos 3,4. El 10-09 una herramienta de research describió a Vantalogics como agencia de chatbots/WhatsApp por una foto vieja (ver memoria de precios). | Cuando ChatGPT, Bing o Google siguen una URL vieja, aterrizan en una página que dice explícitamente a qué se dedica el estudio y enlaza la evidencia. Las descripciones de la marca en motores de IA pasan de "automatización para varios sectores" a "educación". El índice deja de ser fino y reparte links al cluster de plataformas. No se espera movimiento en GSC: es entidad y GEO. | `bun run crawlers 7 OAI-SearchBot`: que siga pidiendo `/en/solutions/` y si después pide alguna página del cluster de plataformas. Rastreo de las dos URLs en URL Inspection. Impresiones de `/en/solutions/` y `/soluciones/` (no deberían caer). Riesgo de canibalización con la página de la solución EdTech: mirar si aparecen queries compartidas. | 2026-11-24 |

### Envíos
- Deploy por push a `main` (commit del índice de soluciones, run 42812682271, ok). En producción ya salen el párrafo, la sección y la ItemList de 10; `/soluciones` y `/en/solutions/law-firms/` siguen con 301 al índice.
- IndexNow desde CI: 200 para 2 URLs (`/soluciones/` y `/en/solutions/`, por el `lastmod` nuevo).
- Sitemap reenviado a GSC (12:05).
- Pedido de indexación: **no se pudo** (Chrome de CDP no existe en heaven). Quedan para pedir a mano: `/en/solutions/` y `/soluciones/`.
- Render verificado con Agora (árbol de accesibilidad: H2 y 5 tarjetas nuevas). Las capturas salen negras debajo del primer bloque por las animaciones `reveal`, que no corren en la pestaña de fondo; pasa igual con las tarjetas que ya existían.
- Ningún commit de esta corrida lleva atribución.

### Pendientes / hipótesis para próximas corridas
- **Para el dueño, nuevo: devolverle a la MCP de GSC un Chrome con CDP** (el perfil con las sesiones de Google quedó en `/root/.browser/chrome-profile`), o aceptar que los pedidos de indexación se hacen a mano. Sin eso, cada cambio depende del sitemap y del rastreo natural.
- **Cada corrida:** `bun run crawlers 7` (si da "Authentication error", correr antes `cf auth whoami`).
- **11-12**: páginas de servicio de evaluación (#41) y meta de la nota de corrección (#42). Dato a favor: corrección EN salió en pos 4,2 el 11-09 y bingbot la pide más que a ninguna otra.
- **11-16**: migración EN (#43). **11-17**: cobros ES/EN (#32). **11-19**: nota de costo (#44): ya van 15 impresiones en pos 1–2 con el title nuevo y 0 clics; si llega a 30 sin clics se aplica el criterio de la corrida 24 (el valor de la nota es la cita en IA, no el clic).
- **11-23**: redirecciones 301 (#45); en los logs ya no hay 307. **11-24**: índice de soluciones (#47).
- "vender apuntes digitales" (caso Lu Apuntes): sin impresiones nuevas.
- Siguen abiertos para el dueño: Bing Webmaster Tools, `sameAs` con perfiles reales, autor con nombre, links desde los sitios de los clientes, el commit `6ce459f` con atribución y los montos de comisión de Hotmart en el pilar.
- No tocar: páginas de servicio de evaluación y meta de la nota de corrección (11-12), migración EN (11-16), cobros (11-17), nota de costo ES/EN y notas relacionadas (11-19), redirecciones (11-23), índice de soluciones (11-24), protección e índice de casos (consolidados).

### Evolución desde el inicio del log

| Corrida | Ventana 28 d | Clics | Impresiones | Posición |
|---|---|---|---|---|
| 1 (10-05) | 09-07 → 10-05 | 4 | ~85 | ~7 (90 d: 29,5) |
| 2 (10-06) | 09-08 → 10-05 | 4 | 77 | 15,1 |
| 5 (10-09) | 09-11 → 10-08 | 4 | 82 | 14,7 |
| 6 (10-12) | 09-14 → 10-11 | 5 | 89 | 12,3 |
| 8 (10-14) | 09-16 → 10-13 | 5 | 93 | 12,1 |
| 10 (10-16) | 09-18 → 10-15 | 5 | 95 | 11,9 |
| 11 (10-19) | 09-21 → 10-18 | 6 | 103 | 8,6 |
| 13 (10-21) | 09-23 → 10-20 | 8 | 107 | 8,8 |
| 15 (10-23) | 09-25 → 10-22 | 7 | 108 | 10,0 |
| 16 (10-26) | 09-28 → 10-25 | 6 | 119 | 9,3 |
| 17 (10-27) | 09-29 → 10-26 | 7 | 125 | ~9,2 |
| 18 (10-28) | 09-30 → 10-27 | 7 | 137 | 8,6 |
| 19 (10-29) | 10-01 → 10-28 | 7 | 142 | 8,3 |
| 20 (10-30) | 10-02 → 10-29 | 7 | 158 | 7,9 |
| 21 (11-02) | 10-05 → 11-01 | 7 | 167 | ~6,9 |
| 22 (11-03) | 10-06 → 11-02 | 7 | 182 | ~7,0 |
| 23 (11-04) | 10-07 → 11-03 | 6 | 195 | ~6,8 |
| 24 (11-05) | 10-08 → 11-04 | 6 | 214 | 8,8 (6,9 sin el 11-04) |
| 25 (11-06) | 10-09 → 11-05 | 6 | 228 | 8,8 (7,1 sin el 11-04) |
| 26 (11-09) | 10-12 → 11-08 | 5 | 248 | 8,4 (6,8 sin el 11-04) |
| 27 (11-10) | 10-13 → 11-09 | 5 | 263 | 8,4 (6,8 sin el 11-04) |

---

## 2026-11-11 — Corrida 28

### Métricas generales (GSC, datos hasta 2026-11-10; el 11-10 es preliminar)

| Ventana | Clics | Impresiones | CTR | Posición |
|---|---|---|---|---|
| Últimos 28 d (10-14 → 11-10) | 4 | 272 | 1,5 % | 8,4 (7,0 sin el 11-04) |
| Últimos 7 d (11-04 → 11-10) | 0 | 101 | 0 % | 10,9 (6,9 sin el 11-04) |
| 7 d anteriores (10-28 → 11-03) | 0 | 79 | 0 % | 6,1 |

- **Decimoquinta semana seguida de récord en 28 d: 272 impresiones (263 ayer).** La semana pasa de 79 a 101 (+28 %). El 11-10 ya trae 15 siendo preliminar.
- **Clics: 4 en 28 d (se fue de la ventana el clic del 10-13) y 16 días seguidos sin clics.** Los 4 son de Argentina (home 2, protección ES 1, migración ES 1).
- **Nota de costo EN: 73 imp en pos 4,6, 0 clics.** La query de universidad suma 23 imp en pos 1,7 en 28 d. Del 11-08 al 11-10 aparece desde Canadá, Italia, Reino Unido, Corea y USA, casi siempre en pos 1–2. Con el title nuevo ya van ~20 impresiones en pos 1–2 y 0 clics. Se evalúa el 11-19 (si llega a 30 sin clics, criterio de la corrida 24).
- Corrección EN 35 imp (pos 21,5, arrastrada por el 11-04; el 11-10 salió 1 vez en pos 60 desde Reino Unido para "auto-marked quizzes"). Corrección ES 29 en pos 8,1. `/en/` 25 en pos 3,2. Protección ES 19 en pos 7,2 con 1 clic.
- **Migración ES: 0 impresiones desde el 11-05 (6 días).** Venía con ~1 por día. Ya tuvo un hueco igual del 10-02 al 10-17, así que con este volumen no se lee como caída. Migración EN (title nuevo #43 desde el 11-02): 5 imp desde el cambio, en pos 33,5 (la query de Engrade) y dos días en pos 9. Antes del cambio salía en pos 3–7. Muestra chica; se mira el 11-16 como estaba previsto.
- Queries visibles (16): las mismas de ayer más "auto-marked quizzes" (pos 60) y "rv apoyo escolar" (pos 5). Ninguna query nueva con intención del público.

### Indexación
- `/en/solutions/` y `/soluciones/` (#47, de ayer): todavía sin rastreo nuevo (último 11-03 y 11-07). Indexadas, Breadcrumbs válidos.
- Sitemap: 48 URLs válidas, 0 errores, bajado el 11-10 a las 12:05. Hoy no cambió nada, así que no se reenvía.
- `request_indexing` sigue sin funcionar (no hay Chrome con CDP en heaven). Siguen pendientes de pedido manual `/en/solutions/` y `/soluciones/`.

### Crawlers (`bun run crawlers 7`, 11-04 → 11-11)
- Otra vez "Authentication error" al primer intento; `cf auth whoami` refrescó el token.
- **bingbot pidió `/en/solutions/` 7 veces, la última hoy**, y `/soluciones/` 4. Ya leyó la versión nueva del #47 (IndexNow del 11-10). También relee mucho las páginas `/ar/` (noindex, fuera del sitemap) y las URLs retiradas, que dan 301.
- **OAI-SearchBot: 41 pedidos, las mismas 4 páginas.** Protección ES y EN todos los días; `/en/solutions/` y `/en/solutions/law-firms/` el 11-07. Ninguna página nueva entra a su ciclo.
- ChatGPT-User: solo la sesión del 11-08 (home, hub, caso Apoyo Escolar RV, privacidad). PerplexityBot: corrección ES (11-06). GPTBot: solo sitemap/robots. ClaudeBot, Claude-User y Claude-SearchBot: 0.
- Googlebot: 123 pedidos sobre 40 rutas; `/` 10 veces y `/blog/` 7. Sigue releyendo las URLs de sectores retirados (301). Los `/en/ 301` de hoy son pedidos por http, que redirigen bien (verificado con curl).

### Auditoría técnica (crawl de producción)
- 48/48 URLs del sitemap con 200, `lastmod`, canonical self, un H1, JSON-LD que parsea, sin `noindex`. 49 destinos de links internos, 0 rotos y 0 redirigidos. robots.txt y llms.txt 200. http y www redirigen con 301.
- Solo detalles de longitud: 21 URLs con title de más de 65 caracteres o meta de más de 165 (la peor, evals ES con 206). Son páginas de casos, que ya se sabe que no traen clics (corrida 21), y notas con 1–3 impresiones. No se tocan: no hay dato que lo justifique.

### GEO / SERP
- "vantalogics plataformas educativas" en el buscador de la sesión: nada propio, solo papers. Es el mismo bloqueo de índice de siempre.
- "migrar academia online por etapas sin perder alumnos convivencia dos plataformas": la respuesta generada dice que **las fuentes no tratan la convivencia de dos plataformas con alumnos activos**. Cita papers (RIDE, UNAM), guías genéricas de migración de datos (Acronis, D2L, Shopify Plus), Teachfloor y un foro de alumnos donde la solución es "terminá el curso en la plataforma vieja". Confirma el hueco anotado en las corridas 16 y 21 (migración por etapas). Se encara después de la revisión del #43 (11-16). Sin evidencia propia de la convivencia en el repo del cliente todavía: hay que buscarla antes de escribir (la guía la trata en el paso 7 y en el punto 10 del checklist).

### Cambios
**Ninguno.** Todo lo que tiene tráfico está en ventana de espera (corrección y servicios de evaluación 11-12, migración EN 11-16, cobros 11-17, costo 11-19, redirecciones 11-23, índice de soluciones 11-24) o ya consolidado (protección, casos). No apareció ningún error técnico ni ninguna query nueva con intención que pida una página. Cambiar algo hoy solo mezclaría variables en las pruebas abiertas.

### Envíos
- Sin deploy de contenido, sin IndexNow y sin reenvío del sitemap: no cambió ninguna URL.
- Solo se commitea este registro.

### Pendientes / hipótesis para próximas corridas
- **11-12**: páginas de servicio de evaluación (#41) y meta de la nota de corrección (#42).
- **11-16**: migración EN (#43). Si el title EN no mejora, no se espeja en ES. En cualquier caso, preparar la sección de **migración por etapas** (convivencia de plataformas) con evidencia del caso Apoyo Escolar RV, buscando antes en su repo cómo convivieron Tiendup/WooCommerce y la plataforma nueva.
- **11-17**: cobros ES/EN (#32). **11-19**: nota de costo (#44). **11-23**: redirecciones (#45) e hipótesis GEO (si ninguna otra página entró al ciclo de OAI-SearchBot, comparar qué tiene protección que no tengan las otras). **11-24**: índice de soluciones (#47).
- **Cada corrida:** `cf auth whoami` y después `bun run crawlers 7`.
- Para el dueño, siguen abiertos: Chrome con CDP para `request_indexing` (o pedir a mano `/en/solutions/` y `/soluciones/`), Bing Webmaster Tools, `sameAs` con perfiles reales, autor con nombre, links desde los sitios de los clientes, el commit `6ce459f` con atribución y los montos de comisión de Hotmart en el pilar.

### Evolución desde el inicio del log

| Corrida | Ventana 28 d | Clics | Impresiones | Posición |
|---|---|---|---|---|
| 1 (10-05) | 09-07 → 10-05 | 4 | ~85 | ~7 (90 d: 29,5) |
| 2 (10-06) | 09-08 → 10-05 | 4 | 77 | 15,1 |
| 6 (10-12) | 09-14 → 10-11 | 5 | 89 | 12,3 |
| 11 (10-19) | 09-21 → 10-18 | 6 | 103 | 8,6 |
| 13 (10-21) | 09-23 → 10-20 | 8 | 107 | 8,8 |
| 16 (10-26) | 09-28 → 10-25 | 6 | 119 | 9,3 |
| 20 (10-30) | 10-02 → 10-29 | 7 | 158 | 7,9 |
| 22 (11-03) | 10-06 → 11-02 | 7 | 182 | ~7,0 |
| 24 (11-05) | 10-08 → 11-04 | 6 | 214 | 8,8 (6,9 sin el 11-04) |
| 26 (11-09) | 10-12 → 11-08 | 5 | 248 | 8,4 (6,8 sin el 11-04) |
| 27 (11-10) | 10-13 → 11-09 | 5 | 263 | 8,4 (6,8 sin el 11-04) |
| 28 (11-11) | 10-14 → 11-10 | 4 | 272 | 8,4 (7,0 sin el 11-04) |

---

## 2026-11-12 — Corrida 29

### Métricas generales (GSC, datos hasta 2026-11-11; el 11-11 es preliminar)

| Ventana | Clics | Impresiones | CTR | Posición |
|---|---|---|---|---|
| Últimos 28 d (10-15 → 11-11) | 4 | 283 | 1,4 % | 8,6 (7,3 sin el 11-04) |
| Últimos 7 d (11-05 → 11-11) | 0 | 91 | 0 % | 7,6 |
| 7 d anteriores (10-29 → 11-04) | 0 | 92 | 0 % | 10,8 (6,2 sin el 11-04) |

- **Decimosexta semana seguida de récord en 28 d: 283 impresiones (272 ayer).** Pero **la semana quedó plana: 91 contra 92**. Es la primera semana sin crecimiento desde el 10-05. El 11-11 todavía es preliminar (11 impresiones en pos 13,5), así que puede subir unas pocas.
- **Clics: 4 en 28 d, todos de Argentina, y 17 días seguidos sin clics** (el último fue migración ES el 10-26).
- **Nota de costo EN: 76 imp en pos 4,6, 0 clics.** La query de universidad suma 26 imp en pos 1,8 en 28 d. Con el title nuevo ya van ~23 impresiones en pos 1–2 sin un clic. Revisión el 11-19 con el criterio de la corrida 24.
- Corrección EN 37 imp (pos 20,8, arrastrada por el 11-04; el 11-11 salió 2 veces en pos 8). Corrección ES 29 en pos 8,1. `/en/` 24 en pos 3,2. Protección ES 21 en pos 6,7 con 1 clic. Migración ES 17 en pos 7,7 con 1 clic, todavía sin impresiones desde el 11-05. Migración EN 12 en pos 15,5.
- Queries visibles (17): las mismas de ayer más "graded quiz: model development" (pos 14, un quiz de Coursera, no es nuestra intención) y "proviamo" (pos 3, ruido). Ninguna query nueva con intención del público.

### Evaluación de cambios anteriores (revisión 11-12: #41 y #42)

- **#41 (FAQ con datos en las páginas de servicio de evaluación): el rastreo funcionó, las impresiones no. Se cierra sin seguir invirtiendo en esas páginas.**
  - Las 4 URLs se rastrearon después del cambio del 10-29: generación EN el 10-31, generación ES el 11-01, corrección asistida ES el 11-02 (**no se rastreaba desde el 08-18**) y corrección asistida EN el 11-03. Todas "Submitted and indexed", con Breadcrumbs válidos.
  - Impresiones del 10-29 al 11-11: generación EN 1 (11-06, pos 5), corrección asistida ES 1 (11-04, pos 10) y corrección asistida EN 1 (10-30, pos 8). Generación ES tiene 4 en todo el período desde el 09-20. Antes del cambio tenían lo mismo: entre 0 y 1 por semana.
  - Aprendizaje: un `lastmod` nuevo consigue que Google rastree en 2–5 días, pero una FAQ con datos no convierte una página de servicio en una página que Google muestra. Para estos temas Google muestra la nota (corrección ES/EN, 66 impresiones), no la página de servicio. Las páginas de servicio se quedan como están: le pasan el link a la nota y son el destino de conversión.
- **#42 (meta con cifras en la nota de corrección): neutro. Se deja la meta como está.**
  - ES antes (10-16 → 10-28, 13 días): ~13 impresiones en pos ~8,5, 0 clics. ES después (10-29 → 11-11, 14 días): 16 impresiones en pos ~7,5, 0 clics. EN después: 25 impresiones en pos 1–8 (sin contar el dato raro del 11-04), 0 clics.
  - Con ~40 impresiones en pos 5–9, el CTR esperado da 1–2 clics. Que haya 0 no prueba que la meta sea peor. Tampoco se puede saber si Google muestra nuestra meta o reescribe el snippet. No hay motivo para revertirla: es la variable más liviana y no cambió la posición.
  - ES con 1 sola impresión del 11-06 al 11-11 (venía de 4 el 11-05). Ya tuvo huecos así (10-17 → 10-21). Se mira en la próxima corrida. Si se cumplen 10 días sin impresiones, se revisa el rastreo.

### Indexación
- Las 4 páginas de servicio de evaluación: indexadas (ver arriba).
- Sitemap: 48 URLs válidas, 0 errores, bajado el 11-10 a las 12:05. Hoy no cambió nada, así que no se reenvía.
- `request_indexing` sigue sin funcionar (no hay Chrome con CDP en heaven). Siguen pendientes de pedido manual `/en/solutions/` y `/soluciones/`, aunque **Googlebot ya pidió `/soluciones/` 4 veces (la última el 11-11)**, así que probablemente ya leyó la versión del #47.

### Crawlers (`bun run crawlers 7`, 11-05 → 11-12)
- `cf auth whoami` antes de correrlo: esta vez no dio "Authentication error".
- **ChatGPT-User, sesiones nuevas: `/` 3 veces el 11-11 y el hub `/plataformas-educativas/` 2 veces el 11-12.** Más la sesión del 11-08 (home, caso Apoyo Escolar RV, privacidad). Son tres días distintos en una semana con alguien en ChatGPT que abre la home y el hub. Es la señal GEO más directa que hay de que el sitio se lee para responder preguntas sobre Vantalogics o sobre plataformas.
- **OAI-SearchBot: 39 pedidos, las mismas 4 páginas.** Protección EN (última hoy) y ES todos los días, `/en/solutions/` y `/en/solutions/law-firms/` el 11-07. Ninguna página nueva entra a su ciclo.
- bingbot: 127 pedidos sobre 41 rutas. Corrección EN sigue siendo la más pedida (15, la última hoy). `/en/solutions/` 6 veces. Los 301 de rutas con barra (`/correccion-asistida/`, `/en/education-platforms/migration/`, `/`) son pedidos por http, que redirigen bien (el crawl de https da 200 en todas).
- Googlebot: 127 pedidos sobre 37 rutas. La nota de costo EN 5 veces (la última hoy) y la ES 3. Sigue releyendo las URLs de los sectores retirados (301).
- PerplexityBot: corrección ES (11-06). GPTBot solo sitemap y robots. ClaudeBot, Claude-User y Claude-SearchBot: 0.

### Auditoría técnica (crawl de producción)
- 48/48 URLs del sitemap con 200, `lastmod`, canonical self, un H1, JSON-LD que parsea y sin `noindex`. 49 destinos de links internos, 0 rotos y 0 redirigidos. robots.txt, llms.txt y la clave de IndexNow responden 200.

### Preparación para el 11-16: sección de migración por etapas
Se buscó en el repo del cliente la evidencia que faltaba (la corrida 28 dejó escrito que no había que escribir sin ella). La guía ES ya cubre la segunda pasada de ventas de la transición (paso 7), el video MP4 conviviendo con el streaming y la plataforma vieja en solo lectura (punto 10). **Le falta esto, todo verificable en el repo de Apoyo Escolar RV:**
1. **El vencimiento del acceso migrado se calcula desde la fecha de compra original, no desde el día de la migración.** El script `migrate-legacy-users.ts` (2025-11-21) pone `expiresAt` = fecha de compra + 12 meses. El plan de migración lo dice como objetivo: "manteniendo el tiempo de acceso restante". La guía no lo menciona en ningún lado. La búsqueda de hoy ("migrar alumnos de Tiendup o WooCommerce… respetar fecha de vencimiento del acceso") no devuelve ninguna fuente que lo trate: son todas guías de migración de tiendas (Shopify, Tiendanube, LitExtension).
2. **La experiencia nueva se prende detrás de un solo interruptor, y la URL del curso no cambia para el alumno.** Commit `4baf2468` (2026-08-13): `PLATFORM_V2` prende y apaga juntos el portal del curso, el progreso, la comunidad, el chat y la gamificación. Con el interruptor apagado, `/my-courses/<curso>` redirige al reproductor de siempre, "así que el alumno no nota nada". 38 endpoints de v2 devuelven 404 si la v2 no está prendida en ese entorno.
3. **Restituir accesos por derecho y no por lo que se observó.** Commit `d886dbcb` (2026-08-18): cuando hay que mudar un grupo, la audiencia sale de las compras completadas y vigentes, porque la base no sabe quién entró al grupo (10.184 de 10.709 eventos son "enlace enviado por email"). Antes de enviar se corre una simulación obligatoria, y los envíos salen a 30 por minuto, con un id determinístico para que apretar dos veces no mande dos mails.
- Datos que no se publican: emails, nombres de alumnos, nombre de la docente, nombre del asistente interno, montos (el script guarda `amount: 0`, que no aporta nada).
- Plan: si el 11-16 el title EN (#43) no muestra nada negativo, sumar a la guía ES y EN una sección "Migrar por etapas sin cortar el acceso" con los 3 puntos, una línea nueva en el checklist ("vencimientos calculados desde la compra original") y una FAQ. Con `updated` nuevo, porque cambia el contenido.

### GEO / SERP
- "migrar alumnos de Tiendup o WooCommerce a plataforma propia respetar fecha de vencimiento del acceso": ninguna fuente trata alumnos ni vencimientos. Citan ecosire, LitExtension, Tiendanube, Seahawk, Kinsta, LaunchTip, WPBeginner, Hackceleration y un PDF de Shopify Plus, todos de migración de tiendas. La respuesta dice que sobre Tiendup no aparece nada. Es el mismo hueco que la corrida 28 encontró sobre la convivencia de plataformas.

### Cambios
**Ninguno en el sitio.** #41 y #42 se cierran sin cambios: revertirlos no tiene sentido, porque ninguno hizo daño, e iterar sobre páginas de servicio no tiene dato que lo justifique. Lo demás sigue en ventana de espera: migración EN 11-16, cobros 11-17, costo 11-19, redirecciones 11-23 e índice de soluciones 11-24. La sección de migración por etapas espera al 11-16 para no mezclarse con la prueba del title EN.

### Envíos
- Sin deploy de contenido, sin IndexNow y sin reenvío del sitemap: no cambió ninguna URL.
- Solo se commitea este registro.

### Pendientes / hipótesis para próximas corridas
- **11-13**: ver si la semana sigue plana con el 11-11 completo. Si la semana del 11-06 al 11-12 queda por debajo de 91, mirar qué página perdió impresiones antes de leerlo como estancamiento.
- **11-16**: migración EN (#43) y, si da el visto bueno, publicar la sección de migración por etapas (ES + EN) con la evidencia de arriba.
- **11-17**: cobros ES/EN (#32). **11-19**: nota de costo (#44). **11-23**: redirecciones (#45) e hipótesis GEO (protección sigue siendo la única página en el ciclo de OAI-SearchBot). **11-24**: índice de soluciones (#47).
- Corrección ES: si llega a 10 días sin impresiones (11-15), revisar el rastreo y la posición por query.
- **Cada corrida:** `cf auth whoami` y después `bun run crawlers 7`. Seguir las sesiones de ChatGPT-User sobre la home y el hub.
- Para el dueño, siguen abiertos: Chrome con CDP para `request_indexing` (o pedir a mano `/en/solutions/` y `/soluciones/`), Bing Webmaster Tools, `sameAs` con perfiles reales, autor con nombre, links desde los sitios de los clientes, el commit `6ce459f` con atribución y los montos de comisión de Hotmart en el pilar.
- No tocar: migración EN (11-16), cobros (11-17), nota de costo ES/EN y notas relacionadas (11-19), redirecciones (11-23), índice de soluciones (11-24), protección y casos (consolidados), páginas de servicio de evaluación y meta de corrección (cerradas hoy).

### Evolución desde el inicio del log

| Corrida | Ventana 28 d | Clics | Impresiones | Posición |
|---|---|---|---|---|
| 1 (10-05) | 09-07 → 10-05 | 4 | ~85 | ~7 (90 d: 29,5) |
| 2 (10-06) | 09-08 → 10-05 | 4 | 77 | 15,1 |
| 6 (10-12) | 09-14 → 10-11 | 5 | 89 | 12,3 |
| 11 (10-19) | 09-21 → 10-18 | 6 | 103 | 8,6 |
| 13 (10-21) | 09-23 → 10-20 | 8 | 107 | 8,8 |
| 16 (10-26) | 09-28 → 10-25 | 6 | 119 | 9,3 |
| 20 (10-30) | 10-02 → 10-29 | 7 | 158 | 7,9 |
| 22 (11-03) | 10-06 → 11-02 | 7 | 182 | ~7,0 |
| 24 (11-05) | 10-08 → 11-04 | 6 | 214 | 8,8 (6,9 sin el 11-04) |
| 26 (11-09) | 10-12 → 11-08 | 5 | 248 | 8,4 (6,8 sin el 11-04) |
| 27 (11-10) | 10-13 → 11-09 | 5 | 263 | 8,4 (6,8 sin el 11-04) |
| 28 (11-11) | 10-14 → 11-10 | 4 | 272 | 8,4 (7,0 sin el 11-04) |
| 29 (11-12) | 10-15 → 11-11 | 4 | 283 | 8,6 (7,3 sin el 11-04) |

---

## 2026-11-13 — Corrida 30

### Métricas generales (GSC, datos hasta 2026-11-12; el 11-12 es preliminar)

| Ventana | Clics | Impresiones | CTR | Posición |
|---|---|---|---|---|
| Últimos 28 d (10-16 → 11-12) | 4 | 295 | 1,4 % | 8,5 (7,2 sin el 11-04) |
| Últimos 7 d (11-06 → 11-12) | 0 | 90 | 0 % | 7,0 |
| 7 d anteriores (10-30 → 11-05) | 0 | 92 | 0 % | 11,5 (7,3 sin el 11-04) |

- **Decimoséptima semana seguida de récord en 28 d: 295 impresiones (283 ayer).** El 11-11 cerró en 14 (ayer figuraba con 11), así que la semana del 11-05 al 11-11 terminó en 94 contra 92: no fue una caída.
- **La semana del 11-06 al 11-12 queda en 90 contra 92, con el 11-12 todavía preliminar (15).** Es la segunda semana plana seguida. La posición queda casi igual sin el dato raro del 11-04 (7,0 contra 7,3). Se miró qué páginas perdieron impresiones, como estaba previsto:
  - Bajan: corrección ES 11 → 3 (pero en pos 4,3, contra 7,7 antes), migración ES 8 → 1 (pos 1), Lu Apuntes ES 7 → 2, costo EN 32 → 27 y costo ES 6 → 2.
  - Suben: protección ES 3 → 10, caso SIED ES 0 → 7, migración EN 3 → 7 (pos 23 → 16; el 11-12 salió 3 veces en pos 6), corrección EN 10 → 11 (pos 47 → 9,5), `/en/` 1 → 5, caso Apoyo Escolar RV ES 0 → 4.
  - Lectura: no hay una página que se caiga. El total se mantiene porque se compensan altibajos de 1 a 8 impresiones por página, con el volumen de ahora. Las páginas que bajan en impresiones salen mejor posicionadas.
- **Clics: 4 en 28 d, todos de Argentina, y 18 días seguidos sin clics** (el último fue migración ES el 10-26).
- **Nota de costo EN: 80 imp en pos 4,6, 0 clics.** La query de universidad suma 27 imp en pos 1,8. Revisión el 11-19.
- Queries visibles (19): las mismas que ayer. Ninguna nueva con intención del público.

### Evaluación pendiente del 11-12
- **Corrección ES:** ya no está en riesgo de los 10 días sin impresiones. Salió el 11-10 (pos 5) y 2 veces el 11-12 (pos 4). Se cierra el seguimiento.
- **Migración ES:** volvió a salir el 11-12, en pos 1 (también el 11-03). Lleva sin rastreo desde el 10-19, indexada. Nada que hacer.

### Indexación
- **`/soluciones/` se rastreó el 11-11 a las 23:07, después del deploy del #47 (11-10).** Google ya tiene la versión con el párrafo de alcance y la ItemList. Indexada, Breadcrumbs válidos.
- `/en/solutions/`: sigue con el rastreo del 11-03 (indexada). Googlebot no la pidió en 7 días; bingbot sí, 6 veces. Sigue pendiente el pedido manual de indexación.
- Migración ES: indexada, último rastreo 10-19.
- Sitemap: hoy no cambió nada, no se reenvía.

### Crawlers (`bun run crawlers 7`, 11-06 → 11-13)
- `cf auth whoami` antes: sin errores de autenticación.
- **ChatGPT-User: `/` 4 veces y el hub `/plataformas-educativas/` 2 veces el 11-12**, más la sesión del 11-08 (caso Apoyo Escolar RV, privacidad). Sigue la señal de ayer.
- **OAI-SearchBot: 38 pedidos, las mismas 4 páginas** (protección EN, la última hoy; protección ES; `/en/solutions/` y `/en/solutions/law-firms/` el 11-07). Ninguna página nueva entra a su ciclo.
- bingbot: 114 pedidos sobre 41 rutas. Lo más pedido: `/en/blog/` y `/en/solutions/` (6 cada una), evals ES y costo ES (5). Los 301 sobre rutas vigentes (`/en/education-platforms/migration/`, `/ar/cases/academia-dr-la-rosa/`, `/`) son pedidos por http: con https dan 200 (verificado con curl).
- Googlebot: 108 pedidos sobre 32 rutas; `/` 9 veces, `/soluciones/` 3, costo ES 3 y costo EN 2. Sigue releyendo las URLs de los sectores retirados (301).
- PerplexityBot: corrección ES (11-06). GPTBot: solo sitemap y robots. ClaudeBot, Claude-User y Claude-SearchBot: 0.

### Auditoría técnica (crawl de producción)
- 48/48 URLs del sitemap con 200 y `lastmod`, canonical self, un H1, JSON-LD que parsea y sin `noindex`. 49 destinos de links internos: 0 rotos y 0 redirigidos. robots.txt, llms.txt y la clave de IndexNow responden 200.

### GEO / SERP
- **"how much does it cost to add AI tutoring to our university per student"** (la query con más impresiones del sitio): la respuesta cita ibl.ai (2 notas), Quadc, The 74, CallSphere y un par de blogs más. **Todas las fuentes citadas dan montos en dólares por alumno por mes o por año.** Nuestra nota no da montos (regla del dueño: sin precios) sino tokens, proporciones y la fórmula. Es la explicación más probable de las ~25 impresiones en pos 1–2 sin un clic: el snippet no promete el número que la persona busca. **No se cambia la regla.** El 11-19 se evalúa con esto en mente: el valor de la nota es que la citen por el método (tokens por sesión, la fórmula, qué mueve el costo), no el clic. Si se quiere competir por el clic, la única salida compatible con la regla es un title o una meta que prometa "calculá el costo por alumno con la fórmula" y no "cuánto cuesta". Se decide el 11-19, no antes.

### Cambios
**Ninguno en el sitio.** La semana plana no la explica ninguna página que se caiga, así que no hay nada que corregir. Lo demás sigue en ventana de espera: migración EN el 11-16 (con la sección de migración por etapas preparada), cobros el 11-17, costo el 11-19, redirecciones el 11-23 e índice de soluciones el 11-24.

### Envíos
- Sin deploy de contenido, sin IndexNow y sin reenviar el sitemap: no cambió ninguna URL.
- Solo se commitea este registro.

### Pendientes / hipótesis para próximas corridas
- **11-16**: migración EN (#43). Dato a favor: el 11-12 salió 3 veces en pos 6, y en la semana pasó de pos 23 a 16. Si se confirma, publicar la sección "Migrar por etapas sin cortar el acceso" (ES + EN) con la evidencia de la corrida 29.
- **11-17**: cobros ES/EN (#32). **11-19**: nota de costo (#44), con lo que se vio hoy en la SERP: todas las fuentes que aparecen dan dólares, que nosotros no damos. **11-23**: redirecciones (#45) e hipótesis GEO (protección sigue siendo la única página en el ciclo de OAI-SearchBot). **11-24**: índice de soluciones (#47); `/soluciones/` ya se rastreó, `/en/solutions/` no.
- Si la semana del 11-07 al 11-13 vuelve a quedar en ~90, ya son tres semanas planas: revisar si el techo es de cobertura (pocas páginas con impresiones) y no de posición, y priorizar páginas nuevas en los huecos ya detectados (migración por etapas, acceso migrado con vencimiento).
- **Cada corrida:** `cf auth whoami` y después `bun run crawlers 7`.
- Para el dueño, siguen abiertos: Chrome con CDP para `request_indexing` (o pedir a mano `/en/solutions/`), Bing Webmaster Tools, `sameAs` con perfiles reales, autor con nombre, links desde los sitios de los clientes, el commit `6ce459f` con atribución y los montos de comisión de Hotmart en el pilar.
- No tocar: migración EN (11-16), cobros (11-17), nota de costo ES/EN y notas relacionadas (11-19), redirecciones (11-23), índice de soluciones (11-24), protección y casos (consolidados), páginas de servicio de evaluación y meta de corrección (cerradas).

### Evolución desde el inicio del log

| Corrida | Ventana 28 d | Clics | Impresiones | Posición |
|---|---|---|---|---|
| 1 (10-05) | 09-07 → 10-05 | 4 | ~85 | ~7 (90 d: 29,5) |
| 2 (10-06) | 09-08 → 10-05 | 4 | 77 | 15,1 |
| 6 (10-12) | 09-14 → 10-11 | 5 | 89 | 12,3 |
| 11 (10-19) | 09-21 → 10-18 | 6 | 103 | 8,6 |
| 13 (10-21) | 09-23 → 10-20 | 8 | 107 | 8,8 |
| 16 (10-26) | 09-28 → 10-25 | 6 | 119 | 9,3 |
| 20 (10-30) | 10-02 → 10-29 | 7 | 158 | 7,9 |
| 22 (11-03) | 10-06 → 11-02 | 7 | 182 | ~7,0 |
| 24 (11-05) | 10-08 → 11-04 | 6 | 214 | 8,8 (6,9 sin el 11-04) |
| 26 (11-09) | 10-12 → 11-08 | 5 | 248 | 8,4 (6,8 sin el 11-04) |
| 27 (11-10) | 10-13 → 11-09 | 5 | 263 | 8,4 (6,8 sin el 11-04) |
| 28 (11-11) | 10-14 → 11-10 | 4 | 272 | 8,4 (7,0 sin el 11-04) |
| 29 (11-12) | 10-15 → 11-11 | 4 | 283 | 8,6 (7,3 sin el 11-04) |
| 30 (11-13) | 10-16 → 11-12 | 4 | 295 | 8,5 (7,2 sin el 11-04) |

---

## 2026-11-16 — Corrida 31

### Métricas generales (GSC, datos hasta 2026-11-15; el 11-15 es preliminar)

| Ventana | Clics | Impresiones | CTR | Posición |
|---|---|---|---|---|
| Últimos 28 d (10-19 → 11-15) | 3 | 328 | 0,9 % | 8,3 (7,1 sin el 11-04) |
| Últimos 7 d (11-09 → 11-15) | 0 | 108 | 0 % | 7,8 |
| 7 d anteriores (11-02 → 11-08) | 0 | 102 | 0 % | 10,4 (6,3 sin el 11-04) |

- **Decimoctava semana seguida de récord en 28 d: 328 impresiones (295 el 11-13).** La semana vuelve a crecer: 108 contra 102 (+6 %), después de dos semanas planas. El techo de ~90 no se repitió.
- **Clics: 3 en 28 d (se fue de la ventana un clic anterior al 10-19; quedan los 2 del 10-20 y el de migración ES del 10-26) y 21 días seguidos sin clics.** Todos de Argentina.
- **Nota de costo EN: 89 imp en pos 4,3, 0 clics.** La query de universidad suma 34 imp en pos 1,6. En la semana aparece desde USA, Reino Unido, Italia, Austria, Irlanda, Corea y Portugal, casi siempre en pos 1. Revisión el 11-19.
- Corrección EN 40 imp (pos 20,3; Reino Unido 5 en pos 24). **Query nueva con intención: "are automatic maths scoring engines accurate with equivalent answers and unusual formats?" → corrección EN, 3 imp en pos 2,3.** Es una pregunta conversacional larga, del mismo tipo que la de universidad. Se anota; con 3 impresiones no se actúa.
- **Query nueva: "download protection for courses" → protección EN, 3 imp en pos 20,3 (USA).** Primera query no de marca de protección EN. Pos 20: se mira si sube sola.
- Corrección ES 32 en pos 7,6. `/en/` 31 en pos 3,0. Protección ES 23 en pos 7,2. Migración ES 18 en pos 7,4 con 1 clic; EN 15 en pos 13,6.
- Países (7 d): USA 23 (pos 8,2), Costa Rica 9 (pos 1,3), Reino Unido 9, Argentina 8, Chile 6, Colombia 5, España 5. 32 países con al menos una impresión.

### Evaluación de cambios anteriores (revisión 11-16: #43)

- **#43 (title y meta de migración EN): neutro, con muestra chica. No se espeja en ES y no se revierte.**
  - Antes (10-08 → 11-01, rastreo previo al cambio): 12 imp, pos 1–10 (media ~5,5), 0 clics.
  - Después (rastreo del 11-04 → 11-15): 9 imp. Sin la query de Engrade (2 en pos 33,5, fuera de intención) ni el 69 del 11-11: 6 imp en pos 6–9. 0 clics.
  - Lectura: ni ganó clics ni se puede afirmar que bajó la posición (6 impresiones). El title nuevo entra completo en el snippet, que era el objetivo mecánico. Como la ES tiene el único clic de la guía, no se toca su title: la prueba no dio un motivo para hacerlo.
  - Aprendizaje (igual que #42): con 1–2 impresiones por día, los cambios de title/meta no se pueden medir en 2 semanas. La palanca que queda es el contenido.

### Indexación
- **`/en/solutions/` se rastreó hoy a las 10:43** (#47). Se cierra el pedido manual pendiente desde el 11-10.
- Migración EN: rastreada el 11-15 (antes del cambio de hoy). Migración ES: rastreada el 11-13. Las dos indexadas, Breadcrumbs válidos.
- `batch_url_inspection` falló con "[SSL] record layer failure" en las 7 URLs a la vez; una por una con `inspect_url_enhanced` funcionó. Probable problema de concurrencia del wrapper.
- `request_indexing` sigue roto ("Chrome is not reachable on 127.0.0.1:9222").

### Crawlers (`bun run crawlers 7`, 11-09 → 11-16)
- **Los conteos salieron todos en múltiplos de 10 y con muy pocas rutas por bot** (bingbot 9, Googlebot 7). Antes la ventana de 7 días daba conteos casi exactos y 30–40 rutas. La API devolvió una muestra más gruesa esta vez; no se comparan los números con las corridas anteriores.
- **Casi todo lo que firma como bot de IA son escáneres:** OAI-SearchBot pidió `/litellm/spend/logs` y `/prisma/schema.prisma`, ClaudeBot `/litellm/key/info`, GPTBot `/.env.production.local`, PerplexityBot `/azure-pipelines.yml`, DuckAssistBot `/apps/web/.env`, Perplexity-User `/.vercel/project.json`. Todos 404. Es el mismo patrón que los falsos Googlebot de `/wp/`: user agents falsos buscando secretos. No hay nada expuesto.
- Pedidos reales: OAI-SearchBot sigue con protección EN (11-13). Googlebot: `/`, costo ES, evals ES, `/soluciones/` y **migración EN el 11-15**. bingbot: hub EN, búsqueda semántica EN, corrección asistida EN.
- ChatGPT-User: 0 en la muestra (la semana pasada abría home y hub). Con la muestra gruesa no se puede afirmar que se cortó.

### Auditoría técnica (crawl de producción, después del deploy)
- 48/48 URLs del sitemap con 200, canonical self, un H1 y sin `noindex`. Links internos de las dos páginas cambiadas: 0 rotos. robots.txt, llms.txt y sitemap 200; llms.txt ya lista la guía con la fecha nueva.
- Cloudflare devuelve 403 al user agent `Python-urllib` (con curl, 200). No afecta a crawlers reales; para auditar hay que usar curl.

### GEO / SERP
- "migrate online course students to new platform keep access expiration date original purchase": aparecen ayudas de plataformas (Thinkific con la columna de vencimiento en la importación masiva, Learnybox, Ruzuku), avisos de migración de academias puntuales (Integrative Nutrition, The Expedition Project, Elastic, Coursera) y listas genéricas. Ninguna fuente explica por qué el vencimiento se cuenta desde la compra original ni cómo convivir por etapas con datos de un caso. Es el hueco que cubre la sección nueva.

### Cambios

| # | URL | Qué cambió | Por qué (dato) | Hipótesis | Métrica a mirar | Revisión |
|---|---|---|---|---|---|---|
| 48 | `/plataformas-educativas/migracion/` + `/en/education-platforms/migration/` | **Sección nueva "Migrar por etapas sin cortar el acceso" / "Migrating in stages without cutting off access"**, entre el paso 7 y la sección de video, con tres subsecciones: (1) el vencimiento se cuenta desde la compra original (cada compra importada vence 12 meses después de su fecha original: `scripts/migrate-legacy-users.ts` del repo de Apoyo Escolar RV, `planId: legacy-12-months`); (2) la experiencia nueva se prende con un solo interruptor, sin rebuild, la URL del curso no cambia y los 38 endpoints de v2 no existen con el interruptor apagado (commit `4baf2468`, 2026-08-13); (3) los accesos se restituyen por derecho y no por lo observado: 10.184 de 10.709 eventos eran "enlace enviado", simulación obligatoria, 30 envíos por minuto con id fijo (commit `d886dbcb`, 2026-08-18). **Checklist**: ítem nuevo 4 ("vencimientos calculados desde la fecha de compra original"), pasa de 10 a 11 puntos. **FAQ nueva**: "¿Se puede migrar sin cerrar la academia un fin de semana?". `updated` → 2026-11-16 (dateModified en el WebPage y lastmod en el sitemap). Title y meta sin cambios (ES y EN). Sin montos, sin nombres de personas, sin LearnBase, sin recomendar competidores. | La guía lleva 6 semanas estancada en pos 6–9 (ES 18 imp en pos 7,4; EN 15 en 13,6) y #43 no movió nada. Tres búsquedas (corridas 28 y 29, y hoy en EN) muestran que ninguna fuente trata la convivencia de plataformas con alumnos activos ni el vencimiento del acceso migrado. Es contenido con evidencia propia que la SERP no tiene. | Google relee la guía en 2–5 días (como #41 con `lastmod` nuevo). Con más profundidad, la guía sube de pos 7 a 3–5 en sus queries y suma impresiones para "migrar alumnos", "convivencia de plataformas" y "vencimiento". Que la citen los motores de IA por el dato del vencimiento y la restitución por derecho. | Rastreo de las 2 URLs; impresiones y posición (28 d) de migración ES/EN; queries nuevas con "etapas", "acceso", "vencimiento", "expiry", "without losing"; web search de las queries de la corrida 28. | 2026-11-30 |

### Envíos
- Deploy por push a `main` (run 43863246264, ok en 31 s). IndexNow desde CI: `200 for 2 URLs` (las dos guías).
- Sitemap reenviado a GSC (12:05).
- `request_indexing` sin Chrome: pedir a mano las dos guías de migración si el dueño puede.

### Pendientes / hipótesis para próximas corridas
- **11-17**: cobros ES/EN (#32). **11-19**: nota de costo (#44): 34 imp en pos 1,6 en la query de universidad y 0 clics; decidir con el criterio de la corrida 24 y lo visto en la SERP de la corrida 30 (todas las fuentes citadas dan dólares). **11-23**: redirecciones (#45) e hipótesis GEO de OAI-SearchBot. **11-24**: índice de soluciones (#47), ya rastreado en ES y EN. **11-30**: migración por etapas (#48).
- Ver el rastreo de las dos guías de migración en las próximas corridas.
- Queries conversacionales en inglés (universidad, "maths scoring engines… equivalent answers") salen en pos 1–2 sin clics: patrón de AI Overview. Si la de corrección suma 10+ impresiones, revisar que la nota EN responda en la primera línea si la corrección automática acepta respuestas equivalentes y formatos raros.
- Crawlers: si la próxima corrida vuelve a dar conteos en múltiplos de 10 con 7 días, revisar `scripts/crawler-hits.mjs` (límite de filas o cambio de muestreo de la API).
- **Cada corrida:** `cf auth whoami` y después `bun run crawlers 7`.
- Para el dueño, siguen abiertos: Chrome con CDP para `request_indexing` (o pedir a mano las dos guías de migración), Bing Webmaster Tools, `sameAs` con perfiles reales, autor con nombre, links desde los sitios de los clientes, el commit `6ce459f` con atribución y los montos de comisión de Hotmart en el pilar.
- No tocar: migración ES/EN (11-30), cobros (11-17), nota de costo ES/EN y relacionadas (11-19), redirecciones (11-23), índice de soluciones (11-24), protección y casos (consolidados), páginas de servicio de evaluación y meta de corrección (cerradas).

### Evolución desde el inicio del log

| Corrida | Ventana 28 d | Clics | Impresiones | Posición |
|---|---|---|---|---|
| 1 (10-05) | 09-07 → 10-05 | 4 | ~85 | ~7 (90 d: 29,5) |
| 2 (10-06) | 09-08 → 10-05 | 4 | 77 | 15,1 |
| 6 (10-12) | 09-14 → 10-11 | 5 | 89 | 12,3 |
| 11 (10-19) | 09-21 → 10-18 | 6 | 103 | 8,6 |
| 13 (10-21) | 09-23 → 10-20 | 8 | 107 | 8,8 |
| 16 (10-26) | 09-28 → 10-25 | 6 | 119 | 9,3 |
| 20 (10-30) | 10-02 → 10-29 | 7 | 158 | 7,9 |
| 22 (11-03) | 10-06 → 11-02 | 7 | 182 | ~7,0 |
| 24 (11-05) | 10-08 → 11-04 | 6 | 214 | 8,8 (6,9 sin el 11-04) |
| 26 (11-09) | 10-12 → 11-08 | 5 | 248 | 8,4 (6,8 sin el 11-04) |
| 28 (11-11) | 10-14 → 11-10 | 4 | 272 | 8,4 (7,0 sin el 11-04) |
| 30 (11-13) | 10-16 → 11-12 | 4 | 295 | 8,5 (7,2 sin el 11-04) |
| 31 (11-16) | 10-19 → 11-15 | 3 | 328 | 8,3 (7,1 sin el 11-04) |

---

## 2026-11-17 — Corrida 32

### Métricas generales (GSC, datos hasta 2026-11-16; el 11-16 es preliminar)

| Ventana | Clics | Impresiones | CTR | Posición |
|---|---|---|---|---|
| Últimos 28 d (10-20 → 11-16) | 3 | 346 | 0,9 % | 8,6 (7,5 sin el 11-04) |
| Últimos 7 d (11-10 → 11-16) | 0 | 114 | 0 % | 8,8 |
| 7 d anteriores (11-03 → 11-09) | 0 | 101 | 0 % | 10,5 (incluye el 11-04) |

- **Decimonovena semana seguida de récord en 28 d: 346 impresiones (328 ayer).** La semana sube a 114 contra 101 (+13 %). El 11-16 ya trae 22 siendo preliminar, el día con más impresiones desde el 11-04.
- **Clics: 3 en 28 d, todos de Argentina, y 22 días seguidos sin clics** (el último fue migración ES el 10-26).
- La posición del 11-16 (12,7) la tiran el caso Lu Apuntes ES (3 imp desde Argentina en pos 17 para "luapuntes") y corrección EN (pos 54 desde Reino Unido). Lu Apuntes ES suma 21 imp en 28 d (pos 10,5), casi todas búsquedas de marca del cliente en las que su propio sitio va primero.
- Nota de costo EN: 89 imp en pos 4,3; la query de universidad 36 imp en pos 1,9, 0 clics. Revisión el 11-19.
- "download protection for courses" → protección EN: 4 imp en pos 21 (USA, 11-14 a 11-16). Sigue en pos 19–23, no sube sola todavía.
- "are automatic maths scoring engines accurate…" → corrección EN: sigue en 3 imp (umbral para actuar: 10).

### Evaluación de cambios anteriores (revisión 11-17: #32 y #34)

- **#32 (guía de cobros y acceso ES/EN) y #34 (link en el footer): sin demanda en 4 semanas. Se mantiene el contenido y se ataca el enlazado contextual.**
  - Desde la publicación (10-20): ES 2 imp en pos 6, EN 1 imp en pos 2. 0 clics. Es la página del cluster con menos impresiones (protección ES 26, migración ES 17 en el mismo período).
  - **URL Inspection: cobros ES no se rastrea desde el 10-20 (28 días) y la única URL de referencia que Google lista es el sitemap.** Googlebot no la pidió en los últimos 7 días (`bun run crawlers 7`). EN se rastreó el 11-07; refieren el sitemap, la ES y la nota tutor o búsqueda semántica EN.
  - El footer (#34, en todas las páginas) no cambió nada: pasar de 3 a 46 páginas de origen no hizo que Google la releyera. Un link de footer pesa poco.
  - **Los dos casos de donde salen los datos de la guía (Lu Apuntes y Apoyo Escolar RV) no la enlazaban.** La guía enlaza a los casos (`cases:`), pero los casos no enlazaban a la guía: el campo `guides` de `src/data/cases.ts` solo tenía migración y protección. Los casos sí se rastrean (Lu Apuntes ES 11-14, Apoyo ES 11-14 y EN 11-14) y ChatGPT-User abrió los dos el 11-13 en una sesión que pasó por home, hub y migración, pero no por cobros.
  - SERP de hoy ("cómo dar acceso automático a un curso online cuando el alumno paga por transferencia o Mercado Pago"): conectores de Zapier (Kajabi, Teachable, Thinkific, systeme.io), docs de Mercado Pago, un plugin de Moodle y la ayuda de Tiendanube. **La respuesta generada dice textualmente que "los resultados no explican cómo detectar transferencias automáticamente".** Es lo que cubre la guía (CVU por orden, estados de la transferencia). El contenido no es el problema: falta que Google lo relea y le dé peso.
  - Title ES contra el hub: el hub va por "desarrollo de plataformas educativas a medida" y la guía por "cobrar cursos online y dar acceso automático". No compiten (ninguna query visible las cruza). No se toca el title.

### Indexación
- Migración ES (#48): último rastreo 11-13; EN 11-15. Ninguna de las dos se releyó todavía después del deploy de ayer. Indexadas, Breadcrumbs válidos.
- Cobros ES: indexada, último rastreo 10-20 (ver arriba). Cobros EN: indexada, 11-07.
- Lu Apuntes ES: indexada; URL Inspection dice rastreo del 11-06, pero los logs de Cloudflare muestran a Googlebot pidiéndola el 11-14.
- `request_indexing` sigue sin Chrome.

### Crawlers (`bun run crawlers 7`, 11-10 → 11-17)
- `cf auth whoami` sin errores. **Los conteos vuelven a ser casi exactos** (bingbot 150 pedidos sobre 54 rutas, Googlebot 180 sobre 58). La muestra gruesa de ayer fue puntual; no hace falta tocar `scripts/crawler-hits.mjs`.
- **ChatGPT-User, 11-12 y 11-13: `/` 4 veces, hub, migración ES, caso Apoyo Escolar RV y caso Lu Apuntes.** Es una sesión que recorrió el cluster y los casos.
- OAI-SearchBot: protección EN 7 veces (la última hoy). Sigue siendo la única página real en su ciclo.
- bingbot: lo más pedido es evals ES (7), `/` (5), `/ar/blog/` (5), hub EN y hub ES (4 cada uno), costo ES (4). Cobros EN el 11-12.
- Googlebot: `/` 6, `/en/blog/` 5, `/soluciones/` 4; migración ES 11-13, migración EN 11-15, protección ES 11-16. Ningún pedido a cobros ES.
- Todo lo demás que firma como GPTBot, ClaudeBot, Claude-User, Claude-SearchBot, PerplexityBot, Perplexity-User y DuckAssistBot son escáneres buscando `.env` y credenciales, con 404. También hay falsos Googlebot con el mismo patrón.

### Auditoría técnica (crawl de producción, después del deploy)
- 48/48 URLs del sitemap con 200, canonical self, un H1 y sin `noindex`. Los 37 destinos de links internos de los 4 casos cambiados responden 200. robots.txt, llms.txt y la clave de IndexNow responden 200. JSON-LD del caso Lu Apuntes parsea y ya incluye `cobros-y-acceso/#webpage` en la lista de lecturas.

### Cambios

| # | URL | Qué cambió | Por qué (dato) | Hipótesis | Métrica a mirar | Revisión |
|---|---|---|---|---|---|---|
| 49 | `/casos/lu-apuntes/`, `/casos/apoyo-escolar-rv/`, `/en/cases/lu-apuntes/`, `/en/cases/apoyo-escolar-rv/` | `guides` en `src/data/cases.ts`: Lu Apuntes pasa a `["cobros-y-acceso", "proteccion-de-contenido"]` y Apoyo Escolar RV a `["migracion", "cobros-y-acceso", "proteccion-de-contenido"]`. La guía de cobros aparece en el bloque "Guías y notas con datos de este caso" con su title y description, y en el JSON-LD del caso. Sin cambio de `updated` (el contenido del caso no cambia, como en #5 y #34). AR no tiene páginas de plataformas. | Cobros ES: 2 imp en 4 semanas, sin rastreo desde el 10-20 y con el sitemap como única referencia para Google. Los casos que aportan sus datos (el destacado de Lu Apuntes es justamente la transferencia que se acredita sola) no la enlazaban. Los casos se rastrean cada semana y ChatGPT-User los abrió el 11-13. | Google relee cobros ES en 1–2 semanas al encontrarla desde páginas que rastrea seguido y con anchor temático. Con eso empieza a sumar impresiones como pasó con migración y protección (3–4 semanas de 1–2 impresiones antes de despegar). Una sesión de ChatGPT-User que entra por un caso llega a la guía. | Último rastreo de cobros ES/EN en URL Inspection; URLs de referencia; impresiones y queries de las 2 URLs (28 d); pedidos de Googlebot y ChatGPT-User a cobros en `bun run crawlers 7`. | 2026-12-01 |

### Envíos
- Deploy por push a `main` (run 44079691050, ok en 36 s). El IndexNow de CI no envía nada porque ningún `lastmod` cambió.
- IndexNow a mano: `200` para los 4 casos y las 2 guías de cobros.
- Sitemap sin cambios de `lastmod`: no se reenvía.
- Pedido manual de indexación para el dueño, si puede: cobros ES (28 días sin rastreo) y las dos guías de migración.

### Pendientes / hipótesis para próximas corridas
- **11-19**: nota de costo (#44): 36 imp en pos 1,9 en la query de universidad y 0 clics. Decidir con el criterio de la corrida 24 y lo que se vio en la SERP de la corrida 30. **11-23**: redirecciones (#45) e hipótesis GEO de OAI-SearchBot. **11-24**: índice de soluciones (#47). **11-30**: migración por etapas (#48). **12-01**: enlazado de cobros desde los casos (#49).
- Mirar en cada corrida si cobros ES se rastrea (hoy: 10-20) y si migración ES/EN se releyó después del #48.
- Si cobros ES sigue sin rastreo el 11-24, sumar un link contextual desde la sección "Migrar por etapas" de la guía de migración ("los accesos se restituyen por derecho"), que ya va a llevar una semana publicada. Hoy no se toca para no editar la guía dos días seguidos.
- "download protection for courses" (protección EN, pos 21): si llega a 10 impresiones sin subir de pos 15, revisar si la EN responde "download protection" en el H2 y en la primera línea.
- **Cada corrida:** `cf auth whoami` y después `bun run crawlers 7`.
- Para el dueño, siguen abiertos: Chrome con CDP para `request_indexing` (o pedir a mano cobros ES y las dos guías de migración), Bing Webmaster Tools, `sameAs` con perfiles reales, autor con nombre, links desde los sitios de los clientes, el commit `6ce459f` con atribución y los montos de comisión de Hotmart en el pilar.
- No tocar: migración ES/EN (11-30), casos y cobros (12-01), nota de costo ES/EN y relacionadas (11-19), redirecciones (11-23), índice de soluciones (11-24), protección (consolidada), páginas de servicio de evaluación y meta de corrección (cerradas).

### Evolución desde el inicio del log

| Corrida | Ventana 28 d | Clics | Impresiones | Posición |
|---|---|---|---|---|
| 1 (10-05) | 09-07 → 10-05 | 4 | ~85 | ~7 (90 d: 29,5) |
| 2 (10-06) | 09-08 → 10-05 | 4 | 77 | 15,1 |
| 6 (10-12) | 09-14 → 10-11 | 5 | 89 | 12,3 |
| 11 (10-19) | 09-21 → 10-18 | 6 | 103 | 8,6 |
| 13 (10-21) | 09-23 → 10-20 | 8 | 107 | 8,8 |
| 16 (10-26) | 09-28 → 10-25 | 6 | 119 | 9,3 |
| 20 (10-30) | 10-02 → 10-29 | 7 | 158 | 7,9 |
| 22 (11-03) | 10-06 → 11-02 | 7 | 182 | ~7,0 |
| 24 (11-05) | 10-08 → 11-04 | 6 | 214 | 8,8 (6,9 sin el 11-04) |
| 26 (11-09) | 10-12 → 11-08 | 5 | 248 | 8,4 (6,8 sin el 11-04) |
| 28 (11-11) | 10-14 → 11-10 | 4 | 272 | 8,4 (7,0 sin el 11-04) |
| 30 (11-13) | 10-16 → 11-12 | 4 | 295 | 8,5 (7,2 sin el 11-04) |
| 31 (11-16) | 10-19 → 11-15 | 3 | 328 | 8,3 (7,1 sin el 11-04) |
| 32 (11-17) | 10-20 → 11-16 | 3 | 346 | 8,6 (7,5 sin el 11-04) |

---

## 2026-11-18 — Corrida 33

### Métricas generales (GSC, datos hasta 2026-11-17; el 11-17 es preliminar)

| Ventana | Clics | Impresiones | CTR | Posición |
|---|---|---|---|---|
| Últimos 28 d (10-21 → 11-17) | 2 | 362 | 0,6 % | 8,8 (7,7 sin el 11-04) |
| Últimos 7 d (11-11 → 11-17) | 1 | 122 | 0,8 % | 9,2 |
| 7 d anteriores (11-04 → 11-10) | 0 | 103 | 0 % | 10,7 (incluye el 11-04) |

- **Vigésima semana seguida de récord en 28 d: 362 impresiones (346 ayer).** La semana sube a 122 contra 103 (+18 %). El 11-16 cerró en 24 y el 11-17 ya trae 23 siendo preliminar: son los dos días con más impresiones desde que el sitio está en el índice.
- **Se cortó la racha de 22 días sin clics: 1 clic el 11-16, "luapuntes" → caso Lu Apuntes ES (Argentina, pos 15).** Es una búsqueda de marca del cliente. En 28 d quedan 2 clics porque se fueron de la ventana los del 10-20.
- Nota de costo EN: 97 imp en pos 4,3, 0 clics. La query de universidad suma 38 imp en pos 2,0. Revisión mañana (#44).
- Corrección EN: 39 imp en pos 22,9. La posición la tiran queries británicas lejanas: "auto-marked quizzes" (4 imp en pos 55, Reino Unido, 11-16 y 11-17, nueva) y "automatic grading" (pos 48). La conversacional "are automatic maths scoring engines accurate with equivalent answers and unusual formats?" sigue en 3 imp en pos 2,3.
- Lu Apuntes ES: 26 imp (pos 10,8). Aparecen dos queries sin marca: "venta de apuntes" (2 imp en pos 8, Puerto Rico) y "vender apuntes digitales" (1 en pos 15). Se anotan; con 3 impresiones no se actúa.
- "download protection for courses" → protección EN: sigue en 4 imp en pos 21.
- Migración EN: en 7 d, 4 imp en pos 21,8, todas de queries anonimizadas. El 69 del 11-11 y la query de Engrade (pos 33) explican casi todo. Se mira en la revisión de #48 (11-30).

### Indexación
- **Cobros ES: sigue sin rastreo desde el 10-20 (29 días). La única referencia que lista Google es el sitemap.** Los casos con el link nuevo (#49, ayer) todavía no se releyeron: el último pedido de Googlebot a los casos fue el 11-14.
- Migración ES: último rastreo 11-13. EN: 11-15. Ninguna se releyó después del #48 (11-16). Indexadas, Breadcrumbs válidos.
- Sitemap reenviado después del deploy de hoy (12:05).

### Crawlers (`bun run crawlers 7`, 11-11 → 11-18)
- `cf auth whoami` sin errores. Conteos casi exactos (bingbot 139 pedidos sobre 51 rutas, Googlebot 167 sobre 56).
- **GPTBot pidió hoy (11-18) 8 páginas reales por primera vez**: RAG ES y EN, tutor o búsqueda ES, evaluar un tutor EN, costo ES y EN, migración ES y la solución EdTech EN. Hasta ahora solo pedía sitemap y robots. Es el crawler de entrenamiento de OpenAI, no el de búsqueda, pero es la primera vez que entra al contenido.
- OAI-SearchBot: protección EN 7 veces (la última hoy). Sigue siendo la única página real en su ciclo.
- ChatGPT-User: la sesión del 11-12 y 11-13 (home, hub, migración ES, los dos casos). Nada nuevo.
- bingbot: lo más pedido es evals ES (7, hoy), `/ar/blog/` (6), corrección ES (4), hub EN (4), `/` y `/soluciones/` (4).
- Googlebot: `/` 8 (hoy), `/en/blog/` y `/soluciones/` 4, evals ES 3. Ningún pedido a cobros ES ni a las guías de migración después del 11-15.
- Todo lo que firma ClaudeBot, Claude-User, Claude-SearchBot, PerplexityBot, Perplexity-User y DuckAssistBot son escáneres que buscan `.env` y credenciales: todos 404 (o 307 que terminan en 404 por la normalización de `//`).

### Auditoría técnica (crawl de producción)
- 48/48 URLs del sitemap con 200, canonical self, un H1 y sin `noindex`. Las dos notas cambiadas: 200 y todos sus links internos dan 200. llms.txt con las fechas nuevas.
- Titles de más de 65 caracteres en casos y algunas páginas de servicio (el máximo es Apoyo Escolar RV, con 84). Ya se sabía. Los casos están en ventana hasta el 12-01: no se tocan.

### GEO / SERP
- **"are automatic maths scoring engines accurate with equivalent answers and unusual formats?"**: la respuesta generada cita la documentación de Learnosity (numéricamente igual, "formatted as", simbólicamente igual), papers de arXiv (MARIO Eval y uno de corrección de respuestas cortas con LLM) y la ayuda de proveedores. **Dice textualmente que no encontró "ninguna prueba independiente" de precisión: son promesas de proveedores, no mediciones.**
- "auto-marked quizzes accuracy open answers numbers units": guía de e-learning de Manchester, Wiris, Learning Pool, Cadmus, Kiddom, NFER y la Open University. De nuevo, la conclusión es que "no hay benchmarks independientes".
- Nuestra nota tiene justo lo que falta: una validación medida (115 correcciones manuales, 110 decididas y todas correctas, 5 abstenciones, y las 4 diferencias eran errores de la corrección manual) y el detalle de unidades, fracciones, notación científica y coma decimal. Pero estaba en el cuerpo, a mitad de la nota, y no como respuesta directa a la pregunta.

### Cambios

| # | URL | Qué cambió | Por qué (dato) | Hipótesis | Métrica a mirar | Revisión |
|---|---|---|---|---|---|---|
| 50 | `/en/blog/automatic-quiz-grading-with-ai/` + `/blog/correccion-automatica-de-cuestionarios-con-ia/` | **FAQ nueva, en el segundo lugar**: EN "Is automatic marking accurate when students write equivalent answers or unusual formats?" / ES "¿La corrección automática acierta cuando el alumno escribe una respuesta equivalente o en un formato raro?". Primera oración con la respuesta (solo si el motor compara valores y no texto), después unidades, fracciones, notación científica, coma decimal y partes por etiqueta, la validación contra 115 correcciones manuales y la salida "no soportado". **Sin cifras nuevas**: todo ya estaba en el cuerpo. La pregunta EN usa "automatic marking", el término británico. Entra al FAQPage (pasa de 4 a 5 preguntas). `updated: 2026-11-18` (dateModified y lastmod). Title, meta y cuerpo sin cambios. | La query conversacional sale en pos 2,3 (patrón de AI Overview, como la de universidad) y la respuesta generada dice que no hay pruebas independientes: nuestra medición es justo eso. Corrección EN suma impresiones británicas ("auto-marked quizzes" en pos 55) y la nota no usaba nunca "marking". El umbral de 10 impresiones de la corrida 31 era para reescribir la primera línea. Esto es una FAQ que solo reordena datos ya publicados, sin riesgo para la ES (pos 7,6). | Google relee las dos notas en 2–5 días con el `lastmod` nuevo. La FAQ es el fragmento que se cita para preguntas de equivalencia y formatos, y la nota EN suma impresiones británicas con "marking" en mejor posición. | Rastreo de las 2 URLs; impresiones y posición (28 d) de corrección EN/ES; queries con "equivalent", "marking", "auto-marked", "formats"; web search de la query conversacional (¿nos cita?). | 2026-12-02 |
| 51 | `/llms.txt` (`src/pages/llms.txt.ts`) | Las notas muestran la fecha de actualización además de la de publicación: "— 2026-10-15 (actualizado 2026-11-18)" / "(updated …)". Afecta a corrección, costo y evals, ES y EN. | Las notas que se actualizaron (costo el 11-05, evals el 10-14) seguían figurando en llms.txt solo con la fecha de publicación de agosto o julio. La frescura real tiene que verse donde leen los motores de IA. | Señal de frescura coherente con el `dateModified` del JSON-LD y el sitemap. No se espera nada medible en GSC. | Que llms.txt siga respondiendo 200 y refleje cada `updated` nuevo. | Sin revisión (higiene) |

### Envíos
- Deploy por push a `main` (commit `4bc78eb`, ok). IndexNow desde CI: `200 for 6 URLs` (las 2 notas y los índices de blog con `lastmod` nuevo).
- Sitemap reenviado a GSC (12:05).
- `request_indexing` sigue sin Chrome. Si el dueño puede pedir indexación a mano: cobros ES (29 días sin rastreo) y las dos notas de corrección.

### Pendientes / hipótesis para próximas corridas
- **11-19 (mañana): nota de costo (#44).** Datos de hoy: EN 97 imp en pos 4,3; la query de universidad 38 imp en pos 2,0; 0 clics. Decidir con el criterio de la corrida 24 y con la SERP de la corrida 30 (todas las fuentes citadas dan dólares, que nosotros no damos). **11-23**: redirecciones (#45) e hipótesis GEO de OAI-SearchBot. **11-24**: índice de soluciones (#47) y, si cobros ES sigue sin rastreo, el link contextual desde "Migrar por etapas". **11-30**: migración por etapas (#48). **12-01**: casos y cobros (#49). **12-02**: FAQ de equivalencias en corrección (#50).
- GPTBot empezó a leer contenido real hoy. Mirar si vuelve, y si OAI-SearchBot suma alguna página además de protección EN.
- Lu Apuntes: si "vender apuntes digitales" o "venta de apuntes" llegan a 10 impresiones, evaluar si conviene una sección o una nota sobre vender material digital de estudio (con los datos del caso: entrega automática, biblioteca, visor y PDFs con marca personal) en vez de dejar que rankee el caso.
- **Cada corrida:** `cf auth whoami` y después `bun run crawlers 7`.
- Para el dueño, siguen abiertos: Chrome con CDP para `request_indexing`, Bing Webmaster Tools, `sameAs` con perfiles reales, autor con nombre, links desde los sitios de los clientes, el commit `6ce459f` con atribución y los montos de comisión de Hotmart en el pilar.
- No tocar: notas de corrección ES/EN (12-02), migración ES/EN (11-30), casos y cobros (12-01), nota de costo ES/EN y relacionadas (decisión mañana), redirecciones (11-23), índice de soluciones (11-24), protección (consolidada), páginas de servicio de evaluación (cerradas).

### Evolución desde el inicio del log

| Corrida | Ventana 28 d | Clics | Impresiones | Posición |
|---|---|---|---|---|
| 1 (10-05) | 09-07 → 10-05 | 4 | ~85 | ~7 (90 d: 29,5) |
| 2 (10-06) | 09-08 → 10-05 | 4 | 77 | 15,1 |
| 6 (10-12) | 09-14 → 10-11 | 5 | 89 | 12,3 |
| 11 (10-19) | 09-21 → 10-18 | 6 | 103 | 8,6 |
| 13 (10-21) | 09-23 → 10-20 | 8 | 107 | 8,8 |
| 16 (10-26) | 09-28 → 10-25 | 6 | 119 | 9,3 |
| 20 (10-30) | 10-02 → 10-29 | 7 | 158 | 7,9 |
| 22 (11-03) | 10-06 → 11-02 | 7 | 182 | ~7,0 |
| 24 (11-05) | 10-08 → 11-04 | 6 | 214 | 8,8 (6,9 sin el 11-04) |
| 26 (11-09) | 10-12 → 11-08 | 5 | 248 | 8,4 (6,8 sin el 11-04) |
| 28 (11-11) | 10-14 → 11-10 | 4 | 272 | 8,4 (7,0 sin el 11-04) |
| 30 (11-13) | 10-16 → 11-12 | 4 | 295 | 8,5 (7,2 sin el 11-04) |
| 31 (11-16) | 10-19 → 11-15 | 3 | 328 | 8,3 (7,1 sin el 11-04) |
| 32 (11-17) | 10-20 → 11-16 | 3 | 346 | 8,6 (7,5 sin el 11-04) |
| 33 (11-18) | 10-21 → 11-17 | 2 | 362 | 8,8 (7,7 sin el 11-04) |

---

## 2026-11-19 — Corrida 34

### Métricas generales (GSC, datos hasta 2026-11-18; el 11-18 es preliminar)

| Ventana | Clics | Impresiones | CTR | Posición |
|---|---|---|---|---|
| Últimos 28 d (10-22 → 11-18) | 2 | 370 | 0,5 % | 8,7 (7,7 sin el 11-04) |
| Últimos 7 d (11-12 → 11-18) | 1 | 122 | 0,8 % | 9,0 |
| 7 d anteriores (11-05 → 11-11) | 0 | 94 | 0 % | 7,6 |

- **Vigesimoprimera semana seguida de récord en 28 d: 370 impresiones (362 ayer).** La semana sube a 122 contra 94 (+30 %), con el 11-18 todavía en 13 (preliminar). El 11-17 cerró en 24, igual que el 11-16.
- Clics: 2 en 28 d, los dos de Argentina en mobile ("luapuntes" el 11-16 y migración ES el 10-26).
- La posición de la semana empeora (7,6 → 9,0) porque crecen las impresiones lejanas: corrección EN británica (pos 55) y "luapuntes" en pos 12–17. No hay ninguna página que haya perdido posición en sus queries.
- Queries visibles (23): las mismas de ayer. Nada nuevo con intención del público. "download protection for courses" sube a 5 imp (pos 21,4; umbral para actuar: 10). "venta de apuntes" 2 y "vender apuntes digitales" 1 (umbral: 10).

### Evaluación de cambios anteriores (revisión 11-19: #44)

- **#44 (title + sección de universidad en la nota de costo): se consolida sin más cambios. Falló la hipótesis del clic y se cumplió la de posición; según el criterio de la corrida 24, el valor de la página pasa a ser la cita, no el clic.**
  - Desde el rastreo de la versión nueva (11-05): 37 impresiones de la nota EN, ~30 de ellas en pos 1–2, y 0 clics. En 28 d: 101 imp en pos 4,4. La query de universidad suma 40 imp en pos 1,9.
  - Cómo son esas impresiones: **la misma pregunta larga, una o dos por día, casi todas desktop y desde 11 países distintos** (Italia, Reino Unido, Irlanda, Emiratos, Francia, India, Canadá, Corea, Austria, Portugal, USA). No es el patrón de gente buscando en Google y eligiendo un resultado azul.
  - **SERP real de Google (OpenSEO, USA, desktop, 3 lecturas): la nota sale en la posición orgánica 3 en las 3 lecturas.** GSC la da en pos 1 casi todos los días. Esa diferencia encaja con un link dentro del AI Overview o AI Mode, que GSC cuenta con la posición del bloque. Es una inferencia: GSC no separa el AI Overview y la herramienta de SERP no lo devuelve.
  - La posición se sostuvo (era la condición: no caer de ~5). El title nuevo no trajo clics porque la respuesta se resuelve arriba del resultado. No hay nada para cambiar en la página: el `answer` y la primera FAQ ya responden la pregunta de universidad, sin montos.
  - Web search de la misma pregunta (otro buscador, US): cita a ibl.ai, getmonetizely, quadc, callsphere y otros, todos vendedores, con montos en USD. La respuesta generada marca que "no hay un precio confiable específico de universidades" y que nadie cuantifica integración ni horas del equipo. Nosotros no aparecemos ahí: es el mismo bloqueo de Bing de siempre.
- Se cierra el seguimiento de #44. La nota de costo ES/EN queda consolidada; volver a tocarla solo si cae de pos 5 en la query de universidad o aparece una query nueva con 10 o más impresiones.

### Dato nuevo: el hub no está en el top 30 de su query de dinero

- SERP real de Google Argentina (OpenSEO, desktop, profundidad 30): **vantalogics.com no aparece en los primeros 30 resultados de "desarrollo de plataformas educativas a medida" ni de "migrar academia de hotmart a plataforma propia".** En GSC el hub ES suma 3 imp en 28 d (pos 5,7), todas de queries anonimizadas, no de la principal.
- El on-page del hub está bien (title, H1 y meta con la frase exacta; 9 H2 que cubren la intención; casos y FAQ). Lo que falta es autoridad externa: el sitio tiene 3 meses en el índice y no se le conocen links de otros dominios. La herramienta de backlinks de OpenSEO no está disponible en modo gratis, así que no se pudo medir.
- Los volúmenes de keywords de OpenSEO para Argentina vienen en 0 para todas las queries del cluster (solo "plataforma educativa" da 46). Es un dato de Google Ads agrupado, no sirve para priorizar.
- Conclusión: el cuello de botella del hub no se resuelve editando la página. **Se sube la prioridad del pendiente del dueño "links desde los sitios de los clientes"** (Apoyo Escolar RV, Lu Apuntes, Academia SIED y Dr. La Rosa, con un "Desarrollado por Vantalogics" que apunte al caso o al hub). Es la palanca que más mueve la query principal.

### Indexación (URL Inspection por la API; la batch de la MCP dio timeout dos veces)
- **Cobros ES: sigue sin rastreo desde el 10-20 (30 días)**, con el sitemap como única referencia. Bingbot sí la pidió hoy (por http, 301 a https).
- Casos Lu Apuntes y Apoyo Escolar RV: último rastreo 11-14, todavía sin releer el link a cobros (#49).
- Corrección ES: rastreo 11-04; EN: 11-14. Ninguna se releyó después del #50 (ayer).
- Migración ES 11-13, EN 11-15 (sin releer después del #48). Costo EN 11-05, ES 11-07.
- Todas "Submitted and indexed".

### Crawlers (`bun run crawlers 7`, 11-12 → 11-19)
- `cf auth whoami` sin errores. Bingbot 137 pedidos sobre 54 rutas.
- **OAI-SearchBot pidió `/en/solutions/` hoy (11-19), la primera página real distinta de protección EN** que entra en su ciclo. Protección EN sigue con 7 pedidos (la última hoy). Se mira en la revisión de #47 (11-24).
- **ChatGPT-User, 11-18: caso Academia SIED ES y `/en/cases/`.** Sesión nueva, distinta de la del 11-13 (home, hub, migración y los otros dos casos).
- GPTBot: las 8 páginas reales del 11-18 (sin pedidos nuevos hoy).
- bingbot: lo más pedido es evals ES y `/ar/blog/` (6 cada una), `/`, `/soluciones/` y la nota de costo en `/ar/` (4). Corrección ES 3. Las `/ar/` son noindex: Bing gasta pedidos ahí, pero sacarlas del rastreo le impediría ver el noindex. No se toca.
- Lo que firma ClaudeBot, Claude-User, Claude-SearchBot, PerplexityBot y Perplexity-User siguen siendo escáneres con 404 (todos el 11-15).

### Auditoría técnica (crawl de producción)
- 48/48 URLs del sitemap con 200, canonical self, un H1, sin `noindex` y con JSON-LD que parsea. robots.txt, llms.txt y la clave de IndexNow en 200.

### Cambios
- **Ninguno en el sitio.** Las páginas con señal están en ventana de revisión (corrección 12-02, casos y cobros 12-01, migración 11-30, índice de soluciones 11-24, redirecciones 11-23) y #44 se cierra sin tocar la página. Los umbrales de protección EN y de Lu Apuntes no se alcanzaron. El problema nuevo (hub fuera del top 30) es de autoridad, no de contenido.

### Envíos
- Sin deploy de contenido: no hay `lastmod` nuevos, así que no se reenvía el sitemap ni se manda IndexNow.
- `request_indexing` sigue sin Chrome. Si el dueño puede pedir a mano: cobros ES (30 días sin rastreo).

### Pendientes / hipótesis para próximas corridas
- **11-23**: redirecciones (#45) e hipótesis GEO de OAI-SearchBot (hoy sumó `/en/solutions/`). **11-24**: índice de soluciones (#47) y, si cobros ES sigue sin rastreo, el link contextual desde "Migrar por etapas" de la guía de migración. **11-30**: migración por etapas (#48). **12-01**: casos y cobros (#49). **12-02**: FAQ de equivalencias en corrección (#50).
- Nota de costo: solo se reabre si la query de universidad cae de pos 5 o aparece otra query con 10+ impresiones.
- Repetir la SERP real del hub ("desarrollo de plataformas educativas a medida", AR, profundidad 30) una vez por semana (próxima: 11-26) para tener la línea de base de autoridad. Cuesta créditos de OpenSEO: no más de una vez por semana.
- Umbrales vigentes: "download protection for courses" 10 imp (hoy 5); "venta de apuntes"/"vender apuntes digitales" 10 imp (hoy 3).
- **Cada corrida:** `cf auth whoami` y después `bun run crawlers 7`.
- **Para el dueño, en orden de impacto:** (1) links desde los sitios de los clientes hacia el caso o el hub (es lo que falta para la query principal); (2) Bing Webmaster Tools (sin Bing no hay cita en ChatGPT ni Copilot); (3) Chrome con CDP para `request_indexing` o pedido manual de cobros ES; (4) `sameAs` con perfiles reales y autor con nombre; (5) el commit `6ce459f` con atribución y los montos de comisión de Hotmart en el pilar.
- No tocar: notas de corrección ES/EN (12-02), migración ES/EN (11-30), casos y cobros (12-01), redirecciones (11-23), índice de soluciones (11-24), nota de costo ES/EN (consolidada), protección (consolidada), páginas de servicio de evaluación (cerradas).

### Evolución desde el inicio del log

| Corrida | Ventana 28 d | Clics | Impresiones | Posición |
|---|---|---|---|---|
| 1 (10-05) | 09-07 → 10-05 | 4 | ~85 | ~7 (90 d: 29,5) |
| 2 (10-06) | 09-08 → 10-05 | 4 | 77 | 15,1 |
| 6 (10-12) | 09-14 → 10-11 | 5 | 89 | 12,3 |
| 11 (10-19) | 09-21 → 10-18 | 6 | 103 | 8,6 |
| 13 (10-21) | 09-23 → 10-20 | 8 | 107 | 8,8 |
| 16 (10-26) | 09-28 → 10-25 | 6 | 119 | 9,3 |
| 20 (10-30) | 10-02 → 10-29 | 7 | 158 | 7,9 |
| 22 (11-03) | 10-06 → 11-02 | 7 | 182 | ~7,0 |
| 24 (11-05) | 10-08 → 11-04 | 6 | 214 | 8,8 (6,9 sin el 11-04) |
| 26 (11-09) | 10-12 → 11-08 | 5 | 248 | 8,4 (6,8 sin el 11-04) |
| 28 (11-11) | 10-14 → 11-10 | 4 | 272 | 8,4 (7,0 sin el 11-04) |
| 30 (11-13) | 10-16 → 11-12 | 4 | 295 | 8,5 (7,2 sin el 11-04) |
| 31 (11-16) | 10-19 → 11-15 | 3 | 328 | 8,3 (7,1 sin el 11-04) |
| 32 (11-17) | 10-20 → 11-16 | 3 | 346 | 8,6 (7,5 sin el 11-04) |
| 33 (11-18) | 10-21 → 11-17 | 2 | 362 | 8,8 (7,7 sin el 11-04) |
| 34 (11-19) | 10-22 → 11-18 | 2 | 370 | 8,7 (7,7 sin el 11-04) |

---

## 2026-11-20 — Corrida 35

### Métricas generales (GSC, datos hasta 2026-11-19; el 11-19 es preliminar)

| Ventana | Clics | Impresiones | CTR | Posición |
|---|---|---|---|---|
| Últimos 28 d (10-23 → 11-19) | 2 | 380 | 0,5 % | 9,2 (8,3 sin el 11-04) |
| Últimos 7 d (11-13 → 11-19) | 1 | 123 | 0,8 % | 11,1 |
| 7 d anteriores (11-06 → 11-12) | 0 | 93 | 0 % | 6,9 |

- **Vigesimosegunda semana seguida de récord en 28 d: 380 impresiones (370 ayer).** La semana sube a 123 contra 93 (+32 %). El 11-18 cerró en 16 y el 11-19 ya trae 16 siendo preliminar.
- Clics: 2 en 28 d, los mismos de ayer ("luapuntes" el 11-16 y migración ES el 10-26).
- **La posición de la semana empeora (6,9 → 11,1), pero no hay ninguna página que haya perdido posición en sus queries.** Crecen las impresiones lejanas: Lu Apuntes ES (21 imp en pos 13,3, búsquedas de marca del cliente donde su propio sitio va primero), la nota de evals ES (9 imp en pos 15,4, ver abajo), "migrate from engrade pro" → migración EN (2 imp en pos 47 el 11-19) y corrección EN británica (pos 52–56). Corrección ES marca 23,6 en la semana por **una sola impresión en pos 91 el 11-19**; el resto de sus días sigue en pos 5–8.
- Queries visibles (23). Nueva: **"tutorial de evaluación de agente" → evals ES, 4 imp en pos 25–27, todas desde España (11-18 y 11-19).** Las demás son las de ayer. Nota de costo EN: 101 imp en pos 4,2; la query de universidad 42 imp en pos 1,9 (consolidada). "download protection for courses" sigue en 5 imp (umbral 10). "venta de apuntes" 2 y "vender apuntes digitales" 1 (umbral 10).

### Dato nuevo: la nota de evals ES se rastreó y empieza a tener impresiones

- **URL Inspection: evals ES rastreada el 11-15** (Googlebot la pidió 2 veces ese día). Venía de un rastreo del 10-01, así que recién ahora Google indexa la versión reorientada a educación (#22, 10-14), que la corrida 19 dejó como "no concluyente por falta de rastreo".
- Impresiones: 0 en la semana 11-06 → 11-12 y 9 en la semana 11-13 → 11-19 (pos 15,4). Solo 4 tienen query visible (la del tutorial, en España); el resto está anonimizado. Bingbot la pidió 5 veces el 11-18: es la página que más rastrea Bing después de `/ar/blog/`.
- **No se toca.** La SERP de "tutorial de evaluación de agentes de IA evals" (web search, US) son tutoriales con código de Google (ADK, Vertex AI), OpenAI, IBM y DataCamp, sobre evaluar agentes en general. Nuestra nota trata evals para tutores y correctores en educación: para esa query no es la mejor respuesta, y perseguirla nos alejaría del tema del sitio. La versión nueva lleva 5 días en el índice. Se mira la evolución hasta el 12-04 (3 semanas de datos con la versión nueva). Si aparece una query sobre evaluar tutores o correctores, ahí sí vale ajustar la primera línea.
- Evals EN: rastreo 11-06, 4 imp en 28 d (pos 6,8). Sin cambios.

### Indexación (URL Inspection por la API)
- **Corrección EN rastreada el 11-19 (Googlebot la pidió 2 veces): Google ya vio la FAQ de equivalencias (#50).** Corrección ES sigue con el rastreo del 11-04 (todavía no se releyó después del #50).
- **Cobros ES: sigue sin rastreo desde el 10-20 (31 días)**, con una sola URL de referencia. Bingbot la pidió el 11-19 (con barra y sin barra, la sin barra con 301).
- Casos Lu Apuntes y Apoyo Escolar RV: rastreo 11-14, todavía sin releer el link a cobros (#49).
- Migración ES 11-13, EN 11-15. Hub ES 11-18. `/en/solutions/` 11-16. Todas "Submitted and indexed".

### Crawlers (`bun run crawlers 7`, 11-13 → 11-20)
- `cf auth whoami` sin errores. Bingbot 137 pedidos sobre 55 rutas, Googlebot 147 sobre 57.
- OAI-SearchBot: protección EN 7 veces (la última hoy) y `/en/solutions/` 2 veces (11-19). Nada nuevo desde ayer.
- ChatGPT-User: las sesiones del 11-13 (home, migración, Apoyo Escolar RV, Lu Apuntes) y del 11-18 (Academia SIED, `/en/cases/`). Nada nuevo.
- GPTBot: las 8 páginas del 11-18; ningún pedido nuevo.
- bingbot: `/ar/blog/` 7 (hoy), evals ES 5, la nota de costo en `/ar/` 5, `/soluciones/` 4, búsqueda semántica EN y `/en/solutions/` 3.
- Googlebot: `/` 5, `/en/solutions/` 3, `/soluciones/` y `/en/blog/` 3, evals ES y corrección EN 2. También recorre los 301 de las páginas retiradas (contables, estudios jurídicos, ecommerce, notas viejas): siguen respondiendo 301.
- Lo que firma ClaudeBot, Claude-User, Claude-SearchBot, PerplexityBot, Perplexity-User y DuckAssistBot siguen siendo escáneres con 404 (todos el 11-15).

### Auditoría técnica (crawl de producción)
- 48/48 URLs del sitemap con 200, canonical self, un H1 y sin `noindex`. El JSON-LD de las 48 parsea sin errores. robots.txt, llms.txt y la clave de IndexNow en 200.

### GEO / SERP
- "are automatic maths scoring engines accurate with equivalent answers and unusual formats?" (web search, US): las mismas fuentes que el 11-18 (Learnosity, MARIO Eval, papers de arXiv). La respuesta sigue diciendo que no encontró ninguna auditoría independiente de precisión. No nos cita: es el mismo bloqueo de Bing de siempre (el buscador de la herramienta no nos tiene). En Google, la versión con la FAQ se rastreó ayer; se evalúa el 12-02.

### Cambios
- **Ninguno en el sitio.** No vence ninguna revisión hoy y las páginas con señal están en ventana (redirecciones 11-23, índice de soluciones 11-24, migración 11-30, casos y cobros 12-01, corrección 12-02). La única señal nueva (evals ES) es de una versión que lleva 5 días en el índice y de una query que no es del público del sitio. No se alcanzó ningún umbral.

### Envíos
- Sin deploy de contenido: no hay `lastmod` nuevos, así que no se reenvía el sitemap ni se manda IndexNow.
- `request_indexing` sigue sin Chrome. Si el dueño puede pedir a mano: cobros ES (31 días sin rastreo) y corrección ES.

### Pendientes / hipótesis para próximas corridas
- **11-23**: redirecciones (#45) e hipótesis GEO de OAI-SearchBot (protección EN y `/en/solutions/`). **11-24**: índice de soluciones (#47) y, si cobros ES sigue sin rastreo, el link contextual desde "Migrar por etapas" de la guía de migración. **11-26**: SERP real del hub (AR, profundidad 30). **11-30**: migración por etapas (#48). **12-01**: casos y cobros (#49). **12-02**: FAQ de equivalencias en corrección (#50). **12-04**: evolución de evals ES con la versión reorientada.
- Umbrales vigentes: "download protection for courses" 10 imp (hoy 5); "venta de apuntes"/"vender apuntes digitales" 10 imp (hoy 3); evals ES: actuar solo si aparece una query de evaluación de tutores o correctores, no por la del tutorial genérico.
- "migrate from engrade pro" → migración EN (4 imp, pos 40–47): no es nuestro público (gradebook de escuelas de EE. UU.). No se persigue.
- **Cada corrida:** `cf auth whoami` y después `bun run crawlers 7`.
- **Para el dueño, en orden de impacto:** (1) links desde los sitios de los clientes hacia el caso o el hub; (2) Bing Webmaster Tools; (3) Chrome con CDP para `request_indexing` o pedido manual de cobros ES; (4) `sameAs` con perfiles reales y autor con nombre; (5) el commit `6ce459f` con atribución y los montos de comisión de Hotmart en el pilar.
- No tocar: notas de corrección ES/EN (12-02), evals ES/EN (12-04), migración ES/EN (11-30), casos y cobros (12-01), redirecciones (11-23), índice de soluciones (11-24), nota de costo ES/EN (consolidada), protección (consolidada), páginas de servicio de evaluación (cerradas).

### Evolución desde el inicio del log

| Corrida | Ventana 28 d | Clics | Impresiones | Posición |
|---|---|---|---|---|
| 1 (10-05) | 09-07 → 10-05 | 4 | ~85 | ~7 (90 d: 29,5) |
| 2 (10-06) | 09-08 → 10-05 | 4 | 77 | 15,1 |
| 6 (10-12) | 09-14 → 10-11 | 5 | 89 | 12,3 |
| 11 (10-19) | 09-21 → 10-18 | 6 | 103 | 8,6 |
| 13 (10-21) | 09-23 → 10-20 | 8 | 107 | 8,8 |
| 16 (10-26) | 09-28 → 10-25 | 6 | 119 | 9,3 |
| 20 (10-30) | 10-02 → 10-29 | 7 | 158 | 7,9 |
| 22 (11-03) | 10-06 → 11-02 | 7 | 182 | ~7,0 |
| 24 (11-05) | 10-08 → 11-04 | 6 | 214 | 8,8 (6,9 sin el 11-04) |
| 26 (11-09) | 10-12 → 11-08 | 5 | 248 | 8,4 (6,8 sin el 11-04) |
| 28 (11-11) | 10-14 → 11-10 | 4 | 272 | 8,4 (7,0 sin el 11-04) |
| 30 (11-13) | 10-16 → 11-12 | 4 | 295 | 8,5 (7,2 sin el 11-04) |
| 31 (11-16) | 10-19 → 11-15 | 3 | 328 | 8,3 (7,1 sin el 11-04) |
| 32 (11-17) | 10-20 → 11-16 | 3 | 346 | 8,6 (7,5 sin el 11-04) |
| 33 (11-18) | 10-21 → 11-17 | 2 | 362 | 8,8 (7,7 sin el 11-04) |
| 34 (11-19) | 10-22 → 11-18 | 2 | 370 | 8,7 (7,7 sin el 11-04) |
| 35 (11-20) | 10-23 → 11-19 | 2 | 380 | 9,2 (8,3 sin el 11-04) |

---

## 2026-11-23 — Corrida 36

La MCP de GSC dio timeout en las dos primeras consultas. Todo lo de GSC salió de la API directa con la misma cuenta de servicio.

### Métricas generales (GSC, datos hasta 2026-11-22; el 11-22 es preliminar)

| Ventana | Clics | Impresiones | CTR | Posición |
|---|---|---|---|---|
| Últimos 28 d (10-26 → 11-22) | 3 | 398 | 0,8 % | 9,6 |
| Últimos 7 d (11-16 → 11-22) | 2 | 117 | 1,7 % | 13,0 |
| 7 d anteriores (11-09 → 11-15) | 0 | 109 | 0 % | 7,8 |

- **Vigesimotercera semana seguida de récord en 28 d: 398 impresiones (380 el 11-20).** La semana suma 117 contra 109 (+7 %). El fin de semana bajó (13 y 10), como los anteriores.
- **Primer clic sin marca en protección EN: el 11-21, 4 impresiones en pos 5,2 y 1 clic, desde Croacia en mobile.** Las queries de ese día están anonimizadas. Es la página que OAI-SearchBot relee todos los días. En 28 d suma 12 imp (pos 14,3), con 9 en la última semana.
- El otro clic de la semana es "luapuntes" del 11-16 (ya registrado). En 28 d: Lu Apuntes ES, migración ES y protección EN, 1 cada una.
- **La posición semanal empeora (7,8 → 13,0) y otra vez no es porque alguna página haya perdido posición en sus queries.** Pesan "auto-marked quizzes" → corrección EN (3 imp en pos 72 el 11-21, Reino Unido), "migrate from engrade pro" (pos 47), "tutorial de evaluación de agente" (pos 25–27, España) y Lu Apuntes en pos 13–25. Reino Unido aporta 12 impresiones en pos 29,5 y España 11 en pos 20.
- Corrección ES: 1 imp en pos 30 el 11-22, después del rastreo del 11-20. Son impresiones sueltas (del 11-14 al 11-16 estaba en pos 5–8). Se mira el 12-02 con #50.
- Nota de costo EN: 108 imp en pos 4,2; la query de universidad 45 imp en pos 1,8 (consolidada). "venta de apuntes" llega a 3 imp (pos 8,7) y "vender apuntes digitales" sigue en 1: el umbral es 10. "download protection for courses" sigue en 5 (umbral 10).
- Países (7 d): USA 23 (pos 13,4), Argentina 20 (1 clic), Reino Unido 12, España 11, Croacia 4 (1 clic), Chile, Ecuador e Italia 4.

### Evaluación de cambios anteriores (revisión 11-23: #45 e hipótesis GEO de OAI-SearchBot)

- **#45 (http y URL sin barra → 301 a la canónica): funcionó. Se consolida.**
  - Logs de 7 días: ningún 307 en páginas. Los 301 que se ven a URLs con barra (bingbot en corrección asistida, la nota de corrección, cobros ES) son pedidos por http que terminan en https. Los 301 de Googlebot y OAI-SearchBot son a sectores retirados, como corresponde.
  - URL Inspection: `http://vantalogics.com/plataformas-educativas/` y `https://vantalogics.com/plataformas-educativas` son "URL is unknown to Google". Google no guarda variantes duplicadas, y las 48 del sitemap tienen como canonical de Google la propia.
  - Producción: http → 301 a https, sin barra → 301 a con barra, www → 301 al dominio, `/en/solutions/law-firms/` → 301 a `/en/solutions/`.
- **Hipótesis GEO (qué tiene protección que no tengan las otras para estar en el ciclo de OAI-SearchBot): nada de la plantilla. Se cierra.**
  - Las páginas del cluster EN y las notas que más impresiones tienen comparten la misma estructura: entre 2.000 y 3.300 palabras, 12 a 17 H2, 1 a 3 tablas, `answer` arriba y el mismo JSON-LD (WebPage + Service u Organization + FAQPage + Speakable + BreadcrumbList en el cluster; BlogPosting en las notas). Protección no tiene nada que falte en migración, cobros o el hub.
  - Lo que sí la distingue es la demanda. ChatGPT-User la abrió antes de que entrara al ciclo diario (corrida 26), y la otra página real que OAI-SearchBot relee, `/en/solutions/`, entra por URLs viejas de sectores retirados que el índice de ChatGPT todavía guarda (`accounting-firms` y `clinics-and-medical-practices` el 11-19). O sea que el ciclo de OAI-SearchBot sigue lo que ChatGPT ya tiene y le piden, y no un formato que podamos copiar.
  - Aprendizaje: para que otra página entre al índice de ChatGPT no alcanza con editarla. Hace falta que ChatGPT la encuentre, y eso pasa por el índice de Bing (Bing Webmaster Tools, pendiente del dueño) y por links externos. No se cambia ninguna página por esta hipótesis.
  - El primer clic sin marca de protección EN llega justo en la página que está en ese ciclo. Una sola muestra, pero encaja con que sea la página del sitio con más señales de uso.
- Intenté medir referers externos (chatgpt.com, perplexity.ai) en los logs de Cloudflare: el plan de la zona no da acceso al campo `clientRefererHost` de GraphQL, y el sitio no tiene analítica propia. No hay manera de contar visitas que llegan desde ChatGPT por ahora.

### Indexación (URL Inspection por la API)
- **Caso Apoyo Escolar RV rastreado hoy (11-23), con el link a cobros (#49).** Es el primero de los casos con el link nuevo que Google relee. Lu Apuntes sigue con el rastreo del 11-14.
- **Cobros ES: sigue sin rastreo desde el 10-20 (34 días)**, con 1 URL de referencia. Cobros EN: 11-07.
- **Corrección ES rastreada el 11-20: Google ya vio la FAQ de equivalencias (#50) en las dos versiones** (EN el 11-19).
- Protección ES 11-16, EN 11-13. Migración ES 11-13, EN 11-15. Hub ES 11-18. `/soluciones/` 11-15, `/en/solutions/` 11-16. Evals ES 11-15. Todas "Submitted and indexed".
- Sitemap: 48 URLs, 0 errores, último download 11-21.

### Crawlers (`bun run crawlers 7`, 11-16 → 11-23)
- `cf auth whoami` sin errores. Bingbot 108 pedidos sobre 39 rutas (baja desde 137); Googlebot 73 sobre 30 (baja desde 147).
- OAI-SearchBot: protección EN 7 veces (la última hoy), `/en/solutions/` 2 y dos URLs de sectores retirados (301 a `/en/solutions/`) el 11-19.
- **ChatGPT-User: la home 3 veces el 11-21.** Sesión nueva. También la de SIED y `/en/cases/` del 11-18.
- GPTBot: las 8 páginas del 11-18, sin pedidos nuevos.
- bingbot: evals ES, `/ar/blog/`, la nota del tutor en `/ar/` y corrección asistida ES, 5 cada una. Corrección ES 4. Protección EN y hub EN 3.
- Googlebot: `/` 4, `/en/solutions/` 3, `/blog/` y corrección EN 2, caso Apoyo Escolar RV hoy. Sigue recorriendo los 301 de las páginas retiradas.
- ClaudeBot, Claude-User, Claude-SearchBot, PerplexityBot, Perplexity-User y DuckAssistBot: 0 pedidos esta semana (ni siquiera los escáneres).

### Auditoría técnica (crawl de producción)
- 48/48 URLs del sitemap con 200, canonical self, un H1, sin `noindex` y con JSON-LD que parsea. robots.txt, llms.txt y la clave de IndexNow en 200.

### GEO / SERP (web search, US)
- "how to stop students sharing course account and downloading course videos": Vanderbilt, Drexel, UH, systeme.io, Gumlet, LearnDash, vdocipher, SendPulse. La respuesta dice que no se puede impedir del todo y recomienda capas; nadie da datos de una academia real.
- "download protection for online courses videos PDFs watermark": LearnWorlds, Kwiga, LearnDash, Gumlet, Locklizard, VeryPDF. La respuesta marca que son promesas de vendedores y que la marca en el PDF disuade pero no impide. Nuestra página tiene justo lo que falta (alertas medidas, falsos positivos, PDFs cifrados), pero el buscador de la herramienta no nos tiene: es el mismo bloqueo de Bing.

### Cambios
- **Ninguno en el sitio.** #45 se consolida y la hipótesis GEO se cierra sin nada que copiar entre páginas. Las páginas con señal están en ventana: índice de soluciones (#47) mañana, migración (#48) el 11-30, casos y cobros (#49) el 12-01, corrección (#50) el 12-02 y evals el 12-04. No se alcanzó ningún umbral. El link a cobros desde la guía de migración se decide mañana: el caso Apoyo Escolar RV, que ya enlaza a cobros, se rastreó hoy, y conviene ver si eso alcanza antes de tocar la guía, que está en ventana hasta el 11-30.

### Envíos
- Sin deploy de contenido: no hay `lastmod` nuevos, así que no se reenvía el sitemap ni se manda IndexNow.
- `request_indexing` sigue sin Chrome. Si el dueño puede pedirlo a mano: cobros ES (34 días sin rastreo).

### Pendientes / hipótesis para próximas corridas
- **11-24**: índice de soluciones (#47). OAI-SearchBot sigue entrando por URLs de sectores retirados y aterriza en el índice con el párrafo de alcance. Cobros ES: si sigue sin rastreo, decidir el link contextual desde "Migrar por etapas" teniendo en cuenta que el caso Apoyo Escolar RV con el link se rastreó hoy. **11-26**: SERP real del hub (AR, profundidad 30). **11-30**: migración por etapas (#48). **12-01**: casos y cobros (#49). **12-02**: FAQ de equivalencias en corrección (#50). **12-04**: evals ES.
- Protección EN: seguir las impresiones sin marca después del primer clic. Si "download protection for courses" u otra query llega a 10 imp, evaluar la primera línea EN con ese término.
- Umbrales vigentes: "download protection for courses" 10 imp (hoy 5); "venta de apuntes"/"vender apuntes digitales" 10 imp (hoy 4 entre las dos).
- **Cada corrida:** `cf auth whoami` y después `bun run crawlers 7`. Para GSC, si la MCP da timeout, la API directa (`/tmp/seo36/gsc.py` hace overview, pages, queries, qdate, pd e inspect; hay que regenerarlo si se borró `/tmp`).
- **Para el dueño, en orden de impacto:** (1) links desde los sitios de los clientes hacia el caso o el hub; (2) Bing Webmaster Tools (lo que se vio hoy refuerza esto: el índice de ChatGPT solo relee lo que ya conoce); (3) Chrome con CDP para `request_indexing` o pedido manual de cobros ES; (4) `sameAs` con perfiles reales y autor con nombre; (5) el commit `6ce459f` con atribución y los montos de comisión de Hotmart en el pilar.
- No tocar: notas de corrección ES/EN (12-02), evals ES/EN (12-04), migración ES/EN (11-30), casos y cobros (12-01), índice de soluciones (mañana), nota de costo ES/EN, protección y redirecciones (consolidadas), páginas de servicio de evaluación (cerradas).

### Evolución desde el inicio del log

| Corrida | Ventana 28 d | Clics | Impresiones | Posición |
|---|---|---|---|---|
| 1 (10-05) | 09-07 → 10-05 | 4 | ~85 | ~7 (90 d: 29,5) |
| 2 (10-06) | 09-08 → 10-05 | 4 | 77 | 15,1 |
| 6 (10-12) | 09-14 → 10-11 | 5 | 89 | 12,3 |
| 11 (10-19) | 09-21 → 10-18 | 6 | 103 | 8,6 |
| 13 (10-21) | 09-23 → 10-20 | 8 | 107 | 8,8 |
| 16 (10-26) | 09-28 → 10-25 | 6 | 119 | 9,3 |
| 20 (10-30) | 10-02 → 10-29 | 7 | 158 | 7,9 |
| 22 (11-03) | 10-06 → 11-02 | 7 | 182 | ~7,0 |
| 24 (11-05) | 10-08 → 11-04 | 6 | 214 | 8,8 (6,9 sin el 11-04) |
| 26 (11-09) | 10-12 → 11-08 | 5 | 248 | 8,4 (6,8 sin el 11-04) |
| 28 (11-11) | 10-14 → 11-10 | 4 | 272 | 8,4 (7,0 sin el 11-04) |
| 30 (11-13) | 10-16 → 11-12 | 4 | 295 | 8,5 (7,2 sin el 11-04) |
| 31 (11-16) | 10-19 → 11-15 | 3 | 328 | 8,3 (7,1 sin el 11-04) |
| 32 (11-17) | 10-20 → 11-16 | 3 | 346 | 8,6 (7,5 sin el 11-04) |
| 33 (11-18) | 10-21 → 11-17 | 2 | 362 | 8,8 (7,7 sin el 11-04) |
| 34 (11-19) | 10-22 → 11-18 | 2 | 370 | 8,7 (7,7 sin el 11-04) |
| 35 (11-20) | 10-23 → 11-19 | 2 | 380 | 9,2 (8,3 sin el 11-04) |
| 36 (11-23) | 10-26 → 11-22 | 3 | 398 | 9,6 |

---

## 2026-11-24 — Corrida 37

La MCP de GSC dio timeout otra vez. Todo lo de GSC salió de la API directa con la misma cuenta de servicio (`/tmp/seo37/gsc.py`: overview, dims con filtro, inspect, sitemaps).

### Métricas generales (GSC, datos hasta 2026-11-23; el 11-23 es preliminar)

| Ventana | Clics | Impresiones | CTR | Posición |
|---|---|---|---|---|
| Últimos 28 d (10-27 → 11-23) | 2 | 408 | 0,5 % | 10,3 |
| 28 d anteriores (09-29 → 10-26) | 7 | 125 | 5,6 % | 9,2 |
| Últimos 7 d (11-17 → 11-23) | 1 | 109 | 0,9 % | 15,0 |
| 7 d anteriores (11-10 → 11-16) | 1 | 116 | 0,9 % | 8,8 |

- **Vigesimocuarta semana seguida de récord en 28 d: 408 impresiones (398 ayer), 3,3 veces las de los 28 d anteriores.** La semana baja un 6 % (109 contra 116), con el 11-23 todavía preliminar (15).
- Clics en 28 d: 2, "luapuntes" (11-16) y protección EN (11-21). El de migración ES del 10-26 salió de la ventana.
- **La posición semanal empeora otra vez (8,8 → 15,0) por queries lejanas y no porque alguna página haya perdido posición.** Nueva: **"ai tuition management" → nota de costo EN, 4 imp en pos 56 el 11-23 (USA).** Por web search es software de cobro de cuotas escolares (Veracross, Blackbaud, Kinderpedia), así que no es nuestro público y no se persigue. Siguen pesando "auto-marked quizzes" (5 imp en pos 70), "migrate from engrade pro" (pos 47) y "tutorial de evaluación de agente" (pos 25).
- Nota de costo EN: la query de universidad tiene 47 imp en 28 d en pos 2,2 y 0 clics. El 11-23 marcó pos 10–11 en 2 impresiones desde Aruba y Palestina: con el día preliminar y esos países no se lee como caída. Se mira en la próxima corrida.
- Protección ES: de 12 imp en pos 4,2 a 5 imp en pos 7,2 en la semana. Protección EN: 8 imp en pos 9,9 y el clic del 11-21. "download protection for courses" sigue en 5 imp en 28 d (umbral 10).
- `/en/` baja de 11 a 4 impresiones en la semana. Son búsquedas anonimizadas y la home nunca pasó de 6 impresiones por día. No se actúa.
- Marca de clientes: "plataforma sied" 4 imp en pos 10 → caso SIED; "apoyo escolar rv" 8 en pos 8,1; Lu Apuntes 21 + 3 + 2 en pos 12–17. "venta de apuntes" 3 y "vender apuntes digitales" 1 (umbral 10).
- Dispositivos (7 d): mobile 44 imp (pos 13,1, 1 clic), desktop 60 (pos 17,3; venía de 76 en pos 9,7), tablet 5. Países: USA 23 imp en pos 19,9 (la empuja la query de cuotas), Croacia 4 con el clic, Italia 4 en pos 1.

### Evaluación de cambios anteriores (revisión 11-24: #47 y link a cobros)

- **#47 (párrafo de alcance, sección de plataformas e ItemList en el índice de soluciones): se consolida sin efecto medible. No hay nada que revertir.**
  - Rastreo: `/soluciones/` el 11-15 y `/en/solutions/` el 11-16. Google ya tiene la versión nueva en las dos.
  - OAI-SearchBot sigue pidiendo `/en/solutions/` (2 veces el 11-19), y entra por URLs viejas (`clinics-and-medical-practices` y `accounting-firms`, con 301). En 14 días no siguió desde ahí a ninguna página del cluster de plataformas. El párrafo no hizo que el índice de ChatGPT pidiera páginas nuevas, y eso coincide con lo que se aprendió ayer: el ciclo de OAI-SearchBot sigue la demanda.
  - GSC: el índice de soluciones tenía entre 1 y 5 impresiones por semana antes del cambio (la última de `/en/solutions/` fue el 11-09, 2 imp en pos 1) y ninguna después. Con ese volumen no se distingue de ruido. No aparecieron queries compartidas con la página de la solución EdTech, así que no hay canibalización.
  - Descripción de la marca: un web search de "Vantalogics qué hace empresa plataformas educativas" no encuentra nada sobre Vantalogics (ni la descripción vieja ni la nueva). Es el bloqueo de Bing de siempre.
  - Se deja como está: el párrafo es correcto, le dice a quien llega por una URL vieja a qué se dedica el estudio, y reparte links al cluster. Se cierra la revisión.
- **Link contextual a cobros desde "Migrar por etapas": no se agrega.** En el build, cobros ES recibe links desde el menú de todas las páginas ES, desde el hub (3), la guía de migración (2), protección (2), el índice de soluciones (2), el índice de casos (3) y los 4 casos. El problema no es que Google no la encuentre, sino la prioridad de rastreo: URL Inspection da 1 sola URL de referencia y último rastreo el 10-20 (35 días). Un link más en una página que se rastreó el 11-13 no cambia eso, y la guía está en ventana hasta el 11-30 (#48). La palanca que falta es el pedido manual de indexación (tarea del dueño mientras no haya Chrome con CDP). El caso Apoyo Escolar RV, que enlaza a cobros, se rastreó el 11-23; se mira si eso lleva a Googlebot a cobros antes del 12-01 (#49).

### Indexación (URL Inspection por la API)
- Cobros ES 10-20 (35 días, 1 referencia); cobros EN 11-07 (3 referencias).
- Casos: Apoyo Escolar RV 11-23, Lu Apuntes 11-14.
- Migración ES 11-13, EN 11-15. Hub ES 11-18. Home 11-16, `/en/` 11-20. Nota de costo EN 11-05. Todas "Submitted and indexed" con el canonical de Google igual al propio.
- Sitemap: 48 URLs, 0 errores, 0 advertencias, último download hoy 11:07.

### Crawlers (`bun run crawlers 7`, 11-17 → 11-24)
- `cf auth whoami` sin errores. Bingbot 117 pedidos sobre 43 rutas (108 la semana pasada); Googlebot 70 sobre 26.
- OAI-SearchBot: protección EN 7 veces (la última hoy), `/en/solutions/` 2 y las dos URLs de sectores retirados del 11-19. Nada nuevo.
- **ChatGPT-User: la home 4 veces hoy (11-24)**, después de las 3 del 11-21. Es la segunda sesión en la home en 4 días. Los pedidos del 11-23 a `/.env.old`, `/config.yml` y similares con ese user agent son escáneres (404).
- GPTBot: las 8 páginas del 11-18, sin pedidos nuevos.
- bingbot: la nota del tutor en `/ar/` y corrección asistida ES 6 cada una (hoy), `/ar/blog/` 4, hub EN 4 (hoy), `/soluciones/` 3, protección EN y migración EN 3. Cobros ES el 11-19.
- Googlebot: `/` 4 y `/en/solutions/` 3 (11-21), `/blog/` 2, corrección EN 2, caso Apoyo Escolar RV el 11-23. Sigue recorriendo los 301 de las páginas retiradas.
- ClaudeBot, Claude-User, Claude-SearchBot, PerplexityBot, Perplexity-User y DuckAssistBot: 0.

### Auditoría técnica (crawl de producción)
- 48/48 URLs del sitemap con 200, canonical self, un H1, sin `noindex` y con JSON-LD que parsea. robots.txt, llms.txt y la clave de IndexNow en 200.

### GEO / SERP (web search, US)
- "Vantalogics qué hace empresa plataformas educativas": no hay ningún resultado de Vantalogics. Aparecen DataArt, Cleveroad, Capterra y el BID. El buscador de la herramienta sigue sin tener el sitio.
- "ai tuition management" software: SourceForge, G2, Capterra, Veracross. Es facturación de cuotas, no tutoría con IA.

### Cambios
- **Ninguno en el sitio.** #47 se consolida sin nada que revertir. El link a cobros desde migración no se agrega porque ya hay más de 20 links internos hacia esa página. No se alcanzó ningún umbral, y las páginas con señal están en ventana: migración (#48) el 11-30, casos y cobros (#49) el 12-01, corrección (#50) el 12-02 y evals el 12-04.

### Envíos
- Sin deploy de contenido: no hay `lastmod` nuevos, así que no se reenvía el sitemap ni se manda IndexNow.
- `request_indexing` sigue sin Chrome. Si el dueño puede pedirlo a mano: cobros ES (35 días sin rastreo).

### Pendientes / hipótesis para próximas corridas
- **11-25**: query de universidad de la nota de costo. Si el 11-24 y el 11-25 siguen en pos ≥ 8, mirar si es un cambio de SERP (web search US). **11-26**: SERP real del hub (AR, profundidad 30, OpenSEO). **11-30**: migración por etapas (#48). **12-01**: casos y cobros (#49), y si Googlebot llegó a cobros ES después del rastreo del caso Apoyo Escolar RV. **12-02**: FAQ de equivalencias en corrección (#50). **12-04**: evals ES.
- Umbrales vigentes: "download protection for courses" 10 imp (hoy 5); "venta de apuntes"/"vender apuntes digitales" 10 imp (hoy 4 entre las dos). No se persiguen "ai tuition management", "migrate from engrade pro" ni "auto-marked quizzes" (no son nuestro público o están a más de 40 posiciones).
- **Cada corrida:** `cf auth whoami` y después `bun run crawlers 7`. Para GSC, si la MCP da timeout, la API directa (`/tmp/seo37/gsc.py`; regenerarlo si se borró `/tmp`).
- **Para el dueño, en orden de impacto:** (1) links desde los sitios de los clientes hacia el caso o el hub; (2) Bing Webmaster Tools (hoy el web search tampoco encuentra la marca); (3) Chrome con CDP para `request_indexing` o pedido manual de cobros ES; (4) `sameAs` con perfiles reales y autor con nombre; (5) el commit `6ce459f` con atribución y los montos de comisión de Hotmart en el pilar.
- No tocar: notas de corrección ES/EN (12-02), evals ES/EN (12-04), migración ES/EN (11-30), casos y cobros (12-01), nota de costo ES/EN, protección, redirecciones e índice de soluciones (consolidados), páginas de servicio de evaluación (cerradas).

### Evolución desde el inicio del log

| Corrida | Ventana 28 d | Clics | Impresiones | Posición |
|---|---|---|---|---|
| 1 (10-05) | 09-07 → 10-05 | 4 | ~85 | ~7 (90 d: 29,5) |
| 2 (10-06) | 09-08 → 10-05 | 4 | 77 | 15,1 |
| 6 (10-12) | 09-14 → 10-11 | 5 | 89 | 12,3 |
| 11 (10-19) | 09-21 → 10-18 | 6 | 103 | 8,6 |
| 13 (10-21) | 09-23 → 10-20 | 8 | 107 | 8,8 |
| 16 (10-26) | 09-28 → 10-25 | 6 | 119 | 9,3 |
| 20 (10-30) | 10-02 → 10-29 | 7 | 158 | 7,9 |
| 22 (11-03) | 10-06 → 11-02 | 7 | 182 | ~7,0 |
| 24 (11-05) | 10-08 → 11-04 | 6 | 214 | 8,8 (6,9 sin el 11-04) |
| 26 (11-09) | 10-12 → 11-08 | 5 | 248 | 8,4 (6,8 sin el 11-04) |
| 28 (11-11) | 10-14 → 11-10 | 4 | 272 | 8,4 (7,0 sin el 11-04) |
| 30 (11-13) | 10-16 → 11-12 | 4 | 295 | 8,5 (7,2 sin el 11-04) |
| 31 (11-16) | 10-19 → 11-15 | 3 | 328 | 8,3 (7,1 sin el 11-04) |
| 32 (11-17) | 10-20 → 11-16 | 3 | 346 | 8,6 (7,5 sin el 11-04) |
| 33 (11-18) | 10-21 → 11-17 | 2 | 362 | 8,8 (7,7 sin el 11-04) |
| 34 (11-19) | 10-22 → 11-18 | 2 | 370 | 8,7 (7,7 sin el 11-04) |
| 35 (11-20) | 10-23 → 11-19 | 2 | 380 | 9,2 (8,3 sin el 11-04) |
| 36 (11-23) | 10-26 → 11-22 | 3 | 398 | 9,6 |
| 37 (11-24) | 10-27 → 11-23 | 2 | 408 | 10,3 |

---

## 2026-11-25 — Corrida 38

La MCP de GSC respondió para rendimiento. La batch de URL Inspection cayó ("Search Console exited"), así que la inspección y los sitemaps salieron de la API directa (`/tmp/seo38/inspect.py`).

### Métricas generales (GSC, datos hasta 2026-11-24; el 11-24 es preliminar)

| Ventana | Clics | Impresiones | CTR | Posición |
|---|---|---|---|---|
| Últimos 28 d (10-28 → 11-24) | 2 | 409 | 0,5 % | 10,6 |
| 28 d anteriores (09-30 → 10-27) | 7 | 137 | 5,1 % | 8,6 |
| Últimos 7 d (11-18 → 11-24) | 1 | 104 | 1,0 % | 15,6 |
| 7 d anteriores (11-11 → 11-17) | 1 | 123 | 0,8 % | 9,2 |

- **28 d plano: 409 impresiones (408 ayer).** Es récord por una impresión, pero la serie dejó de crecer: la semana baja un 15 % (104 contra 123). La semana anterior tuvo dos días de 24 (11-16 y 11-17) y esta ninguno pasa de 18.
- **La posición semanal empeora (9,2 → 15,6) por los mismos días con queries lejanas que en las corridas 36 y 37:** 11-23 (pos 26,7: "ai tuition management" en pos 56 y "auto-marked quizzes" en pos 77), 11-21 (pos 21,1) y 11-19 (pos 19,6). Ninguna página perdió posición en sus queries propias.
- Clics en 28 d: los mismos 2 ("luapuntes" el 11-16 y protección EN el 11-21).
- Dispositivos (28 d): desktop 256 imp en pos 11,7 y 0 clics; mobile 136 en pos 9,3 y los 2 clics; tablet 17. Países (7 d): USA 23 (pos 20,5), Reino Unido 14 (pos 29), España 12 (pos 21,9), Argentina 8, Italia 6 (pos 1), Croacia 4 (el clic).

### Revisión del día (11-25): query de universidad de la nota de costo EN

- **Fue un día suelto. Sin cambios.** "how much does it cost to add ai tutoring to our university?" marcó pos 1 los días 11-18, 19, 20, 21 y 22, pos 10,5 el 11-23 (2 imp, Aruba y Palestina) y **otra vez pos 1 el 11-24 (2 imp)**. No llegó al criterio de la corrida 37 (pos ≥ 8 el 11-24 y el 11-25), así que no hace falta revisar la SERP. Se mantiene el criterio de consolidación del #44: volver a tocar la nota solo si cae de pos 5 en esta query de forma sostenida.
- La nota EN baja de pos 3,7 a 12,6 en la semana solo por las 4 impresiones de "ai tuition management" en pos 56 (no se persigue, ver corrida 37). Hay una impresión de "homework" en pos 2 (11-21), suelta.

### Otras señales de la semana

- **Corrección ES: 3 imp en pos 43,3 contra 6 en pos 5,8.** Son 3 impresiones sueltas: pos 91 (11-19), 30 (11-22) y **9 (11-24)**. Del 11-04 al 11-16 estuvo siempre en pos 4–9. Con 1 impresión por día no se puede separar ruido de un efecto del #50 (rastreado el 11-20). Se evalúa el 12-02 como estaba previsto.
- Corrección EN: 15 imp (10 la semana anterior). La pregunta de los motores de corrección de matemáticas está en pos 1 el 11-23 y el 11-24 (venía en pos 3–7): es la FAQ de equivalencias del #50. Lo que tira la posición promedio hacia abajo es "auto-marked quizzes" (pos 72–77).
- Protección EN: 8 imp en pos 10,6 (21,2 la semana anterior) y el clic del 11-21. "download protection for courses" suma 2 imp en la semana (pos 15 y 23); sigue lejos del umbral de 10.
- Caso SIED ES: 6 imp en pos 8,3 (20,2 la semana anterior), con "plataforma sied" y "sied salud" en pos 10. Lu Apuntes ES baja de 18 a 8 imp, siempre en búsquedas de marca del cliente.
- Evals ES: 7 imp en pos 21,9, casi todas de "tutorial de evaluación de agente" (pos 22–27, España). Sigue sin aparecer una query de evaluación de tutores o correctores. Se mira el 12-04.

### Indexación (URL Inspection por la API)
- **Caso Lu Apuntes rastreado el 11-24, con el link a cobros (#49).** Con Apoyo Escolar RV (11-23), los dos casos que enlazan a cobros ya se releyeron.
- **Cobros ES: sigue sin rastreo desde el 10-20 (36 días), con 1 URL de referencia.** Se mira el 12-01 si los dos casos releídos llevan a Googlebot hasta cobros. Cobros EN: 11-07 (3 referencias).
- Home rastreada hoy (11-25). Corrección ES 11-20, EN 11-19. Migración ES 11-13, EN 11-15. Hub ES 11-18. Protección EN 11-13. Nota de costo EN 11-05. Todas "Submitted and indexed" con el canonical de Google igual al propio.
- Sitemap: 48 URLs, 0 errores, 0 advertencias, último download 11-24 11:07.

### Crawlers (`bun run crawlers 7`, 11-18 → 11-25)
- `cf auth whoami` sin errores. **Hoy la salida volvió muestreada (múltiplos de 10 y solo las rutas más pedidas)**, así que no se comparan los totales con la semana pasada.
- **OAI-SearchBot: protección EN con 20 pedidos (muestreados) hoy, 11-25.** Sigue siendo la única página real en su ciclo.
- ChatGPT-User: la home el 11-24 (la sesión ya registrada ayer) y SIED el 11-18. El `/.env.old` del 11-23 es un escáner.
- bingbot: corrección asistida ES (11-23 y 11-24), búsqueda semántica EN (11-24), `/soluciones/` hoy, protección EN, caso Dr. La Rosa EN y tutor EN el 11-19.
- Googlebot: `/en/solutions/` el 11-18 y los 301 de notas retiradas (11-18 y hoy). El 301 de `/` de hoy es el pedido por http; URL Inspection da la home rastreada hoy.
- GPTBot, ClaudeBot, Claude-User, Claude-SearchBot, PerplexityBot, Perplexity-User y DuckAssistBot: 0.

### Auditoría técnica (crawl de producción)
- 48/48 URLs del sitemap con 200, canonical self, un H1, sin `noindex` y con JSON-LD que parsea. robots.txt, llms.txt y la clave de IndexNow en 200.

### Cambios
- **Ninguno en el sitio.** La revisión del día (query de universidad) se cierra sin cambios: fue un solo día en pos 10,5. Las páginas con señal siguen en ventana: migración (#48) el 11-30, casos y cobros (#49) el 12-01, corrección (#50) el 12-02 y evals el 12-04. No se alcanzó ningún umbral. La semana más floja (−15 %) no viene de ninguna página que haya perdido posición, sino de menos días con picos de impresiones, y con este volumen no justifica editar páginas que están en ventana.

### Envíos
- Sin deploy de contenido: no hay `lastmod` nuevos, así que no se reenvía el sitemap ni se manda IndexNow.
- `request_indexing` sigue sin Chrome. Si el dueño puede pedirlo a mano: cobros ES (36 días sin rastreo).

### Pendientes / hipótesis para próximas corridas
- **11-26**: SERP real del hub (AR, profundidad 30, OpenSEO). **11-30**: migración por etapas (#48). **12-01**: casos y cobros (#49), y si Googlebot llegó a cobros ES después de releer los dos casos (11-23 y 11-24). **12-02**: FAQ de equivalencias en corrección (#50); para corrección ES mirar si vuelve a pos 4–9 de forma estable. **12-04**: evals ES.
- Si la semana próxima vuelve a bajar contra la anterior, mirar si el freno es estacional (fin de cuatrimestre en el hemisferio sur, feriados de EE. UU.) o de alguna página, antes de tocar nada.
- Umbrales vigentes: "download protection for courses" 10 imp (hoy 5 en 28 d); "venta de apuntes"/"vender apuntes digitales" 10 imp (hoy 4). No se persiguen "ai tuition management", "migrate from engrade pro", "auto-marked quizzes" ni "homework".
- **Cada corrida:** `cf auth whoami` y después `bun run crawlers 7`. Si la batch de URL Inspection de la MCP falla, `/tmp/seo38/inspect.py` (regenerarlo si se borró `/tmp`).
- **Para el dueño, en orden de impacto:** (1) links desde los sitios de los clientes hacia el caso o el hub; (2) Bing Webmaster Tools; (3) Chrome con CDP para `request_indexing` o pedido manual de cobros ES; (4) `sameAs` con perfiles reales y autor con nombre; (5) el commit `6ce459f` con atribución y los montos de comisión de Hotmart en el pilar.
- No tocar: notas de corrección ES/EN (12-02), evals ES/EN (12-04), migración ES/EN (11-30), casos y cobros (12-01), nota de costo ES/EN, protección, redirecciones e índice de soluciones (consolidados), páginas de servicio de evaluación (cerradas).

### Evolución desde el inicio del log

| Corrida | Ventana 28 d | Clics | Impresiones | Posición |
|---|---|---|---|---|
| 1 (10-05) | 09-07 → 10-05 | 4 | ~85 | ~7 (90 d: 29,5) |
| 2 (10-06) | 09-08 → 10-05 | 4 | 77 | 15,1 |
| 6 (10-12) | 09-14 → 10-11 | 5 | 89 | 12,3 |
| 11 (10-19) | 09-21 → 10-18 | 6 | 103 | 8,6 |
| 13 (10-21) | 09-23 → 10-20 | 8 | 107 | 8,8 |
| 16 (10-26) | 09-28 → 10-25 | 6 | 119 | 9,3 |
| 20 (10-30) | 10-02 → 10-29 | 7 | 158 | 7,9 |
| 22 (11-03) | 10-06 → 11-02 | 7 | 182 | ~7,0 |
| 24 (11-05) | 10-08 → 11-04 | 6 | 214 | 8,8 (6,9 sin el 11-04) |
| 26 (11-09) | 10-12 → 11-08 | 5 | 248 | 8,4 (6,8 sin el 11-04) |
| 28 (11-11) | 10-14 → 11-10 | 4 | 272 | 8,4 (7,0 sin el 11-04) |
| 30 (11-13) | 10-16 → 11-12 | 4 | 295 | 8,5 (7,2 sin el 11-04) |
| 31 (11-16) | 10-19 → 11-15 | 3 | 328 | 8,3 (7,1 sin el 11-04) |
| 32 (11-17) | 10-20 → 11-16 | 3 | 346 | 8,6 (7,5 sin el 11-04) |
| 33 (11-18) | 10-21 → 11-17 | 2 | 362 | 8,8 (7,7 sin el 11-04) |
| 34 (11-19) | 10-22 → 11-18 | 2 | 370 | 8,7 (7,7 sin el 11-04) |
| 35 (11-20) | 10-23 → 11-19 | 2 | 380 | 9,2 (8,3 sin el 11-04) |
| 36 (11-23) | 10-26 → 11-22 | 3 | 398 | 9,6 |
| 37 (11-24) | 10-27 → 11-23 | 2 | 408 | 10,3 |
| 38 (11-25) | 10-28 → 11-24 | 2 | 409 | 10,6 |

---

## 2026-11-26 — Corrida 39

GSC salió entero de la API directa (`/tmp/seo39/gsc.py` e `inspect.py`), sin pasar por la MCP.

### Métricas generales (GSC, datos hasta 2026-11-25; el 11-25 es preliminar)

| Ventana | Clics | Impresiones | CTR | Posición |
|---|---|---|---|---|
| Últimos 28 d (10-29 → 11-25) | 2 | 412 | 0,5 % | 10,7 |
| 28 d anteriores (10-01 → 10-28) | 7 | 142 | 4,9 % | 8,3 |
| Últimos 7 d (11-19 → 11-25) | 1 | 101 | 1,0 % | 15,3 |
| 7 d anteriores (11-12 → 11-18) | 1 | 125 | 0,8 % | 9,2 |

- **28 d: 412 impresiones, récord por 3 (409 ayer), 2,9 veces los 28 d anteriores.** La semana baja un 19 % (101 contra 125). La semana anterior tuvo dos días de 24 (11-16 y 11-17); esta no pasa de 18. Es la segunda semana seguida a la baja contra la anterior, así que toca el chequeo previsto en la corrida 38 (ver abajo).
- Clics en 28 d: los mismos 2 ("luapuntes" el 11-16 y protección EN el 11-21).
- La posición semanal (9,2 → 15,3) la siguen tirando las mismas queries lejanas: "auto-marked quizzes" (5 imp en pos 74), "ai tuition management" (4 en pos 56), "migrate from engrade pro" (2 en pos 47) y "tutorial de evaluación de agente" (4 en pos 24,5). Ninguna página perdió posición en sus queries propias.
- Query de universidad (nota de costo EN): 12 imp en la semana en pos 3,2. Por día: pos 1 el 11-24 y **pos 5 el 11-25 (2 imp, preliminar)**. El criterio del #44 es reabrir la nota solo si cae de pos 5 de forma sostenida: un día en el límite no alcanza. Se mira mañana.
- La pregunta de motores de corrección de matemáticas → corrección EN: 5 imp en pos 3, pos 1 el 11-24.
- Países (7 d): USA 22 (pos 20,4), Reino Unido 14 (pos 29), España 11 (pos 21,5), Argentina 9 (pos 11,7), Colombia 6, Italia 5 (pos 1), Croacia 4 (el clic).

### ¿La semana floja es de alguna página o es estacional? (chequeo de la corrida 38)

- **Páginas, semana contra semana:** Lu Apuntes ES baja de 21 a 7 imp, `/en/` de 14 a 2, `/en/privacy/` de 8 a 0 y `/casos/` de 6 a 0. Suman −40 impresiones; el resto del sitio queda igual o sube (corrección EN 8 → 15, caso SIED ES 4 → 7, migración ES 3 → 5).
- Ninguna de esas cuatro es una caída de posición. Lu Apuntes son búsquedas de marca del cliente (su sitio va primero). Las de `/en/` y `/en/privacy/` son casi todas de un mismo día (11-15: 6 + 6 impresiones, anonimizadas) y fuera de eso la home EN nunca pasó de 4 por día. `/casos/` tuvo el clic de "luapuntes" del 11-16.
- Conclusión: no hay página con problema. La baja es menos búsquedas de marca de clientes y la falta de un pico como el del 11-15. Sin datos para separar lo estacional (fin de cuatrimestre en el sur, Thanksgiving hoy en EE. UU.). No se actúa.

### Revisión del día (11-26): SERP real del hub (OpenSEO, Google Argentina, desktop, profundidad 30)

- **"desarrollo de plataformas educativas a medida": vantalogics.com sigue fuera del top 30.** Igual que el 11-19.
- **"migrar academia de hotmart a plataforma propia": sigue fuera del top 30.** Igual que el 11-19.
- Web search de "desarrollo de plataformas educativas a medida Argentina academia online" (US): El Cronista, pedidos de Workana, DataArt, Aprender21 y tesis de UdeSA y UNLP. Ninguna agencia con casos de academias reales. No aparecemos (el bloqueo de Bing de siempre).
- Lectura: una semana más y sin ningún cambio de autoridad, el resultado no podía moverse. Confirma lo de la corrida 34: el on-page del hub está bien y lo que falta son links de otros dominios. Revisé si alguno de los repos de clientes en `/projects/` ya enlaza al sitio: el único que menciona Vantalogics es `apoyoescolarrv`, y es el reporte de errores del servidor, no un link visible. Poner un "Desarrollado por Vantalogics" en el sitio de un cliente es una decisión del dueño con el cliente, no de esta rutina.
- Próxima lectura: 12-10 (cada dos semanas en vez de cada semana, mientras no haya links nuevos: cuesta créditos y no aporta si no cambió nada de autoridad).

### Indexación (URL Inspection por la API)
- **Cobros ES: sigue sin rastreo de Googlebot desde el 10-20 (37 días), con 1 URL de referencia.** Novedad: **GPTBot la pidió el 11-25** (ver crawlers). Cobros EN: 11-07 (3 referencias).
- **Migración EN rastreada hoy (11-26).** Es la primera relectura después del #48; migración ES sigue en el 11-13.
- Corrección ES 11-20, EN 11-19. Hub ES 11-18. `/en/` 11-20. `/en/privacy/` 11-18. Nota de costo EN 11-05. Todas "Submitted and indexed" con el canonical de Google igual al propio.
- Sitemap: 48 URLs, 0 errores, 0 advertencias, último download 11-24 11:07.

### Crawlers (`bun run crawlers 7`, 11-19 → 11-26)
- `cf auth whoami` sin errores. Bingbot 119 pedidos sobre 40 rutas; Googlebot 106 sobre 37.
- OAI-SearchBot: protección EN 7 veces (la última hoy), `/en/solutions/` y una URL de sector retirado el 11-19. Nada nuevo.
- **GPTBot: sesión nueva el 11-25 con 7 páginas: home, `/casos/`, casos Academia SIED (ES y EN) y Dr. La Rosa, `/privacidad/` y cobros ES.** Cobros ES es justo la página que Googlebot no relee hace 37 días.
- ChatGPT-User: la home 4 veces el 11-24 (ya registrada). Lo del 11-23 (`/.env.old`, `/config.yml`) son escáneres con 404.
- bingbot: corrección asistida ES 7 (11-25), la nota del tutor en `/ar/` 6, el comparativo tutor/búsqueda semántica en `/ar/` 5, migración EN, hub EN, `/en/blog/` y tutor EN 4. Cobros ES el 11-19.
- Googlebot: `/` 6, corrección EN 4 (11-25), `/blog/` y `/en/blog/` 3, `/en/` hoy, migración EN hoy, evals ES/EN, casos Lu Apuntes EN y SIED EN. Sigue recorriendo los 301 de las páginas retiradas.
- ClaudeBot, Claude-User, Claude-SearchBot, PerplexityBot, Perplexity-User y DuckAssistBot: 0.

### Auditoría técnica (crawl de producción)
- 48/48 URLs del sitemap con 200, canonical self, un H1, sin `noindex` y con JSON-LD que parsea. robots.txt, llms.txt y la clave de IndexNow en 200.

### Cambios
- **Ninguno en el sitio.** La SERP del hub confirma que el problema es de autoridad y no de la página. La semana floja no viene de ninguna página que haya perdido posición. Las páginas con señal siguen en ventana: migración (#48) el 11-30 (la EN se releyó hoy), casos y cobros (#49) el 12-01, corrección (#50) el 12-02 y evals el 12-04. No se alcanzó ningún umbral.

### Envíos
- Sin deploy de contenido: no hay `lastmod` nuevos, así que no se reenvía el sitemap ni se manda IndexNow.
- `request_indexing` sigue sin Chrome. Si el dueño puede pedirlo a mano: cobros ES (37 días sin rastreo de Googlebot).

### Pendientes / hipótesis para próximas corridas
- **11-27**: query de universidad. Si el 11-26 y el 11-27 marcan pos > 5, mirar la SERP (web search US y, si hace falta, OpenSEO USA). **11-30**: migración por etapas (#48); la EN ya está releída. **12-01**: casos y cobros (#49), y si Googlebot llega a cobros ES (GPTBot ya la pidió el 11-25). **12-02**: FAQ de equivalencias en corrección (#50); corrección ES, ver si vuelve a pos 4–9 estable. **12-04**: evals ES. **12-10**: SERP real del hub (AR, profundidad 30).
- Si la tercera semana (11-26 → 12-02) vuelve a bajar, separar marca de clientes de lo demás antes de leerlo como tendencia del sitio.
- Umbrales vigentes: "download protection for courses" 10 imp (hoy 5 en 28 d); "venta de apuntes"/"vender apuntes digitales" 10 imp (hoy 4). No se persiguen "ai tuition management", "migrate from engrade pro", "auto-marked quizzes" ni "homework".
- **Cada corrida:** `cf auth whoami` y después `bun run crawlers 7`. GSC por la API directa (`/tmp/seo39/gsc.py overview` y `gsc.py x <desde> <hasta> <dims> [filtro JSON]`; `inspect.py <urls>`). Regenerarlos si se borró `/tmp`.
- **Para el dueño, en orden de impacto:** (1) links desde los sitios de los clientes hacia el caso o el hub (hoy se volvió a confirmar que es lo único que le falta al hub); (2) Bing Webmaster Tools; (3) Chrome con CDP para `request_indexing` o pedido manual de cobros ES; (4) `sameAs` con perfiles reales y autor con nombre; (5) el commit `6ce459f` con atribución y los montos de comisión de Hotmart en el pilar.
- No tocar: notas de corrección ES/EN (12-02), evals ES/EN (12-04), migración ES/EN (11-30), casos y cobros (12-01), nota de costo ES/EN, protección, redirecciones e índice de soluciones (consolidados), páginas de servicio de evaluación (cerradas).

### Evolución desde el inicio del log

| Corrida | Ventana 28 d | Clics | Impresiones | Posición |
|---|---|---|---|---|
| 1 (10-05) | 09-07 → 10-05 | 4 | ~85 | ~7 (90 d: 29,5) |
| 2 (10-06) | 09-08 → 10-05 | 4 | 77 | 15,1 |
| 6 (10-12) | 09-14 → 10-11 | 5 | 89 | 12,3 |
| 11 (10-19) | 09-21 → 10-18 | 6 | 103 | 8,6 |
| 13 (10-21) | 09-23 → 10-20 | 8 | 107 | 8,8 |
| 16 (10-26) | 09-28 → 10-25 | 6 | 119 | 9,3 |
| 20 (10-30) | 10-02 → 10-29 | 7 | 158 | 7,9 |
| 22 (11-03) | 10-06 → 11-02 | 7 | 182 | ~7,0 |
| 24 (11-05) | 10-08 → 11-04 | 6 | 214 | 8,8 (6,9 sin el 11-04) |
| 26 (11-09) | 10-12 → 11-08 | 5 | 248 | 8,4 (6,8 sin el 11-04) |
| 28 (11-11) | 10-14 → 11-10 | 4 | 272 | 8,4 (7,0 sin el 11-04) |
| 30 (11-13) | 10-16 → 11-12 | 4 | 295 | 8,5 (7,2 sin el 11-04) |
| 31 (11-16) | 10-19 → 11-15 | 3 | 328 | 8,3 (7,1 sin el 11-04) |
| 32 (11-17) | 10-20 → 11-16 | 3 | 346 | 8,6 (7,5 sin el 11-04) |
| 33 (11-18) | 10-21 → 11-17 | 2 | 362 | 8,8 (7,7 sin el 11-04) |
| 34 (11-19) | 10-22 → 11-18 | 2 | 370 | 8,7 (7,7 sin el 11-04) |
| 35 (11-20) | 10-23 → 11-19 | 2 | 380 | 9,2 (8,3 sin el 11-04) |
| 36 (11-23) | 10-26 → 11-22 | 3 | 398 | 9,6 |
| 37 (11-24) | 10-27 → 11-23 | 2 | 408 | 10,3 |
| 38 (11-25) | 10-28 → 11-24 | 2 | 409 | 10,6 |
| 39 (11-26) | 10-29 → 11-25 | 2 | 412 | 10,7 |

---

## 2026-11-27 — Corrida 40

GSC salió entero de la API directa (`/tmp/seo40/gsc.py` y `urlinspect.py`). El script de inspección se renombró: `inspect.py` tapaba el módulo `inspect` de Python y rompía la importación de `google-auth` cuando se corría desde su carpeta. Las dependencias ya no estaban instaladas en el sistema; se corren con `uv run -q --with google-api-python-client --with google-auth python -I gsc.py ...`.

### Métricas generales (GSC, datos hasta 2026-11-26; el 11-26 es preliminar)

| Ventana | Clics | Impresiones | CTR | Posición |
|---|---|---|---|---|
| Últimos 28 d (10-30 → 11-26) | 2 | 419 | 0,5 % | 11,9 |
| 28 d anteriores (10-02 → 10-29) | 7 | 158 | 4,4 % | 7,9 |
| Últimos 7 d (11-20 → 11-26) | 1 | 111 | 0,9 % | 17,2 |
| 7 d anteriores (11-13 → 11-19) | 1 | 123 | 0,8 % | 11,1 |

- **28 d: 419 impresiones, récord (412 ayer), 2,7 veces los 28 d anteriores.** La semana baja un 10 % (111 contra 123), menos que ayer (−19 %), porque el 11-26 tuvo 26 impresiones, el mejor día del período.
- **El pico del 11-26 es de queries lejanas en mobile:** 17 imp en pos 36 (desktop 9 en pos 7,3). Casi todo anonimizado: migración EN 3 imp en pos 61, corrección EN 3 en pos 61, tutor o búsqueda semántica EN 1 en pos 85. Por eso la posición semanal empeora (11,1 → 17,2) sin que ninguna página haya perdido posición en sus queries propias.
- Clics en 28 d: los mismos 2 ("luapuntes" el 11-16 y protección EN el 11-21).
- Nota de costo EN: 30 imp en pos 11,9 (28 en pos 4,1 la semana anterior). Lo que baja el promedio es el 11-23 (6 imp en pos 40,8, "ai tuition management"); el resto de los días está entre pos 1 y 5,8.
- La pregunta de motores de corrección de matemáticas → corrección EN: 5 imp en pos 3. Protección ES 9 imp en pos 8,4; EN 8 en pos 10,9. Casos SIED ES 8 (pos 9,5), Lu Apuntes ES 8 (pos 16), Apoyo Escolar RV 3. "venta de apuntes" 1 imp en pos 10.

### Revisión del día (11-27): query de universidad de la nota de costo EN

- Por día: pos 1 del 11-18 al 11-22, 10,5 el 11-23, 1 el 11-24, **5 el 11-25 (2 imp) y 6 el 11-26 (1 imp, preliminar)**. El criterio de la corrida 39 pedía pos > 5 el 11-26 y el 11-27. El 11-26 cumple por poco y del 11-27 todavía no hay datos.
- Se adelantó la mirada a la SERP (web search US): getmonetizely (dos guías de precios), ibl.ai ("what AI tutoring actually costs 2026" y "AI cost math for higher education per seat vs usage"), finmodelslab, quadc, el Substack de Marc Watkins, LSI y una calculadora de ROI de OpenEducat. Todas las fuentes dan montos en dólares o calculadoras por alumno. ibl.ai tiene dos notas de 2026 sobre el tema exacto; si alguna entró hace poco, explicaría el paso de pos 1 a pos 5–6.
- **Decisión: sin cambios.** Son 3 impresiones en dos días, una de ellas preliminar. Lo que tienen los que están arriba son cifras en dólares, y esta nota no puede darlas (regla de no publicar precios). Lo que sí se puede reforzar son proporciones, tokens por sesión y horas. Se decide con los datos del 11-27 y 11-28: si la query se queda en pos > 5 los dos días, se lee la nota de ibl.ai y se compara qué responde que la nuestra no responda sin montos.

### Indexación (URL Inspection por la API)
- **Cobros ES: sigue sin rastreo de Googlebot desde el 10-20 (38 días), con 1 URL de referencia.** GPTBot la pidió el 11-25. Cobros EN: 11-07 (3 referencias).
- Migración EN 11-26 (releída después del #48); migración ES sigue en el 11-13. Hub ES 11-18. Corrección ES 11-20. Nota de costo EN 11-05. Evals ES 11-15. Casos Apoyo Escolar RV 11-23 y Lu Apuntes 11-24. Home 11-25. Todas "Submitted and indexed" con el canonical de Google igual al propio.
- Sitemap: 48 URLs, 0 errores, 0 advertencias, último download 11-24 11:07.

### Crawlers (`bun run crawlers 7`, 11-20 → 11-27)
- `cf auth whoami` sin errores. Bingbot 111 pedidos sobre 32 rutas; Googlebot 120 sobre 39.
- **Claude-User: la home el 11-27. Es el primer pedido de un agente de Claude desde que se registran los crawlers** (todas las corridas anteriores daban 0). Claude-User es un fetch que dispara una persona desde Claude, no un rastreo. Esta rutina no usó ese user agent (el crawl de auditoría va con `Mozilla/5.0 seo-audit`). No se puede saber si fue un prospecto, el dueño u otra sesión.
- **ChatGPT-User: el hub ES (`/plataformas-educativas/`) el 11-27, por primera vez.** Hasta ahora ChatGPT-User solo había pedido la home y SIED. Igual que con Claude-User, es una consulta de una persona en ChatGPT. Hay que ver si se repite.
- OAI-SearchBot: protección EN 7 veces (la última hoy). Sigue siendo la única página en su ciclo.
- GPTBot: la sesión de 7 páginas del 11-25 (ya registrada), nada nuevo.
- bingbot: corrección asistida ES 7 (11-25), búsqueda semántica y tutor o búsqueda en `/ar/` (noindex) 5–6 hoy, migración EN 5 hoy, tutor EN y `/ar/` 4, nota de costo ES 3 (11-23).
- Googlebot: `/` 7 hoy, búsqueda semántica EN 3 hoy, `/en/` 3, corrección EN, `/blog/` y `/en/blog/` 3 (11-25), caso Apoyo Escolar RV 2 (11-26), tutor EN, hub EN, migración EN, evals EN y RAG EN el 11-26. Sigue recorriendo los 301 de las páginas retiradas. No pidió cobros ES.
- ClaudeBot, Claude-SearchBot, PerplexityBot, Perplexity-User y DuckAssistBot: 0.

### Auditoría técnica (crawl de producción)
- 48/48 URLs del sitemap con 200, canonical self, un H1, sin `noindex` y con JSON-LD que parsea. robots.txt, llms.txt y la clave de IndexNow en 200. Las URLs `/ar/*` que pide bingbot responden 200 con `noindex, follow` y no están en el sitemap (como está previsto).

### Cambios
- **Ninguno en el sitio.** La query de universidad bajó a pos 5–6 en dos días con 3 impresiones, y el criterio del #44 pide que la caída se sostenga. Las páginas con señal siguen en ventana: migración (#48) el 11-30, casos y cobros (#49) el 12-01, corrección (#50) el 12-02 y evals el 12-04. No se alcanzó ningún umbral. El pico del 11-26 son queries lejanas en mobile.

### Envíos
- Sin deploy de contenido: no hay `lastmod` nuevos, así que no se reenvía el sitemap ni se manda IndexNow.
- `request_indexing` sigue sin Chrome. Si el dueño puede pedirlo a mano: cobros ES (38 días sin rastreo de Googlebot).

### Pendientes / hipótesis para próximas corridas
- **Próxima corrida (11-30 o antes)**: query de universidad con los datos del 11-27 y 11-28. Si sigue en pos > 5 los dos días, leer la nota de ibl.ai sobre lo que cuesta el tutoreo con IA en 2026 y ver qué contesta que la nuestra no contesta sin montos (proporciones, sesiones, tokens). **11-30**: migración por etapas (#48); la EN ya está releída, la ES no. **12-01**: casos y cobros (#49), y si Googlebot llega a cobros ES. **12-02**: FAQ de equivalencias en corrección (#50); corrección ES, ver si vuelve a pos 4–9 estable. **12-04**: evals ES. **12-10**: SERP real del hub (AR, profundidad 30).
- Mirar si Claude-User y ChatGPT-User vuelven a pedir páginas, y cuáles. Si se repiten sobre el hub o los casos, es demanda real de asistentes y conviene revisar que esas páginas respondan en las primeras líneas qué hace el estudio y para quién.
- Si la tercera semana (11-26 → 12-02) vuelve a bajar, separar marca de clientes de lo demás antes de leerlo como tendencia del sitio.
- Umbrales vigentes: "download protection for courses" 10 imp (hoy 5 en 28 d); "venta de apuntes"/"vender apuntes digitales" 10 imp (hoy 4). No se persiguen "ai tuition management", "migrate from engrade pro", "auto-marked quizzes" ni "homework".
- **Cada corrida:** `cf auth whoami` y después `bun run crawlers 7`. GSC por la API directa con `uv run` (ver arriba); los scripts están en `/tmp/seo40/` (`gsc.py overview`, `gsc.py x <desde> <hasta> <dims> [filtro JSON]`, `urlinspect.py <urls>`, `audit.py`). Regenerarlos si se borró `/tmp`, y nunca llamar a un script `inspect.py`.
- **Para el dueño, en orden de impacto:** (1) links desde los sitios de los clientes hacia el caso o el hub; (2) Bing Webmaster Tools; (3) Chrome con CDP para `request_indexing` o pedido manual de cobros ES; (4) `sameAs` con perfiles reales y autor con nombre; (5) el commit `6ce459f` con atribución y los montos de comisión de Hotmart en el pilar.
- No tocar: notas de corrección ES/EN (12-02), evals ES/EN (12-04), migración ES/EN (11-30), casos y cobros (12-01), nota de costo ES/EN (salvo lo de la query de universidad), protección, redirecciones e índice de soluciones (consolidados), páginas de servicio de evaluación (cerradas).

### Evolución desde el inicio del log

| Corrida | Ventana 28 d | Clics | Impresiones | Posición |
|---|---|---|---|---|
| 1 (10-05) | 09-07 → 10-05 | 4 | ~85 | ~7 (90 d: 29,5) |
| 2 (10-06) | 09-08 → 10-05 | 4 | 77 | 15,1 |
| 6 (10-12) | 09-14 → 10-11 | 5 | 89 | 12,3 |
| 11 (10-19) | 09-21 → 10-18 | 6 | 103 | 8,6 |
| 13 (10-21) | 09-23 → 10-20 | 8 | 107 | 8,8 |
| 16 (10-26) | 09-28 → 10-25 | 6 | 119 | 9,3 |
| 20 (10-30) | 10-02 → 10-29 | 7 | 158 | 7,9 |
| 22 (11-03) | 10-06 → 11-02 | 7 | 182 | ~7,0 |
| 24 (11-05) | 10-08 → 11-04 | 6 | 214 | 8,8 (6,9 sin el 11-04) |
| 26 (11-09) | 10-12 → 11-08 | 5 | 248 | 8,4 (6,8 sin el 11-04) |
| 28 (11-11) | 10-14 → 11-10 | 4 | 272 | 8,4 (7,0 sin el 11-04) |
| 30 (11-13) | 10-16 → 11-12 | 4 | 295 | 8,5 (7,2 sin el 11-04) |
| 31 (11-16) | 10-19 → 11-15 | 3 | 328 | 8,3 (7,1 sin el 11-04) |
| 32 (11-17) | 10-20 → 11-16 | 3 | 346 | 8,6 (7,5 sin el 11-04) |
| 33 (11-18) | 10-21 → 11-17 | 2 | 362 | 8,8 (7,7 sin el 11-04) |
| 34 (11-19) | 10-22 → 11-18 | 2 | 370 | 8,7 (7,7 sin el 11-04) |
| 35 (11-20) | 10-23 → 11-19 | 2 | 380 | 9,2 (8,3 sin el 11-04) |
| 36 (11-23) | 10-26 → 11-22 | 3 | 398 | 9,6 |
| 37 (11-24) | 10-27 → 11-23 | 2 | 408 | 10,3 |
| 38 (11-25) | 10-28 → 11-24 | 2 | 409 | 10,6 |
| 39 (11-26) | 10-29 → 11-25 | 2 | 412 | 10,7 |
| 40 (11-27) | 10-30 → 11-26 | 2 | 419 | 11,9 |

---

## 2026-11-30 — Corrida 41

GSC salió entero de la API directa. `/tmp/seo40/` ya no existía: los scripts se regeneraron en `/tmp/seo41/` (`gsc.py overview <fin>`, `gsc.py x <desde> <hasta> <dims> [filtro JSON]`, `gsc.py sitemaps`, `urlinspect.py <urls>`, `submit.py`, `audit.py [urls para contar links entrantes]`), corridos con `uv run -q --with google-api-python-client --with google-auth python -I`.

### Métricas generales (GSC, datos hasta 2026-11-29; el 11-28 y el 11-29 son preliminares)

| Ventana | Clics | Impresiones | CTR | Posición |
|---|---|---|---|---|
| Últimos 28 d (11-02 → 11-29) | 2 | 478 | 0,4 % | 13,8 |
| 28 d anteriores (10-05 → 11-01) | 7 | 167 | 4,2 % | 6,9 |
| Últimos 7 d (11-23 → 11-29) | 0 | 149 | 0 % | 21,1 |
| 7 d anteriores (11-16 → 11-22) | 2 | 118 | 1,7 % | 12,9 |

- **28 d: 478 impresiones, récord (419 en la corrida 40), 2,9 veces los 28 d anteriores.** La semana **sube un 26 %** (149 contra 118) y corta la racha de dos semanas a la baja. Del 11-26 al 11-28 hubo los tres mejores días del período (27, 32 y 24).
- **La posición empeora (12,9 → 21,1) por las mismas queries lejanas, ahora con más peso:** mobile 68 imp en pos 28,1 contra desktop 77 en 15,9. Corrección EN 19 imp en pos 40,6 ("auto-marked quizzes" 6 en pos 77), migración EN 5 en pos 52, cobros EN 3 en pos 64, comparativo tutor/búsqueda EN 3 en pos 68, "ai tuition management" 4 en pos 56. Casi todo anonimizado. Ninguna página perdió posición en sus queries propias.
- Clics: 0 en la semana. Los 2 de 28 d siguen siendo "luapuntes" (11-16) y protección EN (11-21).
- Países (7 d): USA 30 (pos 15,2), Argentina 15 (14,5), Reino Unido 12 (41,2), España 12 (19,3), México 10 (5,2), Colombia 8.

### Revisión: query de universidad (nota de costo EN)

- **Volvió a pos 1.** Por día: 5 (11-25), 6 (11-26), **1 (11-27, 3 imp), 2 (11-28), 1 (11-29)**. Fueron dos días en pos 5–6 y no se sostuvo. Se cierra sin cambios y sin leer la nota de ibl.ai; sigue el criterio del #44 (reabrir solo si cae de pos 5 de forma sostenida). En la semana: 13 imp en pos 3,5.
- La nota EN tiene días en pos 41 (11-23 y 11-28) por "ai tuition management". El resto de los días está entre pos 3 y 5,4.

### Revisión #48 (migración por etapas, 11-16)

- **ES: Google todavía no la releyó.** Último rastreo 11-13, el sitemap con `lastmod` 11-16 se bajó el 11-27 y no alcanzó. No se puede evaluar. Impresiones parejas: 10 en pos 7,6 del 11-17 al 11-29 (0,77 por día) contra 19 en pos 7,4 en los 30 días previos (0,63 por día).
- **EN: releída el 11-26.** Del 11-17 al 11-29: 8 imp en pos 45,1 contra 15 en pos 13,6 antes. La caída de posición es de impresiones anonimizadas lejanas en mobile del 11-26 al 11-28 (las mismas de corrección EN y cobros EN) y de "migrate from engrade pro" (pos 47). No hay query propia que haya bajado. Con 3 días desde la relectura no hay base para decidir.
- **Decisión: no se toca. Nueva revisión el 12-14.** La hipótesis (subir de pos 7 a 3–5) todavía no se puede probar ni descartar.

### ¿A cobros ES y migración ES les faltan links internos? (descartado)

- Cobros ES lleva 41 días sin rastreo de Googlebot y migración ES 17. Se contaron los links en el contenido (sin header, nav ni footer) de las 48 URLs del sitemap: **cobros ES recibe 7, igual que cobros EN; migración ES 6, igual que la EN; protección 7 y 7.** El enlazado es simétrico y la guía de migración ya enlaza a cobros ES. Que Googlebot relea las EN y no las ES no es por links internos. Se descarta el link contextual desde "Migrar por etapas" que estaba pendiente desde la corrida 36.
- Cobros ES sí la leen los bots de IA: GPTBot (11-25), OAI-SearchBot (11-29) y ClaudeBot (11-29).

### Indexación (URL Inspection por la API)
- Nota de costo EN rastreada el 11-29. Cobros EN 11-28. Hub EN y migración EN 11-26. Home 11-25. Lu Apuntes 11-24, Apoyo Escolar RV 11-23. Corrección ES 11-20, EN 11-19. Hub ES 11-18. Evals ES 11-15. Migración ES 11-13. Protección EN 11-13. **Cobros ES 10-20.** Todas "Submitted and indexed" con el canonical de Google igual al propio.
- Sitemap: 48 URLs, 0 errores, 0 advertencias, último download 11-27 21:29.

### Crawlers (`bun run crawlers 7`, 11-23 → 11-30)
- `cf auth whoami` sin errores.
- **ClaudeBot: 55 pedidos sobre 48 rutas, todos el 11-29.** Es el primer rastreo real de ClaudeBot desde que se mide (todas las corridas anteriores daban 0 o pedidos sueltos). Pasó por el hub, las guías ES y EN, cobros ES, casos, blog y soluciones.
- **PerplexityBot: la nota de costo EN el 11-29 (2 pedidos).** Primer pedido de Perplexity.
- **OAI-SearchBot: amplía su ciclo a 8 páginas.** Además de protección EN (7, hoy): home y `/blog/` (11-28), caso SIED, `/casos/`, `/privacidad/` y cobros ES (11-29).
- **ChatGPT-User: el hub ES 2 veces, el caso Dr. La Rosa y el caso Apoyo Escolar RV, todo el 11-27.** Es la misma sesión de la corrida 40 (hub), que después abrió dos casos. Claude-User: la home el 11-27 (ya registrada). Se cumplió la condición de la corrida 40 (se repite sobre el hub y los casos): ver el cambio #52.
- GPTBot: sesión nueva el 11-28 con 9 páginas: migración ES, las 4 soluciones de EdTech y las notas de costo, RAG y comparativo tutor/búsqueda (ES).
- bingbot 91 pedidos sobre 34 rutas: migración EN 4 (11-27), `/en/blog/`, notas EN, protección EN, migración ES (11-28). Googlebot 147 sobre 51: nota de costo EN 3 (11-29), `/blog/`, `/en/blog/` y `/soluciones/` 4, y sigue con los 301 de páginas retiradas.
- Claude-SearchBot, Perplexity-User y DuckAssistBot: 0.

### Auditoría técnica (crawl de producción)
- 48/48 URLs del sitemap con 200, canonical self, un H1, sin `noindex` y con JSON-LD que parsea. robots.txt, llms.txt y la clave de IndexNow en 200.
- **Hallazgo en los casos:** el hub ES responde en las primeras líneas qué hacemos y para quién ("La respuesta corta…"). Las páginas de caso no: abren con una frase del cliente ("Una academia digital que convierte…") y en ningún lugar del texto dicen que la plataforma la hizo Vantalogics (solo "Construimos…" en primera persona y el `creator` del JSON-LD). El dato más citable de cada caso (`highlight`: migración desde Tiendup y WooCommerce, el 99,4 % de 5.563 respuestas corregibles sin IA, cobro por transferencia con cuenta virtual por orden) solo aparecía en el índice `/casos/` y en llms.txt, no en la página del caso.

### GEO / SERP
- Web search (US) de "empresa de desarrollo de plataformas educativas a medida para academias online casos": DataArt, Innowise, Cleveroad, Workana, Fiverr y tesis. La respuesta generada cierra con "la mayoría son páginas comerciales y no casos verificados" y recomienda "pedir referencias de clientes concretos". Las páginas de caso con autoría explícita y datos del producto en vivo son justo esa referencia. No aparecemos (el bloqueo de Bing de siempre).

### Cambios

| # | URL | Qué cambió | Por qué (dato) | Hipótesis | Métrica a mirar | Revisión |
|---|---|---|---|---|---|---|
| 52 | `/casos/*` y `/en/cases/*` (8 URLs; plantilla `CaseStudyPage.astro`, strings `cases.detail.lead` en es/en/ar, estilo `.case-lead`) | **Párrafo de entrada debajo del H1**: en negrita "Vantalogics diseñó y desarrolló la plataforma de {cliente}, que hoy tiene {N} estudiantes." / "Vantalogics designed and built the {client} platform, which has {N} students today.", seguido del `highlight` que ya existía en `src/data/cases.ts`. El mismo texto entra como `abstract` del CreativeWork. `updated` de los 4 casos → 2026-11-30 (dateModified y lastmod; arrastra el lastmod de `/casos/` y `/en/cases/`). **Sin datos nuevos**: el número de estudiantes y el highlight ya estaban publicados en el sitio. Title, meta y H1 sin cambios. | ChatGPT-User abrió el hub ES 2 veces y los casos Dr. La Rosa y Apoyo Escolar RV el 11-27; OAI-SearchBot sumó SIED y `/casos/` el 11-29; ClaudeBot leyó los 8 casos el 11-29. Son páginas que los asistentes usan para verificar quién construye qué, y no decían en el texto quién hizo la plataforma. La respuesta generada para la búsqueda de proveedores pide justamente casos verificados. En GSC los casos tienen impresiones de marca de cliente ("plataforma sied", "sied salud", "venta de apuntes universitarios" en pos 9–10) sin clics. | Que cuando un asistente abra un caso, la primera oración atribuya la plataforma a Vantalogics con el alcance y el dato clave, y que eso aparezca en respuestas que nombren a la empresa junto a sus clientes. En Google, snippets más informativos en las búsquedas de marca de cliente. No se espera un cambio grande de impresiones. | Rastreo de los 8 casos (Googlebot y bots de IA) con la versión nueva; impresiones, CTR y posición de los casos (28 d); pedidos de ChatGPT-User/Claude-User a casos; si una búsqueda de "plataforma de Academia SIED" o "quién desarrolló Lu Apuntes" en un asistente nombra a Vantalogics. | 2026-12-14 |

### Envíos
- Deploy por push a `main` (run 46415395219, ok). IndexNow desde CI: `200 for 10 URLs` (los 8 casos y los 2 índices).
- Sitemap reenviado a GSC por la API.
- En producción: los 8 casos muestran el párrafo nuevo y el crawl sigue con 48/48 sin problemas.
- `request_indexing` sigue sin Chrome. Si el dueño puede pedirlo a mano: cobros ES (41 días) y migración ES (17 días, con el #48 sin leer).

### Pendientes / hipótesis para próximas corridas
- **12-01**: casos y cobros (#49). Ojo: el #52 tocó los mismos casos hoy; la métrica del #49 era si Googlebot llega a cobros ES después de releer los casos, y eso no cambia. **12-02**: FAQ de equivalencias en corrección (#50); corrección ES, ver si vuelve a pos 4–9 estable. **12-04**: evals ES. **12-10**: SERP real del hub (AR, profundidad 30). **12-14**: #48 (migración, sobre todo si la ES se releyó) y #52 (casos).
- Ver si ClaudeBot vuelve (¿ciclo o rastreo único?) y si PerplexityBot suma páginas además de la nota de costo EN.
- Umbrales vigentes: "download protection for courses" 10 imp (hoy 3 en 7 d, pos 15,7); "venta de apuntes"/"vender apuntes digitales" 10 imp. No se persiguen "ai tuition management", "migrate from engrade pro", "auto-marked quizzes" ni "homework".
- **Cada corrida:** `cf auth whoami` y después `bun run crawlers 7`. GSC por la API directa con los scripts de `/tmp/seo41/` (regenerarlos si se borró `/tmp`; nunca llamar a un script `inspect.py`).
- **Para el dueño, en orden de impacto:** (1) links desde los sitios de los clientes hacia el caso o el hub; (2) Bing Webmaster Tools; (3) Chrome con CDP para `request_indexing` o pedido manual de cobros ES y migración ES; (4) `sameAs` con perfiles reales y autor con nombre; (5) el commit `6ce459f` con atribución y los montos de comisión de Hotmart en el pilar.
- No tocar: casos (#52, 12-14), notas de corrección ES/EN (12-02), evals ES/EN (12-04), migración ES/EN (12-14), cobros (12-01), nota de costo ES/EN (consolidada, criterio del #44), protección, redirecciones e índice de soluciones (consolidados), páginas de servicio de evaluación (cerradas).

### Evolución desde el inicio del log

| Corrida | Ventana 28 d | Clics | Impresiones | Posición |
|---|---|---|---|---|
| 1 (10-05) | 09-07 → 10-05 | 4 | ~85 | ~7 (90 d: 29,5) |
| 2 (10-06) | 09-08 → 10-05 | 4 | 77 | 15,1 |
| 6 (10-12) | 09-14 → 10-11 | 5 | 89 | 12,3 |
| 11 (10-19) | 09-21 → 10-18 | 6 | 103 | 8,6 |
| 13 (10-21) | 09-23 → 10-20 | 8 | 107 | 8,8 |
| 16 (10-26) | 09-28 → 10-25 | 6 | 119 | 9,3 |
| 20 (10-30) | 10-02 → 10-29 | 7 | 158 | 7,9 |
| 22 (11-03) | 10-06 → 11-02 | 7 | 182 | ~7,0 |
| 24 (11-05) | 10-08 → 11-04 | 6 | 214 | 8,8 (6,9 sin el 11-04) |
| 26 (11-09) | 10-12 → 11-08 | 5 | 248 | 8,4 (6,8 sin el 11-04) |
| 28 (11-11) | 10-14 → 11-10 | 4 | 272 | 8,4 (7,0 sin el 11-04) |
| 30 (11-13) | 10-16 → 11-12 | 4 | 295 | 8,5 (7,2 sin el 11-04) |
| 31 (11-16) | 10-19 → 11-15 | 3 | 328 | 8,3 (7,1 sin el 11-04) |
| 32 (11-17) | 10-20 → 11-16 | 3 | 346 | 8,6 (7,5 sin el 11-04) |
| 33 (11-18) | 10-21 → 11-17 | 2 | 362 | 8,8 (7,7 sin el 11-04) |
| 34 (11-19) | 10-22 → 11-18 | 2 | 370 | 8,7 (7,7 sin el 11-04) |
| 35 (11-20) | 10-23 → 11-19 | 2 | 380 | 9,2 (8,3 sin el 11-04) |
| 36 (11-23) | 10-26 → 11-22 | 3 | 398 | 9,6 |
| 37 (11-24) | 10-27 → 11-23 | 2 | 408 | 10,3 |
| 38 (11-25) | 10-28 → 11-24 | 2 | 409 | 10,6 |
| 39 (11-26) | 10-29 → 11-25 | 2 | 412 | 10,7 |
| 40 (11-27) | 10-30 → 11-26 | 2 | 419 | 11,9 |
| 41 (11-30) | 11-02 → 11-29 | 2 | 478 | 13,8 |

---

## 2026-12-01 — Corrida 42

GSC salió entero de la API directa con los scripts de `/tmp/seo41/` (seguían ahí).

### Métricas generales (GSC, datos hasta 2026-11-30; el 11-29 y el 11-30 son preliminares)

| Ventana | Clics | Impresiones | CTR | Posición |
|---|---|---|---|---|
| Últimos 28 d (11-03 → 11-30) | 2 | 480 | 0,4 % | 14,2 |
| 28 d anteriores (10-06 → 11-02) | 7 | 183 | 3,8 % | 6,9 |
| Últimos 7 d (11-24 → 11-30) | 0 | 153 | 0 % | 20,1 |
| 7 d anteriores (11-17 → 11-23) | 1 | 110 | 0,9 % | 15,0 |

- **28 d: 480 impresiones, récord (478 ayer), 2,6 veces los 28 d anteriores.** La semana sube un 39 % (153 contra 110). Del 11-26 al 11-30 todos los días tienen entre 19 y 32 impresiones; antes del 11-26 ninguno pasaba de 24.
- La posición sigue empeorando por lo mismo: mobile 72 imp en pos 28,4 contra desktop 78 en 13,0. Corrección EN 22 imp en pos 42,9 ("auto-marked quizzes" 6 en pos 77,7), migración EN 6 en 44,5, cobros EN 3 en 63,7, comparativo tutor/búsqueda EN 3 en 68. Ninguna página perdió posición en sus queries propias.
- Clics: 0 en la semana. Los 2 de 28 d son "luapuntes" (11-16) y protección EN (11-21).
- Query de universidad (nota de costo EN): 13 imp en la semana en pos 2,1; 55 en 28 d en pos 2,2, todas sin clic. Es el patrón de AI Overview ya registrado; title, meta y sección se cambiaron en el #44 y la nota sigue consolidada.
- Pregunta de motores de corrección de matemáticas → corrección EN: 8 imp en 28 d en pos 2,8 (pos 1 el 11-30).
- Marca de clientes: "luapuntes" 21 imp en pos 12,9 (era pos 7 a principios de noviembre, ahora 13–27), "apoyo escolar rv" 9 en pos 8,9, "plataforma sied" 5 en pos 10. Lo que mueve la posición en esas búsquedas son los resultados del propio cliente y sus redes; no es una señal sobre nuestra página.
- Países (7 d): USA 25 (pos 7,8), México 14 (5,6), Argentina 14 (14,9), Reino Unido 12 (42), España 11 (19,1).

### Revisión #49 (cobros enlazada desde los casos, 11-17)

- **No funcionó para lo que buscaba.** Googlebot releyó los casos que llevan el link (Apoyo Escolar RV el 11-23 y 11-26, Lu Apuntes el 11-24) y aun así no pidió cobros ES: último rastreo 10-20 (42 días), 1 URL de referencia en URL Inspection. Cobros ES tiene **0 impresiones en 28 d** y ninguna query visible desde septiembre. Cobros EN: rastreada el 11-28, 3 imp en pos 63,7.
- Los bots de IA sí la leen: GPTBot (11-25), OAI-SearchBot y ClaudeBot (11-29). ChatGPT-User no la abrió.
- **Decisión: se mantiene el link** (es el bloque de guías del caso, útil para quien llega al caso y para los asistentes), pero se descarta el enlazado interno como palanca de rastreo. Ya van tres pruebas que lo descartan: link desde el hub (#5 en protección funcionó, cobros no), simetría de links contados en la corrida 41 y este #49.
- Patrón que se confirma: **Googlebot no relee las guías ES de plataformas aunque cambie el `lastmod`**. Migración ES tiene `lastmod` 11-16, el sitemap se bajó el 11-27 y el 11-30, y sigue con el rastreo del 11-13. En cambio sí recorre `/blog/`, `/soluciones/`, evals ES, costo ES y RAG ES. Lo único que queda es el pedido manual de indexación (sin Chrome desde el 11-06) o links externos.

### SERP del tema cobros (web search US)
- "cómo cobrar cursos online con Mercado Pago y dar acceso automático al alumno": solo documentación de Mercado Pago (suscripciones y planes) y ayuda de Tiendanube. Ninguna fuente explica cómo habilitar el acceso al curso después del pago; la respuesta generada lo dice explícitamente.
- "webhook Mercado Pago no llega pago aprobado conciliación notificaciones duplicadas": solo la documentación oficial de notificaciones. La respuesta generada dice que no encontró nada sobre duplicados ni conciliación.
- La guía de cobros responde justo eso con datos (16 de 205 pagos sin acreditar, devolución automática de pagos dobles, conciliación cada 10 minutos). El hueco existe; el problema es que Google no la muestra, no el contenido. Google lee "cobrar cursos con Mercado Pago" como suscripciones; la guía no las trata porque ninguno de los dos clientes usa suscripciones de Mercado Pago (`grep preapproval` en los dos repos: nada). No se agrega una sección sin evidencia propia.

### Indexación (URL Inspection por la API)
- Todas "Submitted and indexed" con canonical igual al propio: home 11-25, hub ES 11-18, cobros EN 11-28, casos Lu Apuntes 11-24, Apoyo Escolar RV 11-23, SIED ES 11-13, Dr. La Rosa 11-15, Lu Apuntes EN y SIED EN 11-25, corrección ES 11-20 y EN 11-19, evals ES 11-15, migración ES 11-13, **cobros ES 10-20**.
- Los casos todavía no se releyeron después del #52 (deploy de ayer). Normal a un día.
- Sitemap: 48 URLs, 0 errores, 0 advertencias, último download 11-30 12:07 (el reenvío de ayer).

### Crawlers (`bun run crawlers 7`, 11-24 → 12-01)
- `cf auth whoami` sin errores.
- ClaudeBot: el mismo rastreo del 11-29 (55 pedidos, 48 rutas), nada después. Todavía no se sabe si es un ciclo.
- PerplexityBot: la nota de costo EN otra vez el 11-30 (2 pedidos). Sigue siendo la única página que pide.
- OAI-SearchBot: protección EN 7 veces (hoy), `/blog/` hoy, más la tanda del 11-28/29 (home, SIED, `/casos/`, privacidad, cobros ES). Pidió también una URL vieja de blog que responde 301.
- ChatGPT-User y Claude-User: nada nuevo desde el 11-27.
- GPTBot: 15 páginas en dos sesiones (11-25 y 11-28), ya registradas.
- bingbot 77 pedidos sobre 27 rutas, muchos a `/ar/*` (noindex, 200, como está previsto). Googlebot 139 sobre 48; no pidió cobros ES ni migración ES. Los "301" de `/blog` y `/` son las variantes sin barra o sin https (verificado con curl: `/blog` → `/blog/`, `http://` y `www` → `https://vantalogics.com/`).

### Auditoría técnica (crawl de producción)
- 48/48 URLs del sitemap con 200, canonical self, un H1, sin `noindex` y con JSON-LD que parsea. robots.txt, llms.txt y la clave de IndexNow en 200.

### Cambios
- **Ninguno en el sitio.** El #49 se evaluó y se mantiene sin cambios (ver arriba). Las demás páginas con señal están en ventana: corrección (#50) mañana, evals el 12-04, migración (#48) y casos (#52) el 12-14. Ningún umbral se alcanzó: "download protection for courses" 8 imp en 28 d (umbral 10), "venta de apuntes"/"vender apuntes digitales" 6 (umbral 10). Reescribir cobros ES para perseguir suscripciones sería contenido sin evidencia, y el problema medido es de rastreo y demanda, no de respuesta.

### Envíos
- Sin deploy de contenido: no hay `lastmod` nuevos, así que no se reenvía el sitemap ni se manda IndexNow.
- `request_indexing` sigue sin Chrome. **Si el dueño puede pedirlo a mano en GSC: cobros ES (42 días) y migración ES (18 días, con el #48 sin leer).** Es la única palanca que queda para esas dos.

### Pendientes / hipótesis para próximas corridas
- **12-02**: FAQ de equivalencias en corrección (#50); corrección ES, ver si vuelve a pos 4–9 estable; corrección EN, queries con "marking" y "equivalent". **12-04**: evals ES ("tutorial de evaluación de agente" 9 imp en pos 25,3 en 28 d). **12-10**: SERP real del hub (AR, profundidad 30). **12-14**: #48 (migración) y #52 (casos).
- Ver si ClaudeBot vuelve y si PerplexityBot suma páginas además de la nota de costo EN.
- Umbrales vigentes: "download protection for courses" 10 imp (hoy 8); "venta de apuntes"/"vender apuntes digitales" 10 (hoy 6). No se persiguen "ai tuition management", "migrate from engrade pro", "auto-marked quizzes" ni "homework".
- **Cada corrida:** `cf auth whoami` y después `bun run crawlers 7`. GSC por la API directa con los scripts de `/tmp/seo41/` (regenerarlos si se borró `/tmp`; nunca llamar a un script `inspect.py`).
- **Para el dueño, en orden de impacto:** (1) links desde los sitios de los clientes hacia el caso o el hub; (2) Bing Webmaster Tools; (3) pedido manual de indexación de cobros ES y migración ES (o Chrome con CDP para `request_indexing`); (4) `sameAs` con perfiles reales y autor con nombre; (5) el commit `6ce459f` con atribución y los montos de comisión de Hotmart en el pilar.
- No tocar: casos (#52, 12-14), notas de corrección ES/EN (12-02), evals ES/EN (12-04), migración ES/EN (12-14), cobros (enlazado descartado como palanca; contenido sin cambios hasta que Google la relea), nota de costo ES/EN (consolidada, criterio del #44), protección, redirecciones e índice de soluciones (consolidados), páginas de servicio de evaluación (cerradas).

### Evolución desde el inicio del log

| Corrida | Ventana 28 d | Clics | Impresiones | Posición |
|---|---|---|---|---|
| 1 (10-05) | 09-07 → 10-05 | 4 | ~85 | ~7 (90 d: 29,5) |
| 2 (10-06) | 09-08 → 10-05 | 4 | 77 | 15,1 |
| 6 (10-12) | 09-14 → 10-11 | 5 | 89 | 12,3 |
| 11 (10-19) | 09-21 → 10-18 | 6 | 103 | 8,6 |
| 13 (10-21) | 09-23 → 10-20 | 8 | 107 | 8,8 |
| 16 (10-26) | 09-28 → 10-25 | 6 | 119 | 9,3 |
| 20 (10-30) | 10-02 → 10-29 | 7 | 158 | 7,9 |
| 22 (11-03) | 10-06 → 11-02 | 7 | 182 | ~7,0 |
| 24 (11-05) | 10-08 → 11-04 | 6 | 214 | 8,8 (6,9 sin el 11-04) |
| 26 (11-09) | 10-12 → 11-08 | 5 | 248 | 8,4 (6,8 sin el 11-04) |
| 28 (11-11) | 10-14 → 11-10 | 4 | 272 | 8,4 (7,0 sin el 11-04) |
| 30 (11-13) | 10-16 → 11-12 | 4 | 295 | 8,5 (7,2 sin el 11-04) |
| 31 (11-16) | 10-19 → 11-15 | 3 | 328 | 8,3 (7,1 sin el 11-04) |
| 32 (11-17) | 10-20 → 11-16 | 3 | 346 | 8,6 (7,5 sin el 11-04) |
| 33 (11-18) | 10-21 → 11-17 | 2 | 362 | 8,8 (7,7 sin el 11-04) |
| 34 (11-19) | 10-22 → 11-18 | 2 | 370 | 8,7 (7,7 sin el 11-04) |
| 35 (11-20) | 10-23 → 11-19 | 2 | 380 | 9,2 (8,3 sin el 11-04) |
| 36 (11-23) | 10-26 → 11-22 | 3 | 398 | 9,6 |
| 37 (11-24) | 10-27 → 11-23 | 2 | 408 | 10,3 |
| 38 (11-25) | 10-28 → 11-24 | 2 | 409 | 10,6 |
| 39 (11-26) | 10-29 → 11-25 | 2 | 412 | 10,7 |
| 40 (11-27) | 10-30 → 11-26 | 2 | 419 | 11,9 |
| 41 (11-30) | 11-02 → 11-29 | 2 | 478 | 13,8 |
| 42 (12-01) | 11-03 → 11-30 | 2 | 480 | 14,2 |

---

## 2026-12-02 — Corrida 43

GSC salió entero de la API directa con los scripts de `/tmp/seo41/` (seguían ahí).

### Métricas generales (GSC, datos hasta 2026-12-01; el 11-30 y el 12-01 son preliminares)

| Ventana | Clics | Impresiones | CTR | Posición |
|---|---|---|---|---|
| Últimos 28 d (11-04 → 12-01) | 2 | 489 | 0,4 % | 14,0 |
| 28 d anteriores (10-07 → 11-03) | 6 | 195 | 3,1 % | 6,8 |
| Últimos 7 d (11-25 → 12-01) | 0 | 159 | 0 % | 18,9 |
| 7 d anteriores (11-18 → 11-24) | 1 | 104 | 1,0 % | 15,6 |

- **28 d: 489 impresiones, récord otra vez (480 ayer), 2,5 veces los 28 d anteriores.** La semana sube un 53 % (159 contra 104). El 12-01 (preliminar) tiene 22 imp en pos 5,9, el mejor día de posición desde el 11-20.
- La posición de la semana mejora un poco (20,1 ayer → 18,9), pero la brecha sigue siendo la misma: desktop 81 imp en pos 11,6 contra mobile 75 en pos 27,3. Reino Unido 8 imp en pos 51 ("auto-marked quizzes" en pos 78).
- Clics: 0 en la semana. Los 2 de 28 d siguen siendo "luapuntes" (11-16) y protección EN (11-21).
- Query de universidad (nota de costo EN): 14 imp en la semana en pos 2,0, sin clic. La nota EN suma 129 imp en 28 d (pos 7,6). Sigue consolidada (criterio del #44).
- Otras queries visibles de la semana: "tutorial de evaluación de agente" 4 imp en pos 21,5 (evals ES, revisión 12-04), "download protection for courses" 2 en pos 16 (umbral 10 en 28 d, no alcanzado), marcas de clientes en pos 8–27.
- Países (7 d): USA 27 (pos 7,9), México 16 (6,0), Argentina 15 (13,9), España 14 (15,5), Reino Unido 8 (51), India 7 (16,7).

### Revisión #50 (FAQ de equivalencias en corrección, 11-18)

- Google releyó las dos notas: EN el 11-19 (y otra vez el 11-25 y hoy), ES el 11-20.
- **EN:** la query conversacional ("are automatic maths scoring engines accurate with equivalent answers and unusual formats?") tuvo 3 imp en pos 1–5 antes de la relectura y 5 en pos 1–7 después (pos media 3). Sigue con el patrón de AI Overview: aparece arriba y no tiene clics. Las impresiones de la nota subieron de 1,6 a 3 por día, pero casi todas son "auto-marked quizzes" desde desktop del Reino Unido en pos 70–78. No apareció ninguna query con "marking" ni "equivalent" aparte de esa.
- **ES:** 4 imp en 11 días después de la relectura (0,36 por día, pos 7–30) contra 34 en 26 días entre el 10-22 y el 11-16 (1,3 por día, pos 4–11). **La caída empezó el 11-06, antes del #50** (del 11-06 al 11-20: 0,53 por día). No hay ninguna query visible de la ES en 90 días, así que no se puede saber qué búsqueda perdió.
- Web search (US) de la query conversacional EN: Learnosity, arXiv (MARIO Eval, m-rater) y ACL. La respuesta generada vuelve a decir que las afirmaciones "no tienen benchmarks independientes para uso real en clase". Web search ES de "corrección automática de cuestionarios con IA es confiable": Catedu, UCM y TFGs de la UPM; la respuesta dice que "no devolvió métricas de precisión concretas". La nota trae justo eso (115 correcciones manuales, 43 % de veredictos inconsistentes). No aparecemos en ninguna de las dos por el bloqueo de Bing de siempre. El hueco está en el índice, no en el contenido.
- **ChatGPT-User abrió corrección ES y el caso Apoyo Escolar RV el 12-01.** Es la primera vez que un asistente abre la nota de corrección para un usuario. Abrió el caso en la misma sesión, así que siguió el link al caso del que salen los datos.
- **Decisión: el #50 queda neutral y se mantiene.** La FAQ no movió ninguna métrica, pero tampoco hizo daño: la query de equivalencias sigue arriba y la caída de la ES ya venía de antes. No se reescribe la primera línea de la ES: Google la releyó hace 12 días, un asistente la acaba de usar y no hay queries para justificar un cambio. Se vuelve a mirar la ES el 12-16, con 28 días completos después de la relectura.

### Indexación (URL Inspection por la API)
- Todas "Submitted and indexed" con canonical igual al propio: home 11-25, hub ES 11-18, Lu Apuntes 11-24, Apoyo Escolar RV 11-23, **SIED ES hoy (primera relectura de un caso después del #52)**, Dr. La Rosa 11-15, Lu Apuntes EN 11-25, corrección ES 11-20, corrección EN 11-25, evals ES 11-15, migración ES 11-13, **cobros ES 10-20 (43 días)**.
- Sitemap: 48 URLs, 0 errores, 0 advertencias, último download 11-30 12:07.

### Crawlers (`bun run crawlers 7` y `bun run crawlers 2`)
- `cf auth whoami` sin errores. La consulta de 7 días salió muestreada (múltiplos de 10). Los conteos exactos de abajo son de la de 2 días (11-30 → 12-02).
- **PerplexityBot suma páginas: el hub ES (12-01) y evals EN (12-02)**, además de la nota de costo EN (otra vez hoy). Hasta ahora solo pedía la nota de costo EN.
- **DuckAssistBot: primer pedido, protección ES (12-02).** DuckDuckGo usa el índice de Bing.
- ChatGPT-User: corrección ES y caso Apoyo Escolar RV (12-01), ver arriba.
- OAI-SearchBot: protección EN (2 hoy), `/blog/` y una URL vieja de blog con 301 (12-01).
- ClaudeBot: nada después del rastreo del 11-29. Todavía no se sabe si es un ciclo.
- bingbot: 15 pedidos en 7 rutas (casos, tutor EN, Lu Apuntes EN, `/ar/*`). Googlebot: 24 pedidos; leyó la home, la nota de costo ES y EN, el caso SIED y corrección EN. No pidió cobros ES ni migración ES.

### Auditoría técnica (crawl de producción)
- 48/48 URLs del sitemap con 200, canonical self, un H1, sin `noindex` y con JSON-LD que parsea. robots.txt, llms.txt y la clave de IndexNow en 200.

### Cambios
- **Ninguno en el sitio.** Se evaluó el #50 (neutral, se mantiene). Lo demás está en ventana: evals el 12-04, migración (#48) y casos (#52) el 12-14. Ningún umbral se alcanzó: "download protection for courses" está por debajo de 10 imp en 28 d, igual que "venta de apuntes"/"vender apuntes digitales". Las dos SERP de hoy confirman que el contenido ya responde lo que las respuestas generadas dicen que falta. Lo que frena es la indexación en Bing y la falta de links externos, y eso no se arregla editando las páginas.

### Envíos
- Sin deploy de contenido: no hay `lastmod` nuevos, así que no se reenvía el sitemap ni se manda IndexNow.
- `request_indexing` sigue sin Chrome. **Si el dueño puede pedirlo a mano en GSC: cobros ES (43 días) y migración ES (19 días, con el #48 sin leer).**

### Pendientes / hipótesis para próximas corridas
- **12-04**: evals ES ("tutorial de evaluación de agente" 4 imp en la semana en pos 21,5). **12-10**: SERP real del hub (AR, profundidad 30). **12-14**: #48 (migración) y #52 (casos; SIED ES ya se releyó hoy). **12-16**: corrección ES con 28 d después de la relectura del 11-20.
- Ver si PerplexityBot sigue sumando páginas, si DuckAssistBot vuelve, si ChatGPT-User repite sobre corrección o los casos y si ClaudeBot vuelve.
- Umbrales vigentes: "download protection for courses" 10 imp; "venta de apuntes"/"vender apuntes digitales" 10. No se persiguen "ai tuition management", "migrate from engrade pro", "auto-marked quizzes" ni "homework".
- **Cada corrida:** `cf auth whoami` y después `bun run crawlers 7` (si sale muestreado, repetir con 2 días). GSC por la API directa con los scripts de `/tmp/seo41/` (regenerarlos si se borró `/tmp`; nunca llamar a un script `inspect.py`).
- **Para el dueño, en orden de impacto:** (1) links desde los sitios de los clientes hacia el caso o el hub; (2) Bing Webmaster Tools; (3) pedido manual de indexación de cobros ES y migración ES (o Chrome con CDP para `request_indexing`); (4) `sameAs` con perfiles reales y autor con nombre; (5) el commit `6ce459f` con atribución y los montos de comisión de Hotmart en el pilar.
- No tocar: casos (#52, 12-14), notas de corrección ES/EN (#50 cerrado; ES se mira el 12-16), evals ES/EN (12-04), migración ES/EN (12-14), cobros (contenido sin cambios hasta que Google la relea), nota de costo ES/EN (consolidada, criterio del #44), protección, redirecciones e índice de soluciones (consolidados), páginas de servicio de evaluación (cerradas).

### Evolución desde el inicio del log

| Corrida | Ventana 28 d | Clics | Impresiones | Posición |
|---|---|---|---|---|
| 1 (10-05) | 09-07 → 10-05 | 4 | ~85 | ~7 (90 d: 29,5) |
| 2 (10-06) | 09-08 → 10-05 | 4 | 77 | 15,1 |
| 6 (10-12) | 09-14 → 10-11 | 5 | 89 | 12,3 |
| 11 (10-19) | 09-21 → 10-18 | 6 | 103 | 8,6 |
| 13 (10-21) | 09-23 → 10-20 | 8 | 107 | 8,8 |
| 16 (10-26) | 09-28 → 10-25 | 6 | 119 | 9,3 |
| 20 (10-30) | 10-02 → 10-29 | 7 | 158 | 7,9 |
| 22 (11-03) | 10-06 → 11-02 | 7 | 182 | ~7,0 |
| 24 (11-05) | 10-08 → 11-04 | 6 | 214 | 8,8 (6,9 sin el 11-04) |
| 26 (11-09) | 10-12 → 11-08 | 5 | 248 | 8,4 (6,8 sin el 11-04) |
| 28 (11-11) | 10-14 → 11-10 | 4 | 272 | 8,4 (7,0 sin el 11-04) |
| 30 (11-13) | 10-16 → 11-12 | 4 | 295 | 8,5 (7,2 sin el 11-04) |
| 31 (11-16) | 10-19 → 11-15 | 3 | 328 | 8,3 (7,1 sin el 11-04) |
| 32 (11-17) | 10-20 → 11-16 | 3 | 346 | 8,6 (7,5 sin el 11-04) |
| 33 (11-18) | 10-21 → 11-17 | 2 | 362 | 8,8 (7,7 sin el 11-04) |
| 34 (11-19) | 10-22 → 11-18 | 2 | 370 | 8,7 (7,7 sin el 11-04) |
| 35 (11-20) | 10-23 → 11-19 | 2 | 380 | 9,2 (8,3 sin el 11-04) |
| 36 (11-23) | 10-26 → 11-22 | 3 | 398 | 9,6 |
| 37 (11-24) | 10-27 → 11-23 | 2 | 408 | 10,3 |
| 38 (11-25) | 10-28 → 11-24 | 2 | 409 | 10,6 |
| 39 (11-26) | 10-29 → 11-25 | 2 | 412 | 10,7 |
| 40 (11-27) | 10-30 → 11-26 | 2 | 419 | 11,9 |
| 41 (11-30) | 11-02 → 11-29 | 2 | 478 | 13,8 |
| 42 (12-01) | 11-03 → 11-30 | 2 | 480 | 14,2 |
| 43 (12-02) | 11-04 → 12-01 | 2 | 489 | 14,0 |

---

## 2026-12-03 — Corrida 44

GSC salió entero de la API directa con los scripts de `/tmp/seo41/` (seguían ahí).

### Métricas generales (GSC, datos hasta 2026-12-02; el 12-01 y el 12-02 son preliminares)

| Ventana | Clics | Impresiones | CTR | Posición |
|---|---|---|---|---|
| Últimos 28 d (11-05 → 12-02) | 3 | 490 | 0,6 % | 13,9 |
| 28 d anteriores (10-08 → 11-04) | 6 | 215 | 2,8 % | 8,8 |
| Últimos 7 d (11-26 → 12-02) | 1 | 170 | 0,6 % | 20,0 |
| 7 d anteriores (11-19 → 11-25) | 1 | 101 | 1,0 % | 15,3 |

- **28 d: 490 impresiones, récord (489 ayer), 2,3 veces los 28 d anteriores.** La semana sube un 68 % (170 contra 101). Desde el 11-26 todos los días tienen entre 20 y 32 impresiones.
- **Clic nuevo el 12-02: nota de costo EN (tutor por alumno), desde Italia, pos ~1.** Es el primer clic de esa nota, que suma 129 impresiones en 28 d. La query no es visible (anonimizada). La query de universidad: 57 imp en 28 d en pos 2,2, 13 en la semana en pos 1,5, todas sin clic (patrón de AI Overview, nota consolidada por el criterio del #44).
- La brecha de posición por dispositivo sigue igual: desktop 83 imp en pos 14,0, mobile 83 en pos 26,7. Por página no hay una que rinda peor en mobile (los casos van igual o mejor en mobile). La causa es la mezcla de queries lejanas anonimizadas (ver auditoría mobile abajo).
- **Migración ES sube a 12 imp en la semana (5 la anterior)**, de 1 a 4 por día desde el 11-27, en pos 5–8 salvo el 12-02 (4 imp en pos 26, con "como migrar una membresia a otra plataforma" en pos 86). Google todavía no la releyó (último rastreo 11-13), así que no es efecto del #48. Se mira en la revisión del 12-14.
- Query conversacional nueva: "how can online maths practice products grade symbolic answers automatically?" → corrección EN, 1 imp en pos 10 (12-02). Es la misma familia que la de equivalencias (pos 2,8). Una sola impresión: no se actúa.
- Países (7 d): Argentina 15 (pos 13,6), USA, México, España, Reino Unido; Italia 4 imp en pos 1,2 con el clic.

### Indexación (URL Inspection por la API)
- Todas "Submitted and indexed" con canonical igual al propio: home 11-25, hub ES 11-18, migración ES 11-13, **cobros ES 10-20 (44 días)**, Apoyo Escolar RV 11-23, Lu Apuntes 11-24, Dr. La Rosa 11-15, SIED EN 11-25, evals ES 11-15, evals EN 11-26, corrección ES 11-20, nota de costo EN 11-29.
- Sitemap: 48 URLs, 0 errores, 0 advertencias, último download 11-30 12:07.

### Crawlers (`bun run crawlers 7`, muestreado; conteos exactos con `bun run crawlers 2`, 12-01 → 12-03)
- `cf auth whoami` sin errores.
- Sin novedades frente a ayer: PerplexityBot con hub ES (12-01), nota de costo EN y evals EN (12-02); DuckAssistBot con protección ES (12-02); ChatGPT-User con corrección ES y Apoyo Escolar RV (12-01); OAI-SearchBot con protección EN (2 hoy). ClaudeBot sigue sin volver desde el 11-29.
- bingbot 14 pedidos en 8 rutas (los 4 casos ES/EN, `/en/cases/`, protección EN hoy). Googlebot 22 pedidos: home, nota de costo ES y EN, corrección EN, SIED ES. No pidió cobros ES ni migración ES.

### Auditoría técnica
- Crawl de producción: 48/48 URLs del sitemap con 200, canonical self, un H1, sin `noindex` y con JSON-LD que parsea.
- **Primera medición de rendimiento mobile** (el log nunca la tenía; CrUX no tiene datos por volumen). La API anónima de PageSpeed Insights devolvió cuota diaria agotada, así que se midió con el audit del Chromium de Agora en viewport 390×844 mobile sobre la nota de costo EN (la página con más impresiones): **TTFB 54 ms, LCP 520 ms (el bloque de respuesta corta), CLS 0, 0 KB de JS, 108 KB transferidos en 7 pedidos**, sin overflow horizontal, sin imágenes sin `alt` ni links rotos. El único contraste bajo marcado ("Discuss your product", 1,11) es un falso positivo: el texto oscuro va sobre un gradiente blanco. **El rendimiento mobile está descartado como causa de la brecha de posición.** Todas las páginas comparten la misma plantilla estática.

### Cambios
- **Ninguno en el sitio.** No vence ninguna revisión hoy y las páginas con señal están en ventana: evals ES mañana, migración (#48) y casos (#52) el 12-14, corrección ES el 12-16. Ningún umbral se alcanzó: "download protection for courses" 9 imp en 28 d en pos 19,1 (umbral 10; el title EN ya dice "from downloading"), "venta de apuntes"/"venta de apuntes universitarios" 5 (umbral 10). La subida de migración ES llega antes de que Google relea la versión del #48: tocarla ahora mezclaría las dos señales.

### Envíos
- Sin deploy de contenido: no hay `lastmod` nuevos, así que no se reenvía el sitemap ni se manda IndexNow.
- `request_indexing` sigue sin Chrome. **Si el dueño puede pedirlo a mano en GSC: cobros ES (44 días) y migración ES (20 días, con el #48 sin leer y con impresiones en subida).**

### Pendientes / hipótesis para próximas corridas
- **12-04**: evals ES ("tutorial de evaluación de agente" 11 imp en 28 d en pos 23,8; actuar solo si aparece una query de evaluación de tutores o correctores). **12-10**: SERP real del hub (AR, profundidad 30). **12-14**: #48 (migración; mirar si la subida de impresiones de la ES sigue y si Google la releyó) y #52 (casos). **12-16**: corrección ES.
- Ver si la nota de costo EN suma más clics (¿el clic de Italia abre una serie o fue suelto?), si PerplexityBot sigue sumando páginas y si ClaudeBot vuelve.
- Umbrales vigentes: "download protection for courses" 10 imp sin subir de pos 15; "venta de apuntes"/"vender apuntes digitales" 10. No se persiguen "ai tuition management", "migrate from engrade pro", "auto-marked quizzes" ni "homework".
- **Cada corrida:** `cf auth whoami` y después `bun run crawlers 7` (si sale muestreado, repetir con 2 días). GSC por la API directa con los scripts de `/tmp/seo41/`. Rendimiento mobile: audit de Agora (la API anónima de PageSpeed no tiene cuota).
- **Para el dueño, en orden de impacto:** (1) links desde los sitios de los clientes hacia el caso o el hub; (2) Bing Webmaster Tools; (3) pedido manual de indexación de cobros ES y migración ES (o Chrome con CDP para `request_indexing`); (4) `sameAs` con perfiles reales y autor con nombre; (5) el commit `6ce459f` con atribución y los montos de comisión de Hotmart en el pilar.
- No tocar: casos (#52, 12-14), notas de corrección ES/EN (ES se mira el 12-16), evals ES/EN (12-04), migración ES/EN (12-14), cobros (contenido sin cambios hasta que Google la relea), nota de costo ES/EN (consolidada, criterio del #44), protección, redirecciones e índice de soluciones (consolidados), páginas de servicio de evaluación (cerradas).

### Evolución desde el inicio del log

| Corrida | Ventana 28 d | Clics | Impresiones | Posición |
|---|---|---|---|---|
| 1 (10-05) | 09-07 → 10-05 | 4 | ~85 | ~7 (90 d: 29,5) |
| 2 (10-06) | 09-08 → 10-05 | 4 | 77 | 15,1 |
| 6 (10-12) | 09-14 → 10-11 | 5 | 89 | 12,3 |
| 11 (10-19) | 09-21 → 10-18 | 6 | 103 | 8,6 |
| 13 (10-21) | 09-23 → 10-20 | 8 | 107 | 8,8 |
| 16 (10-26) | 09-28 → 10-25 | 6 | 119 | 9,3 |
| 20 (10-30) | 10-02 → 10-29 | 7 | 158 | 7,9 |
| 22 (11-03) | 10-06 → 11-02 | 7 | 182 | ~7,0 |
| 24 (11-05) | 10-08 → 11-04 | 6 | 214 | 8,8 (6,9 sin el 11-04) |
| 26 (11-09) | 10-12 → 11-08 | 5 | 248 | 8,4 (6,8 sin el 11-04) |
| 28 (11-11) | 10-14 → 11-10 | 4 | 272 | 8,4 (7,0 sin el 11-04) |
| 30 (11-13) | 10-16 → 11-12 | 4 | 295 | 8,5 (7,2 sin el 11-04) |
| 31 (11-16) | 10-19 → 11-15 | 3 | 328 | 8,3 (7,1 sin el 11-04) |
| 32 (11-17) | 10-20 → 11-16 | 3 | 346 | 8,6 (7,5 sin el 11-04) |
| 33 (11-18) | 10-21 → 11-17 | 2 | 362 | 8,8 (7,7 sin el 11-04) |
| 34 (11-19) | 10-22 → 11-18 | 2 | 370 | 8,7 (7,7 sin el 11-04) |
| 35 (11-20) | 10-23 → 11-19 | 2 | 380 | 9,2 (8,3 sin el 11-04) |
| 36 (11-23) | 10-26 → 11-22 | 3 | 398 | 9,6 |
| 37 (11-24) | 10-27 → 11-23 | 2 | 408 | 10,3 |
| 38 (11-25) | 10-28 → 11-24 | 2 | 409 | 10,6 |
| 39 (11-26) | 10-29 → 11-25 | 2 | 412 | 10,7 |
| 40 (11-27) | 10-30 → 11-26 | 2 | 419 | 11,9 |
| 41 (11-30) | 11-02 → 11-29 | 2 | 478 | 13,8 |
| 42 (12-01) | 11-03 → 11-30 | 2 | 480 | 14,2 |
| 43 (12-02) | 11-04 → 12-01 | 2 | 489 | 14,0 |
| 44 (12-03) | 11-05 → 12-02 | 3 | 490 | 13,9 |

---

## 2026-12-04 — Corrida 45

GSC salió entero de la API directa con los scripts de `/tmp/seo41/` (seguían ahí).

### Métricas generales (GSC, datos hasta 2026-12-03; el 12-02 y el 12-03 son preliminares)

| Ventana | Clics | Impresiones | CTR | Posición |
|---|---|---|---|---|
| Últimos 28 d (11-06 → 12-03) | 3 | 524 | 0,6 % | 15,4 |
| 28 d anteriores (10-09 → 11-05) | 6 | 229 | 2,6 % | 8,8 |
| Últimos 7 d (11-27 → 12-03) | 1 | 196 | 0,5 % | 21,1 |
| 7 d anteriores (11-20 → 11-26) | 1 | 112 | 0,9 % | 17,3 |

- **28 d: 524 impresiones, récord (490 ayer), 2,3 veces los 28 d anteriores.** La semana sube un 75 % (196 contra 112). **El 12-03 (preliminar) tiene 51 impresiones, el mejor día del log**, pero en pos 26,5: mobile 29 imp en pos 40,8 contra desktop 21 en 7,9. Son queries lejanas y anonimizadas sobre páginas EN: corrección EN 11 imp en pos 20,9, evaluar un tutor EN 7 en pos 50, cobros EN 4 en 24, migración EN 4 en 60. Ninguna página perdió posición en sus queries propias.
- Query de universidad (nota de costo EN): 15 imp en la semana en pos 1,1, sin clic. Sigue consolidada (criterio del #44). El clic de Italia del 12-02 no se repitió.
- Otras queries visibles de la semana: "tutorial de evaluación de agente" 5 imp en pos 23,2; "auto-marked quizzes" 5 en pos 78; "download protection for courses" 3 en pos 17,7 (10 imp en 28 d, ver abajo); marcas de clientes ("apoyo escolar rv" pos 12–15, "sied" 27); la conversacional de equivalencias otra vez en pos 2 (12-03).
- Países (12-03): USA 9 (pos 11,3), Argentina 4, México 3, Sri Lanka 3 y Turquía 2 en pos 1 (queries anonimizadas).

### Revisión: evals ES (versión reorientada a educación, #22; releída el 11-15)

- **Tres semanas con la versión nueva en el índice y no mejoró:** 23 imp en 28 d en pos 18,0 y 0 clics, todas desde España. La única query visible sigue siendo "tutorial de evaluación de agente": pos 25–27 del 11-18 al 11-19 y pos 22–28 del 11-23 al 12-03 (una sola vez en pos 10, el 12-01). Apareció una vez "ia para evaluación automática" en pos 49 (11-27). No apareció ninguna query sobre evaluar tutores o correctores, que era la condición para ajustar la primera línea.
- **Diagnóstico:** de las seis notas del blog es la única sin un solo dato propio. Su ejemplo ("pasó de 71 sobre 100 a 84") es ilustrativo. El aprendizaje del 10-28 sigue vigente: ganan las páginas con evidencia propia. Además, la nota de corrección enlaza a evals ("calibrarlo contra juicio humano"), pero evals no enlazaba ni a la nota de corrección ni al caso, que tienen justo un eval real: un juez medido sobre 185 respuestas y un set de 115 correcciones manuales.
- Evals EN: 9 imp en 28 d en pos 16,3, releída el 11-26. PerplexityBot la pidió el 12-02.

### Cambios

| # | URL | Qué cambió | Por qué (dato) | Hipótesis | Métrica a mirar | Revisión |
|---|---|---|---|---|---|---|
| 53 | `/blog/evals-para-agentes-de-ia/` + `/en/blog/evals-for-ai-agents/` | **Sección nueva "Un eval real: el corrector de Apoyo Escolar RV" / "A real eval: the Apoyo Escolar RV grader"**, entre "El juez, cuando hace falta" y "Cómo se usa". Tiene una tabla con los dos sets (185 respuestas pendientes de 12 ejercicios: la IA como juez dio veredictos opuestos para respuestas idénticas y afectó a 80 de 185 alumnos, el 43 %; 115 correcciones manuales: el motor con clave decidió 110, se abstuvo en 5 y acertó las 110) y tres lecciones: el juez se midió y no pasó (resolvía 24 de 25 veces, pero el veredicto cambiaba), los casos salieron de la operación (las 4 diferencias eran errores de la corrección manual) y los fallos son el material del set (`0,188 m` → 188 metros, `Rta: -3` sin signo). Links al caso y a la nota de corrección (ES y EN). **FAQ "¿Se puede usar un modelo para evaluar al agente?"**: una oración con el 43 % (entra al FAQPage). `updated: 2026-12-04` (dateModified, lastmod y llms.txt). **Sin datos nuevos**: todo sale de la nota de corrección y del caso, ya publicados. Title, meta, `answer` y H1 sin cambios. AR no se toca (noindex). | Evals ES: 23 imp en 28 d en pos 18 y 0 clics, estancada después de 3 semanas con la versión nueva en el índice. Era la única nota sin evidencia propia y no enlazaba a la nota de corrección, que sí enlaza hacia ella. | Google relee las dos notas en 1–2 semanas (evals ES se rastrea cada ~2–4 semanas). Con un caso medido, la nota pasa a ser citable para "cómo evaluar un agente/juez de IA" y sube de pos ~23 en su query hacia la página 1–2. El link de vuelta refuerza la nota de corrección ES, que cae desde el 11-06. | Rastreo de las 2 URLs; impresiones, posición y queries (28 d) de evals ES/EN, sobre todo "tutorial de evaluación de agente" y queries con "juez", "judge", "calibrar", "corrector"; impresiones de corrección ES (revisión 12-16); pedidos de bots de IA a evals en `bun run crawlers`. | 2026-12-18 |

### Indexación (URL Inspection por la API)
- Todas "Submitted and indexed" con canonical igual al propio: home 11-25, evals ES 11-15, evals EN 11-26, migración ES 11-13, **cobros ES 10-20 (45 días)**, corrección ES 11-20, SIED ES 12-02, Lu Apuntes 11-24.
- Sitemap: 48 URLs, 0 errores, 0 advertencias, último download 12-04 02:04. Reenviado después del deploy.

### Crawlers (`bun run crawlers 2`, 12-02 → 12-04)
- `cf auth whoami` sin errores.
- **ChatGPT-User abrió la home 3 veces el 12-03.** OAI-SearchBot sigue con protección EN (2 hoy). PerplexityBot otra vez la nota de costo EN (12-03). ClaudeBot sigue sin volver desde el 11-29. DuckAssistBot no repitió.
- bingbot: 15 pedidos en 11 rutas (casos SIED y Apoyo Escolar RV, `/en/cases/`, protección EN, tutor ES, RAG EN hoy, `/ar/*`).
- **Googlebot: solo 4 pedidos en 2 días (`/en/solutions/`)**, contra 22–24 en las corridas anteriores. Puede ser muestreo de la API de Cloudflare o un bache de rastreo. Se mira en la próxima corrida con 7 días.

### Auditoría técnica
- Crawl de producción: 48/48 URLs del sitemap con 200, canonical self, un H1, sin `noindex` y con JSON-LD que parsea. Evals ES/EN en producción con la sección nueva, JSON-LD válido y los 4 links nuevos en 200.

### Envíos
- Deploy por push a `main` (run 47330779979, ok). **IndexNow desde CI: 200 para 6 URLs** (evals ES/EN, `/blog/`, `/en/blog/` y lo que arrastra el lastmod).
- Sitemap reenviado a GSC.
- `request_indexing` sigue sin Chrome. **Si el dueño puede pedirlo a mano en GSC: cobros ES (45 días), migración ES (21 días, con el #48 sin leer) y ahora evals ES.**

### Umbral alcanzado: "download protection for courses"
- 10 imp en 28 d en pos 19,1 (umbral 10), pero el umbral pedía además estar en pos ≤ 15. El title EN ya dice "from downloading". No se toca la página de protección (consolidada): se vuelve a mirar si baja de pos 15.

### Pendientes / hipótesis para próximas corridas
- **12-10**: SERP real del hub (AR, profundidad 30). **12-14**: #48 (migración; mirar si sigue la subida de la ES y si Google la releyó) y #52 (casos). **12-16**: corrección ES (28 d después de la relectura del 11-20; mirar si el link nuevo desde evals ayuda). **12-18**: #53 (evals).
- Ver si Googlebot vuelve a su ritmo normal (7 días en `bun run crawlers`), si ChatGPT-User sigue abriendo la home, si ClaudeBot vuelve y si algún bot de IA pide evals después del cambio.
- Umbrales vigentes: "download protection for courses" pos ≤ 15 con 10+ imp; "venta de apuntes"/"vender apuntes digitales" 10 imp. No se persiguen "ai tuition management", "migrate from engrade pro", "auto-marked quizzes" ni "homework".
- **Cada corrida:** `cf auth whoami` y después `bun run crawlers 7` (si sale muestreado, repetir con 2 días). GSC por la API directa con los scripts de `/tmp/seo41/`. Rendimiento mobile: audit de Agora.
- **Para el dueño, en orden de impacto:** (1) links desde los sitios de los clientes hacia el caso o el hub; (2) Bing Webmaster Tools; (3) pedido manual de indexación de cobros ES, migración ES y evals ES (o Chrome con CDP para `request_indexing`); (4) `sameAs` con perfiles reales y autor con nombre; (5) el commit `6ce459f` con atribución y los montos de comisión de Hotmart en el pilar.
- No tocar: evals ES/EN (#53, 12-18), casos (#52, 12-14), notas de corrección ES/EN (ES se mira el 12-16), migración ES/EN (12-14), cobros (contenido sin cambios hasta que Google la relea), nota de costo ES/EN (consolidada, criterio del #44), protección, redirecciones e índice de soluciones (consolidados), páginas de servicio de evaluación (cerradas).

### Evolución desde el inicio del log

| Corrida | Ventana 28 d | Clics | Impresiones | Posición |
|---|---|---|---|---|
| 1 (10-05) | 09-07 → 10-05 | 4 | ~85 | ~7 (90 d: 29,5) |
| 2 (10-06) | 09-08 → 10-05 | 4 | 77 | 15,1 |
| 6 (10-12) | 09-14 → 10-11 | 5 | 89 | 12,3 |
| 11 (10-19) | 09-21 → 10-18 | 6 | 103 | 8,6 |
| 13 (10-21) | 09-23 → 10-20 | 8 | 107 | 8,8 |
| 16 (10-26) | 09-28 → 10-25 | 6 | 119 | 9,3 |
| 20 (10-30) | 10-02 → 10-29 | 7 | 158 | 7,9 |
| 22 (11-03) | 10-06 → 11-02 | 7 | 182 | ~7,0 |
| 24 (11-05) | 10-08 → 11-04 | 6 | 214 | 8,8 (6,9 sin el 11-04) |
| 26 (11-09) | 10-12 → 11-08 | 5 | 248 | 8,4 (6,8 sin el 11-04) |
| 28 (11-11) | 10-14 → 11-10 | 4 | 272 | 8,4 (7,0 sin el 11-04) |
| 30 (11-13) | 10-16 → 11-12 | 4 | 295 | 8,5 (7,2 sin el 11-04) |
| 31 (11-16) | 10-19 → 11-15 | 3 | 328 | 8,3 (7,1 sin el 11-04) |
| 32 (11-17) | 10-20 → 11-16 | 3 | 346 | 8,6 (7,5 sin el 11-04) |
| 33 (11-18) | 10-21 → 11-17 | 2 | 362 | 8,8 (7,7 sin el 11-04) |
| 34 (11-19) | 10-22 → 11-18 | 2 | 370 | 8,7 (7,7 sin el 11-04) |
| 35 (11-20) | 10-23 → 11-19 | 2 | 380 | 9,2 (8,3 sin el 11-04) |
| 36 (11-23) | 10-26 → 11-22 | 3 | 398 | 9,6 |
| 37 (11-24) | 10-27 → 11-23 | 2 | 408 | 10,3 |
| 38 (11-25) | 10-28 → 11-24 | 2 | 409 | 10,6 |
| 39 (11-26) | 10-29 → 11-25 | 2 | 412 | 10,7 |
| 40 (11-27) | 10-30 → 11-26 | 2 | 419 | 11,9 |
| 41 (11-30) | 11-02 → 11-29 | 2 | 478 | 13,8 |
| 42 (12-01) | 11-03 → 11-30 | 2 | 480 | 14,2 |
| 43 (12-02) | 11-04 → 12-01 | 2 | 489 | 14,0 |
| 44 (12-03) | 11-05 → 12-02 | 3 | 490 | 13,9 |
| 45 (12-04) | 11-06 → 12-03 | 3 | 524 | 15,4 |

---

## 2026-12-07 — Corrida 46

GSC salió entero de la API directa con los scripts de `/tmp/seo41/` (seguían ahí).

### Métricas generales (GSC, datos hasta 2026-12-06; el 12-05 y el 12-06 son preliminares)

| Ventana | Clics | Impresiones | CTR | Posición |
|---|---|---|---|---|
| Últimos 28 d (11-09 → 12-06) | 3 | 562 | 0,5 % | 16,2 |
| 28 d anteriores (10-12 → 11-08) | 5 | 248 | 2,0 % | 8,4 |
| Últimos 7 d (11-30 → 12-06) | 1 | 185 | 0,5 % | 19,1 |
| 7 d anteriores (11-23 → 11-29) | 0 | 150 | 0 % | 21,1 |

- **28 d: 562 impresiones, récord (524 en la corrida 45), 2,3 veces los 28 d anteriores.** La semana sube un 23 %. Los clics no acompañan: 3 contra 5. El pico del 12-03 (52 imp) no se sostuvo: 26, 22 y 16 los tres días siguientes.
- Query de universidad (nota de costo EN): 16 imp en la semana en pos 1,1, sin clic (58 en 28 d en pos 2,1).
- **Corrección ES se recupera: 8 imp en pos 9,2 en la semana, contra 2 la anterior.** Se evalúa el 12-16.
- Migración ES: 10 imp (5 la anterior), en pos 21,7 por "como migrar una membresia a otra plataforma" (2 en pos 84). Protección ES: 10 (7 la anterior), con "como proteger el contenido de una membresia" en pos 83. La palabra "membresía" aparece en dos guías, pero a más de 80 posiciones. Se anota, no se actúa.
- "download protection for courses": 11 imp en 28 d en pos 18,9. El umbral pide pos ≤ 15.
- **Familia "vender apuntes" → caso Lu Apuntes: 7 imp en 28 d en pos 8–10** ("venta de apuntes" 4, "venta de apuntes universitarios" 2, "vender apuntes online" 1), dos de ellas el 12-06 desde Argentina. Ver #54.
- Dispositivo (7 d): desktop 98 imp en pos 15,0, mobile 84 en 24,5.

### Cambios

| # | URL | Qué cambió | Por qué (dato) | Hipótesis | Métrica a mirar | Revisión |
|---|---|---|---|---|---|---|
| 54 | `/plataformas-educativas/vender-apuntes-online/` + `/en/education-platforms/sell-study-notes-online/` (nuevas, `order: 4`) | Guía answer-first con evidencia de Lu Apuntes: cuatro formas de vender, la ficha, una cuenta virtual por compra, lectura sin descarga con los datos del comprador, tabla de fallas en el celular (hojas de ~2 GB de memoria por imágenes de Canva, 10 s de espera al abrir, 54 MB bajados en cinco minutos para un apunte de 12,5 MB), diferencia entre vencer, archivar y actualizar, seis pruebas y 6 FAQ. Sin precios y sin recomendar competidores. Service, WebPage, BreadcrumbList y FAQPage. La enlazan el hub, cobros, migración, protección, `/soluciones/`, `/casos/` y el caso Lu Apuntes (7 páginas por idioma). | La familia "vender apuntes" aparece en pos 8–10 con el caso, que no responde esa intención. **El umbral de 10 imp no se alcanzó (7 en 28 d, 8 en total) y se actúa igual**: la última página nueva es del 10-20, las guías nuevas con evidencia propia son lo que trajo impresiones sin marca, y la guía no altera el texto de las páginas en ventana. SERP (web search US): landings de Sellfy y Payhip y notas sobre Wuolah; la respuesta generada dice que las fuentes "no explican cómo evitar que alguien redistribuya el PDF" ni detallan el cobro por transferencia. | Se indexa en 1–3 días (como #4, #25 y #32) y en 3–4 semanas reemplaza al caso en esas queries, con más variantes ("vender apuntes en pdf", "plataforma para vender apuntes"). Riesgo: que se quede sin demanda, como cobros. | Indexación de las 2 URLs; impresiones, posición y queries con "apuntes"/"notes"; si el caso y la guía se pisan en la misma query. | Indexación 12-10; rendimiento 2027-01-04 |
| 55 | `/casos/lu-apuntes/` + EN, hub ES/EN | **Datos vencidos corregidos contra luapuntes.com**: 6 → 9 apuntes y 1.147 → 1.440 páginas (suma de las 9 fichas públicas). "Producto revisado en dic. 2026". El caso suma la guía nueva como primera tarjeta. `updated: 2026-12-07`. | El sitio del cliente muestra 9 apuntes y 1.440 páginas. Es un error de datos, así que se corrige aunque los casos estén en ventana (#52). El párrafo de entrada del #52 no cambia. | Ninguna grande sobre tráfico. | Relectura de las 4 URLs. El #52 se lee el 12-14 sabiendo que Lu Apuntes cambió hoy. | 2026-12-14 |
| 56 | `/plataformas-educativas/cobros-y-acceso/` + EN | **Afirmación falsa corregida**: decía que cuando un apunte deja de venderse también deja de mostrarse a quien lo tenía. En el código (`isSellable` / `isReadable`, commit `6720711` del 2026-08-12) archivar lo saca de la venta y quien lo compró lo sigue leyendo; solo el vencimiento corta la lectura. Link a la guía nueva. `updated: 2026-12-07`. | Error encontrado al verificar los datos del #54. Estaba publicado desde el 10-20. | El `lastmod` nuevo puede hacer que Google relea cobros ES (48 días sin rastreo), aunque con migración ES no alcanzó. | Rastreo de cobros ES. | 2026-12-14 |

- Evidencia del #54, verificada en el repo de Lu Apuntes: `5215113` y `1c1194b` (imágenes de Canva), `2c8703f` (10 s del manifest), `120a90f` (54 MB en cinco minutos), `e55968a` (vencimientos en segundo plano), `c36fc47` (búsqueda), `d12c85b` (lectura vertical), `d879ae3` (copia con marca desde el panel), `4680e82` y `9b27649` (no prometer acceso de por vida), `lib/watermark.ts` (nombre, documento y celular). No se publica el pedido impreso con imprentas (beta).

### Indexación (URL Inspection por la API)
- Antes del deploy, 16 URLs inspeccionadas, todas "Submitted and indexed" con canonical propio: **home y Lu Apuntes ES 12-04**, SIED ES 12-02, nota de costo EN 11-29, protección ES 11-27, Apoyo Escolar RV, evals EN y hub EN 11-26, corrección EN y Lu Apuntes EN 11-25, Dr. La Rosa 11-24, corrección ES 11-20, hub ES 11-18, **evals ES 11-15 (el #53 sigue sin leer)**, migración ES 11-13, cobros ES 10-20.
- Casos ES releídos después del #52: SIED y Lu Apuntes.
- Guía nueva justo después del deploy: ES "URL is unknown to Google", EN "Discovered - currently not indexed". Es lo esperable a minutos de publicar.

### Crawlers (`bun run crawlers 7`, muestreado; `bun run crawlers 2`, 12-05 → 12-07)
- `cf auth whoami` sin errores.
- OAI-SearchBot sigue con protección EN (2 hoy). PerplexityBot: nota de costo EN (12-06). ChatGPT-User, ClaudeBot y DuckAssistBot: nada en 2 días. Ningún bot de IA pidió evals después del #53.
- bingbot: 21 pedidos en 11 rutas (protección EN, migración EN, RAG EN, `/soluciones/`, `/ar/*`).
- **Googlebot: 4 pedidos en 2 días y ninguno a una página**, igual de bajo que en la corrida 45. URL Inspection muestra rastreos del 12-04, así que no hay bloqueo. No se puede distinguir un bache de rastreo del muestreo de Cloudflare.

### Auditoría técnica
- Crawl de producción antes (48/48) y después (50/50) del deploy: 200, canonical self, un H1, sin `noindex` y con JSON-LD que parsea. Sin links internos rotos en el build. robots.txt permite a los bots de IA. llms.txt incluye la guía nueva.
- Guía nueva ES en 390×844: sin overflow horizontal, CLS 0, 0 KB de JS. LCP sin dato en esta medición.
- SERP real de OpenSEO (AR, profundidad 10) para "vender apuntes online" y "venta de apuntes universitarios": sin filas propias. Es la línea de base del #54.

### Envíos
- Deploy por push a `main` (commit `8a398f1`, run 47816709907, ok). **IndexNow desde CI: 200 para 10 URLs** (guía nueva, hub, cobros, caso Lu Apuntes e índice de casos, ES y EN).
- Sitemap reenviado a GSC (50 URLs).
- El hub no tiene `request_indexing`. **Si el dueño puede pedirlo a mano en GSC: la guía nueva ES, cobros ES (48 días), migración ES (24 días) y evals ES.**

### Pendientes / hipótesis para próximas corridas
- **12-08**: indexación de la guía nueva. **12-10**: SERP real del hub (AR, profundidad 30). **12-14**: #48 (migración), #52 (casos), #55 y #56. **12-16**: corrección ES. **12-18**: #53 (evals). **2027-01-04**: rendimiento del #54.
- **Revisar una vez por mes los datos de los 4 casos contra los sitios de los clientes.** Hoy solo se revisó Lu Apuntes: faltan Apoyo Escolar RV, Dr. La Rosa y SIED (después del 12-14).
- Umbrales vigentes: "download protection for courses" pos ≤ 15 con 10+ imp. Se cierra el de "vender apuntes" (#54). Se anotan las queries con "membresía" (pos 80+). No se persiguen "ai tuition management", "migrate from engrade pro", "auto-marked quizzes" ni "homework".
- **Cada corrida:** `cf auth whoami` y después `bun run crawlers 7` (si sale muestreado, repetir con 2 días). GSC por la API directa con los scripts de `/tmp/seo41/`. Rendimiento mobile: audit de Agora.
- **Para el dueño, en orden de impacto:** (1) links desde los sitios de los clientes hacia el caso o el hub; (2) Bing Webmaster Tools; (3) pedido manual de indexación de las 4 URLs de arriba; (4) `sameAs` con perfiles reales y autor con nombre; (5) el commit `6ce459f` con atribución y los montos de comisión de Hotmart en el pilar.
- No tocar: guía de apuntes (#54), cobros (#56), casos (#52 y #55), evals ES/EN (#53, 12-18), notas de corrección ES/EN (12-16), migración ES/EN (12-14), nota de costo ES/EN (consolidada, criterio del #44), protección, redirecciones e índice de soluciones (consolidados), páginas de servicio de evaluación (cerradas).

### Evolución desde el inicio del log

| Corrida | Ventana 28 d | Clics | Impresiones | Posición |
|---|---|---|---|---|
| 1 (10-05) | 09-07 → 10-05 | 4 | ~85 | ~7 (90 d: 29,5) |
| 2 (10-06) | 09-08 → 10-05 | 4 | 77 | 15,1 |
| 6 (10-12) | 09-14 → 10-11 | 5 | 89 | 12,3 |
| 11 (10-19) | 09-21 → 10-18 | 6 | 103 | 8,6 |
| 13 (10-21) | 09-23 → 10-20 | 8 | 107 | 8,8 |
| 16 (10-26) | 09-28 → 10-25 | 6 | 119 | 9,3 |
| 20 (10-30) | 10-02 → 10-29 | 7 | 158 | 7,9 |
| 22 (11-03) | 10-06 → 11-02 | 7 | 182 | ~7,0 |
| 24 (11-05) | 10-08 → 11-04 | 6 | 214 | 8,8 (6,9 sin el 11-04) |
| 26 (11-09) | 10-12 → 11-08 | 5 | 248 | 8,4 (6,8 sin el 11-04) |
| 28 (11-11) | 10-14 → 11-10 | 4 | 272 | 8,4 (7,0 sin el 11-04) |
| 30 (11-13) | 10-16 → 11-12 | 4 | 295 | 8,5 (7,2 sin el 11-04) |
| 31 (11-16) | 10-19 → 11-15 | 3 | 328 | 8,3 (7,1 sin el 11-04) |
| 32 (11-17) | 10-20 → 11-16 | 3 | 346 | 8,6 (7,5 sin el 11-04) |
| 33 (11-18) | 10-21 → 11-17 | 2 | 362 | 8,8 (7,7 sin el 11-04) |
| 34 (11-19) | 10-22 → 11-18 | 2 | 370 | 8,7 (7,7 sin el 11-04) |
| 35 (11-20) | 10-23 → 11-19 | 2 | 380 | 9,2 (8,3 sin el 11-04) |
| 36 (11-23) | 10-26 → 11-22 | 3 | 398 | 9,6 |
| 37 (11-24) | 10-27 → 11-23 | 2 | 408 | 10,3 |
| 38 (11-25) | 10-28 → 11-24 | 2 | 409 | 10,6 |
| 39 (11-26) | 10-29 → 11-25 | 2 | 412 | 10,7 |
| 40 (11-27) | 10-30 → 11-26 | 2 | 419 | 11,9 |
| 41 (11-30) | 11-02 → 11-29 | 2 | 478 | 13,8 |
| 42 (12-01) | 11-03 → 11-30 | 2 | 480 | 14,2 |
| 43 (12-02) | 11-04 → 12-01 | 2 | 489 | 14,0 |
| 44 (12-03) | 11-05 → 12-02 | 3 | 490 | 13,9 |
| 45 (12-04) | 11-06 → 12-03 | 3 | 524 | 15,4 |
| 46 (12-07) | 11-09 → 12-06 | 3 | 562 | 16,2 |

---

## 2026-12-08 — Corrida 47

GSC salió de la API directa con los scripts de `/tmp/seo41/`.

### Métricas generales (GSC, datos hasta 2026-12-07; el 12-06 y el 12-07 son preliminares)

| Ventana | Clics | Impresiones | CTR | Posición |
|---|---|---|---|---|
| Últimos 28 d (11-10 → 12-07) | 3 | 571 | 0,5 % | 16,3 |
| 28 d anteriores (10-13 → 11-09) | 5 | 264 | 1,9 % | 8,4 |
| Últimos 7 d (12-01 → 12-07) | 1 | 190 | 0,5 % | 18,8 |
| 7 d anteriores (11-24 → 11-30) | 0 | 155 | 0 % | 19,9 |

- **28 d: 571 impresiones, récord (562 ayer), 2,2 veces los 28 d anteriores.** La semana sube un 23 %. Los clics siguen sin acompañar (3 contra 5).
- Query de universidad (nota de costo EN): 16 imp en la semana en pos 1,4, sin clic (57 en 28 d en pos 2,2). Sigue el criterio del #44.
- Corrección ES: 7 imp en pos 9,3 (3 la semana anterior). Se evalúa el 12-16.
- Protección EN: 15 imp (6 la anterior). "download protection for courses": 5 en pos 17,2 en la semana y 13 en pos 18,5 en 28 d. El umbral pide pos ≤ 15.
- Migración ES: 10 imp (5 la anterior), en pos 29,1 por 3 impresiones de "como migrar una membresia a otra plataforma" en pos 83.
- Apoyo Escolar RV ES: 15 imp (5 la anterior), todas las visibles de marca del cliente ("curso rv" 5 en pos 38,6, "apoyo escolar rv" 5 en 14,2, "apoyo rv" 2 en 7,5).
- Dispositivo (7 d): desktop 107 imp en pos 15,5, mobile 80 en 23,6. Países: USA 41, Argentina 23, España 22, México 11.

### Revisión: indexación de la guía de apuntes (#54)
- **Cumplida en menos de un día: ES y EN "Submitted and indexed", rastreadas el 12-07, canonical propio.** La ES ya tiene 1 impresión en pos 9. El rendimiento se mira el 2027-01-04, como estaba previsto.
- El 12-08 la pidieron OAI-SearchBot (EN), GPTBot (ES y EN) y ClaudeBot (ES y EN), un día después de publicarla.

### `request_indexing` volvió a funcionar
- **El log decía desde el 11-06 que no había Chrome. Era información vieja:** `gsc-chrome.service` está activo en 127.0.0.1:9222 con la sesión de Search Console. Se usa con `node /projects/mcp-gsc-multi/request-indexing.mjs sc-domain:vantalogics.com 0 <urls>`.
- Pedidas y aceptadas hoy 4 URLs: cobros ES, migración ES, evals ES y hub ES.
- **Tres se releyeron el mismo día:** cobros ES (último rastreo 10-20, 49 días), migración ES (11-13, con el #48 sin leer) y hub ES (11-18). Evals ES seguía en 11-15 al cierre.
- Para esas páginas, el pedido manual consiguió lo que no consiguieron el `lastmod`, el reenvío del sitemap ni los links internos (#49).
- **La cuota parece compartida por cuenta con las rutinas de Apoyo Escolar RV y NCLEX**, que corren después: como mucho 4 o 5 URLs por corrida y solo con contenido nuevo sin releer.

### Cambios

| # | URL | Qué cambió | Por qué (dato) | Hipótesis | Métrica a mirar | Revisión |
|---|---|---|---|---|---|---|
| 57 | `/casos/academia-dr-la-rosa/` + EN, y donde se repite el texto (índices de casos, "Otros casos", llms.txt) | **Dato falso corregido**: decía "154 clases en video". Son 154 clases, 138 en video. "Producto revisado en dic. 2026", `updated: 2026-12-08`. | La ficha pública del curso en curso.pulso.health dice "154 lessons" y "138 video lessons". Los demás datos coinciden: 14 autoevaluaciones, 3 cursos y 600+ estudiantes. | Ninguna sobre tráfico. El dato pasa a coincidir con la fuente que un asistente puede abrir para verificarlo. | Relectura de las 2 URLs. | 2026-12-22 |
| 58 | `/casos/academia-sied/` + EN, y donde se repite el texto | **Datos vencidos**: 51 → 54 clases en la formación principal y 850+ → 900+ estudiantes. Misma fecha de revisión y `updated`. | platform.siedonline.org muestra "54 lessons" y "932+ Estudiantes". Las 33 horas y los 3 programas coinciden. El total publicado (24.000+) no cambia. | Ídem #57. | Ídem #57. | 2026-12-22 |

- Los casos estaban en ventana (#52). Se tocaron porque son errores de datos. El párrafo de entrada del #52 no cambia, salvo el número de alumnos de SIED y el `highlight` de Dr. La Rosa.
- **Apoyo Escolar RV: sin cambios.** Coinciden las 9 áreas y las 5 universidades de la home del cliente. Los "22.000+ estudiantes" son cuentas registradas: un conteo agregado de solo lectura da 23.172 cuentas sin administradores y 18.729 con al menos un curso. El sitio del cliente publica "+18.700 estudiantes hicieron nuestros cursos", que es la segunda medida. Quien compare los dos sitios ve números distintos: decisión del dueño (ver abajo). No se revisó "1 año de acceso según el plan".
- Queda hecha la revisión mensual de los 4 casos. Próxima: enero de 2027.

### Indexación (URL Inspection por la API)
- 17 URLs inspeccionadas, todas "Submitted and indexed" con canonical propio. Además de las de arriba: Dr. La Rosa ES 12-08, Apoyo Escolar RV 12-07, home y Lu Apuntes ES 12-04, SIED ES 12-02, protección ES 11-27, home EN, hub EN y evals EN 11-26, corrección ES 11-20, protección EN 11-13.
- El rastreo de Dr. La Rosa es del mismo día del deploy: no se sabe si leyó la versión nueva.

### Crawlers (`bun run crawlers 7`, 12-01 → 12-08)
- `cf auth whoami` sin errores. La consulta de 2 días salió muestreada; la de 7 dio conteos finos por página, aunque los totales por bot no cierran con la suma.
- **Googlebot volvió a su ritmo:** 28 rutas en la semana, muchas del 12-07 y el 12-08. El bache de las corridas 45 y 46 se cierra.
- **ClaudeBot volvió** (no aparecía desde el 11-29): home y las dos guías de apuntes.
- ChatGPT-User: la home 4 veces en la semana, la última hoy. PerplexityBot: nota de costo EN (5, hoy), evals EN y home EN (12-04). Evals EN tuvo un pedido el día del #53.
- bingbot: 22 rutas, entre ellas cobros ES y hub ES (12-05).

### Auditoría técnica
- Crawl de producción antes y después del deploy: 50/50 con 200, canonical self, un H1, sin `noindex` y con JSON-LD que parsea. `http`, `www` y URL sin barra responden 301; una URL inexistente, 404. robots.txt permite a los bots de IA.
- En producción no queda ningún "850+", "51 clases" ni "154 clases en video" en los casos, los índices ni llms.txt.

### GEO / SERP (web search US)
- "cómo migrar una membresía a otra plataforma": documentación de Hotmart, Kajabi y MemberPress. La respuesta generada dice que "no hay una guía general e independiente". La guía de migración podría cubrirlo, pero el tema central ahí es mover cobros recurrentes y ningún cliente nuestro usa suscripciones (corrida 42). Sin evidencia propia no se agrega.
- "download protection for online courses": LearnDash, Moodle, Gumlet y LearnWorlds. No aparecemos.
- "Vantalogics plataformas educativas a medida": la marca sigue sin aparecer en este buscador.

### Envíos
- Deploy por push a `main` (run 48056112788, ok). **IndexNow desde CI: 200 para 6 URLs** (los 2 casos y el índice, ES y EN).
- Sitemap reenviado a GSC (50 URLs). Pedido de indexación de 4 URLs (ver arriba).

### Pendientes / hipótesis para próximas corridas
- **12-09**: ver si evals ES se releyó. Si no, no repetir el pedido antes del 12-11. Candidatas siguientes: protección EN (11-13, impresiones en subida) y corrección ES solo después de su revisión del 12-16.
- **12-10**: SERP real del hub (AR, profundidad 30). **12-14**: #52 (casos). **12-16**: corrección ES. **12-18**: #53 (evals).
- **12-22** (dos semanas después de la relectura de hoy): **#48 (migración; antes 12-14)**, porque la ES recién se leyó hoy; #56 (cobros), para ver si aparece alguna impresión; #57 y #58. **2027-01-04**: #54.
- Umbrales vigentes: "download protection for courses" pos ≤ 15 con 10+ imp. Se anotan las queries con "membresía" (pos 80+). No se persiguen "ai tuition management", "migrate from engrade pro", "auto-marked quizzes" ni "homework".
- **Cada corrida:** `cf auth whoami`, `bun run crawlers 7` y 2, GSC con `/tmp/seo41/` y pedido de indexación con el script de arriba para lo que cambió y no se releyó.
- **Para el dueño, en orden de impacto:** (1) links desde los sitios de los clientes hacia el caso o el hub; (2) Bing Webmaster Tools; (3) decidir si Apoyo Escolar RV se presenta con 22.000+ registrados o con los 18.700 que publica el cliente; (4) `sameAs` con más perfiles reales (hoy GitHub e Instagram) y autor con nombre; (5) el commit `6ce459f` con atribución y los montos de comisión de Hotmart en el pilar. **Ya no hace falta pedir indexación a mano.**
- No tocar: guía de apuntes (#54), cobros (#56), casos (#52, #55, #57, #58), evals ES/EN (#53), corrección ES/EN (12-16), migración ES/EN (12-22), nota de costo ES/EN (consolidada), protección, redirecciones e índice de soluciones (consolidados), páginas de servicio de evaluación (cerradas).

### Evolución desde el inicio del log

| Corrida | Ventana 28 d | Clics | Impresiones | Posición |
|---|---|---|---|---|
| 1 (10-05) | 09-07 → 10-05 | 4 | ~85 | ~7 (90 d: 29,5) |
| 2 (10-06) | 09-08 → 10-05 | 4 | 77 | 15,1 |
| 6 (10-12) | 09-14 → 10-11 | 5 | 89 | 12,3 |
| 11 (10-19) | 09-21 → 10-18 | 6 | 103 | 8,6 |
| 13 (10-21) | 09-23 → 10-20 | 8 | 107 | 8,8 |
| 16 (10-26) | 09-28 → 10-25 | 6 | 119 | 9,3 |
| 20 (10-30) | 10-02 → 10-29 | 7 | 158 | 7,9 |
| 22 (11-03) | 10-06 → 11-02 | 7 | 182 | ~7,0 |
| 24 (11-05) | 10-08 → 11-04 | 6 | 214 | 8,8 (6,9 sin el 11-04) |
| 26 (11-09) | 10-12 → 11-08 | 5 | 248 | 8,4 (6,8 sin el 11-04) |
| 28 (11-11) | 10-14 → 11-10 | 4 | 272 | 8,4 (7,0 sin el 11-04) |
| 30 (11-13) | 10-16 → 11-12 | 4 | 295 | 8,5 (7,2 sin el 11-04) |
| 31 (11-16) | 10-19 → 11-15 | 3 | 328 | 8,3 (7,1 sin el 11-04) |
| 32 (11-17) | 10-20 → 11-16 | 3 | 346 | 8,6 (7,5 sin el 11-04) |
| 33 (11-18) | 10-21 → 11-17 | 2 | 362 | 8,8 (7,7 sin el 11-04) |
| 34 (11-19) | 10-22 → 11-18 | 2 | 370 | 8,7 (7,7 sin el 11-04) |
| 35 (11-20) | 10-23 → 11-19 | 2 | 380 | 9,2 (8,3 sin el 11-04) |
| 36 (11-23) | 10-26 → 11-22 | 3 | 398 | 9,6 |
| 37 (11-24) | 10-27 → 11-23 | 2 | 408 | 10,3 |
| 38 (11-25) | 10-28 → 11-24 | 2 | 409 | 10,6 |
| 39 (11-26) | 10-29 → 11-25 | 2 | 412 | 10,7 |
| 40 (11-27) | 10-30 → 11-26 | 2 | 419 | 11,9 |
| 41 (11-30) | 11-02 → 11-29 | 2 | 478 | 13,8 |
| 42 (12-01) | 11-03 → 11-30 | 2 | 480 | 14,2 |
| 43 (12-02) | 11-04 → 12-01 | 2 | 489 | 14,0 |
| 44 (12-03) | 11-05 → 12-02 | 3 | 490 | 13,9 |
| 45 (12-04) | 11-06 → 12-03 | 3 | 524 | 15,4 |
| 46 (12-07) | 11-09 → 12-06 | 3 | 562 | 16,2 |
| 47 (12-08) | 11-10 → 12-07 | 3 | 571 | 16,3 |

---

## 2026-12-09 — Corrida 48

GSC salió de la API directa con los scripts de `/tmp/seo41/`.

### Métricas generales (GSC, datos hasta 2026-12-08; el 12-07 y el 12-08 son preliminares)

| Ventana | Clics | Impresiones | CTR | Posición |
|---|---|---|---|---|
| Últimos 28 d (11-11 → 12-08) | 3 | 580 | 0,5 % | 16,5 |
| 28 d anteriores (10-14 → 11-10) | 4 | 274 | 1,5 % | 8,4 |
| Últimos 7 d (12-02 → 12-08) | 1 | 193 | 0,5 % | 19,6 |
| 7 d anteriores (11-25 → 12-01) | 0 | 160 | 0 % | 18,9 |

- **28 d: 580 impresiones, récord (571 ayer), 2,1 veces los 28 d anteriores.** La semana sube un 21 %. Clics sin cambio (1 en la semana).
- Query de universidad (nota de costo EN): 14 imp en la semana en pos 1,8, sin clic. Sigue el criterio del #44.
- **Corrección EN: 30 imp en la semana en pos 22,1 (22 en pos 40,1 la anterior).** Las visibles son "auto-marked quizzes" (15 en 28 d, pos 71,8, no se persigue) y una conversacional sobre motores de matemática con respuestas equivalentes (9 en pos 2,7). Corrección ES: 7 en pos 9,3. Se evalúan el 12-16.
- Protección EN: 15 imp (9 la anterior) en pos 17,7. Ver #59.
- Familia "apuntes": la guía nueva ES ya recibe "vender apuntes" (pos 11) y "vender apuntes digitales" (pos 9). La EN recibe "buying and selling notes" (pos 2) y "how to buy and sell notes" (pos 26). El caso sigue con "venta de apuntes" (pos 8,5) y "venta de apuntes universitarios" (pos 10). Todavía no se pisan en la misma query. Rendimiento el 2027-01-04.
- Dispositivo (7 d): desktop 111 imp en pos 16,9, mobile 80 en 23,6. Países: USA 46, Argentina 25, España 18, México 10.

### Umbral alcanzado: "download protection for courses" (protección EN)
- **15 imp en 28 d en pos 17,9** (6 en la semana en pos 16,2). El umbral de la corrida 32 era 10 impresiones sin subir de pos 15, y la acción prevista era revisar si la página responde "download protection" en el title y los H2.
- La corrida 45 lo postergó porque el `title` decía "from downloading". **Ese es el H1. El `<title>` real era "Protect your online course videos and PDFs | Vantalogics" y no tenía "download"**, igual que la meta y los H2. Las que rankean (corrida 47: LearnDash, Moodle, Gumlet, LearnWorlds) lo dicen literal.

### Cambios

| # | URL | Qué cambió | Por qué (dato) | Hipótesis | Métrica a mirar | Revisión |
|---|---|---|---|---|---|---|
| 59 | `/en/education-platforms/content-protection/` (+ un H2 en la ES) | **Title EN**: "Download protection for courses: videos and PDFs \| Vantalogics" (antes "Protect your online course videos and PDFs"). **Meta EN**: "What download protection can and can't stop: expiring links, …" (156 caracteres; el resto igual). **H2 EN**: "Video download protection: streaming with expiring links". **H2 ES**, para mantener el espejo: "Protección del video contra la descarga: streaming con enlaces que vencen". H1, `answer`, cuerpo, FAQ y `updated` sin cambios: no es contenido nuevo y la página está en el ciclo diario de OAI-SearchBot. | "download protection for courses": 15 imp en 28 d en pos 17,9, la única query visible de la página, que sube de 9 a 15 imp por semana. El title no tenía la palabra de la query. | El title con las palabras de la query lleva la página de pos ~18 a la primera página (≤ 10) en 2–3 semanas, sin perder las impresiones que ya tiene. Si no se mueve, el problema es autoridad y no se insiste. | Posición e impresiones de "download protection for courses" (28 d); queries nuevas con "download"; CTR de protección EN; que OAI-SearchBot la siga pidiendo; la ES no debería moverse. | 2026-12-23 |

### Indexación (URL Inspection por la API)
- **Evals ES releída el 12-09**, con el #53 incluido (pedido manual de ayer). Evals EN el 12-08.
- **También releídas el 12-08**: cobros ES (49 días sin rastreo), migración ES, corrección ES y EN, Dr. La Rosa ES. Cobros EN el 11-28.
- **Pendientes de leer cambios**: SIED ES (12-02, el #58 es del 12-08), **Dr. La Rosa EN (09-30: 70 días sin rastreo, el #57 sin leer)** y protección EN (11-13).
- Guías de apuntes ES y EN: indexadas, rastreadas el 12-07.
- Sitemap: 50 URLs, 0 errores, 0 advertencias, último download 12-08. Reenviado.

### Crawlers (`bun run crawlers 2`, 12-07 → 12-09)
- `cf auth whoami` sin errores.
- **OAI-SearchBot pidió la guía de apuntes EN (12-08)** además de protección EN (2 hoy). Es la segunda página que entra a su ciclo.
- GPTBot: 8 páginas el 12-08 (las dos guías de apuntes, home, Dr. La Rosa, migración, costo, RAG, tutor o búsqueda). ClaudeBot: home y las dos guías de apuntes. PerplexityBot: nota de costo EN. **DuckAssistBot volvió: evals EN (12-09).** ChatGPT-User: home (12-08).
- Googlebot: 38 rutas en 2 días, entre ellas las 301 de las notas retiradas. Sigue en su ritmo normal.
- bingbot: 10 rutas (`/casos/` 3 veces hoy, evals ES, RAG ES/EN, `/ar/*`).

### Auditoría técnica
- Build ok (68 páginas). Crawl de producción después del deploy: 50/50 con 200, canonical self, un H1, sin `noindex` y con JSON-LD que parsea. robots.txt permite a los bots de IA. llms.txt 200.
- En producción: `<title>` y H2 nuevos visibles en protección EN y el H2 nuevo en la ES. No había links internos al ancla vieja del H2.

### Envíos
- Deploy por push a `main` (commit `586321b`, run 48297819165, ok). IndexNow desde CI no mandó nada porque el `lastmod` no cambió. **IndexNow a mano: 200 para protección ES y EN.**
- Sitemap reenviado a GSC.
- **`request_indexing` (cuenta 0): protección EN, Dr. La Rosa EN y SIED ES, las 3 aceptadas.** Dr. La Rosa EN figuraba como ya pedida antes.

### Pendientes / hipótesis para próximas corridas
- **12-10**: SERP real del hub (AR, profundidad 30) y ver si Google releyó las 3 URLs de hoy. **12-14**: #52 (casos). **12-16**: corrección ES/EN (la EN sube en impresiones). **12-18**: #53 (evals, que ya se releyó). **12-22**: #48 (migración), #56 (cobros), #57 y #58. **12-23**: #59. **2027-01-04**: #54.
- Umbrales vigentes: se cierra el de "download protection for courses" (#59). Se anotan las queries con "membresía" (pos 80+). No se persiguen "ai tuition management", "migrate from engrade pro", "auto-marked quizzes" ni "homework".
- **Cada corrida:** `cf auth whoami`, `bun run crawlers 2` (y 7 si hace falta), GSC con `/tmp/seo41/`, pedido de indexación para lo que cambió y no se releyó (máximo 4–5 URLs). Si el cambio no toca `updated`, mandar IndexNow a mano.
- **Para el dueño, en orden de impacto:** (1) links desde los sitios de los clientes hacia el caso o el hub; (2) Bing Webmaster Tools; (3) decidir si Apoyo Escolar RV se presenta con 22.000+ registrados o con los 18.700 que publica el cliente; (4) `sameAs` con más perfiles reales y autor con nombre; (5) el commit `6ce459f` con atribución y los montos de comisión de Hotmart en el pilar.
- No tocar: protección ES/EN (#59, 12-23), guía de apuntes (#54), cobros (#56), casos (#52, #55, #57, #58), evals ES/EN (#53), corrección ES/EN (12-16), migración ES/EN (12-22), nota de costo ES/EN (consolidada), redirecciones e índice de soluciones (consolidados), páginas de servicio de evaluación (cerradas).

### Evolución desde el inicio del log

| Corrida | Ventana 28 d | Clics | Impresiones | Posición |
|---|---|---|---|---|
| 1 (10-05) | 09-07 → 10-05 | 4 | ~85 | ~7 (90 d: 29,5) |
| 2 (10-06) | 09-08 → 10-05 | 4 | 77 | 15,1 |
| 6 (10-12) | 09-14 → 10-11 | 5 | 89 | 12,3 |
| 11 (10-19) | 09-21 → 10-18 | 6 | 103 | 8,6 |
| 13 (10-21) | 09-23 → 10-20 | 8 | 107 | 8,8 |
| 16 (10-26) | 09-28 → 10-25 | 6 | 119 | 9,3 |
| 20 (10-30) | 10-02 → 10-29 | 7 | 158 | 7,9 |
| 22 (11-03) | 10-06 → 11-02 | 7 | 182 | ~7,0 |
| 24 (11-05) | 10-08 → 11-04 | 6 | 214 | 8,8 (6,9 sin el 11-04) |
| 26 (11-09) | 10-12 → 11-08 | 5 | 248 | 8,4 (6,8 sin el 11-04) |
| 28 (11-11) | 10-14 → 11-10 | 4 | 272 | 8,4 (7,0 sin el 11-04) |
| 30 (11-13) | 10-16 → 11-12 | 4 | 295 | 8,5 (7,2 sin el 11-04) |
| 31 (11-16) | 10-19 → 11-15 | 3 | 328 | 8,3 (7,1 sin el 11-04) |
| 32 (11-17) | 10-20 → 11-16 | 3 | 346 | 8,6 (7,5 sin el 11-04) |
| 33 (11-18) | 10-21 → 11-17 | 2 | 362 | 8,8 (7,7 sin el 11-04) |
| 34 (11-19) | 10-22 → 11-18 | 2 | 370 | 8,7 (7,7 sin el 11-04) |
| 35 (11-20) | 10-23 → 11-19 | 2 | 380 | 9,2 (8,3 sin el 11-04) |
| 36 (11-23) | 10-26 → 11-22 | 3 | 398 | 9,6 |
| 37 (11-24) | 10-27 → 11-23 | 2 | 408 | 10,3 |
| 38 (11-25) | 10-28 → 11-24 | 2 | 409 | 10,6 |
| 39 (11-26) | 10-29 → 11-25 | 2 | 412 | 10,7 |
| 40 (11-27) | 10-30 → 11-26 | 2 | 419 | 11,9 |
| 41 (11-30) | 11-02 → 11-29 | 2 | 478 | 13,8 |
| 42 (12-01) | 11-03 → 11-30 | 2 | 480 | 14,2 |
| 43 (12-02) | 11-04 → 12-01 | 2 | 489 | 14,0 |
| 44 (12-03) | 11-05 → 12-02 | 3 | 490 | 13,9 |
| 45 (12-04) | 11-06 → 12-03 | 3 | 524 | 15,4 |
| 46 (12-07) | 11-09 → 12-06 | 3 | 562 | 16,2 |
| 47 (12-08) | 11-10 → 12-07 | 3 | 571 | 16,3 |
| 48 (12-09) | 11-11 → 12-08 | 3 | 580 | 16,5 |

---

## 2026-12-10 — Corrida 49

GSC salió de la API directa con los scripts de `/tmp/seo41/`.

### Métricas generales (GSC, datos hasta 2026-12-09; el 12-08 y el 12-09 son preliminares)

| Ventana | Clics | Impresiones | CTR | Posición |
|---|---|---|---|---|
| Últimos 28 d (11-12 → 12-09) | 4 | 597 | 0,7 % | 16,5 |
| 28 d anteriores (10-15 → 11-11) | 4 | 286 | 1,4 % | 8,6 |
| Últimos 7 d (12-03 → 12-09) | 1 | 199 | 0,5 % | 18,4 |
| 7 d anteriores (11-26 → 12-02) | 1 | 172 | 0,6 % | 20,3 |

- **28 d: 597 impresiones, récord (580 ayer), 2,1 veces los 28 d anteriores. Los clics se emparejan por primera vez desde la corrida 26 (4 contra 4).** El clic nuevo es del 12-09: "lu apuntes" → caso Lu Apuntes ES (Argentina, mobile).
- La posición de la semana mejora de 20,3 a 18,4. Los últimos tres días están en pos 11,6, 15,4 y 13,9, contra 19–27 la semana anterior.
- **Primera señal del #59: "download protection for courses" en pos 7 el 12-09 (2 imp), el mismo día en que Google releyó protección EN con el title nuevo.** Venía en 14,5–19. Un día no alcanza; la revisión sigue el 12-23. En la semana: 8 imp en pos 13,9 (17 en 28 d en pos 16,6).
- **Cobros EN: 10 imp en la semana en pos 12,1** (4 en pos 50,2 la anterior), todas con queries anónimas. Está en ventana (#56) y Google todavía no leyó el cambio del 12-07: ver Envíos.
- Query de universidad (nota de costo EN): 15 imp en la semana en pos 2,2, sin clic. Desde el 11-06 la nota suma 161 impresiones y 1 clic. Esta query y "are automatic maths scoring engines accurate with equivalent answers…" (corrección EN, pos 2,7) son preguntas largas y conversacionales: tienen la forma de las consultas que arma el modo IA de Google, donde aparecer cuenta como impresión casi sin clics. Se sigue con el criterio del #44 (reabrir solo si cae de pos 5 de forma sostenida).
- Familia "apuntes": la guía ES sigue con "vender apuntes" (11) y "vender apuntes digitales" (9). La EN suma "sell my notes" (26). El caso sigue con "venta de apuntes" (8,5) y "venta de apuntes universitarios" (10). Todavía no se pisan en la misma query.
- Dispositivo (7 d): desktop 110 imp en pos 15,1, mobile 86 en 23,1. Países: USA 53, Argentina 28 (el clic), España 16, México 10, Reino Unido 9.

### Revisión del día (12-10): SERP real del hub (OpenSEO, Google Argentina, desktop, profundidad 30)
- **"desarrollo de plataformas educativas a medida": vantalogics.com sigue fuera del top 30.** Tercera medición igual (11-19, 11-26 y hoy). Entre medio el hub se releyó (12-08), se sumaron dos guías del cluster que lo enlazan y los casos ganaron el párrafo de autoría (#52). Nada de eso lo movió. Se confirma la lectura de la corrida 39: el problema es de autoridad (links de otros dominios), no del on-page. **No se reescribe el hub.** La próxima medición sirve solo si cambia algo afuera del sitio.
- Línea de base del #59, misma herramienta (Google USA, desktop, profundidad 30): **"download protection for courses" → protección EN en pos 21**, vista en las 3 lecturas. GSC promedia 16,6 en 28 d y dio pos 7 el 12-09, así que la SERP real va un poco detrás. Se vuelve a medir el 12-23.

### Indexación (URL Inspection por la API)
- **Releídas después de los pedidos de ayer: protección EN (12-09, con el title del #59) y SIED ES (12-09, con el #58).**
- **Dr. La Rosa EN sigue en el 09-30 (71 días)** aunque se pidió ayer y antes. Tiene los mismos 6 links internos que SIED EN y que la versión ES, que se releyeron. No es un problema de enlazado. No se repite el pedido antes del 12-14.
- También releídas: Lu Apuntes ES y EN, SIED EN y `/casos/` (12-09); Dr. La Rosa ES, `/en/cases/`, hub ES, protección ES y corrección EN (12-08); guías de apuntes ES y EN (12-07). Todas "Submitted and indexed" con canonical propio.
- **Cobros EN sigue en el 11-28**, sin leer el #56 (12-07).

### Crawlers (`bun run crawlers 2`, 12-08 → 12-10)
- `cf auth whoami` sin errores.
- OAI-SearchBot: protección EN (2 hoy), sigue en su ciclo diario.
- **ChatGPT-User: cobros ES, home y Apoyo Escolar RV EN (12-09).** Es la primera vez que ChatGPT-User abre cobros ES.
- PerplexityBot: tutor o búsqueda semántica EN (12-09, primera vez) y nota de costo EN (hoy). DuckAssistBot: evals EN (12-09). **ClaudeBot y GPTBot: ninguna página en 2 días.**
- Googlebot: 43 rutas en 2 días, entre ellas los 4 casos, protección EN y la guía de apuntes ES. Ritmo normal.
- bingbot: 14 rutas (cobros ES, hub EN, SIED, Dr. La Rosa, `/casos/` y `/en/cases/`, protección EN).
- Los pedidos a `/.env`, `/.git/config`, `/.aws/credentials` y `/wp-config.php` con user agent de ChatGPT-User o de Googlebot son escáneres que falsifican el bot. Todos dan 404 o 403.

### Auditoría técnica
- Crawl de producción: 50/50 URLs del sitemap con 200, canonical self, un H1, sin `noindex` y con JSON-LD que parsea. robots.txt y llms.txt responden 200. El `<title>` del #59 está en producción.
- Links internos de los casos: los 8 tienen 6 links de contenido entrantes cada uno, simétrico ES/EN.

### GEO / SERP (web search US)
- "how much does it cost to add AI tutoring to our university per student": la respuesta generada cita a ibl.ai, OpenEduCat, un estudio de Stanford y un ensayo del Reino Unido. No aparecemos (el bloqueo de Bing de siempre). La respuesta termina con "preguntá si el precio es por asiento o por uso" y "el uso conviene cuando solo una parte de los alumnos lo usa mucho". Es justo la sección "inscriptos no es lo mismo que activos" que agregó el #44: el contenido ya cubre lo que se cita, lo que falta es estar en el índice de Bing.
- "cómo vender apuntes online sin que los compartan": Sellfy, Payhip, Shopify Community y notas de blogs. La respuesta generada dice que "ninguno garantiza que no se compartan" y que la marca de agua sirve "para disuadir y rastrear". La guía de apuntes (#54) responde eso con datos de un caso real, pero no aparece en este buscador.

### Cambios
- **Ninguno en el sitio.** No se alcanzó ningún umbral nuevo. Todas las páginas con señal están en ventana: protección (#59, 12-23), cobros (#56, 12-22), casos (#52, 12-14), corrección (12-16), evals (#53, 12-18), migración (#48, 12-22) y la guía de apuntes (#54, 2027-01-04). El hub no se movió con tres semanas de cambios internos, así que reescribirlo no se justifica con datos.

### Envíos
- **`request_indexing` (cuenta 0): cobros EN, aceptada.** Tiene el #56 sin leer y las impresiones subieron de 4 a 10 en la semana. Una sola URL para no gastar la cuota que comparten las rutinas de Apoyo Escolar RV y NCLEX.
- No hubo deploy, así que no se mandó IndexNow ni se reenvió el sitemap.

### Pendientes / hipótesis para próximas corridas
- **12-11**: ver si cobros EN se releyó y si "download protection for courses" se sostiene en pos ≤ 10 con los datos del 12-10. **12-14**: #52 (casos) y Dr. La Rosa EN (si sigue en el 09-30, pedirla una vez más). **12-16**: corrección ES/EN. **12-18**: #53 (evals). **12-22**: #48 (migración), #56 (cobros), #57 y #58. **12-23**: #59 (GSC y SERP real de OpenSEO, USA, profundidad 30, línea de base pos 21). **2027-01-04**: #54.
- SERP real del hub: no volver a medirla hasta que haya un link externo nuevo hacia el sitio.
- Umbrales vigentes: ninguno abierto. Se anotan las queries con "membresía" (pos 80+). No se persiguen "ai tuition management", "migrate from engrade pro", "auto-marked quizzes" ni "homework".
- **Cada corrida:** `cf auth whoami`, `bun run crawlers 2` (y 7 si hace falta), GSC con `/tmp/seo41/`, pedido de indexación para lo que cambió y no se releyó (máximo 4–5 URLs). Si el cambio no toca `updated`, mandar IndexNow a mano.
- **Para el dueño, en orden de impacto (sin cambios):** (1) links desde los sitios de los clientes hacia el caso o el hub: con tres mediciones planas del hub, es lo único que queda por probar para la keyword principal; (2) Bing Webmaster Tools, porque las respuestas generadas citan lo que nuestras guías ya cubren y no aparecemos; (3) decidir si Apoyo Escolar RV se presenta con 22.000+ registrados o con los 18.700 que publica el cliente; (4) `sameAs` con más perfiles reales y autor con nombre; (5) el commit `6ce459f` con atribución y los montos de comisión de Hotmart en el pilar.
- No tocar: protección ES/EN (#59, 12-23), guía de apuntes (#54), cobros (#56), casos (#52, #55, #57, #58), evals ES/EN (#53), corrección ES/EN (12-16), migración ES/EN (12-22), nota de costo ES/EN (consolidada), hub (autoridad, no on-page), redirecciones e índice de soluciones (consolidados), páginas de servicio de evaluación (cerradas).

### Evolución desde el inicio del log

| Corrida | Ventana 28 d | Clics | Impresiones | Posición |
|---|---|---|---|---|
| 1 (10-05) | 09-07 → 10-05 | 4 | ~85 | ~7 (90 d: 29,5) |
| 2 (10-06) | 09-08 → 10-05 | 4 | 77 | 15,1 |
| 6 (10-12) | 09-14 → 10-11 | 5 | 89 | 12,3 |
| 11 (10-19) | 09-21 → 10-18 | 6 | 103 | 8,6 |
| 13 (10-21) | 09-23 → 10-20 | 8 | 107 | 8,8 |
| 16 (10-26) | 09-28 → 10-25 | 6 | 119 | 9,3 |
| 20 (10-30) | 10-02 → 10-29 | 7 | 158 | 7,9 |
| 22 (11-03) | 10-06 → 11-02 | 7 | 182 | ~7,0 |
| 24 (11-05) | 10-08 → 11-04 | 6 | 214 | 8,8 (6,9 sin el 11-04) |
| 26 (11-09) | 10-12 → 11-08 | 5 | 248 | 8,4 (6,8 sin el 11-04) |
| 28 (11-11) | 10-14 → 11-10 | 4 | 272 | 8,4 (7,0 sin el 11-04) |
| 30 (11-13) | 10-16 → 11-12 | 4 | 295 | 8,5 (7,2 sin el 11-04) |
| 31 (11-16) | 10-19 → 11-15 | 3 | 328 | 8,3 (7,1 sin el 11-04) |
| 32 (11-17) | 10-20 → 11-16 | 3 | 346 | 8,6 (7,5 sin el 11-04) |
| 33 (11-18) | 10-21 → 11-17 | 2 | 362 | 8,8 (7,7 sin el 11-04) |
| 34 (11-19) | 10-22 → 11-18 | 2 | 370 | 8,7 (7,7 sin el 11-04) |
| 35 (11-20) | 10-23 → 11-19 | 2 | 380 | 9,2 (8,3 sin el 11-04) |
| 36 (11-23) | 10-26 → 11-22 | 3 | 398 | 9,6 |
| 37 (11-24) | 10-27 → 11-23 | 2 | 408 | 10,3 |
| 38 (11-25) | 10-28 → 11-24 | 2 | 409 | 10,6 |
| 39 (11-26) | 10-29 → 11-25 | 2 | 412 | 10,7 |
| 40 (11-27) | 10-30 → 11-26 | 2 | 419 | 11,9 |
| 41 (11-30) | 11-02 → 11-29 | 2 | 478 | 13,8 |
| 42 (12-01) | 11-03 → 11-30 | 2 | 480 | 14,2 |
| 43 (12-02) | 11-04 → 12-01 | 2 | 489 | 14,0 |
| 44 (12-03) | 11-05 → 12-02 | 3 | 490 | 13,9 |
| 45 (12-04) | 11-06 → 12-03 | 3 | 524 | 15,4 |
| 46 (12-07) | 11-09 → 12-06 | 3 | 562 | 16,2 |
| 47 (12-08) | 11-10 → 12-07 | 3 | 571 | 16,3 |
| 48 (12-09) | 11-11 → 12-08 | 3 | 580 | 16,5 |
| 49 (12-10) | 11-12 → 12-09 | 4 | 597 | 16,5 |

---

## 2026-12-11 — Corrida 50

GSC salió de la API directa con los scripts de `/tmp/seo41/` (`uv run -q --with google-api-python-client --with google-auth python -I`).

### Métricas generales (GSC, datos hasta 2026-12-10; el 12-09 y el 12-10 son preliminares)

| Ventana | Clics | Impresiones | CTR | Posición |
|---|---|---|---|---|
| Últimos 28 d (11-13 → 12-10) | 5 | 622 | 0,8 % | 16,7 |
| 28 d anteriores (10-16 → 11-12) | 4 | 298 | 1,3 % | 8,5 |
| Últimos 7 d (12-04 → 12-10) | 2 | 190 | 1,1 % | 15,2 |
| 7 d anteriores (11-27 → 12-03) | 1 | 197 | 0,5 % | 21,2 |

- **28 d: 622 impresiones y 5 clics, los dos récords del log en esta ventana** (597 y 4 ayer). Los clics superan a los de los 28 d anteriores (5 contra 4); ayer estaban empatados.
- **La posición semanal mejora de 21,2 a 15,2.** El 12-10 fue el mejor día del log en impresiones desde el pico del 12-03: 41 imp en pos 13,8, con 1 clic (Dr. La Rosa ES, query anónima).
- **#59 se sostiene: "download protection for courses" en pos 7 (12-09) y pos 6 (12-10), 2 imp cada día.** Antes del title nuevo estaba en 14,5–19. En la semana: 9 imp en pos 11,6. Revisión formal el 12-23 (GSC + SERP real, línea de base pos 21).
- Guía de apuntes EN: 18 imp en la semana en pos 14,6, con cinco variantes nuevas ("sell note online" pos 8, "buying and selling notes" 2, "sell your notes online" 22, "sell my notes" 27, "how to buy and sell notes" 37). La ES: 6 imp en pos 13,2. El caso Lu Apuntes sigue con "venta de apuntes" y "vender apuntes online" en pos 10. Todavía no se pisan en la misma query. Rendimiento el 2027-01-04.
- Cobros EN: 6 imp en la semana en pos 4,0.
- Query de universidad (nota de costo EN): 14 imp en la semana en pos 2,8 (56 en 28 d en pos 2,3), sin clic. Criterio del #44.
- "plataforma sied" → caso SIED: 8 imp en la semana en pos 8,4 (12 en 28 d). Es navegacional hacia el sitio del cliente: no se persigue un clic ahí.
- Evals ES: "tutorial de evaluación de agente" 3 imp en pos 26 (15 en 28 d en pos 24,6). Igual que antes del #53; se evalúa el 12-18.
- Dispositivo (7 d): desktop 111 imp en pos 15,9, mobile 77 en 14,2 (mobile queda mejor que desktop en posición esta semana, arrastrado por los casos en búsquedas de marca; en la corrida 49 daba 23,1). Países: USA 54, Argentina 27 (1 clic), España 18, México 9, Reino Unido 9, Colombia 8.

### Revisión del día (12-11)
- **Cobros EN releída el 12-10** (pedido manual de ayer), con el #56. Googlebot la pidió 2 veces ese día.
- "download protection for courses" se sostiene en pos ≤ 10 con los datos del 12-10: cumplido (ver arriba).

### Indexación (URL Inspection por la API)
- Todas "Submitted and indexed" con canonical propio: cobros EN (12-10), protección EN (12-09), cobros ES (12-08), guías de apuntes ES y EN (12-07), home (12-04), home EN (11-26).
- **Dr. La Rosa EN sigue en el 09-30 (72 días).** Tiene 6 links internos entrantes (home EN, `/en/cases/`, los otros 3 casos EN, hub EN), igual que los demás casos. No se repite el pedido antes del 12-14, como estaba previsto.

### Crawlers (`bun run crawlers 2`, 12-09 → 12-11)
- `cf auth whoami` sin errores.
- OAI-SearchBot: protección EN (2 hoy), sigue en su ciclo diario.
- ChatGPT-User: cobros ES, home y Apoyo Escolar RV EN (12-09). El resto son escáneres que falsifican el user agent (`/.env*`, `/.aws/credentials`, `/wp-config.php`), todos 403/404.
- PerplexityBot: tutor o búsqueda semántica EN (12-09) y nota de costo EN (12-10). GPTBot: home (12-10). **ClaudeBot y DuckAssistBot: nada en 2 días.**
- Googlebot: 23 rutas, entre ellas cobros EN, las dos notas de evals, corrección ES, los casos y la guía de apuntes ES. Ritmo normal.

### Auditoría técnica
- Crawl de producción (`audit.py`): 50/50 URLs del sitemap con 200, canonical self, un H1, sin `noindex` y JSON-LD que parsea. robots.txt y llms.txt 200.
- Links entrantes de contenido: Dr. La Rosa EN 6, guía de apuntes EN 7.

### GEO / SERP (web search US)
- "sell study notes online how to stop people sharing the PDF": foros de Adobe y Udemy, plugins de Moodle (Secure PDF, PDF Protect) y la página de un vendedor de DRM de documentos. La respuesta generada concluye que un PDF descargado no se puede bloquear y que lo más fuerte es mostrar la página como imagen dentro de un visor propio. Es lo que la guía de apuntes explica con el caso de Lu Apuntes (lectura sin descarga con los datos del comprador). No aparecemos (bloqueo de Bing de siempre).
- "plataforma SIED educación médica": devuelve el SIED de la Universidad de Mar del Plata y plataformas mexicanas; ni el sitio del cliente ni nuestro caso. Confirma que la query "plataforma sied" de GSC es ambigua y navegacional.

### Cambios
- **Ninguno en el sitio.** Las páginas con señal están todas en ventana: protección (#59, 12-23), cobros (#56, 12-22), casos (#52, 12-14), corrección (12-16), evals (#53, 12-18), migración (#48, 12-22) y guías de apuntes (#54, 2027-01-04). La señal de hoy (#59 en pos 6–7, la guía EN sumando variantes) pide esperar, no tocar.

### Envíos
- Sin deploy: no se mandó IndexNow ni se reenvió el sitemap.
- Sin `request_indexing`: no hay contenido cambiado sin releer, salvo Dr. La Rosa EN, que espera al 12-14.

### Pendientes / hipótesis para próximas corridas
- **12-14**: #52 (casos) y Dr. La Rosa EN (si sigue en el 09-30, pedirla una vez más). **12-16**: corrección ES/EN. **12-18**: #53 (evals; "tutorial de evaluación de agente" en pos ~25 como línea de base). **12-22**: #48 (migración), #56 (cobros, ES y EN ya releídas), #57 y #58. **12-23**: #59 (GSC y SERP real de OpenSEO, USA, profundidad 30, línea de base pos 21). **2027-01-04**: #54.
- SERP real del hub: no volver a medirla hasta que haya un link externo nuevo hacia el sitio.
- Umbrales vigentes: ninguno abierto. Se anotan las queries con "membresía" (pos 70+) y "plataforma sied" (navegacional). No se persiguen "ai tuition management", "migrate from engrade pro", "auto-marked quizzes" ni "homework".
- **Cada corrida:** `cf auth whoami`, `bun run crawlers 2` (y 7 si hace falta), GSC con `/tmp/seo41/` vía `uv run`, pedido de indexación para lo que cambió y no se releyó (máximo 4–5 URLs). Si el cambio no toca `updated`, mandar IndexNow a mano.
- **Para el dueño, en orden de impacto (sin cambios):** (1) links desde los sitios de los clientes hacia el caso o el hub; (2) Bing Webmaster Tools; (3) decidir si Apoyo Escolar RV se presenta con 22.000+ registrados o con los 18.700 que publica el cliente; (4) `sameAs` con más perfiles reales y autor con nombre; (5) el commit `6ce459f` con atribución y los montos de comisión de Hotmart en el pilar.
- No tocar: protección ES/EN (#59, 12-23), guía de apuntes (#54), cobros (#56), casos (#52, #55, #57, #58), evals ES/EN (#53), corrección ES/EN (12-16), migración ES/EN (12-22), nota de costo ES/EN (consolidada), hub (autoridad, no on-page), redirecciones e índice de soluciones (consolidados), páginas de servicio de evaluación (cerradas).

### Evolución desde el inicio del log

| Corrida | Ventana 28 d | Clics | Impresiones | Posición |
|---|---|---|---|---|
| 1 (10-05) | 09-07 → 10-05 | 4 | ~85 | ~7 (90 d: 29,5) |
| 2 (10-06) | 09-08 → 10-05 | 4 | 77 | 15,1 |
| 6 (10-12) | 09-14 → 10-11 | 5 | 89 | 12,3 |
| 11 (10-19) | 09-21 → 10-18 | 6 | 103 | 8,6 |
| 13 (10-21) | 09-23 → 10-20 | 8 | 107 | 8,8 |
| 16 (10-26) | 09-28 → 10-25 | 6 | 119 | 9,3 |
| 20 (10-30) | 10-02 → 10-29 | 7 | 158 | 7,9 |
| 22 (11-03) | 10-06 → 11-02 | 7 | 182 | ~7,0 |
| 24 (11-05) | 10-08 → 11-04 | 6 | 214 | 8,8 (6,9 sin el 11-04) |
| 26 (11-09) | 10-12 → 11-08 | 5 | 248 | 8,4 (6,8 sin el 11-04) |
| 28 (11-11) | 10-14 → 11-10 | 4 | 272 | 8,4 (7,0 sin el 11-04) |
| 30 (11-13) | 10-16 → 11-12 | 4 | 295 | 8,5 (7,2 sin el 11-04) |
| 31 (11-16) | 10-19 → 11-15 | 3 | 328 | 8,3 (7,1 sin el 11-04) |
| 32 (11-17) | 10-20 → 11-16 | 3 | 346 | 8,6 (7,5 sin el 11-04) |
| 33 (11-18) | 10-21 → 11-17 | 2 | 362 | 8,8 (7,7 sin el 11-04) |
| 34 (11-19) | 10-22 → 11-18 | 2 | 370 | 8,7 (7,7 sin el 11-04) |
| 35 (11-20) | 10-23 → 11-19 | 2 | 380 | 9,2 (8,3 sin el 11-04) |
| 36 (11-23) | 10-26 → 11-22 | 3 | 398 | 9,6 |
| 37 (11-24) | 10-27 → 11-23 | 2 | 408 | 10,3 |
| 38 (11-25) | 10-28 → 11-24 | 2 | 409 | 10,6 |
| 39 (11-26) | 10-29 → 11-25 | 2 | 412 | 10,7 |
| 40 (11-27) | 10-30 → 11-26 | 2 | 419 | 11,9 |
| 41 (11-30) | 11-02 → 11-29 | 2 | 478 | 13,8 |
| 42 (12-01) | 11-03 → 11-30 | 2 | 480 | 14,2 |
| 43 (12-02) | 11-04 → 12-01 | 2 | 489 | 14,0 |
| 44 (12-03) | 11-05 → 12-02 | 3 | 490 | 13,9 |
| 45 (12-04) | 11-06 → 12-03 | 3 | 524 | 15,4 |
| 46 (12-07) | 11-09 → 12-06 | 3 | 562 | 16,2 |
| 47 (12-08) | 11-10 → 12-07 | 3 | 571 | 16,3 |
| 48 (12-09) | 11-11 → 12-08 | 3 | 580 | 16,5 |
| 49 (12-10) | 11-12 → 12-09 | 4 | 597 | 16,5 |
| 50 (12-11) | 11-13 → 12-10 | 5 | 622 | 16,7 |

---

## 2026-12-14 — Corrida 51

GSC salió de la API directa con los scripts de `/tmp/seo41/` (`uv run -q --with google-api-python-client --with google-auth python -I`).

### Métricas generales (GSC, datos hasta 2026-12-13; el 12-12 y el 12-13 son preliminares)

| Ventana | Clics | Impresiones | CTR | Posición |
|---|---|---|---|---|
| Últimos 28 d (11-16 → 12-13) | 7 | 665 | 1,1 % | 17,2 |
| 28 d anteriores (10-19 → 11-15) | 3 | 329 | 0,9 % | 8,4 |
| Últimos 7 d (12-07 → 12-13) | 4 | 210 | 1,9 % | 15,0 |
| 7 d anteriores (11-30 → 12-06) | 1 | 187 | 0,5 % | 19,4 |

- **28 d: 7 clics y 665 impresiones, los dos récords del log** (5 y 622 el viernes). Los clics más que duplican a los 28 d anteriores (7 contra 3).
- **Semana: 4 clics, todos de casos.** Hubo 2 en "lu apuntes" (Argentina, mobile, 12-09 y 12-13), 1 en Dr. La Rosa ES y 1 en `/casos/` (query anónima). La posición semanal mejora de 19,4 a 15,0.
- **#59 sigue: "download protection for courses" 14 imp en la semana en pos 9,0** (22 en 28 d en pos 12,4). Revisión formal el 12-23.
- "tutorial de evaluación de agente" → evals ES: 12 imp en la semana en pos 26,2 (24 en 28 d). La demanda crece y la posición no cambia. Se evalúa el 12-18 (#53).
- Query de universidad (nota de costo EN): 9 imp en la semana en pos 3,8 (50 en 28 d en pos 2,5), sin clic. Criterio del #44.
- Guía de apuntes EN: 13 imp en la semana repartidas en 9 variantes ("notes selling website" pos 4, "buying and selling notes" 2, "sell note online" 8, "how to sell your notes" 9). Rendimiento el 2027-01-04.
- Dispositivo (7 d): desktop 116 imp en pos 15,0 (2 clics), mobile 91 en 15,1 (2 clics). Países: USA 55, Argentina 37 (los 2 clics de "lu apuntes"), España 16, México 14, Colombia 9, Reino Unido 9.

### Revisión: #52 (párrafo de autoría en los casos, 11-30)
- Casos, 28 d antes (11-02 → 11-29): 106 imp y 2 clics (3,8 imp/día). Después (12-01 → 12-13, 13 días): 82 imp y 3 clics (6,3 imp/día). En Google sube, pero el empuje viene de búsquedas de marca de los clientes ("lu apuntes"/"luapuntes" ~40 imp en 28 d, "plataforma sied" 13), que dependen de la demanda de cada marca y no del párrafo. Además Lu Apuntes cambió de datos el 12-07 (#55).
- Rastreo: los 8 casos se releyeron con la versión nueva (12-08 → 12-12), salvo Dr. La Rosa EN.
- GEO: en web search (US), "quién desarrolló la plataforma de Lu Apuntes" y "Academia Dr. La Rosa plataforma online de salud" no devuelven ni a los clientes ni a nosotros. Ese buscador no tiene ningún dato de estas marcas, así que el #52 no se puede medir ahí.
- **Veredicto: se consolida.** Es neutral o positivo y no tiene costo. No se toca más.

### Revisión: Dr. La Rosa EN
- URL Inspection: sigue en el 09-30 (75 días). Las otras 7 versiones de los casos se releyeron entre el 12-08 y el 12-12. Comparé su `<head>` con SIED EN: mismo canonical, mismos hreflang, mismo robots y 344 palabras contra 331. Tiene los mismos 6 links internos. No hay diferencia técnica.
- **`request_indexing` (cuenta 0): aceptada**, como estaba previsto.

### Hallazgo: Bing Webmaster Tools (#60)
- **El sitio no estaba dado de alta, pero Bing ya lo tiene indexado.** La cuenta de Bing Webmaster del Chrome compartido (la del usuario) tenía apoyoescolarrv.com, app.apoyoescolarrv.com, nclexfirsttry.com, uselearnbase.com y girlymode.app, pero no vantalogics.com. Lo agregué a mano (sin importar desde GSC, para no darle a Bing acceso por OAuth) y lo verifiqué con el meta tag `msvalidate.01`.
- **Site Explorer: 73 URLs indexadas, 5 con aviso, 1 excluida y 0 errores.** Desde octubre el log daba por hecho que "no estamos en el índice de Bing", pero eso salía de búsquedas `site:` bloqueadas con captcha. **Lo que falla es el ranking, no la indexación.** Hay que corregir esa lectura: las respuestas generadas que no nos citan no se explican porque falte el índice, sino por la autoridad y la competencia en cada query.
- Search Performance en Bing, 10-22 → 12-12: **11 impresiones y 0 clics**. Es la primera medición directa.
- AI Performance (citas en Copilot y partners), mismo período: **0 citas**. Queda como línea de base.
- Sitemap: ya figuraba (Bing lo había descubierto el 10-24, última lectura el 12-10, 50 URLs). Lo reenvié hoy.
- URL Inspection en Bing: indexadas la nota de costo EN, hub ES y EN, protección EN, Lu Apuntes ES, Dr. La Rosa EN y corrección EN. **Las guías de apuntes ES y EN figuraban como "Discovered but not crawled"** desde el 12-07. Pedí su indexación desde Bing (las dos aceptadas; la cuota es de 100 URLs por día).
- Avisos de Bing: "Title too long" en la nota de costo EN y en Lu Apuntes ES, y "Meta description too long or too short" en la nota de costo EN. No se tocan: la nota de costo está consolidada en Google en pos 2–4 y el aviso es de Bing. También marca `alt` vacío en logos de clientes (ver #61).
- Cómo usarlo: la búsqueda de URL de Bing no toma el texto escrito por CDP. Hay que setear el valor con el setter nativo de `HTMLInputElement` más un evento `input`, y después hacer clic en "Inspect".

### Crawlers (`bun run crawlers 3`, 12-11 → 12-14)
- `cf auth whoami` sin errores.
- OAI-SearchBot: protección EN (3 hoy), sigue en su ciclo diario.
- ChatGPT-User: cobros ES y home (12-13). El resto son escáneres que falsifican el user agent (`/.env*`, `/.aws/credentials`, `/config.*`), todos 404.
- PerplexityBot: nota de costo EN (12-11). GPTBot: 3 pedidos, ninguna página. **ClaudeBot, Claude-User y DuckAssistBot: nada.**
- bingbot: 15 rutas (cobros ES, evals ES y EN, protección ES y EN, hub EN, Apoyo Escolar RV EN, Dr. La Rosa EN). Los 301 son pedidos por http que redirigen a https.
- Googlebot: 31 rutas, entre ellas Lu Apuntes ES y EN, SIED EN, Apoyo Escolar RV ES y EN, migración EN y el hub EN. Ritmo normal.

### Indexación (URL Inspection de Google por la API)
- Todas "Submitted and indexed" con canonical propio: casos ES (Dr. La Rosa 12-08; Lu Apuntes, Apoyo Escolar RV y SIED 12-09), casos EN (Lu Apuntes y SIED 12-09, Apoyo Escolar RV 12-12), protección EN (12-09), migración ES (12-08), **migración EN (12-13)** y evals ES (12-09).
- Dr. La Rosa EN: 09-30 (ver arriba).

### Auditoría técnica
- Crawl de producción (`audit.py`): 50/50 URLs del sitemap con 200, canonical self, un H1, sin `noindex` y JSON-LD que parsea. robots.txt y llms.txt 200. El meta `msvalidate.01` y los `alt` nuevos están en producción.

### Cambios

| # | URL | Qué cambió | Por qué (dato) | Hipótesis | Métrica a mirar | Revisión |
|---|---|---|---|---|---|---|
| 60 | Todo el sitio (`src/layouts/main.astro`) + Bing Webmaster Tools | Meta `msvalidate.01` en el `<head>`. Sitio agregado y verificado en la cuenta de Bing Webmaster del usuario, sitemap reenviado y pedido de indexación en Bing de las dos guías de apuntes. | Bing Webmaster era la tarea pendiente número 2 desde octubre. Las respuestas generadas basadas en Bing citan contenido que nuestras guías cubren, y no aparecemos. Las dos guías de apuntes figuraban "Discovered but not crawled" en Bing. | Con el sitio verificado tenemos datos de Bing (impresiones, citas en Copilot, cobertura) y podemos pedir indexación sin depender de IndexNow. Que las guías de apuntes entren al índice de Bing en una semana. | Estado de las guías en Bing; impresiones en Bing (línea de base: 11 en 52 días); citas en AI Performance (línea de base: 0); URLs indexadas (línea de base: 73). | 2026-12-21 |
| 61 | `/casos/*` y `/en/cases/*` (`CaseStudyPage.astro`) | El logo del cliente usa el nombre del cliente como `alt` cuando `logoAlt` está vacío (Lu Apuntes y Dr. La Rosa). Se sacó el `aria-label` del `div`, que los lectores de pantalla ignoran. Las tarjetas (`CaseCard.astro`) siguen con `alt=""` porque llevan el nombre en texto al lado. | Bing marca "Alt attribute for images is missing" en Dr. La Rosa EN. En la página del caso el logo no tiene texto al lado, así que el `alt` vacío dejaba la imagen sin nombre. | Ninguna sobre tráfico: es accesibilidad y asociación de la imagen con la marca del cliente. | Que el aviso de Bing desaparezca de los casos. | 2026-12-21 |

- No se tocó contenido: las páginas con señal están en ventana. `updated` no cambió, así que el CI no mandó IndexNow ("no URL changed").

### Envíos
- Deploys por push a `main`: `eb2162e` (run 49282176482) y el de `alt` (run 49284455302), los dos ok.
- Google `request_indexing` (cuenta 0): Dr. La Rosa EN, aceptada.
- Bing: sitemap reenviado; indexación pedida para `/plataformas-educativas/vender-apuntes-online/` y `/en/education-platforms/sell-study-notes-online/`.

### Pendientes / hipótesis para próximas corridas
- **12-15**: ver si Dr. La Rosa EN se releyó. **12-16**: corrección ES/EN. **12-18**: #53 (evals; "tutorial de evaluación de agente" 24 imp en 28 d en pos ~25). **12-21**: #60 y #61 en Bing. **12-22**: #48 (migración; la EN ya se releyó el 12-13), #56, #57 y #58. **12-23**: #59 (GSC + SERP real de OpenSEO, USA, profundidad 30, línea de base pos 21). **2027-01-04**: #54.
- **Bing Webmaster entra en la rutina:** en cada corrida, mirar Search Performance y AI Performance de vantalogics.com y pedir indexación en Bing de lo que cambie (cuota de 100 URLs por día, no comparte cupo con Google). Antes de reescribir una página "porque no la cita ChatGPT", verificar en Bing si está indexada y en qué posición.
- SERP real del hub: no volver a medirla hasta que haya un link externo nuevo.
- Umbrales vigentes: ninguno abierto. Se anotan las queries con "membresía" (pos 45+) y "plataforma sied" (navegacional). No se persiguen "ai tuition management", "migrate from engrade pro", "auto-marked quizzes" ni "homework".
- **Cada corrida:** `cf auth whoami`, `bun run crawlers 2` (y 7 si hace falta), GSC con `/tmp/seo41/` vía `uv run`, Bing Webmaster (rendimiento y citas), pedido de indexación para lo que cambió y no se releyó (Google: máximo 4–5 URLs; Bing: sin ese límite).
- **Para el dueño, en orden de impacto:** (1) links desde los sitios de los clientes hacia el caso o el hub: Bing también lo marca como su recomendación principal ("not enough inbound links from high quality domains"); (2) decidir si Apoyo Escolar RV se presenta con 22.000+ registrados o con los 18.700 que publica el cliente; (3) `sameAs` con más perfiles reales y autor con nombre; (4) el commit `6ce459f` con atribución y los montos de comisión de Hotmart en el pilar. ~~Bing Webmaster Tools~~: hecho el 12-14.
- No tocar: protección ES/EN (#59, 12-23), guía de apuntes (#54), cobros (#56), casos (#52 consolidado; #55, #57, #58, #61), evals ES/EN (#53), corrección ES/EN (12-16), migración ES/EN (12-22), nota de costo ES/EN (consolidada), hub (autoridad, no on-page), redirecciones e índice de soluciones (consolidados), páginas de servicio de evaluación (cerradas).

### Evolución desde el inicio del log

| Corrida | Ventana 28 d | Clics | Impresiones | Posición |
|---|---|---|---|---|
| 1 (10-05) | 09-07 → 10-05 | 4 | ~85 | ~7 (90 d: 29,5) |
| 6 (10-12) | 09-14 → 10-11 | 5 | 89 | 12,3 |
| 11 (10-19) | 09-21 → 10-18 | 6 | 103 | 8,6 |
| 13 (10-21) | 09-23 → 10-20 | 8 | 107 | 8,8 |
| 20 (10-30) | 10-02 → 10-29 | 7 | 158 | 7,9 |
| 26 (11-09) | 10-12 → 11-08 | 5 | 248 | 8,4 (6,8 sin el 11-04) |
| 31 (11-16) | 10-19 → 11-15 | 3 | 328 | 8,3 (7,1 sin el 11-04) |
| 36 (11-23) | 10-26 → 11-22 | 3 | 398 | 9,6 |
| 41 (11-30) | 11-02 → 11-29 | 2 | 478 | 13,8 |
| 46 (12-07) | 11-09 → 12-06 | 3 | 562 | 16,2 |
| 49 (12-10) | 11-12 → 12-09 | 4 | 597 | 16,5 |
| 50 (12-11) | 11-13 → 12-10 | 5 | 622 | 16,7 |
| 51 (12-14) | 11-16 → 12-13 | 7 | 665 | 17,2 |

(Tabla completa corrida por corrida en la corrida 50. Bing, primera medición: 11 impresiones, 0 clics y 0 citas en Copilot entre el 10-22 y el 12-12; 73 URLs indexadas.)

---

## 2026-12-15 — Corrida 52

GSC salió de la API directa. `/tmp/seo41/` ya no existe, así que los scripts se rehicieron en una ruta persistente: `/root/.local/share/vantalogics-seo/` (ver Herramientas).

### Métricas generales (GSC, datos hasta 2026-12-14; el 12-13 y el 12-14 son preliminares)

| Ventana | Clics | Impresiones | CTR | Posición |
|---|---|---|---|---|
| Últimos 28 d (11-17 → 12-14) | 6 | 682 | 0,9 % | 17,4 |
| 28 d anteriores (10-20 → 11-16) | 4 | 348 | 1,1 % | 8,6 |
| Últimos 7 d (12-08 → 12-14) | 4 | 224 | 1,8 % | 15,7 |
| 7 d anteriores (12-01 → 12-07) | 1 | 193 | 0,5 % | 18,6 |

- **28 d: 682 impresiones, récord (665 ayer), casi el doble de los 28 d anteriores.** Los clics pasan de 7 a 6 porque uno salió de la ventana.
- **La guía de apuntes EN (#54) ya es la página con más impresiones de la semana: 41 en pos 15,9, con su primer clic, a los 8 días de publicada.** Las guías de migración, protección y cobros tenían entre 1 y 3 impresiones en sus primeras dos semanas. La ES suma 10 en pos 13,3.
- **#59: "download protection for courses" 16 imp en la semana en pos 7,2** (5 en pos 17,2 la anterior). Revisión formal el 12-23.
- Lu Apuntes ES: 32 imp y 2 clics (8 y 0 la anterior), por "lu apuntes" (16 imp en pos 10,1).
- "tutorial de evaluación de agente" → evals ES: 12 imp en pos 26,2, sin cambio. Se evalúa el 12-18.
- Query de universidad (nota de costo EN): 7 imp en pos 3,9 (16 en pos 1,4 la anterior). Dentro del criterio del #44 (reabrir si cae de pos 5 de forma sostenida).
- Corrección ES: 2 imp (7 la anterior). Corrección EN: 11 en pos 28,8 (28 la anterior). Se evalúan mañana.
- Canibalización: solo "luapuntes", la marca del cliente, aparece con 5 URLs propias. No se actúa.
- Dispositivo (7 d): desktop 116 imp en pos 14,2, mobile 104 en 17,6. Países: USA 54, Argentina 42, España 18, México 14.

### Hallazgo: la guía de apuntes había quedado desactualizada en 8 días
- El repo de Lu Apuntes cambió la lectura entre el 12-12 y el 12-14 (`bec6002`, `f6e45ed`): el servidor dibuja cada página y manda una imagen. Ya no existe la ruta que entregaba el PDF por tramos. Está en producción: el JS público de luapuntes.com pide `/files/…/pages/…`.
- La guía decía "el visor la va pidiendo por tramos" y "ahora pide solo los tramos que necesita". Era falso desde ayer, en la página que más crece.
- El cambio es además la respuesta a lo que preguntan los buscadores. En la corrida 50 la respuesta generada para "sell study notes online how to stop people sharing the PDF" ya concluía que lo más fuerte es mostrar la página como imagen. Hoy "PDF viewer without download button can students still save the file" concluye lo mismo y cita un plugin de Moodle (Secure PDF), foros de Canvas y de Adobe. No encontré a nadie que lo cuente con un caso en producción.

### Cambios

| # | URL | Qué cambió | Por qué (dato) | Hipótesis | Métrica a mirar | Revisión |
|---|---|---|---|---|---|---|
| 62 | `/plataformas-educativas/vender-apuntes-online/` + `/en/education-platforms/sell-study-notes-online/` | **Dato vencido corregido y sección reescrita**: "La lectura: páginas como imagen en lugar de un PDF". Cuenta por qué un visor que recibe el PDF no alcanza aunque esconda el botón, con una tabla de tres formas de entrega, lo que pasa a resolver el servidor (nitidez, búsqueda, enlaces, topes) y el costo (no se selecciona texto, no lo lee un lector de pantalla). FAQ nueva: "¿Alcanza con sacar el botón de descarga del visor?". Se actualizan `answer`, la FAQ de compartir PDFs, una fila de la tabla de fallas y la prueba 4. `updated: 2026-12-15`. Title, meta y H1 sin cambios. | Error de datos, así que se toca aunque estuviera en ventana. 41 imp en la semana la EN. | La página conserva las queries de "sell notes" y suma alguna sobre evitar la descarga o compartir PDFs. | Impresiones y posición de las dos URLs; queries con "pdf", "download", "share", "compartir" o "descargar". | 2027-01-04 (junto con el #54) |

- **No se publicó** la marca oculta que agregó el cliente el 12-12 ni los valores de los topes: contarlo ayuda a esquivarlos.
- **Protección ES/EN no se tocó.** No dice nada falso (la parte de PDFs describe a Apoyo Escolar RV) y el #59 se mide el 12-23. Ese día, si el title funcionó, sumar ahí una sección corta sobre páginas como imagen, con link a la guía.

### Indexación (URL Inspection de Google por la API, las 50 URLs del sitemap)
- **50 de 50 "Submitted and indexed" con canonical propio.** Primera vez en varias corridas que se revisan todas.
- **Dr. La Rosa EN releída el 12-14** (pedido manual de ayer), después de 75 días. Se cierra ese pendiente.
- La más atrasada es `/blog/evaluar-un-tutor-de-ia-antes-de-abrirlo/`: último rastreo 09-16, con el cambio del 10-14 sin leer. Pedida hoy.

### Crawlers (`bun run crawlers 2`, 12-13 → 12-15)
- `cf auth whoami` sin errores.
- OAI-SearchBot: protección EN (2 hoy). ChatGPT-User: cobros ES y home (12-13). **ClaudeBot, PerplexityBot y DuckAssistBot: nada en 2 días.**
- Googlebot: 35 rutas, entre ellas las dos guías de apuntes y Dr. La Rosa EN (3 veces). bingbot: 17 rutas, ninguna guía de apuntes.

### Bing Webmaster
- 10-22 → 12-13: 11 impresiones, 0 clics y 0 citas en AI Performance. Igual que ayer.
- **Las dos guías de apuntes siguen "Discovered but not crawled"**, un día después del primer pedido. Pedidas de nuevo hoy, con el contenido nuevo.

### Auditoría técnica
- Crawl de producción después del deploy: 50/50 con 200, canonical self, un H1, sin `noindex`, hreflang, JSON-LD que parsea, imágenes con `alt` y 52 links internos sin rotos. `http`, `www` y URL sin barra dan 301; una inexistente, 404.
- Avisos menores que el crawl anterior no miraba: 10 metas de más de 165 caracteres (la peor, evals ES con 206) y 15 titles de más de 65. No se tocan en bloque: casi todas tienen pocas impresiones. La de evals ES se ve el 12-18.

### Envíos
- Deploy por push a `main` (commit `470e387`, run 49536111625, ok). IndexNow desde CI: 200 para las 2 URLs. Sitemap reenviado a GSC, 0 errores.
- `request_indexing` (cuenta 0): guías de apuntes ES y EN y evaluar un tutor ES, las 3 aceptadas.

### Herramientas
- `/root/.local/share/vantalogics-seo/`: `gsc.py <fecha_fin>` (todas las ventanas y cruces), `inspect_urls.py [urls]` (sin argumentos revisa el sitemap entero y tarda varios minutos: correr en segundo plano), `audit.mjs` y `bing.sh <tab> <url> [request]`. Los `.py` van con `uv run -q --with google-api-python-client --with google-auth python -I`.

### Pendientes / hipótesis para próximas corridas
- **12-16**: corrección ES/EN y ver si Google releyó las 3 URLs pedidas hoy. **12-18**: #53 (evals ES; si se toca, acortar la meta de 206 caracteres). **12-21**: #60 y #61 en Bing. **12-22**: #48 (migración), #56, #57 y #58. **12-23**: #59 (GSC + SERP real de OpenSEO, USA, profundidad 30, línea de base pos 21) y sección de páginas como imagen en protección. **2027-01-04**: #54 y #62.
- **Nuevo en cada corrida: `git log` de `/projects/luapuntes` y `/projects/apoyoescolarrv` desde la corrida anterior.** Si cambió algo que una guía describe, se corrige ese día. También es la mejor fuente de contenido propio.
- SERP real del hub: no volver a medirla hasta que haya un link externo nuevo.
- Umbrales vigentes: ninguno abierto. Siguen sin perseguirse "ai tuition management", "migrate from engrade pro", "auto-marked quizzes", "homework" y "plataforma sied".
- **Para el dueño, en orden de impacto (sin cambios):** (1) links desde los sitios de los clientes hacia el caso o el hub; (2) decidir si Apoyo Escolar RV se presenta con 22.000+ registrados o con los 18.700 que publica el cliente; (3) `sameAs` con más perfiles reales y autor con nombre; (4) el commit `6ce459f` con atribución y los montos de comisión de Hotmart en el pilar.
- No tocar: guías de apuntes (#54 y #62, 2027-01-04), protección ES/EN (#59, 12-23), cobros (#56), casos, evals ES/EN (#53), corrección ES/EN (12-16), migración ES/EN (12-22), nota de costo ES/EN (consolidada), hub (autoridad, no on-page), redirecciones e índice de soluciones (consolidados), páginas de servicio de evaluación (cerradas).

### Evolución desde el inicio del log

| Corrida | Ventana 28 d | Clics | Impresiones | Posición |
|---|---|---|---|---|
| 1 (10-05) | 09-07 → 10-05 | 4 | ~85 | ~7 (90 d: 29,5) |
| 20 (10-30) | 10-02 → 10-29 | 7 | 158 | 7,9 |
| 36 (11-23) | 10-26 → 11-22 | 3 | 398 | 9,6 |
| 46 (12-07) | 11-09 → 12-06 | 3 | 562 | 16,2 |
| 50 (12-11) | 11-13 → 12-10 | 5 | 622 | 16,7 |
| 51 (12-14) | 11-16 → 12-13 | 7 | 665 | 17,2 |
| 52 (12-15) | 11-17 → 12-14 | 6 | 682 | 17,4 |

(Tabla completa corrida por corrida en la corrida 50.)

---

## 2026-12-16 — Corrida 53

### Métricas generales (GSC, datos hasta 2026-12-15; el 12-14 y el 12-15 son preliminares)

| Ventana | Clics | Impresiones | CTR | Posición |
|---|---|---|---|---|
| Últimos 28 d (11-18 → 12-15) | 6 | 697 | 0,9 % | 17,5 |
| 28 d anteriores (10-21 → 11-17) | 2 | 363 | 0,6 % | 8,8 |
| Últimos 7 d (12-09 → 12-15) | 4 | 237 | 1,7 % | 15,7 |
| 7 d anteriores (12-02 → 12-08) | 1 | 196 | 0,5 % | 19,6 |

- **28 d: 697 impresiones, récord (682 ayer), y el triple de clics que los 28 d anteriores (6 contra 2).**
- Guía de apuntes EN: 46 imp y 1 clic en la semana, pos 15,1. Es la página con más impresiones.
- **#59: "download protection for courses" 16 imp en la semana en pos 6,4** (6 en pos 16,2 la anterior). Revisión formal el 12-23.
- Lu Apuntes ES: 32 imp y 2 clics, por "lu apuntes" (15 imp en pos 9,7).
- "tutorial de evaluación de agente" → evals ES: 12 imp en pos 25,8, igual. Se evalúa el 12-18.
- Query de universidad (nota de costo EN): 6 imp en pos 3,5 (14 en pos 1,8 la anterior). Dentro del criterio del #44.
- Dispositivo (7 d): desktop 120 imp en pos 14,2, mobile 113 en 17,4. Países: USA 51, Argentina 42 (2 clics), España 24, México 15.

### Revisión: corrección ES/EN (#50, FAQ de equivalencias, 11-18)

| Página | 10-22 → 11-05 | 11-06 → 11-18 | 11-19 → 12-15 (después) |
|---|---|---|---|
| ES | 27 imp en 15 d (1,8 por día) | 7 en 13 d (0,5 por día) | 17 en 27 d (0,6 por día), pos 13,5 |
| EN | 20 en 15 d | 18 en 13 d (1,4 por día) | 76 en 27 d (2,8 por día), pos 30,2 |

- **ES: la FAQ no la bajó.** El ritmo ya había caído el 11-06, 12 días antes del cambio, y después quedó igual.
- **EN: duplica las impresiones por día, casi todas en posiciones lejanas.** De las queries visibles, "auto-marked quizzes" (18 imp, pos 71,9) no se persigue. La que sirve es la conversacional sobre motores de matemática con respuestas equivalentes (10 imp, pos 2,9), y apareció otra: "how can online maths practice products grade symbolic answers automatically?" (1 imp, pos 10).
- **Veredicto: la FAQ se queda y se profundiza el tema que piden las dos preguntas (#63).**

### Hallazgos
- **La nota de corrección contaba la mitad de la historia.** El 10-23, ocho días después de publicarla, una auditoría del código de Apoyo Escolar RV encontró respuestas incorrectas que el motor aprobaba (`c1660b85`, en `origin/main`). La nota solo decía que los tests habían cazado dos errores antes de producción. Para comprobarlo se corrieron los mismos pares en el motor de antes y en el actual: `4` contra `4π`, `4√3` contra `4√2`, `-sen(x)` contra `sen(x)`, `22 °C` contra `20 °C` y `1 C` contra `3x10^-6 C` pasaron de aprobados a rechazados o pendientes.
- **Cobros tenía una regla vencida desde el 11-26** (`78982ddd`): la renovación anticipada con Mercado Pago ahora suma al vencimiento vigente. La revisión del 12-07 no lo vio.
- **Las tablas de todo el sitio no partían línea.** `.typeset-scroll table` usaba `width: max-content`, así que cada celda iba en un solo renglón. La tabla más ancha medía 2.674 px (migración ES) y la de la guía de apuntes EN 2.458 px, dentro de una columna de unos 790. Casi toda la respuesta quedaba fuera de la pantalla, también en escritorio.
- **La guía de apuntes ES pasó de "Submitted and indexed" (ayer) a "Crawled – currently not indexed".** La inspección sigue mostrando el rastreo del 12-07, con el texto anterior al #62. Tuvo 5 impresiones el 12-15, así que el estado puede ser transitorio. No se explica por los links: tiene los mismos 7 enlaces internos que la EN, que sí está indexada.

### Cambios

| # | URL | Qué cambió | Por qué (dato) | Hipótesis | Métrica a mirar | Revisión |
|---|---|---|---|---|---|---|
| 63 | `/blog/correccion-automatica-de-cuestionarios-con-ia/` + `/en/blog/automatic-quiz-grading-with-ai/` | **Dos secciones nuevas.** "Qué cuenta como la misma respuesta: formatos, unidades y fórmulas": ocho pares respuesta/clave corridos en el motor real, y el límite (no hace álgebra). "La auditoría de octubre: cinco respuestas incorrectas que el motor aprobaba": qué aprobaba, por qué y qué hace ahora. La FAQ 2 suma la auditoría y la lista final, "Probá el corrector con respuestas incorrectas". `updated: 2026-12-16`. Title, meta, H1 y `answer` sin cambios. | Las dos preguntas conversacionales visibles de la EN son de esto. Hoy la respuesta generada para la primera dice que no encontró auditorías independientes de motores comerciales, y para la segunda, que ninguna fuente detalla cómo se implementa la equivalencia. | La EN consolida la pregunta de equivalencias y suma variantes con "symbolic", "equivalent" o "maths". | Impresiones y posición de esas queries; web search de las dos preguntas (¿nos cita?). | 2027-01-06 |
| 64 | `/plataformas-educativas/cobros-y-acceso/` + `/en/education-platforms/payments-and-access/` | **Dato vencido corregido**: al renovar con Mercado Pago dentro de los 15 días, el plan nuevo empieza cuando vence el actual. FAQ y sección de vencimientos. `updated: 2026-12-16`. | Error de datos, así que se toca aunque estuviera en ventana (#56). | Ninguna sobre tráfico. | Con el #56. | 2026-12-22 |
| 65 | Todo el sitio (`src/styles/typeset.css`) | Las tablas ocupan el ancho de la columna y las celdas parten línea en escritorio. En celular, cada celda tiene un tope de 17em y las filas quedan compactas. | Tablas de hasta 2.674 px en una columna de 790. Medidas después: todas entran en escritorio. | El lector ve la tabla entera. No se espera efecto directo en ranking. | Revisión visual en la próxima página con tabla nueva. | — |
| 66 | Pie de todas las páginas ES y EN (`src/i18n/{es,en}.ts`) | Link a la guía de apuntes. | Era la única guía del cluster que faltaba en el pie, y es la que más crece. El #34 (cobros en el pie) fue neutral: no se espera que esto solo resuelva la indexación. | La guía ES vuelve al índice con el pedido de hoy y la versión nueva. | Estado en URL Inspection. | 2026-12-21 |

- **Error propio corregido en la misma corrida:** el primer deploy del #66 dejó el link EN como `/en/en/…` (404) en el pie de las páginas en inglés durante un minuto y medio. Los `href` del pie se localizan solos y van siempre sin `/en/`.
- **No se publicó** que la renovación por transferencia (Talo) no suma los días: es un hueco abierto del cliente (ver dueño).

### Indexación (URL Inspection de Google, las 50 URLs del sitemap)
- **49 de 50 indexadas con canonical propio.** La excepción es la guía de apuntes ES (arriba).
- Evaluar un tutor ES, pedida ayer, se releyó el 12-15: estaba en el 09-16. La guía de apuntes EN figura con el rastreo del 12-14, anterior al #62.
- Las más atrasadas: tutor de IA ES (10-21), soluciones EdTech ES (11-01) y las dos de corrección asistida (11-02 y 11-03).

### Crawlers (`bun run crawlers 2`, 12-14 → 12-16)
- El primer intento dio "Authentication error" porque el token de `cf` había vencido. `cf auth whoami` lo renueva: correrlo siempre antes.
- OAI-SearchBot: protección EN (2 hoy). ChatGPT-User: home (hoy). ClaudeBot, PerplexityBot y DuckAssistBot: nada.
- bingbot: 16 rutas, ninguna guía de apuntes. Googlebot: 29 rutas, entre ellas corrección ES y evals ES (12-15).

### Bing Webmaster (10-22 → 12-14)
- 11 impresiones, 0 clics y 0 citas en Copilot. Sin cambios.
- Las dos guías de apuntes siguen "Discovered but not crawled" después de dos pedidos. No se repitió el pedido.

### Auditoría técnica y envíos
- Crawl después del último deploy: 50/50 con 200, 52 links internos sin rotos, JSON-LD que parsea, 404 y redirecciones correctas. Siguen los 21 avisos menores de largo de title o meta.
- Tres deploys por push a `main` (runs 49792650393, 49793121831 y 49793380511), todos ok. IndexNow desde CI con las 4 URLs cambiadas. Sitemap reenviado a GSC.
- Google `request_indexing` (cuenta 0), 4 aceptadas: guía de apuntes ES, corrección ES y EN, cobros ES. Cobros EN queda sin pedir por el cupo. Bing, 3 aceptadas: corrección ES y EN, cobros EN.

### Herramientas
- Nuevos en `/root/.local/share/vantalogics-seo/`: `page.py <ruta> <desde> <hasta>` (una página por día, query, país y dispositivo), `refs.py <rutas>` (estado y URLs de referencia según Google), `inlinks.mjs <rutas>` (quién enlaza a cada página) y `engine/` (el motor de corrección antes y después del 10-23, para verificar ejemplos).

### Pendientes / hipótesis para próximas corridas
- **12-17**: estado de la guía de apuntes ES y relectura de corrección ES/EN y cobros. **12-18**: #53 (evals ES; sumar la lección de la auditoría: el set de 115 daba 110 de 110 y no contenía los casos que rompían el motor; acortar la meta de 206 caracteres). **12-21**: #60, #61 y #66. **12-22**: #48, #56, #57, #58 y #64. **12-23**: #59 (GSC + SERP real de OpenSEO, USA, profundidad 30, línea de base pos 21) y sección de páginas como imagen en protección. **2027-01-04**: #54 y #62. **2027-01-06**: #63.
- **Si el 12-21 la guía de apuntes ES sigue fuera del índice con la versión nueva leída**, comparar con el caso Lu Apuntes ES, que es el que sale por "vender apuntes online" (pos 10), y decidir cuál de las dos responde esa intención.
- En cada corrida, además del `git log` de los repos de clientes desde la última, comparar contra la fecha de publicación de cada guía: los dos datos vencidos de hoy eran de octubre y noviembre, y revisar solo desde ayer no los habría encontrado.
- **Para el dueño, en orden de impacto:** (1) links desde los sitios de los clientes hacia el caso o el hub; (2) **nuevo, en Apoyo Escolar RV:** la renovación anticipada pagada por transferencia no suma los días restantes (`talo.ts` no usa `renewalAccessStart`), y el corrector rechaza `x+y` contra `y+x`; (3) decidir si el caso se presenta con 22.000+ registrados o con los 18.700 que publica el cliente; (4) `sameAs` con más perfiles reales y autor con nombre; (5) el commit `6ce459f` con atribución y los montos de comisión de Hotmart en el pilar.
- No tocar: corrección ES/EN (#63), guías de apuntes (#54 y #62), protección ES/EN (#59), cobros (#56 y #64), casos, evals ES/EN hasta el 12-18, migración ES/EN (12-22), nota de costo ES/EN (consolidada), hub (autoridad, no on-page), redirecciones e índice de soluciones (consolidados), páginas de servicio de evaluación (cerradas).

### Evolución desde el inicio del log

| Corrida | Ventana 28 d | Clics | Impresiones | Posición |
|---|---|---|---|---|
| 1 (10-05) | 09-07 → 10-05 | 4 | ~85 | ~7 (90 d: 29,5) |
| 20 (10-30) | 10-02 → 10-29 | 7 | 158 | 7,9 |
| 36 (11-23) | 10-26 → 11-22 | 3 | 398 | 9,6 |
| 46 (12-07) | 11-09 → 12-06 | 3 | 562 | 16,2 |
| 51 (12-14) | 11-16 → 12-13 | 7 | 665 | 17,2 |
| 52 (12-15) | 11-17 → 12-14 | 6 | 682 | 17,4 |
| 53 (12-16) | 11-18 → 12-15 | 6 | 697 | 17,5 |

(Tabla completa corrida por corrida en la corrida 50.)

---

## 2026-12-17 — Corrida 54

### Métricas generales (GSC, datos hasta 2026-12-16; el 12-15 y el 12-16 son preliminares)

| Ventana | Clics | Impresiones | CTR | Posición |
|---|---|---|---|---|
| Últimos 28 d (11-19 → 12-16) | 6 | 725 | 0,8 % | 17,5 |
| 28 d anteriores (10-22 → 11-18) | 2 | 373 | 0,5 % | 8,8 |
| Últimos 7 d (12-10 → 12-16) | 3 | 251 | 1,2 % | 15,7 |
| 7 d anteriores (12-03 → 12-09) | 1 | 201 | 0,5 % | 18,5 |

- **28 d: 725 impresiones, récord (697 ayer).**
- Guía de apuntes EN: 56 imp y 1 clic en la semana, pos 15,9. ES: 17 imp (4 la anterior), pos 15,8. Sigue siendo el contenido que más rápido creció.
- #59: "download protection for courses" 16 imp en la semana en pos 6,2 (8 en pos 13,9 la anterior). Revisión el 12-23.
- "tutorial de evaluación de agente" → evals ES: 13 imp en pos 25,9, sin cambio. Se evalúa mañana.
- Query de universidad (nota de costo EN): 4 imp en pos 3,0 (15 en pos 2,2). Posición dentro del criterio del #44; bajaron las impresiones.
- **Nuevo: "vender apuntes", "vender apuntes online" y "vender apuntes digitales" ya muestran dos URLs propias**, el caso Lu Apuntes y la guía ES. Son de 1 a 5 imp por query en 28 d, con el caso en pos 9–14. El caso ya enlaza a la guía. No se actúa con este volumen; se decide con el #54.
- Dispositivo (7 d): desktop 138 imp en pos 14,8, mobile 111 en 17,1. Países: USA 55, Argentina 44 (1 clic), España 30, México 16, Colombia 11.

### Indexación (URL Inspection de Google, las 50 URLs que tenía el sitemap al empezar)
- **50 de 50 indexadas con canonical propio.** La guía de apuntes ES volvió a "Submitted and indexed" sin que Google la releyera (sigue el rastreo del 12-07): el "Crawled – currently not indexed" de ayer fue transitorio. Falta que lea la versión del #62.
- Corrección ES/EN y cobros ES se releyeron el 12-16, horas después del pedido. Las revisiones de #63 y #64 cuentan desde ahí.

### Crawlers (`bun run crawlers 2`, 12-15 → 12-17)
- **OAI-SearchBot salió de su ciclo habitual:** además de protección EN pidió la guía de apuntes ES, la home y `/blog/` (12-17). Es la primera guía nueva que lee desde protección.
- **GPTBot leyó 7 páginas en español** (12-17): home, costo de tutor, RAG, tutor o búsqueda, migración, guía de apuntes y Dr. La Rosa. El 12-14 había pedido 3 cosas y ninguna página.
- ChatGPT-User: home (12-16). ClaudeBot, PerplexityBot y DuckAssistBot: nada.
- bingbot: 15 páginas, ninguna guía de apuntes. Googlebot: 10 rutas.

### Hallazgos
- **La guía de migración describía algo que ya no existía cuando se publicó.** El #48 (11-16) contaba en presente que la experiencia nueva de Apoyo Escolar RV estaba detrás de un interruptor, "en producción con todo apagado". El interruptor se había sacado del código el 10-23 (`aa9960e7`), con todo prendido en producción y en pruebas. También decía que se cambiaba "sin volver a publicar la plataforma": en realidad no hace falta tocar el código, pero sí volver a desplegar.
- **Protección ES/EN se contrastó con el código actual y sigue siendo cierta**: aviso cada 15 s, cierre de las dos sesiones, email estampado en cada PDF, PDFs cifrados y descarga rechazada por el servidor. No se toca hasta el 12-23.
- **Hueco de contenido: los grupos de WhatsApp de un curso pago.** Las búsquedas en ES y EN sobre invitar a quien compró y sacar a quien venció devuelven proveedores de API (Whapi, Wassenger, Green-API), plantillas de Zapier y la ayuda de Hotmart. La respuesta generada en ES dice "encontré pocas fuentes que expliquen el flujo completo" y recomienda la API de WhatsApp Business. La documentación de Meta fija **8 participantes por grupo** en esa API, así que no sirve para un curso.
- OpenSEO devolvió 0 para las 32 keywords probadas (México y USA), incluso para "whatsapp group member limit". Es una falla de la herramienta y no un dato de demanda. No gastar más consultas ahí: la demanda de esta guía queda como hipótesis.

### Cambios

| # | URL | Qué cambió | Por qué (dato) | Hipótesis | Métrica a mirar | Revisión |
|---|---|---|---|---|---|---|
| 67 | `/plataformas-educativas/grupos-de-whatsapp-para-cursos/` + `/en/education-platforms/whatsapp-groups-for-online-courses/` (nuevas, `order: 5`) | Guía answer-first: tabla de cuatro formas de tener un grupo (1.024 en la app, 8 en la API oficial, con fuente de Meta), alta por enlace, baja con revisión de renovación, qué hacer si el grupo se pierde, qué va en WhatsApp y qué en la plataforma, siete pruebas y 6 FAQ. Evidencia de Apoyo Escolar RV (`participants.ts`, `worker.ts`, `restitution.ts`, `e27fd5b3`). | El hueco de arriba. Mismo patrón que el #54, que llegó a 41 imp semanales en 8 días. Sin dato propio de GSC porque no había página. | Indexación en días e impresiones en 2 semanas, primero en EN. Que la cita del límite de 8 la haga aparecer en respuestas generadas. | Estado en URL Inspection; impresiones y queries de las dos URLs; repetir las búsquedas web ES y EN. | 2027-01-07 |
| 68 | `/plataformas-educativas/migracion/` + `/en/education-platforms/migration/` | **Dato falso corregido**: la sección del interruptor pasa a pasado y cuenta el final (se prendió, la misma dirección abre el portal nuevo, se sacó del código el 10-23). Link a la guía de grupos. FAQ ajustada. `updated: 2026-12-17`. Title, meta, H1 y `answer` sin cambios. | Error de datos, así que se toca aunque estuviera en ventana (#48). | Ninguna sobre tráfico. | Con el #48. | 2026-12-22 |
| 69 | Hub ES/EN y caso Apoyo Escolar RV ES/EN | Link a la guía nueva desde la fila "Acompañamiento" de la tabla del hub y como cuarta guía del caso. Sin cambio de `updated`. | El link desde el hub hizo indexar protección en un día (#5). | Descubrimiento rápido. | Rastreo de las dos URLs nuevas. | 2026-12-21 |

- **No se publicó** que en Apoyo Escolar RV fallan bajas de grupos por falta de permisos de administrador (ver dueño), ni los bloqueos de números, ni qué herramienta usa el cliente.
- La guía no va al pie todavía: se suma si llega a tener impresiones, como el #66.

### Bing Webmaster (10-22 → 12-15)
- 11 impresiones, 0 clics y 0 citas en Copilot. Sin cambios.
- Las dos guías de apuntes siguen "Discovered but not crawled" a 10 días de publicadas.

### Auditoría técnica y envíos
- `astro check` sin errores. Crawl después del deploy: 52/52 URLs, 54 links internos sin rotos, JSON-LD que parsea, 404 y redirecciones correctas. Siguen los 21 avisos menores de largo de title o meta. `bun run lint` da 5 errores en componentes de React que no se tocaron hoy.
- Deploy por push a `main` (run 50050076401, ok). IndexNow desde CI: 200 para 4 URLs. Sitemap reenviado a GSC, 0 errores.
- `request_indexing` (cuenta 0), 4 aceptadas: las dos guías nuevas y migración ES y EN. Bing, 4 aceptadas: las mismas.

### Pendientes / hipótesis para próximas corridas
- **12-18**: #53 (evals ES; sumar la lección de la auditoría y acortar la meta de 206 caracteres) y ver si Google leyó las dos guías nuevas. **12-21**: #60, #61, #66 y #69. **12-22**: #48, #56, #57, #58, #64 y #68. **12-23**: #59 (GSC + SERP real de OpenSEO, USA, profundidad 30, línea de base pos 21) y sección de páginas como imagen en protección. **2027-01-04**: #54 y #62, con el reparto de "vender apuntes" entre caso y guía. **2027-01-06**: #63. **2027-01-07**: #67.
- Guías contrastadas con el código actual de los clientes: corrección y cobros (12-16), apuntes (12-15), protección y migración (12-17). Falta la sección "Decisiones técnicas" del hub.
- **Para el dueño, en orden de impacto:** (1) links desde los sitios de los clientes hacia el caso o el hub; (2) **en Apoyo Escolar RV, confirmar si ya se resolvieron las bajas de WhatsApp que fallaban**: la auditoría del 10-23 contó 3.199 en 30 días porque la cuenta no era administradora en 81 grupos, y el código solo agregó un aviso (`b77854de`). Si sigue así, hay alumnos vencidos dentro de los grupos; (3) la renovación por transferencia no suma los días restantes y el corrector rechaza `x+y` contra `y+x`; (4) decidir si el caso se presenta con 22.000+ registrados o con los 18.700 que publica el cliente; (5) `sameAs` con más perfiles reales y autor con nombre; (6) el commit `6ce459f` con atribución y los montos de comisión de Hotmart en el pilar.
- No tocar: guías de grupos (#67), migración ES/EN (12-22), corrección ES/EN (#63), guías de apuntes (#54 y #62), protección ES/EN (#59), cobros (#56 y #64), casos, evals ES/EN hasta el 12-18, nota de costo ES/EN (consolidada), hub (autoridad, no on-page), redirecciones e índice de soluciones (consolidados), páginas de servicio de evaluación (cerradas).

### Evolución desde el inicio del log

| Corrida | Ventana 28 d | Clics | Impresiones | Posición |
|---|---|---|---|---|
| 1 (10-05) | 09-07 → 10-05 | 4 | ~85 | ~7 (90 d: 29,5) |
| 20 (10-30) | 10-02 → 10-29 | 7 | 158 | 7,9 |
| 36 (11-23) | 10-26 → 11-22 | 3 | 398 | 9,6 |
| 46 (12-07) | 11-09 → 12-06 | 3 | 562 | 16,2 |
| 52 (12-15) | 11-17 → 12-14 | 6 | 682 | 17,4 |
| 53 (12-16) | 11-18 → 12-15 | 6 | 697 | 17,5 |
| 54 (12-17) | 11-19 → 12-16 | 6 | 725 | 17,5 |

(Tabla completa corrida por corrida en la corrida 50.)


---

## 2026-12-18 — Corrida 55

### Métricas generales (GSC, datos hasta 2026-12-17; el 12-16 y el 12-17 son preliminares)

| Ventana | Clics | Impresiones | CTR | Posición |
|---|---|---|---|---|
| Últimos 28 d (11-20 → 12-17) | 7 | 741 | 0,9 % | 17,4 |
| 28 d anteriores (10-23 → 11-19) | 2 | 380 | 0,5 % | 9,2 |
| Últimos 7 d (12-11 → 12-17) | 3 | 238 | 1,3 % | 16,2 |
| 7 d anteriores (12-04 → 12-10) | 2 | 194 | 1,0 % | 15,2 |

- **28 d: 741 impresiones, récord (725 ayer), y 7 clics, igual que el máximo de esta ventana en las últimas semanas (12-14).**
- **Guía de apuntes EN: segundo clic.** 49 imp y 2 clics en la semana, pos 17,0. Con 11 días publicada ya tiene tantos clics en 28 d como el caso Lu Apuntes ES.
- #59: "download protection for courses" 16 imp en la semana en pos 6,2, igual que ayer. Revisión el 12-23.
- Query de universidad (nota de costo EN): 2 imp en pos 1,0 (14 en pos 2,8 la anterior). La posición está dentro del criterio del #44. Bajan las impresiones: 13 la página esta semana contra 34.
- Dispositivo (7 d): desktop 134 imp en pos 15,8, mobile 102 en 17,0. Países: USA 55, Argentina 44 (1 clic), España 32, México 16, Colombia 11, Reino Unido 8 (1 clic).

### Revisión: #53 (eval real de Apoyo Escolar RV en la nota de evals, 12-04, leído por Google el 12-08 y 12-09)

| | Antes (11-11 → 12-08, 28 d) | Después (12-09 → 12-17, 9 d) |
|---|---|---|
| "tutorial de evaluación de agente" (ES) | 14 imp, pos 24,4 | 17 imp, pos 26,0 |
| Impresiones por día, nota ES | 0,9 | 2,0 |
| Países de la nota ES (filas visibles) | España | España y México |
| Nota EN | 9 imp | 2 imp, sin queries visibles |

- **La evidencia propia no movió la posición.** Subieron la demanda y los países, no el lugar. La causa más probable es la intención: la query pide un tutorial, y la nota no tenía pasos, ni código, ni la palabra "tutorial". En el #59, alinear el title con la query acompañó una suba de pos ~17 a ~6.
- SERP (web search US, ES y EN): Google ADK y Vertex AI, IBM watsonx, Elastic y LangSmith. Todo atado a un producto. Las respuestas generadas dicen que no encuentran "un ejemplo de código concreto en español" ni un tutorial que combine un tutor educativo con un set y código.
- **Veredicto: se itera (#70).**

### Cambios

| # | URL | Qué cambió | Por qué (dato) | Hipótesis | Métrica a mirar | Revisión |
|---|---|---|---|---|---|---|
| 70 | `/blog/evals-para-agentes-de-ia/` + `/en/blog/evals-for-ai-agents/` | **La nota pasa a ser un tutorial en cinco pasos con código** (Python sin dependencias: set en JSON, script que corre el set y frena el despliegue, función para calibrar al juez). Title, H1, meta (de 206 a 153 caracteres) y `answer` nuevos, dos FAQ nuevas. **Resultado propio:** un set de 14 casos corrido contra las dos versiones del corrector de Apoyo Escolar RV da 6/14 antes de la auditoría de octubre y 14/14 ahora, aunque el de antes había acertado 110 de 110 en la muestra real. Se sacaron cifras sin fuente ("80 % del valor", "150 casos a los seis meses", que además contradecía a "2 a 10 por mes"). Misma URL. `updated: 2026-12-18`. AR no se toca (noindex). | La tabla de arriba: 31 imp en 5 semanas, estancada en pos 24–26, y un hueco en español confirmado por la búsqueda. | La query sube de pos ~26 a la página 1–2 y aparecen variantes con "tutorial", "evaluación de agentes", "código" o "python". La EN empieza a mostrar queries. | Posición de "tutorial de evaluación de agente"; queries nuevas ES y EN; repetir las búsquedas web. | 2027-01-08 |
| 71 | `/blog/evaluar-un-tutor-de-ia-antes-de-abrirlo/` + EN | Link en la introducción hacia el tutorial. Sin cambio de `updated`. | Es la nota más cercana y no tenía ningún link en el texto. | Refuerza el #70 y separa intenciones: qué casos probar ahí, cómo correrlos acá. | Con el #70. | 2027-01-08 |

- El código publicado es idéntico, carácter por carácter, al que se corrió. Queda en `/root/.local/share/vantalogics-seo/tutorial-evals/` (`VERSION=antes|ahora python3 evaluar.py`). `calibrar.py` se probó con jueces simulados, no con un modelo.
- **Corregido antes de publicar:** el borrador daba a entender que el set de 14 casos era de octubre. Se armó hoy con los hallazgos de la auditoría, y así lo dice la nota.

### Indexación (URL Inspection de Google, las 52 URLs del sitemap)
- **52 de 52 indexadas con canonical propio.** Las dos guías de grupos (#67) entraron el 12-17, el mismo día que se publicaron. Migración ES se releyó el 12-17.
- Sin leer desde el #62: guía de apuntes ES (12-07) y EN (12-14). Pedidas de nuevo hoy. Migración EN sigue en el 12-13, sin el #68.
- Las más atrasadas: tutor de IA ES (10-21), soluciones EdTech ES (11-01), corrección asistida ES y EN (11-02 y 11-03).

### Crawlers (`bun run crawlers 2`, 12-16 → 12-18)
- **GPTBot leyó 10 páginas el 12-17**, entre ellas las dos guías de grupos el día que salieron. OAI-SearchBot pidió hoy la de grupos EN, y sigue con protección EN.
- bingbot: 23 páginas, **y por primera vez una guía de apuntes (ES, 12-17)**. Googlebot: 13 páginas. ClaudeBot, PerplexityBot y ChatGPT-User: nada.

### Bing Webmaster (10-22 → 12-16)
- 12 impresiones (11 ayer), 0 clics y 0 citas en Copilot.
- Evals ES y EN, indexadas. Las guías de apuntes y las de grupos figuran "Discovered but not crawled"; la de apuntes ES ya tiene el pedido de bingbot del 12-17, así que el panel puede venir atrasado.

### Repos de clientes desde la última corrida
- Apoyo Escolar RV: SEO propio y una corrección de velocidad del panel. Lu Apuntes: nada. Ninguna guía queda desactualizada por eso.

### Auditoría técnica y envíos
- `astro check` sin errores. Crawl después del deploy: 52/52 URLs, 54 links internos sin rotos, JSON-LD que parsea, 404 y redirecciones correctas. Los avisos de largo de title o meta bajan de 21 a 19.
- Deploy por push a `main`, ok. IndexNow desde CI para las dos notas y los dos índices del blog. Sitemap reenviado a GSC.
- `request_indexing` (cuenta 0), 4 aceptadas: evals ES y EN, guías de apuntes ES y EN. Bing, 2 aceptadas: evals ES y EN.

### Pendientes / hipótesis para próximas corridas
- **12-21**: #60, #61, #66 y #69; ver si Google releyó evals y las guías de apuntes. **12-22**: #48, #56, #57, #58, #64 y #68. **12-23**: #59 (GSC + SERP real de OpenSEO, USA, profundidad 30, línea de base pos 21) y sección de páginas como imagen en protección. **2027-01-04**: #54 y #62, con el reparto de "vender apuntes" entre caso y guía. **2027-01-06**: #63. **2027-01-07**: #67. **2027-01-08**: #70 y #71.
- Falta contrastar con el código actual la sección "Decisiones técnicas" del hub.
- **Para el dueño, sin cambios, en orden de impacto:** (1) links desde los sitios de los clientes hacia el caso o el hub; (2) en Apoyo Escolar RV, confirmar si ya se resolvieron las bajas de WhatsApp que fallaban; (3) la renovación por transferencia no suma los días restantes y el corrector rechaza `x+y` contra `y+x`; (4) 22.000+ registrados o los 18.700 que publica el cliente; (5) `sameAs` con más perfiles reales y autor con nombre; (6) el commit `6ce459f` con atribución y los montos de comisión de Hotmart en el pilar.
- No tocar: evals ES/EN (#70), guías de grupos (#67), migración ES/EN (12-22), corrección ES/EN (#63), guías de apuntes (#54 y #62), protección ES/EN (#59), cobros (#56 y #64), casos, nota de costo ES/EN (consolidada), hub (autoridad, no on-page), redirecciones e índice de soluciones (consolidados), páginas de servicio de evaluación (cerradas).

### Evolución desde el inicio del log

| Corrida | Ventana 28 d | Clics | Impresiones | Posición |
|---|---|---|---|---|
| 1 (10-05) | 09-07 → 10-05 | 4 | ~85 | ~7 (90 d: 29,5) |
| 20 (10-30) | 10-02 → 10-29 | 7 | 158 | 7,9 |
| 36 (11-23) | 10-26 → 11-22 | 3 | 398 | 9,6 |
| 46 (12-07) | 11-09 → 12-06 | 3 | 562 | 16,2 |
| 53 (12-16) | 11-18 → 12-15 | 6 | 697 | 17,5 |
| 54 (12-17) | 11-19 → 12-16 | 6 | 725 | 17,5 |
| 55 (12-18) | 11-20 → 12-17 | 7 | 741 | 17,4 |

(Tabla completa corrida por corrida en la corrida 50.)


---

## 2026-12-21 — Corrida 56

### Métricas generales (GSC, datos hasta 2026-12-20; el 12-19 y el 12-20 son preliminares)

| Ventana | Clics | Impresiones | CTR | Posición |
|---|---|---|---|---|
| Últimos 28 d (11-23 → 12-20) | 6 | 803 | 0,7 % | 18,1 |
| 28 d anteriores (10-26 → 11-22) | 3 | 399 | 0,8 % | 9,6 |
| Últimos 7 d (12-14 → 12-20) | 1 | 253 | 0,4 % | 18,0 |
| 7 d anteriores (12-07 → 12-13) | 4 | 213 | 1,9 % | 14,9 |

- **28 d: 803 impresiones, récord (741 el viernes) y el doble que los 28 d anteriores.** Los clics bajan: 1 en la semana contra 4.
- **España pasa de 16 a 47 impresiones por semana** y queda segunda, detrás de USA (60) y delante de Argentina (28).
- Guía de apuntes EN: 65 imp y 1 clic en la semana (36 y 1 la anterior), pos 17,4. Ya es la segunda página del sitio en 28 d (101 imp).
- #59: "download protection for courses" 18 imp en la semana en pos 6,1 (14 en 9,0). Revisión el 12-23.
- #70, señal temprana: "tutorial de evaluación de agente" 19 imp en la semana en pos 18,2 (12 en 26,2). Google releyó la nota el 12-18. La página estuvo en 9,0 el 12-18, 15,3 el 12-19 y 34,0 el 12-20, así que todavía es ruido. OpenSEO la ve en pos 21 en España. Se evalúa el 01-08.
- La query de universidad (nota de costo EN) no aparece en la semana (9 imp la anterior). La nota baja de 24 a 7 imp. En 28 d la query sigue en pos 2,6 con 38 imp. A vigilar.

### Revisiones de hoy

| # | Resultado |
|---|---|
| 60 (Bing Webmaster) | **A medias.** Da datos y permite pedir indexación, pero las dos guías de apuntes siguen "Discovered but not crawled" a 14 días, aunque bingbot pidió la ES el 12-17. 13 impresiones (11 al empezar), 0 clics y 0 citas en Copilot. No se repite el pedido para esas dos. |
| 61 (alt de los logos) | **Hecho.** El `alt` con el nombre del cliente está en producción en Lu Apuntes ES/EN y Dr. La Rosa ES. No se volvió a mirar el aviso en el panel de Bing. |
| 66 (apuntes en el pie) | **Neutral, como el #34.** La guía ES está indexada, pero Google no la relee desde el 12-07. Pedida otra vez hoy. |
| 69 (links a la guía de grupos) | **Funcionó.** Las dos guías se indexaron el 12-17, el día que salieron. |

### Hallazgos
- **"Membresía" no aparecía ni una vez en el contenido del sitio, y Google ya nos mostraba para eso en España.** "como migrar una membresia (a otra plataforma)": 9 imp en 28 d, pos 64–72, en la guía de migración. "como proteger el contenido de una membresia": 5 imp en pos 88,6, en la de protección ES. OpenSEO confirma las posiciones reales en España: 72 y 88.
- La SERP de esas queries es ayuda de producto (MemberPress, Hotmart Club, Kajabi) y trata casi siempre cómo *entrar* a esa plataforma. Las respuestas generadas dicen que no encuentran nada sobre reautorizar tarjetas ni evitar el cobro doble al salir de Hotmart.
- **La guía de migración afirmaba algo falso desde que se publicó:** "la tarjeta del suscriptor … no se puede transferir". Stripe documenta el traslado de tarjetas entre procesadores PCI en los dos sentidos, y si la cuenta es propia, la suscripción ya está ahí. Nunca se había contrastado con la fuente.
- **ChatGPT-User abrió la guía de grupos de WhatsApp ES el 12-19**, a dos días de publicada: alguien la recibió como fuente en una conversación. Es la guía que más rápido llegó a eso.

### Cambios

| # | URL | Qué cambió | Por qué (dato) | Hipótesis | Métrica a mirar | Revisión |
|---|---|---|---|---|---|---|
| 72 | `/plataformas-educativas/migrar-una-membresia/` + `/en/education-platforms/migrate-a-membership/` (nuevas, `order: 6`) | Guía answer-first sobre la parte recurrente: tabla de cinco formas de cobrar y qué se puede mudar en cada una, qué pasa al desconectar una plataforma de Stripe, tres reglas de Mercado Pago (la pausa de 90 días se cancela sola), tabla de seis estados de miembro, seis pasos para mover los cobros, qué hacer cuando hay que volver a suscribirse, cómo proteger el contenido de una membresía, seis pruebas y 6 FAQ. | Las queries de arriba, sin página ni vocabulario que las respondiera. La migración de un curso vendido una vez es otra intención. | Indexación en 1 a 3 días. "como migrar una membresia a otra plataforma" pasa de pos ~70 a menos de 30 en 3 semanas, con la guía nueva en lugar de la de migración. | Posición y URL que Google elige para las dos queries; estado en URL Inspection; repetir las búsquedas web. | 2027-01-11 |
| 73 | `/plataformas-educativas/migracion/` + EN | **Dato falso corregido** en la FAQ de suscripciones y en el punto 9 del checklist, con link a la guía nueva. `updated: 2026-12-21`. Title, meta, H1 y `answer` sin cambios. | Error de datos, así que se toca aunque estuviera en ventana (#48 y #68). | Ninguna sobre tráfico. | Con el #72, para ver si se reparten las queries. | 2027-01-11 |
| 74 | Hub ES/EN | Una oración con link a la guía nueva en la sección de migración. Sin cambio de `updated`. | El link desde el hub hizo indexar rápido protección (#5) y grupos (#69). | Descubrimiento rápido. | Rastreo de las dos URLs. | 2026-12-23 |

- **Qué es propio y qué no:** Apoyo Escolar RV no cobra en forma automática, y la guía lo dice. Lo propio son las fechas y los accesos (12 meses desde la compra original, renovación desde 15 días antes, dos controles de vencimiento). Lo de tarjetas y suscripciones sale de la documentación de Stripe, WooCommerce, Mercado Pago y Ghost, enlazada en cada punto.
- **Sin fuente directa:** que en Hotmart el suscriptor tiene que volver a suscribirse. Las páginas de ayuda de Hotmart no se pudieron leer (devuelven solo el título). Ya lo decía la guía de migración. Falta confirmarlo con su documentación.
- No se agregó "membresía" a protección ES: es el control del #59 hasta el 12-23.

### Indexación (URL Inspection de Google, las 52 URLs que tenía el sitemap al empezar)
- **52 de 52 indexadas con canonical propio.** Evals ES y EN se releyeron el 12-18, horas después del pedido.
- Sin leer desde el #62: guía de apuntes ES (12-07) y EN (12-14). Migración EN sigue en el 12-13.
- **La guía de membresía ES (#72) quedó indexada el mismo día:** rastreada a las 12:08 UTC, un minuto después del push. La EN todavía figura como desconocida.
- Las más atrasadas: tutor de IA ES (10-21), soluciones EdTech ES (11-01), corrección asistida ES y EN (11-02 y 11-03).

### Crawlers (`bun run crawlers 7`, 12-14 → 12-21)
- OAI-SearchBot: protección EN todos los días, y además protección ES, las dos guías de grupos, apuntes ES, la home y `/blog/`. GPTBot: 14 páginas. ChatGPT-User: la home y grupos ES. En los últimos 3 días, ClaudeBot, PerplexityBot y DuckAssistBot no pidieron nada.
- bingbot: 19 páginas en 3 días, entre ellas evals ES hoy y evals EN el 12-19. Googlebot: 12 páginas.

### Repos de clientes desde la última corrida
- Apoyo Escolar RV: redirecciones de cursos renombrados y un arreglo del calendario. Lu Apuntes: compilación de la API. Ninguna guía queda desactualizada.

### Auditoría técnica y envíos
- `astro check` sin errores. Crawl después del deploy: 54/54 URLs, 56 links internos sin rotos, 404 y redirecciones correctas. Siguen los 19 avisos menores de largo de title o meta. Las siete fuentes externas de la guía responden 200.
- Deploy por push a `main` (run 50796969377, ok). IndexNow desde CI. Sitemap reenviado a GSC.
- `request_indexing` (cuenta 0), 5 aceptadas: las dos guías nuevas, migración ES y EN, guía de apuntes ES. Bing, 4 aceptadas: las dos nuevas y migración ES y EN.

### Herramientas
- `inspect_urls.py` ahora consulta en paralelo: todo el sitemap en 1 minuto. Nuevo `check-dist.mjs <rutas>`: title, meta, canonical, hreflang, JSON-LD y sitemap de una página en `dist/`, antes de publicar.

### Pendientes / hipótesis para próximas corridas
- **12-22**: #48, #56, #57, #58, #64 y #68. **12-23**: #59 (GSC + SERP real de OpenSEO, USA, profundidad 30, línea de base pos 21), #74, sección de páginas como imagen en protección y vocabulario de "membresía" en protección ES. **2027-01-04**: #54 y #62, con el reparto de "vender apuntes" entre caso y guía. **2027-01-06**: #63. **2027-01-07**: #67. **2027-01-08**: #70 y #71. **2027-01-11**: #72 y #73.
- Buscar otras palabras que el sitio no usa y Google ya asocia con nosotros, como pasó con "membresía": comparar cada query visible contra el texto de la página que rankea.
- Contrastar con documentación oficial las afirmaciones sobre terceros (Hotmart, Tiendup, Moodle) de las guías de migración y el hub. La sección "Decisiones técnicas" del hub también sigue pendiente contra el código.
- **Para el dueño, sin cambios, en orden de impacto:** (1) links desde los sitios de los clientes hacia el caso o el hub; (2) en Apoyo Escolar RV, confirmar si ya se resolvieron las bajas de WhatsApp que fallaban; (3) la renovación por transferencia no suma los días restantes y el corrector rechaza `x+y` contra `y+x`; (4) 22.000+ registrados o los 18.700 que publica el cliente; (5) `sameAs` con más perfiles reales y autor con nombre; (6) el commit `6ce459f` con atribución y los montos de comisión de Hotmart en el pilar.
- No tocar: guías de membresía (#72), migración ES/EN (#73), evals ES/EN (#70), guías de grupos (#67), corrección ES/EN (#63), guías de apuntes (#54 y #62), protección ES/EN (#59, hasta el 12-23), cobros (#56 y #64), casos, nota de costo ES/EN (consolidada), hub (autoridad, no on-page), redirecciones e índice de soluciones (consolidados), páginas de servicio de evaluación (cerradas).

### Evolución desde el inicio del log

| Corrida | Ventana 28 d | Clics | Impresiones | Posición |
|---|---|---|---|---|
| 1 (10-05) | 09-07 → 10-05 | 4 | ~85 | ~7 (90 d: 29,5) |
| 20 (10-30) | 10-02 → 10-29 | 7 | 158 | 7,9 |
| 36 (11-23) | 10-26 → 11-22 | 3 | 398 | 9,6 |
| 46 (12-07) | 11-09 → 12-06 | 3 | 562 | 16,2 |
| 54 (12-17) | 11-19 → 12-16 | 6 | 725 | 17,5 |
| 55 (12-18) | 11-20 → 12-17 | 7 | 741 | 17,4 |
| 56 (12-21) | 11-23 → 12-20 | 6 | 803 | 18,1 |

(Tabla completa corrida por corrida en la corrida 50.)


---

## 2026-12-22 — Corrida 57

### Métricas generales (GSC, datos hasta 2026-12-21; el 12-20 y el 12-21 son preliminares)

| Ventana | Clics | Impresiones | CTR | Posición |
|---|---|---|---|---|
| Últimos 28 d (11-24 → 12-21) | 6 | 821 | 0,7 % | 18,0 |
| 28 d anteriores (10-27 → 11-23) | 2 | 409 | 0,5 % | 10,3 |
| Últimos 7 d (12-15 → 12-21) | 1 | 245 | 0,4 % | 18,4 |
| 7 d anteriores (12-08 → 12-14) | 4 | 228 | 1,8 % | 15,6 |

- **28 d: 821 impresiones, récord (803 ayer), el doble que los 28 d anteriores.** Los clics de la semana siguen en 1.
- Guía de apuntes EN: 67 imp en la semana (41 la anterior), pos 18,2. Primera página del sitio en 28 d: 108 imp y 2 clics.
- #70: "tutorial de evaluación de agente" 25 imp en la semana en pos 17,5 (12 en 26,2). Sigue subiendo; se evalúa el 01-08.
- #59: "download protection for courses" 16 imp en pos 6,4, sin cambio. Revisión mañana.
- La query de universidad (nota de costo EN) sigue sin aparecer en la semana; la nota baja de 20 a 4 imp. En 28 d la query conserva pos 2,1 con 36 imp. No hay nada on-page que la explique: la página no se tocó y la posición se mantiene.
- Países (7 d): USA 60, España 47 (pos 27,9), Argentina 22, México 19, Colombia 18, Reino Unido 14 (1 clic). Dispositivo: desktop 148 imp en pos 22,6, mobile 97 en 11,9.

### Revisiones de hoy

| # | Resultado |
|---|---|
| 48 (migración, sección por etapas, 11-16) | **No movió la posición.** ES pasó de 18 imp en pos 8,4 a 30 en pos 27,1, pero 10 de esas imp son las queries de "membresía" en España en pos 64–72, que ahora tiene su propia guía (#72). Lo demás son queries anónimas, cerca de una por semana, en pos 1–9, como antes. La hipótesis de subir a pos 3–5 no se cumplió. No se itera: la página tuvo tres cambios de datos desde entonces (#68, #73) y el reparto de queries con la guía de membresía se mira el 01-11. EN: 14 imp en pos 50, todas de "migrate from engrade pro", otra intención. |
| 56 y 64 (cobros, datos corregidos) | **Cerrados.** Sin hipótesis de tráfico. ES se releyó el 12-16, con el #64. EN no se relee desde el 12-10, así que todavía no tiene el #64: pedida hoy. EN pasa de 1 a 25 imp en 28 d (pos 23,9), sin queries visibles. |
| 57 y 58 (datos de Dr. La Rosa y SIED) | **Cerrados.** Google releyó Dr. La Rosa ES y EN el 12-14, SIED ES el 12-09 y SIED EN el 12-20. SIED ES sube de 7 a 19 imp en la semana en pos 8,6, casi todas de "plataforma sied". |
| 68 (migración, interruptor en pasado) | **Cerrado.** Google releyó migración ES y EN el 12-21, con el #68 y el #73. |

### Hallazgos
- **El hub publicaba una tarifa de Hotmart que ya no es cierta.** Decía "9,9 % + USD 0,50 por venta de más de USD 15". La tabla actual del centro de ayuda de Hotmart (artículo 208298448, leído hoy en el Chrome de noVNC: curl solo devuelve el título) dice 9,9 % + USD 1,00 para ventas de más de USD 15 en la misma moneda. El USD 0,50 quedó solo en un párrafo que contradice a la tabla de la misma página. El ejemplo de "USD 12.480 por año" también estaba mal.
- **Tiendup: los topes son ciertos, lo de los docentes no.** Los planes siguen en 3, 10 y 30 cursos, pero el hub decía que "docentes o integraciones no se pueden agregar". Tiendup da 4 instructores en el plan Negocio, ilimitados en Empresa, e integraciones de email marketing y Calendly. Ahora vende también suscripciones con cobro recurrente, que entran a la cuenta del vendedor.
- **"Decisiones técnicas" del hub, contrastada con el código actual: todo sigue siendo cierto.** En Lu Apuntes, la tabla de permisos (`entitlements`), el pago releído en la API de Talo con monto y moneda verificados y cada aviso registrado por id y estado, y la sesión única con aviso a los 30 s (`meQuery`, `SESSION_REVOKED`). En Apoyo Escolar RV, la marca personal solo en PDFs (`pdf-watermark.ts`; la del video se sacó en `4081efd1` y no volvió).
- **Palabras de las queries que las páginas no usan:** la guía de apuntes EN junta queries del lado del alumno que vende sus propios apuntes ("sell my notes", "buy my notes", "how to buy and sell notes", "how to sell notes online"): unas 35 imp en 28 d, en pos 20–46. La nota de corrección EN recibe "auto-marked quizzes" (11 imp en pos 78, sobre todo Reino Unido) y dice "automatic marking" una sola vez. Las dos están en ventana (#62 hasta el 01-04, y Google todavía no leyó el #62 en EN; #63 hasta el 01-06). Se deciden en esas revisiones.
- **OAI-SearchBot pidió la guía de membresía EN el 12-22, al día siguiente de publicarla**, y GPTBot leyó las dos versiones el 12-21.

### Cambios

| # | URL | Qué cambió | Por qué (dato) | Hipótesis | Métrica a mirar | Revisión |
|---|---|---|---|---|---|---|
| 75 | `/plataformas-educativas/` + `/en/education-platforms/` | **Datos de terceros corregidos.** Fila de Hotmart: "9,9 % de cada venta más un cargo fijo por transacción", sin montos en dólares. El ejemplo de USD 12.480 por año pasa a la regla sin dinero: duplicar las ventas duplica lo que se le paga a la plataforma, y en los cursos baratos el cargo fijo pesa más. Fila de Tiendup: se saca "docentes"; queda lo que ningún plan trae (trayectos entre cursos, entregas que corrige un docente, integración con sistemas propios). "Tarifas y planes revisados en diciembre de 2026". `updated: 2026-12-22`. Title, meta, H1 y `answer` sin cambios. | Los dos hallazgos de arriba. Es la página de dinero, y los motores de IA citan justamente estas comparaciones. Sacar los montos cumple además la regla de no publicar dinero, que tenía abierta la excepción de Hotmart (pendiente 6 del dueño). | Ninguna sobre tráfico. La comparación pasa a coincidir con las fuentes que enlaza. | Relectura de las dos URLs. | 2026-12-29 |

### Indexación (URL Inspection de Google, las 54 URLs del sitemap)
- **54 de 54 indexadas con canonical propio.** Las dos guías de membresía (#72) quedaron indexadas el 12-21.
- La guía de apuntes ES sigue sin releerse desde el 12-07, aunque se pidió el 12-18 y el 12-21. Pedida otra vez hoy.
- Las más atrasadas: tutor de IA ES (10-21), soluciones EdTech ES (11-01), corrección asistida ES y EN (11-02 y 11-03).
- `inspect_urls.py` cayó con un error 500 de la API en una URL: ahora reintenta hasta cuatro veces.

### Crawlers (`bun run crawlers 2`, 12-20 → 12-22)
- OAI-SearchBot: protección EN (como todos los días) y membresía EN. GPTBot: 6 páginas, entre ellas las dos de membresía. PerplexityBot: la home EN. ChatGPT-User y ClaudeBot: nada.
- bingbot: 14 páginas, entre ellas Dr. La Rosa ES y EN hoy y la guía de apuntes EN el 12-21. Googlebot: 13 páginas, migración ES tres veces y las dos de membresía.

### Bing Webmaster (10-22 → 12-20)
- 13 impresiones, 0 clics, sin cambios.
- Membresía EN y apuntes EN figuran "Discovered but not crawled"; la de apuntes EN ya la pidió bingbot el 12-21, así que el panel viene atrasado.
- El panel de IndexNow muestra envíos hasta el 12-17, pero los deploys del 12-18 y el 12-21 recibieron 200 en el CI. También es atraso del panel, no una falla del envío.

### Repos de clientes desde la última corrida
- Apoyo Escolar RV: un cambio de SEO propio (`d643d07b`). Lu Apuntes: nada desde el 12-18. Ninguna guía queda desactualizada.

### Auditoría técnica y envíos
- `astro check` sin errores; build de 72 páginas. `check-dist.mjs` del hub ES/EN: title, meta, canonical, hreflang, JSON-LD (Service, WebPage, BreadcrumbList, FAQPage) y sitemap correctos, `dateModified` 2026-12-22.
- Deploy por push a `main` (run 51053469764, ok). IndexNow desde CI: 200 para las dos URLs del hub. Crawl de producción: 54/54 URLs, 56 links internos sin rotos, 404 y redirecciones correctas; siguen los 19 avisos menores de largo de title o meta.
- Sitemap reenviado a GSC. `request_indexing` (cuenta 0), 4 aceptadas: hub ES y EN, cobros EN y guía de apuntes ES. Bing: pedido enviado para el hub ES y EN (las dos ya figuran indexadas).

### Pendientes / hipótesis para próximas corridas
- **12-23**: #59 (GSC + SERP real de OpenSEO, USA, profundidad 30, línea de base pos 21), #74, sección de páginas como imagen en protección y vocabulario de "membresía" en protección ES. **12-29**: #75 (relectura del hub). **2027-01-04**: #54 y #62, con el reparto de "vender apuntes" entre caso y guía y las queries de alumnos que venden sus apuntes en la guía EN. **2027-01-06**: #63, con "auto-marked" en la nota de corrección EN. **2027-01-07**: #67. **2027-01-08**: #70 y #71. **2027-01-11**: #48 junto con #72 y #73.
- Lo que queda de terceros sin fuente directa: que en Hotmart el suscriptor tiene que volver a suscribirse (guías de migración y de membresía). El centro de ayuda de Hotmart se lee con el Chrome de noVNC, no con curl: buscar ahí el artículo de suscripciones.
- **Para el dueño, en orden de impacto:** (1) links desde los sitios de los clientes hacia el caso o el hub; (2) en Apoyo Escolar RV, confirmar si ya se resolvieron las bajas de WhatsApp que fallaban; (3) la renovación por transferencia no suma los días restantes y el corrector rechaza `x+y` contra `y+x`; (4) 22.000+ registrados o los 18.700 que publica el cliente; (5) `sameAs` con más perfiles reales y autor con nombre; (6) el commit `6ce459f` con atribución (los montos de Hotmart ya no están en el hub).
- No tocar: hub ES/EN (#75), guías de membresía (#72), migración ES/EN (#73), evals ES/EN (#70), guías de grupos (#67), corrección ES/EN (#63), guías de apuntes (#54 y #62), protección ES/EN (#59, hasta mañana), cobros, casos, nota de costo ES/EN (consolidada), redirecciones e índice de soluciones (consolidados), páginas de servicio de evaluación (cerradas).

### Evolución desde el inicio del log

| Corrida | Ventana 28 d | Clics | Impresiones | Posición |
|---|---|---|---|---|
| 1 (10-05) | 09-07 → 10-05 | 4 | ~85 | ~7 (90 d: 29,5) |
| 20 (10-30) | 10-02 → 10-29 | 7 | 158 | 7,9 |
| 36 (11-23) | 10-26 → 11-22 | 3 | 398 | 9,6 |
| 46 (12-07) | 11-09 → 12-06 | 3 | 562 | 16,2 |
| 54 (12-17) | 11-19 → 12-16 | 6 | 725 | 17,5 |
| 56 (12-21) | 11-23 → 12-20 | 6 | 803 | 18,1 |
| 57 (12-22) | 11-24 → 12-21 | 6 | 821 | 18,0 |

(Tabla completa corrida por corrida en la corrida 50.)


---

## 2026-12-23 — Corrida 58

### Métricas generales (GSC, datos hasta 2026-12-22; el 12-21 y el 12-22 son preliminares)

| Ventana | Clics | Impresiones | CTR | Posición |
|---|---|---|---|---|
| Últimos 28 d (11-25 → 12-22) | 6 | 829 | 0,7 % | 18,2 |
| 28 d anteriores (10-28 → 11-24) | 2 | 409 | 0,5 % | 10,6 |
| Últimos 7 d (12-16 → 12-22) | 1 | 233 | 0,4 % | 19,2 |
| 7 d anteriores (12-09 → 12-15) | 4 | 240 | 1,7 % | 15,6 |

- **28 d: 829 impresiones, récord (821 ayer), el doble que los 28 d anteriores.** La semana sigue con 1 clic.
- **Guía de membresía ES (#72): primer día con datos y ya en pos 1.** El 12-22, en España, "como migrar una membresia" y "como migrar una membresia a otra plataforma" salen en pos 1 y "como migrar una membresia sin perder miembros" en pos 9. Antes de la guía, esas queries caían en la de migración en pos 64–72. Es un solo día: se evalúa el 01-11.
- Protección ES baja de pos 8,0 a 57,0 en la semana. No es una caída: sus 10 impresiones son casi todas de "como proteger el contenido de una membresia" en pos 90, desde España.
- Guía de apuntes EN: 63 imp en la semana (49 la anterior), pos 20,1. Primera página del sitio en 28 d: 115 imp y 2 clics.
- #70: "tutorial de evaluación de agente" 25 imp en la semana en pos 16,6 (12 en 25,8). Sigue subiendo; se evalúa el 01-08.
- Países (7 d): USA 58, España 51 (pos 31,4), Argentina 19, México 17, Colombia 15, Reino Unido 14 (1 clic). Dispositivo: desktop 141 imp en pos 24,6, mobile 92 en 10,9.

### Revisiones de hoy

| # | Resultado |
|---|---|
| 59 (title EN de protección con "download protection", 12-02) | **Funcionó. Se consolida.** "download protection for courses": de 15 imp en pos 17,9 (28 d, línea de base) a 42 imp en pos 8,4; en los últimos 14 días, 33 imp en pos 6,2 casi todos los días. **SERP real de OpenSEO (Google USA, desktop, profundidad 30): pos 8, vista en 3 de 3 lecturas (era 21).** La ES no se movió por esto. Falta el clic: 0 en 42 imp, que en pos 6–8 todavía es ruido. Mismo patrón que el #70: el title con las palabras de la query mueve la posición. |
| 74 (link a la guía de membresía desde el hub) | **Funcionó.** Las dos guías se indexaron el 12-21, el día de publicación. |
| Vocabulario de "membresía" en protección ES | **Decidido no agregarlo.** La guía de membresía ya tiene un H2 que coincide con la query ("Cómo proteger el contenido de una membresía") y salió pos 1 en sus queries hermanas el primer día. Agregar la palabra a protección pondría dos páginas a competir por una query de 6 imp. Se mira el 12-30 qué URL elige Google para "como proteger el contenido de una membresia". |

### Cambios

| # | URL | Qué cambió | Por qué (dato) | Hipótesis | Métrica a mirar | Revisión |
|---|---|---|---|---|---|---|
| 76 | `/plataformas-educativas/proteccion-de-contenido/` + `/en/education-platforms/content-protection/` | **Sección nueva: "PDFs que se leen sin descargarse: páginas como imagen"** (EN: "PDFs that can be read but not downloaded: pages as images"). Por qué esconder el botón no alcanza, tabla de tres formas de entregar un PDF, el costo (texto no seleccionable, lector de pantalla) y cuándo conviene, con link a la guía de apuntes. Fila nueva en la tabla de medidas. FAQ nueva: "¿Alcanza con sacar el botón de descarga del visor de PDF?". `updated: 2026-12-23`. Title, meta, H1 y `answer` sin cambios. | Pendiente desde el #62: la página decía cómo marcar un PDF pero no cómo evitar que se descargue, y Lu Apuntes lo resuelve así desde diciembre. Con el #59 consolidado, la página ya se puede tocar. En la semana apareció "how do i stop customers from sharing or downloading my paid course videos?" (pos 8). | La EN conserva la pos 6–8 de "download protection for courses" y suma queries sobre PDFs ("download pdf", "view only", "prevent download"). Los motores de IA la citan para "cómo evitar que descarguen un PDF". | Posición de "download protection for courses"; queries nuevas con "pdf" en las dos URLs; relectura de Google; pedidos de OAI-SearchBot. | 2027-01-08 |

- **Antes de publicar, contrastado con el código actual (`origin/main`) de Apoyo Escolar RV:** el enlace firmado del video sigue venciendo a los 30 minutos (`DEFAULT_TTL_SECONDS = 60 * 30` en `rehelios.ts`) y el aviso del reproductor sigue cada 15 s (`PLAYBACK_HEARTBEAT_INTERVAL_MS`). La página sigue diciendo la verdad. No se publicaron los topes exactos de lectura de Lu Apuntes.

### Indexación (URL Inspection de Google, las 54 URLs del sitemap)
- **54 de 54 indexadas con canonical propio.** El hub ES y EN se releyó el 12-22, minutos después del pedido: el #75 ya está en el índice. Cobros EN también se releyó el 12-22, con el #64.
- La guía de apuntes ES sigue sin releerse desde el 12-07, aunque se pidió cuatro veces. Se deja de pedir: no está atrasada por falta de pedidos.
- **`request_indexing` devolvió `quota_exceeded` en el primer pedido** (cuenta 0), después de 4 pedidos ayer. No se pidió nada a Google hoy; protección ES y EN quedan para mañana.
- Las más atrasadas: tutor de IA ES (10-21), soluciones EdTech ES (11-01), corrección asistida ES y EN (11-02 y 11-03).

### Crawlers (`bun run crawlers 2`, 12-21 → 12-23)
- OAI-SearchBot: protección EN (como todos los días) y membresía EN. GPTBot: las dos guías de membresía. ChatGPT-User: la home. PerplexityBot: la home EN. ClaudeBot: nada.
- bingbot: 12 páginas, entre ellas protección EN y apuntes EN el 12-21 y evals ES hoy. Googlebot: 17 páginas; migración ES 3 veces y las dos guías de membresía. Los `/ 301` de Googlebot son pedidos por http (verificado con curl).

### Bing Webmaster
- Protección ES y EN: "Indexed successfully". Pedido de indexación aceptado para las dos.
- Las dos marcan un aviso "Alt attribute for images is missing". Es el `alt=""` de los logos de Lu Apuntes y Dr. La Rosa en las tarjetas de casos (`CaseCard.astro`), que es intencional: al lado del logo ya está el nombre del cliente. No se cambia.

### Repos de clientes desde la última corrida
- Apoyo Escolar RV: comprar sin sesión lleva a registrarse y vuelve al curso, redirecciones y fechas de SEO propio, un arreglo en quizzes. Lu Apuntes: compilación de la API. Ninguna guía queda desactualizada.

### Terceros
- Hotmart, que el suscriptor tenga que volver a suscribirse al salir: **sigue sin fuente directa.** El buscador del centro de ayuda no devuelve nada sobre migrar suscripciones. Los artículos que sí existen dicen que la exportación de suscriptores trae el código, el estado y los datos del suscriptor, y que Hotmart nunca entrega el número de tarjeta. Coincide con lo que dicen las guías, pero no lo afirma. No se cambia el texto.

### Auditoría técnica y envíos
- `astro check` sin errores; build de 72 páginas. `check-dist.mjs` de las dos URLs: title, meta, canonical, hreflang, JSON-LD (Service, WebPage, BreadcrumbList, FAQPage) y sitemap correctos, `dateModified` 2026-12-23.
- Deploy por push a `main` (run 51327445639, ok). IndexNow desde CI: 200 para las dos URLs. Crawl de producción: 54/54 URLs, 56 links internos sin rotos, 404 y redirecciones correctas; siguen los 19 avisos menores de largo de title o meta.
- Sitemap reenviado a GSC.

### Pendientes / hipótesis para próximas corridas
- **12-24**: pedir indexación en Google de protección ES y EN (#76). **12-29**: #75 (ya releído; mirar si cambian las queries del hub). **12-30**: qué URL elige Google para "como proteger el contenido de una membresia". **2027-01-04**: #54 y #62, con el reparto de "vender apuntes" entre caso y guía y las queries de alumnos que venden sus apuntes en la guía EN. **2027-01-06**: #63, con "auto-marked" en la nota de corrección EN. **2027-01-07**: #67. **2027-01-08**: #70, #71 y #76. **2027-01-11**: #48 junto con #72 y #73.
- **Para el dueño, en orden de impacto:** (1) links desde los sitios de los clientes hacia el caso o el hub; (2) en Apoyo Escolar RV, confirmar si ya se resolvieron las bajas de WhatsApp que fallaban; (3) la renovación por transferencia no suma los días restantes y el corrector rechaza `x+y` contra `y+x`; (4) 22.000+ registrados o los 18.700 que publica el cliente; (5) `sameAs` con más perfiles reales y autor con nombre; (6) el commit `6ce459f` con atribución.
- No tocar: protección ES/EN (#76), hub ES/EN (#75), guías de membresía (#72), migración ES/EN (#73), evals ES/EN (#70), guías de grupos (#67), corrección ES/EN (#63), guías de apuntes (#54 y #62), cobros, casos, nota de costo ES/EN (consolidada), redirecciones e índice de soluciones (consolidados), páginas de servicio de evaluación (cerradas).

### Evolución desde el inicio del log

| Corrida | Ventana 28 d | Clics | Impresiones | Posición |
|---|---|---|---|---|
| 1 (10-05) | 09-07 → 10-05 | 4 | ~85 | ~7 (90 d: 29,5) |
| 20 (10-30) | 10-02 → 10-29 | 7 | 158 | 7,9 |
| 36 (11-23) | 10-26 → 11-22 | 3 | 398 | 9,6 |
| 46 (12-07) | 11-09 → 12-06 | 3 | 562 | 16,2 |
| 54 (12-17) | 11-19 → 12-16 | 6 | 725 | 17,5 |
| 56 (12-21) | 11-23 → 12-20 | 6 | 803 | 18,1 |
| 57 (12-22) | 11-24 → 12-21 | 6 | 821 | 18,0 |
| 58 (12-23) | 11-25 → 12-22 | 6 | 829 | 18,2 |

(Tabla completa corrida por corrida en la corrida 50.)


---

## 2026-12-24 — Corrida 59

### Métricas generales (GSC, datos hasta 2026-12-23; el 12-22 y el 12-23 son preliminares)

| Ventana | Clics | Impresiones | CTR | Posición |
|---|---|---|---|---|
| Últimos 28 d (11-26 → 12-23) | 6 | 858 | 0,7 % | 18,2 |
| 28 d anteriores (10-29 → 11-25) | 2 | 412 | 0,5 % | 10,7 |
| Últimos 7 d (12-17 → 12-23) | 1 | 234 | 0,4 % | 19,0 |
| 7 d anteriores (12-10 → 12-16) | 3 | 251 | 1,2 % | 15,7 |

- **28 d: 858 impresiones, récord (829 ayer), el doble que los 28 d anteriores.** La semana sigue con 1 clic. El 12-23 tuvo 40 impresiones en pos 14,9, el mejor día de la semana.
- **Guía de membresía ES (#72): 7 imp en pos 2,9 en su primera semana**; la EN, 4 en pos 5,8. "como migrar una membresia" en pos 1 y "como migrar una membresia sin perder miembros" en pos 3,7. La de migración todavía recibe "como migrar una membresia" (6 imp en pos 80): Google está pasando la query de una a otra.
- #59: "download protection for courses" 18 imp en la semana en pos 6,5, sin cambio. Protección EN: 20 imp en pos 10,3.
- #70: "tutorial de evaluación de agente" 27 imp en la semana en pos 16,2 (13 en 25,9). Sigue subiendo.
- Guía de apuntes EN: 63 imp y 1 clic en la semana, pos 18,7. Primera página del sitio en 28 d: 125 imp y 2 clics. Apareció "vendre notes de cours" (4 imp en pos 6, Francia).
- Países (7 d): USA 59, España 54 (pos 31,5), México 19, Colombia 16, Reino Unido 14 (1 clic), Argentina 13. Dispositivo: desktop 140 imp en pos 24,5, mobile 93 en 10,7.

### Hallazgo: la guía de apuntes ES perdió sus queries frente al caso
- **La guía `/plataformas-educativas/vender-apuntes-online/` tiene 0 impresiones desde el 12-17**, siete días seguidos. Del 12-07 al 12-16 había sacado 21, en pos 8–28 ("vender apuntes", "vender apuntes online", "vender apuntes digitales").
- Esas queries las sigue recibiendo el caso Lu Apuntes, en pos ~10: "vender apuntes online" 6 imp en 28 d, "venta de apuntes universitarios" 5, "vender apuntes" 2, "vender apuntes digitales" 2. El #54 apostaba a que la guía le sacara esas queries al caso. Por ahora pasa lo contrario.
- **La guía no usaba nunca "universitarios" ni "venta de apuntes".** El caso tiene "apuntes universitarios" en el H1 y "apuntes digitales" en el title. Es el mismo hueco de vocabulario que tenía "membresía", que la guía nueva resolvió en pos 1 el primer día.
- Google no relee la guía desde el 12-07, aunque se pidió cuatro veces. El caso se releyó el 12-23.

### Cambios

| # | URL | Qué cambió | Por qué (dato) | Hipótesis | Métrica a mirar | Revisión |
|---|---|---|---|---|---|---|
| 77 | `/plataformas-educativas/vender-apuntes-online/` + `/en/education-platforms/sell-study-notes-online/` | **Solo vocabulario.** ES: "apuntes universitarios" en el `answer` y en la presentación de Lu Apuntes, y una oración antes de la tabla de formas de vender ("La venta de apuntes universitarios pasa hoy por alguna de estas cuatro formas"). EN, espejo: "university study notes" en el `answer` y la misma oración. `updated: 2026-12-24`. Title, meta, H1 y H2 sin cambios. | Lo de arriba. Se toca dentro de la ventana del #54 y el #62 porque Google no leyó la página desde el 12-07, así que el #62 todavía no empezó a medirse, y porque la guía lleva 7 días sin impresiones. El cambio es chico a propósito: si mueve algo, se sabe qué fue. Es UBA y CBC de Medicina (README y sitio de Lu Apuntes), así que "universitarios" es exacto. | Cuando Google la relea, la guía vuelve a recibir impresiones para "vender apuntes*" y suma "venta de apuntes universitarios", y el caso queda con las queries de marca. | Impresiones de la guía ES por query; qué URL elige Google para "venta de apuntes universitarios" y "vender apuntes online"; fecha de relectura. | 2027-01-04 (con #54 y #62) |

### Indexación (URL Inspection de Google, las 54 URLs del sitemap)
- **54 de 54 indexadas con canonical propio.** Se releyeron ayer y hoy `/casos/`, `/casos/lu-apuntes/`, `/en/cases/`, `/en/solutions/` y `/en/blog/`.
- **El #76 todavía no está en el índice:** protección ES sigue con la lectura del 12-08 y la EN con la del 12-09.
- **`request_indexing` volvió a devolver `quota_exceeded` en el primer pedido** (cuenta 0, 9:01 ART), y ayer no se había pedido nada. Es el segundo día seguido. Las rutinas de Apoyo (10:00) y NCLEX (11:00) usan la misma cuenta después que esta, así que vantalogics llega siempre a una cuota ya gastada. No se reintenta hoy.
- Las más atrasadas: tutor de IA ES (10-21), soluciones EdTech ES (11-01), corrección asistida ES y EN (11-02 y 11-03).

### Crawlers (`bun run crawlers 1`, 12-23 → 12-24)
- OAI-SearchBot: protección EN (como todos los días). GPTBot: 2 pedidos. ChatGPT-User, ClaudeBot y PerplexityBot: nada.
- bingbot: 9 páginas, entre ellas migración ES y EN, protección EN y Dr. La Rosa ES y EN. Googlebot: 14 páginas, sobre todo casos e índices EN; ninguna guía.

### Bing Webmaster
- **La guía de apuntes EN ya figura "Indexed successfully"** (el 12-22 decía "Discovered but not crawled"). La ES sigue "Discovered but not crawled". Pedido de indexación enviado para las dos.

### Repos de clientes desde la última corrida
- Apoyo Escolar RV: SEO propio de las landings de cátedra (`39acc1e4`). Lu Apuntes: nada. Ninguna guía queda desactualizada.

### Auditoría técnica y envíos
- `astro check` sin errores; build de 72 páginas. `check-dist.mjs` de las dos URLs: title, meta, canonical, hreflang, JSON-LD (Service, WebPage, BreadcrumbList, FAQPage) y sitemap correctos, `dateModified` 2026-12-24.
- Deploy por push a `main` (run 51581360384, ok). IndexNow desde CI: 200 para las dos URLs. Producción: el texto nuevo está en las dos páginas. Crawl: 54/54 URLs, 56 links internos sin rotos, 404 y redirecciones correctas; siguen los 19 avisos menores de largo de title o meta.
- Sitemap reenviado a GSC.

### Pendientes / hipótesis para próximas corridas
- **Próxima corrida**: pedir indexación en Google, en este orden: protección ES y EN (#76), apuntes ES (#77). Si la cuota vuelve a estar gastada, decidir con el dueño un turno para vantalogics (ver abajo). **12-29**: #75. **12-30**: qué URL elige Google para "como proteger el contenido de una membresia". **2027-01-04**: #54, #62 y #77, con el reparto de "vender apuntes" entre caso y guía y las queries de alumnos que venden sus apuntes en la guía EN. **2027-01-06**: #63, con "auto-marked". **2027-01-07**: #67. **2027-01-08**: #70, #71 y #76. **2027-01-11**: #48 junto con #72 y #73.
- **Para el dueño, en orden de impacto:** (1) links desde los sitios de los clientes hacia el caso o el hub; (2) **cuota de "Solicitar indexación"**: falló dos días seguidos a las 9:00; mover la rutina de vantalogics después de las de Apoyo y NCLEX no sirve si ellas la gastan, conviene repartir los días (por ejemplo, vantalogics lunes, miércoles y viernes); (3) en Apoyo Escolar RV, confirmar si ya se resolvieron las bajas de WhatsApp que fallaban; (4) la renovación por transferencia no suma los días restantes y el corrector rechaza `x+y` contra `y+x`; (5) 22.000+ registrados o los 18.700 que publica el cliente; (6) `sameAs` con más perfiles reales y autor con nombre; (7) el commit `6ce459f` con atribución.
- No tocar: guías de apuntes ES/EN (#77), protección ES/EN (#76), hub ES/EN (#75), guías de membresía (#72), migración ES/EN (#73), evals ES/EN (#70), guías de grupos (#67), corrección ES/EN (#63), cobros, casos, nota de costo ES/EN (consolidada), redirecciones e índice de soluciones (consolidados), páginas de servicio de evaluación (cerradas).

### Evolución desde el inicio del log

| Corrida | Ventana 28 d | Clics | Impresiones | Posición |
|---|---|---|---|---|
| 1 (10-05) | 09-07 → 10-05 | 4 | ~85 | ~7 (90 d: 29,5) |
| 20 (10-30) | 10-02 → 10-29 | 7 | 158 | 7,9 |
| 36 (11-23) | 10-26 → 11-22 | 3 | 398 | 9,6 |
| 46 (12-07) | 11-09 → 12-06 | 3 | 562 | 16,2 |
| 54 (12-17) | 11-19 → 12-16 | 6 | 725 | 17,5 |
| 56 (12-21) | 11-23 → 12-20 | 6 | 803 | 18,1 |
| 58 (12-23) | 11-25 → 12-22 | 6 | 829 | 18,2 |
| 59 (12-24) | 11-26 → 12-23 | 6 | 858 | 18,2 |

(Tabla completa corrida por corrida en la corrida 50.)


---

## 2026-12-25 — Corrida 60

### Métricas generales (GSC, datos hasta 2026-12-24; el 12-23 y el 12-24 son preliminares)

| Ventana | Clics | Impresiones | CTR | Posición |
|---|---|---|---|---|
| Últimos 28 d (11-27 → 12-24) | 6 | 858 | 0,7 % | 18,1 |
| 28 d anteriores (10-30 → 11-26) | 2 | 420 | 0,5 % | 11,9 |
| Últimos 7 d (12-18 → 12-24) | 0 | 228 | 0,0 % | 19,9 |
| 7 d anteriores (12-11 → 12-17) | 3 | 239 | 1,3 % | 16,2 |

- **28 d: 858 impresiones, igual que ayer y el doble que los 28 d anteriores.** La semana queda en 0 clics: los 2 clics de Lu Apuntes del 12-09 y el 12-13 y el del 12-17 salieron de la ventana. El 12-24 tuvo 26 impresiones en pos 24, víspera de feriado.
- **Guía de membresía ES (#72): 12 imp en pos 5,4 en la semana**; "como migrar una membresia sin perder miembros" en pos 4,6, "como migrar una membresia a otra plataforma" en 4,3 y "como migrar una membresia" en 6,0. La de migración todavía recibe "como migrar una membresia" (6 imp en pos 80). El reparto sigue igual que ayer.
- #70: "tutorial de evaluación de agente" 25 imp en la semana en pos 14,8 (16 en 25,9 la anterior). Sigue subiendo; evals ES junta 32 imp en pos 17,8.
- #59: "download protection for courses" 18 imp en pos 6,7, estable.
- Guía de apuntes EN: 64 imp en pos 19,3. La ES sigue en 0 imp desde el 12-17 (#77 todavía sin releer).
- Query nueva de cola: "curso rv" (16 imp en 28 d, pos 31) en el caso Apoyo Escolar RV. Es navegacional, de gente que busca el sitio del cliente: no se trabaja.
- Países (7 d): España 58 (pos 31,0), USA 57, México 18, Reino Unido 12, Colombia 12, Argentina 10. Dispositivo: desktop 140 imp en pos 25,1, mobile 87 en 11,5.

### Hallazgo: la guía de cobros describía un mecanismo que Lu Apuntes cambió ayer
- El commit `bb46e48` de Lu Apuntes (12-24, `origin/main`) pasa los mails a otro proveedor y marca la orden como pagada con un update condicional (`ne(orders.status, "paid")` + `returning`). Solo el aviso que la marca manda el mail de compra. El README dice que el proveedor nuevo no documenta claves de idempotencia y que las de los mensajes solo las usa el proveedor anterior.
- La guía de cobros ES y EN decía "el email de compra se manda con una clave que el servicio de correo usa para no enviarlo dos veces". Con el proveedor nuevo eso ya no es cierto.
- El resto del párrafo se contrastó con el código actual: cada aviso sigue registrándose como `paymentId:status` y se ignora si ya se procesó, y el permiso sigue con `onConflictDoNothing`.

### Cambios

| # | URL | Qué cambió | Por qué (dato) | Hipótesis | Métrica a mirar | Revisión |
|---|---|---|---|---|---|---|
| 78 | `/plataformas-educativas/cobros-y-acceso/` + `/en/education-platforms/payments-and-access/` | **Dato corregido.** El párrafo de Lu Apuntes ahora explica el control nuevo: la orden se marca como pagada solo si todavía no lo estaba, el aviso que la marca primero da el permiso y manda el email, y el otro termina ahí; el control vive en la base de datos, así que vale aunque cambie el servicio de correo. La prueba 2 de la lista pasa a "mandar dos veces el mismo aviso, una vez seguidos y otra vez al mismo tiempo". `updated: 2026-12-25`. Title, meta, H1, `answer` y FAQ sin cambios. No se nombra a ningún proveedor de correo. | El hallazgo de arriba. Es un error de hecho, así que se corrige aunque la página estaba en "no tocar". | Ninguna sobre tráfico. La guía vuelve a coincidir con el código del cliente, y la prueba nueva le suma a la guía un caso que las guías de webhooks no suelen cubrir (avisos simultáneos). | Relectura de las dos URLs. | 2027-01-01 |

### Indexación (URL Inspection de Google, las 54 URLs del sitemap)
- **54 de 54 indexadas con canonical propio.**
- **El #76 y el #77 siguen sin entrar:** protección ES con la lectura del 12-08, protección EN con la del 12-09, apuntes ES con la del 12-07.
- **`request_indexing` devolvió `quota_exceeded` en el primer pedido por tercer día seguido** (cuenta 0, 9:00 ART). No se reintenta.
- Las más atrasadas: tutor de IA ES (10-21), soluciones EdTech ES (11-01), corrección asistida ES y EN (11-02 y 11-03).

### Crawlers (`bun run crawlers 1`, 12-24 → 12-25)
- OAI-SearchBot: protección EN (como todos los días). GPTBot: 1 pedido. ChatGPT-User, ClaudeBot y PerplexityBot: nada.
- bingbot: 6 páginas, entre ellas **protección ES hoy (lleva el #76)** y evals ES. Googlebot: 24 páginas, sobre todo redirecciones viejas, índices y evals ES y EN; ninguna de las guías pendientes.

### Bing Webmaster
- Cobros ES: "Indexed successfully", pedido de indexación aceptado. Cobros EN: "Indexed successfully"; el pedido no devolvió confirmación en dos intentos. Apuntes ES sigue "Discovered but not crawled" (pedido el 12-24; hoy tampoco devolvió confirmación). IndexNow desde el CI ya avisó de las dos de cobros.

### Repos de clientes desde la última corrida
- Lu Apuntes: `bb46e48` (lo de arriba). Apoyo Escolar RV: nada nuevo desde `39acc1e4`. Ninguna otra guía queda desactualizada: no hay otra mención a claves de idempotencia ni a proveedores de correo en el sitio.

### Auditoría técnica y envíos
- `astro check` sin errores; build de 72 páginas. `check-dist.mjs` de las dos URLs: title, meta, canonical, hreflang, JSON-LD (Service, WebPage, BreadcrumbList, FAQPage) y sitemap correctos, `dateModified` 2026-12-25.
- Deploy por push a `main` (run 51781916351, ok). IndexNow desde CI: 200 para las dos URLs. Producción: el texto nuevo está en las dos páginas. Crawl: 54/54 URLs, 56 links internos sin rotos, 404 y redirecciones correctas; siguen los 19 avisos menores de largo de title o meta. `llms.txt` ya lista las guías de membresía y de cobros.
- Sitemap reenviado a GSC.

### Pendientes / hipótesis para próximas corridas
- **Próxima corrida**: pedir indexación en Google, en este orden: protección ES y EN (#76), apuntes ES (#77), cobros ES y EN (#78). **12-29**: #75. **12-30**: qué URL elige Google para "como proteger el contenido de una membresia". **2027-01-01**: #78 (relectura). **2027-01-04**: #54, #62 y #77. **2027-01-06**: #63, con "auto-marked". **2027-01-07**: #67. **2027-01-08**: #70, #71 y #76. **2027-01-11**: #48 junto con #72 y #73.
- **Para el dueño, en orden de impacto:** (1) links desde los sitios de los clientes hacia el caso o el hub; (2) **cuota de "Solicitar indexación": tres días seguidos agotada a las 9:00.** Hay cinco URLs cambiadas esperando y ninguna se pudo pedir. Sigue la propuesta de repartir los días entre vantalogics, Apoyo y NCLEX; (3) en Apoyo Escolar RV, confirmar si ya se resolvieron las bajas de WhatsApp que fallaban; (4) la renovación por transferencia no suma los días restantes y el corrector rechaza `x+y` contra `y+x`; (5) 22.000+ registrados o los 18.700 que publica el cliente; (6) `sameAs` con más perfiles reales y autor con nombre; (7) el commit `6ce459f` con atribución.
- No tocar: cobros ES/EN (#78), guías de apuntes ES/EN (#77), protección ES/EN (#76), hub ES/EN (#75), guías de membresía (#72), migración ES/EN (#73), evals ES/EN (#70), guías de grupos (#67), corrección ES/EN (#63), casos, nota de costo ES/EN (consolidada), redirecciones e índice de soluciones (consolidados), páginas de servicio de evaluación (cerradas).

### Evolución desde el inicio del log

| Corrida | Ventana 28 d | Clics | Impresiones | Posición |
|---|---|---|---|---|
| 1 (10-05) | 09-07 → 10-05 | 4 | ~85 | ~7 (90 d: 29,5) |
| 20 (10-30) | 10-02 → 10-29 | 7 | 158 | 7,9 |
| 36 (11-23) | 10-26 → 11-22 | 3 | 398 | 9,6 |
| 46 (12-07) | 11-09 → 12-06 | 3 | 562 | 16,2 |
| 54 (12-17) | 11-19 → 12-16 | 6 | 725 | 17,5 |
| 56 (12-21) | 11-23 → 12-20 | 6 | 803 | 18,1 |
| 58 (12-23) | 11-25 → 12-22 | 6 | 829 | 18,2 |
| 59 (12-24) | 11-26 → 12-23 | 6 | 858 | 18,2 |
| 60 (12-25) | 11-27 → 12-24 | 6 | 858 | 18,1 |

(Tabla completa corrida por corrida en la corrida 50.)
