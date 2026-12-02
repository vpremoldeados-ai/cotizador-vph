# Instrucciones del proyecto — Cotizador VPH Premoldeados

> Documento de contexto y traspaso para que otro proyecto/sesión retome el trabajo sin perder información.
> Última actualización: 02/07/2026.

---

## 1. Contexto del negocio

- **Empresa:** VPH Vassallo Premoldeados — fábrica de premoldeados de hormigón en la localidad de **Toledo, Córdoba, Argentina** (16 km de Córdoba Capital). Fundada por Marcelo Vassallo (ing. civil) en 2010.
- **Producto principal:** Loseta Cribada (piso de hormigón armado para ingreso a cocheras/estacionamientos). Todas las losetas usan **hierro de construcción 4,2 mm**.
- **Equipo (7 personas):** Marcelo Vassallo (dueño/director), Sofía (administración, ventas por WhatsApp, compras, coordinación de entregas), Gustavo (encargado de planta), Antonio Darío y Matías (operarios), Eduardo (vendedor en la calle para corralones, part-time).
- **Canal principal con clientes:** WhatsApp (+54 9 351 760-5362). Email: vpremoldeados@gmail.com.
- **Clientela:** ~80% Córdoba Capital, ~10% localidades cercanas (hasta 30 km), ~10% resto del país.

---

## 2. Qué es el cotizador y dónde vive

- Es un **único archivo `index.html`** (~122 KB) con HTML+CSS+JS embebido (sin dependencias externas salvo Web3Forms).
- **Repositorio GitHub:** `https://github.com/vpremoldeados-ai/cotizador-vph` (rama `main`).
- **Publicado con GitHub Pages:** `https://vpremoldeados-ai.github.io/cotizador-vph/`
- **Embebido como iframe** (tamaño 1425×710) dentro de la página única (Inicio) del sitio Wix **www.vpremoldeados.com**.
- **ID del sitio Wix:** `6f9e39de-6dde-49fe-9c97-d6709700e7ba`
- Carpeta de trabajo local: `D:\Google Drive VPH\CLAUDE AI\MEJORAS WIX\cotizador-vph` (es un repo git con remote HTTPS).
- Las fotos están en `cotizador-vph/Fotos en Cotizador/Fotos cada producto/<Categoría>/<Producto>/N.jpg`. Marca de agua: solo texto "www.vpremoldeados.com" (sin franja).

---

## 3. FLUJO DE TRABAJO Y GOTCHAS CRÍTICOS (leer sí o sí)

### Publicar cambios
1. Editar `index.html` con las herramientas de archivo (Read/Write/Edit) → escriben en la ruta Windows real.
2. **Commit + Push se hace con GitHub Desktop** (app de escritorio). El git de la terminal **NO tiene credenciales** para `push` (da `could not read Username`). Por eso publica el usuario desde GitHub Desktop, o se automatiza la app.
3. GitHub Pages tarda ~2-4 min en desplegar. Para evitar caché al verificar, usar `?v=N` o `?nc=timestamp` en la URL.

### ⚠️ Gotcha #1 — Lag/truncado del mount de Google Drive (el más peligroso)
La carpeta está en Google Drive. La **terminal (mount Linux) suele ver una versión vieja o TRUNCADA** de `index.html`, mientras que las herramientas de archivo (Read/Write/Edit, ruta Windows) y GitHub Desktop ven la versión real y completa.
- **Síntoma:** `wc -l`/`tail` en bash muestran el archivo cortado o sin `</html>`, aunque el archivo real esté bien.
- **Una vez se publicó una versión truncada y rompió el sitio** (no renderizaban las categorías porque se cortó el script antes de `initCategories()`). Se arregló reescribiendo el final del script.
- **Reglas:**
  - No commitear desde la terminal confiando en lo que ve bash.
  - Después de cada edición, **verificar el final del archivo con la herramienta Read** (que termine en `</script></body></html>`).
  - El diff que muestra **GitHub Desktop** es la fuente de verdad de lo que se va a subir.
  - Si bash quedó desincronizado, `git restore index.html` reescribe la copia local con la versión de `origin`.

### ⚠️ Gotcha #2 — Caché del CDN de GitHub Pages
Al cargar la página puede servir la versión anterior unos minutos. **El archivo real desplegado se verifica** con un XHR síncrono cache-busted desde el navegador (ver sección 9). Si móvil ve lo nuevo y PC lo viejo (o viceversa), casi siempre es caché del navegador → `Ctrl+F5`.

### Método de verificación recomendado (navegador con Claude in Chrome)
- Cargar `https://vpremoldeados-ai.github.io/cotizador-vph/?v=N`.
- Ejecutar JS con `XMLHttpRequest` **síncrono** a `location.origin+location.pathname+'?nc='+Date.now()` para traer el HTML servido sin caché y buscar strings.
- Validar sintaxis del script con `new Function(scriptBody)` (un error de sintaxis rompe TODO el JS y deja la pantalla vacía).
- Validaciones de runtime: `typeof catalog`, `Object.keys(catalog)`, render de pantallas, etc.

---

## 4. Catálogo y precios (estado actual)

4 categorías, 11 productos. **Código `LC60` (Rectangular) ≠ `L60` (Listón).** El **descuento 20% aplica SOLO a LC60**.

| Categoría | Código | Producto | Precio | Tipo | per_m2 / notas |
|---|---|---|---|---|---|
| Losetas Cribadas | **LC60** | Cribada Rectangular | $8.474 → **$6.779 c/20%** | m2 | per_m2 4,3 · MÁS VENDIDA · única en promo |
| Losetas Cribadas | LC40 | Cribada Cuadrada | $4.888 | m2 | per_m2 7 |
| Losetas Green | GB35 | Green Block 35×35×6 | $3.803 | m2 | per_m2 8 |
| Losetas Green | GR35 | Green Rombo 35×35×6 | $4.566 | m2 | per_m2 8 |
| Losetas Green | GC35 | Green Círculo 35×35×6 | $4.566 | m2 | per_m2 8 |
| Topes Estac. | TET50 | Tope Trapecio 15×12×50 | $8.371 | units | |
| Topes Estac. | TEC50 | Tope Circular 18×12×50 | $11.134 | units | |
| Topes Estac. | TET100 | Tope Trapecio 15×12×100 | $21.476 | units | |
| Topes Estac. | TEC100 | Tope Cuadrado 15×15×100 | $25.768 | units | |
| Cordones/Listones | L60 | Listón 60×8×6 | $1.742 | ml | |
| Cordones/Listones | CC10 | Cordón Confinamiento 40×9×10 | $1.603 | ml | |

> Importante: el 26/06/2026 se aplicó **−20% a todos los precios EXCEPTO LC60** (que quedó en $8.474 y muestra su promo aparte). Para futuras actualizaciones de precio, editar el campo `price:` de cada producto; LC60 no se toca salvo indicación expresa.

---

## 5. Promoción y cuenta regresiva

```js
const promotion = { active:true, discount:0.20, endDate: new Date(2026, 6, 3, 23, 59, 59), ... };
const PROMO_CODES = ["LC60"];        // descuento solo en LC60
const MAS_VENDIDA_CODE = "LC60";     // badge "Más vendida"
function getPriceWithDiscount(p, code){ return (promotion.active && PROMO_CODES.includes(code)) ? Math.round(p*(1-promotion.discount)) : p; }
```
- **Banner con cuenta regresiva** (`#promotionBanner`) está en `#screen-categories`, arriba de la grilla. Texto: "🔥 20% OFF en Loseta Cribada Rectangular" + "⏳ Termina en `#countdownDisplay`".
- `updateCountdown()` actualiza `#countdownDisplay` cada segundo y oculta el banner si la promo terminó. Se inicia en `initCategories()`.
- Para renovar la promo: cambiar `endDate`. (Mes en JS es 0-based: julio = 6.)
- En LC60 el Subtotal del detalle ya se calcula con el precio con descuento ($6.779 × cantidad); no se muestra línea "Descuento (20%)" aparte.

---

## 6. Entrega, fletes y formas de pago

```js
const destinations = {
  retiro:   { cost: 0,      ... }, // Retirar en fábrica (Toledo)
  capital:  { cost: 28000,  ... }, // Córdoba Capital
  cercanas: { cost: 39000,  ... }, // Hasta 30 Km Av. Circunv. Cba Cap.
  argentina:{ cost: 185000, ... }  // A todo Argentina (posible variación)
};
```
- El flete se multiplica por la cantidad de pallets (`Math.ceil(unidades / per_pallet)`).
- Para `cercanas` y `argentina` aparece una caja de **localidad** + nota "sujeto a verificar la entrega".
- **Formas de pago:** `contado` (transferencia), `tarjeta-macro` (12 cuotas s/interés), `otros-3` (3 cuotas), `otros-6` (6 cuotas). Se muestran las cuotas y el valor de cada una.

---

## 7. Las 4 pantallas y comportamiento móvil

- Pantalla 1 `#screen-categories` (categorías) · 2 `#screen-products` · 3 `#screen-detail` · 4 `#screen-cart`.
- Título global centrado arriba + breadcrumb a la izquierda debajo.
- **Móvil — apertura a pantalla completa:** el iframe de Wix NO permite auto-altura por código (HtmlComponent no tiene setter de altura sin Wix Studio/headless). Solución vigente: en móvil (`EMBEDDED && innerWidth<768`) la pantalla de categorías muestra "Tocá para ver y cotizar ↗" y al tocar una categoría **abre el cotizador completo en pestaña nueva** con `?cat=<NombreCategoría>`, que aterriza directo en los productos de esa categoría. En PC sigue 100% embebido.
- Existe código de **auto-altura por postMessage** (`type:'vphCotizadorHeight'`) listo para cuando migren a Wix Studio/headless (hoy Wix clásico no lo aprovecha).
- **Resaltado de campos a completar:** en el detalle, cantidad/destino/forma de pago se muestran con borde azul pulsante (`.needs-action`) y pasan a verde (`.field-done`) al completarse. En el carrito los selectores globales se muestran en verde (ya definidos, editables).
- **Chip de precio por m²:** en Cribadas y Green cada tarjeta muestra "$X /m²" (redondeado) en azul/negrita (`.product-per-m2`) para comparar.
- Pantalla 4: botón "+ Agregar más productos" arriba; teléfono junto al botón de email; mismo destino/forma de pago forzado para todo el carrito.

---

## 8. Envío del presupuesto por email (Web3Forms)

El botón **"Enviar por Email"** de la pantalla 4 ya NO usa `mailto`. Ahora envía en segundo plano con **Web3Forms** y el visitante no hace nada más.
- Endpoint: `POST https://api.web3forms.com/submit` (JSON).
- **Access key:** `b6b4a86b-2844-44b4-a9eb-9ffea9a78f89` (cuenta de vpremoldeados@gmail.com).
- El email llega a **vpremoldeados@gmail.com** con asunto "Nuevo presupuesto web - Tel: … - Total $…" y el detalle completo (productos, cantidades, destino, totales, cuotas).
- Requiere teléfono válido (≥10 dígitos) — el botón se habilita solo con teléfono cargado.
- Al enviar muestra "✅ ¡Listo! Recibimos tu pedido". Si el envío falla, abre `mailto` como respaldo.
- El botón de **WhatsApp** sigue funcionando aparte (arma el mensaje y abre wa.me).

---

## 9. Tracking del sitio Wix (Meta Pixel, GA4, GTM, Google Ads)

> Esto vive en el **sitio Wix** (Ajustes → Código personalizado y GTM), NO en el cotizador.

- **Meta Pixel:** `1862540764595189`.
  - **Problema resuelto (26/06/2026):** estaba inicializándose **3 veces** ("Duplicate Pixel ID"). Causa: 2 entradas manuales en Código Personalizado de Wix ("Facebook Pixel" y "24-04-25 Pixel de Meta") + 1 vía GTM.
  - **Fix aplicado:** se **desactivó** la entrada **"24-04-25 Pixel de Meta"** en Wix → Ajustes → Código Personalizado. Quedó en **1 sola inicialización**. Reversible (toggle).
  - Pendiente opcional: confirmar en Meta Events Manager / Pixel Helper que no haya más duplicado y que los eventos lleguen una vez.
- **Google Analytics 4:** `G-18CMTRFK14`, cargado **una sola vez vía GTM** (limpio, sin duplicados).
- **Google Tag Manager:** contenedor `GTM-N2R3PG7` (carga una vez).
- **Google Ads:** tag de conversiones `AW-931711279` (configurado una vez).
- **Eventos personalizados** en dataLayer: `page_view`, `Pageview`, `seccion_visible`, `tiempo_en_pagina`, `scroll_depth`, `scroll`. Advertencias menores de Meta: se mandan con `fbq('track', …)` y conviene `trackCustom`; además `Pageview` debería ser `PageView` (casing). No rompen nada.
- Avisos "[Violation] setTimeout took 60ms" y "preloaded but not used" = ruido de rendimiento, ignorables.

### Verificación GA4 realizada (26/06/2026)
GA4 verificado en vivo por red + Tiempo Real + DebugView. **El tráfico se mide bien**, pero **las conversiones estaban en CERO**:
- GA4 propiedad: `VASSALLO Fábrica Premoldeados`, cuenta `73676003`, property `279943205`. Carga 1 sola vez vía GTM + **server-side tagging** (contenedor en Google Cloud Run `server-side-tagging-…run.app`).
- **Eventos que SÍ llegan (10):** `first_visit`, `page_view`, `Pageview`, `phone_call_click`, `scroll`, `scroll_depth`, `seccion_visible`, `session_start`, `tiempo_en_pagina`, `user_engagement`.
- **Eventos clave (conversiones) definidos:** `generate_lead` ⭐, `lead` ⭐, `purchase` (sin marcar). Los tres marcaban "No se han detectado datos de flujo" en 28 días → **0 conversiones**.
- **Causa raíz:** el lead real (clic WhatsApp/Email) ocurre dentro del **iframe del cotizador (github.io)**, distinto dominio que Wix → sus clics nunca llegaban al GA4 del padre.

### Acciones aplicadas (26/06/2026)
1. **GA4:** se marcó `phone_call_click` como **evento clave (conversión)**. Captura clics al teléfono desde ya. (Reversible: quitar la estrella en GA4 → Admin → Eventos.)
2. **Cotizador (`index.html`):** se agregó GA4 (`gtag` con `send_page_view:false` para NO duplicar vistas) y una función `trackLead(method,value)` que dispara `generate_lead` (currency ARS, value=total) al **Enviar por WhatsApp** y al confirmarse el **Enviar por Email**. ⚠️ Falta **publicar con GitHub Desktop** para que tome efecto.

### Pendiente
- **Publicar el cotizador** (GitHub Desktop) y verificar en GA4 DebugView que `generate_lead` dispare al usar WhatsApp/Email.
- **Verificar conversiones de Google Ads** (`AW-931711279`): misma causa raíz; una vez que el lead dispare, confirmar que registre conversión en Ads.
- **Limpiar `Pageview` duplicado (causa raíz identificada en GTM):** ver sección 12.

---

## 12. Inventario de Google Tag Manager (revisado 26/06/2026)

**Hay 3 contenedores en 2 cuentas (más de lo que se creía):**
- Cuenta *Vassallo Premoldeados* → web **GTM-MR648Z** (no documentado antes; revisar si está instalado o es legado — en el dataLayer del sitio solo aparece GTM-N2R3PG7).
- Cuenta *Vassallo Premoldeados de Hormigón* → servidor **GTM-TDGXHDWQ** (server-side, Cloud Run) + web **GTM-N2R3PG7** (el activo; v18 publicada hace ~17 días).

**Etiquetas en `GTM-N2R3PG7` (10):**
- **Google Analytics configuración de GA4** — ID `G-18CMTRFK14`, `send_page_view=true`, *All Pages*. Es la ÚNICA config de GA4 y manda el `page_view` correcto (1 vez). NO tocar.
- **Etiqueta de Google** — ID `AW-931711279` (Google **Ads**, no GA4), *Initialization*. NO tocar (pausarla rompería Ads).
- **Vinculación de conversiones** (Conversion Linker) — All Pages.
- **Conversiones Google Ads** (`AW-931711279`): *Etiqueta Clic Teléfono Header* (trigger Clic Teléfono Header), *Etiqueta Formulario* (Formulario Oficial), *Etiqueta WhatsApp Oficial* (Activador Whatsapp en Web). → Los leads se miden como conversión en **Ads**, no en GA4 (por eso GA4 estaba en 0).
- **Suite Facebook Conversions API** (4 tags): `…-GA4_Config`, `…-GA4_Event`, `…-Pixel_Event`, `…-Pixel_Setup`. `Pixel_Setup` hace `fbq('init','1862540764595189')` (otra fuente de init del Pixel, sumada a las de Wix).

**⚠️ Causa raíz del `page_view`/`Pageview` duplicado en GA4:**
El tag **`FB_CONVERSIONS_API-…-GA4_Event`** (tipo *evento de GA4*, ID `G-18CMTRFK14`) tiene **Nombre del evento = `{{Event}}`** y dispara en *Custom_Event + DOM_Ready*. Es decir, **reenvía a GA4 todos los eventos del dataLayer con su nombre tal cual**, incluido el `Pageview` (casing), generando el evento extra además del `page_view` de la config. NO es una segunda config de GA4.

**Fix aplicado en workspace (26/06/2026) — PROBADO, falta PUBLICAR:**
- Se creó el activador **"Excepción - Eventos de página (no GA4 relay)"** (Evento personalizado, regex `^(page_view|Pageview|gtm\..*)$`) y se agregó como **excepción** al tag `FB_CONVERSIONS_API-…-GA4_Event`.
- **Probado en Vista previa (Tag Assistant):** en `page_view` el tag `GA4_Event` queda en "no activadas" (deja de duplicar); en `tiempo_en_pagina` (y demás eventos legítimos) sigue activándose. No afecta Meta CAPI ni Google Ads.
- **Estado: PUBLICADO** el 26/06/2026 22:19 como **Versión 19 "Fix page_view duplicado en GA4"** de `GTM-N2R3PG7`. En vivo en producción. Reversible (publicar una versión anterior o quitar la excepción).
- **Confirmación pendiente (24-48 h):** en GA4 → Informes, verificar que el conteo de `page_view` (Vistas) baje y que dejen de entrar eventos `Pageview`/`gtm.dom` nuevos.
- Pendiente menor opcional: la propiedad vieja **UA-73676003-1** (Universal Analytics) sigue apareciendo en el contenedor — UA está discontinuado desde jul-2023, no recoge datos; se puede limpiar en otra pasada.

---

## 13. Revisión de Google Ads (conversiones) — 26/06/2026

**Cuenta:** Google Ads VPH (Nº 675-906-2306), tag `AW-931711279`.

**Estado actual (últimos 30 días): gasta pero NO registra conversiones.**
- Costo **ARS 21.050,14**, **331 impresiones**, **0 conversiones**, 2 campañas habilitadas (Búsqueda).
- Aviso de facturación: **"El saldo está por agotarse"** (revisar método de pago / saldo).

**Acciones de conversión: 17 en total (cuenta MUY desordenada).** Estados:
- **Botón flotante WhatsApp en Web** (Sitio web, valor ARS5000, Principal) → **"Requiere atención"**.
- **Clic Teléfono Header** (Sitio web, Principal, ventana 90 días) → **"Requiere atención"**.
- **Envío de Formulario en Sitio Web** (Principal) → **Activa**.
- **Conversation started** (mensajes, Google) → Activa. **Lead form - Submit** → Secundario, sin conversiones.
- Legado/basura a limpiar: *Tiendanube Website purchases* (Inactiva), *Tiendanube Backend purchases*, varias *Smart campaign* (clicks to call / map / ad clicks), *Calls from Smart Campaign Ads* — todas "No hay conversiones recientes". Tiendanube ni siquiera es la plataforma actual.
- Diagnóstico de la conversión WhatsApp: **Modo de consentimiento OK** (verde). El "Requiere atención" es por **falta de conversiones recientes**, no por etiqueta rota.

**Lectura:** la plumbing está (tags disparan en GTM, consent OK, valores cargados), pero o el **volumen es bajísimo** (331 impresiones ≈ pocos clics) o hay un **problema de atribución** en WhatsApp/Teléfono. No se puede distinguir sin una **prueba real con clic** (Tag Assistant) sobre una sesión con `gclid`.

**Recomendaciones (NO aplicadas, requieren decisión del dueño):**
1. **Probar** el disparo+atribución de WhatsApp y Teléfono con un clic real (Tag Assistant) para confirmar que cuentan.
2. **Limpiar las 17 acciones:** dejar como **Principales** solo WhatsApp + Teléfono + Formulario; pasar el resto (Tiendanube, Smart campaign, compras) a **Secundarias** o eliminarlas. Tener varias "Principales" irrelevantes ensucia la optimización.
3. **Saldo/facturación:** resolver el aviso de saldo por agotarse.
4. **Volumen:** 331 impresiones en 30 días es muy poco; con tan pocos clics, 0 conversiones puede ser simplemente falta de tráfico.

### Matriz de medición de los 4 botones de lead (probado en vivo 27/06/2026)

| Acción de lead | GA4 | Google Ads | Meta Pixel |
|---|---|---|---|
| **Botón flotante Teléfono** (Wix) | ✅ `phone_call_click` | ✅ `phone_call_click` (conv, value 1) | ✅ `phone_call_click` |
| **Botón flotante WhatsApp** (Wix) | ✅ `whatsapp_click` | ✅ `whatsapp_click` (conv, value 1) | ✅ `whatsapp_click` |
| **Cotizador → Enviar por WhatsApp** (iframe) | ✅ `generate_lead` | ❌ **NO** | ❌ **NO** |
| **Cotizador → Enviar por Email** (iframe) | ✅ `generate_lead` | ❌ **NO** | ❌ **NO** |

**Conclusión:**
- Los **2 botones flotantes** del sitio Wix se miden **en los 3 lados** (GA4 + Google Ads + Meta). Su conversión SÍ dispara — el "Requiere atención"/0 conversiones de Ads es por **falta de tráfico de anuncios** (331 impresiones/30d), no por configuración rota.
- ⚠️ **HUECO:** los **2 botones del cotizador** (el lead más caliente: el cliente ya armó el presupuesto) **solo se miden en GA4**. Google Ads y Meta NO los ven, porque el iframe (github.io) solo tiene el gtag de GA4, no el tag de Ads (`AW-931711279`) ni el Pixel de Meta. → Ads/Meta no pueden optimizar ni atribuir esos leads.

**Para cerrar el hueco del cotizador (pendiente, requiere decisión):**
- Opción A (recomendada, robusta): que el cotizador envíe un `postMessage` al Wix padre al hacer clic en WhatsApp/Email, y en GTM un listener dispare la conversión de Ads + el evento de Meta. (El cotizador ya tiene infraestructura de postMessage para la altura.)
- Opción B (rápida): agregar dentro del `index.html` del cotizador el tag de conversión de Google Ads (`gtag('event','conversion',{send_to:'AW-931711279/<label>'})`) y el Pixel de Meta (`fbq('track', ...)`) junto al `trackLead` actual. Más simple pero duplica píxeles en el iframe.

### Cierre del hueco del cotizador — IMPLEMENTADO (Opción A, 27/06/2026)
1. **Cotizador (`index.html`):** `trackLead()` ahora, además del `generate_lead` a GA4, hace `window.parent.postMessage({type:'vph_cotizador_lead', method, value, currency:'ARS'}, '*')`. ⚠️ **Falta PUBLICAR con GitHub Desktop.**
2. **GTM (`GTM-N2R3PG7`, Versión 20 "Cotizador leads a Ads + Meta" — PUBLICADA):** nuevo tag HTML personalizado **"Cotizador Lead - Ads + Meta"** (All Pages) que escucha el `postMessage` (con verificación de origin `vpremoldeados-ai.github.io`) y dispara:
   - Google Ads conversión `AW-931711279/zqpFCMzyg4gYEK-So7wD` (la misma que "Botón flotante WhatsApp en Web") con value y currency ARS.
   - Meta `fbq('trackCustom','cotizador_lead', {...})`.
   - dataLayer `cotizador_lead`.
3. **Validado en vivo:** ambas llamadas (Ads `pagead/conversion/...label=zqpFCMzyg4gYEK-So7wD&value&currency_code=ARS` y Meta `ev=cotizador_lead`) devuelven 200.
- **Nota:** los leads del cotizador (WhatsApp y Email) cuentan como la conversión de WhatsApp en Ads. Si se quiere separar Email, crear una conversión dedicada y ramificar por `method` en el tag.

### ✅ CONFIRMADO end-to-end en producción (02/07/2026)
- Se verificó que `index.html` local está publicado: repo sincronizado con `origin/main` (commit `c5f5de2`), working tree limpio (confirmado también en GitHub Desktop), y el `trackLead()` con GA4 `generate_lead` + `postMessage` ya está en el archivo real.
- Prueba en vivo sobre `https://www.vpremoldeados.com` (Claude in Chrome): se simuló el `postMessage` `vph_cotizador_lead` (origin `vpremoldeados-ai.github.io`) y se confirmó que el listener de GTM lo captura y dispara correctamente:
  - **Google Ads:** evento `conversion` a `AW-931711279/zqpFCMzyg4gYEK-So7wD` con `value` y `currency:'ARS'` — request visto en `googleads.g.doubleclick.net/pagead/viewthroughconversion` y `google.com/pagead/1p-conversion`.
  - **Meta Pixel:** `fbq('track','conversion',{value,currency:'ARS'})` + `fbq('trackCustom','cotizador_lead',{...})`.
  - **dataLayer:** entra el evento `cotizador_lead` con `lead_method` y `lead_value`.
- Nota menor: una de las dos llamadas redundantes de Ads (`viewthroughconversion`) devolvió `503` puntual en la prueba; la equivalente `1p-conversion` sí se registró — no afecta la medición real (Google reintenta/usa la otra ruta).
- **Conclusión: el hueco de medición del cotizador está cerrado y operativo.** No queda pendiente de esta sección.

### 🔧 Fixes de UI móvil (02/07/2026)

**1. Franja de reseñas de Google tapaba el header verde de Wix (custom code, arreglado vía API):**
- Causa: el embed de Wix "CRO - Social proof band v4 (inline)" (`db4f507a-cbf3-4988-80f4-045cd49b2335`, Cuerpo del sitio - Inicio) calculaba la posición `top` de la franja de reseñas solo en base a la altura de la barra de countdown, con un fallback fijo de 45px — nunca medía el header real de Wix.
- Fix (aplicado con la Custom Embeds API de Wix, revisión 6): ahora mide `header`/`#SITE_HEADER` real y suma esa altura al offset. Confirmado por el usuario que ya se ve bien.
- Nota para el futuro: para tocar código personalizado de Wix, usar la **Custom Embeds API** (`GET/PATCH https://www.wixapis.com/embeds/v1/custom-embeds`) vía `CallWixSiteAPI`, no la UI del editor (es frágil, se desactivan toggles por error de auto-scroll).

**2. Pantalla inicial del cotizador (categorías) muy desordenada en móvil — rediseño compacto (`index.html`, pendiente de publicar):**
- Antes: título grande de 2 líneas + "Inicio" suelto sin sentido + tarjetas con miniaturas chicas desalineadas + descripción larga que estiraba las tarjetas.
- Cambios aplicados en `index.html` y **PUBLICADOS Y CONFIRMADOS en producción (02/07/2026)**:
  - Cada tarjeta de categoría ahora muestra **una sola imagen destacada grande** (`.category-img-wrap` / `.category-img`, la primera foto del primer producto) en vez de la fila de miniaturas chicas.
  - Se quitó el texto redundante "Tocá para ver y cotizar ↗" (la tarjeta entera ya es clickeable).
  - La descripción se recorta a 2 líneas con `-webkit-line-clamp` para que no estire la tarjeta.
  - El título global "Selecciona una categoría" se achica en móvil y queda en una sola línea (16px, `white-space:nowrap`).
  - El breadcrumb "Inicio" se oculta por completo en la pantalla de categorías (no aporta nada ahí).
  - Resultado: las 4 categorías entran en pantalla sin scroll, con menos ruido visual. Validado con un mockup en el navegador antes de aplicar, y confirmado en vivo por el usuario tras publicar.

### 🔧 Fix: "Inicio" no volvía a vpremoldeados.com en móvil — PUBLICADO Y CONFIRMADO (02/07/2026)
- **Problema:** en móvil, tocar una categoría abre el cotizador en pantalla completa en una pestaña nueva apuntando a `vpremoldeados-ai.github.io` (escape hatch para evitar scroll anidado dentro del iframe embebido de Wix — ver `selectCategory()`). Una vez ahí, tocar "Inicio" solo reseteaba la vista interna del cotizador, dejando al usuario navegando en el dominio de GitHub Pages sin volver nunca a la web real.
- **Investigación:** se revisó si el cotizador ya tenía una forma de evitar ese escape (auto-ajuste de altura vía `postMessage('vphCotizadorHeight', ...)` a Wix, ya implementado en el cotizador). Se confirmó leyendo el HTML fuente de `www.vpremoldeados.com` que **ese listener NO existe del lado de Wix** — el mecanismo de auto-altura está huérfano, nadie lo escucha. Por eso NO se quitó el escape hatch (sacarlo sin el auto-resize conectado podría reintroducir el scroll cortado que ese hatch evita).
- **Fix aplicado (opción segura, sin tocar el escape hatch):** nueva función `goHomeOrCategories()`. Si el cotizador corre standalone (`!EMBEDDED`, es decir la pestaña de pantalla completa), tocar "Inicio" hace `window.location.href = 'https://www.vpremoldeados.com/'`. Si está embebido normalmente (desktop), sigue comportándose igual que antes (solo resetea la vista interna). El botón "+ Agregar más productos" NO se tocó — sigue dejando elegir otra categoría sin salir del cotizador, para no interrumpir una compra en curso.
- Verificado en vivo: se abrió el cotizador standalone con `?cat=Losetas Cribadas`, se tocó "Inicio" y navegó correctamente a `www.vpremoldeados.com`.
- **Pendiente futuro (mejora prolija, no urgente):** conectar el auto-resize real — agregar en Wix un custom code que escuche `postMessage` tipo `vphCotizadorHeight` y ajuste la altura del iframe del cotizador, para poder eliminar el escape hatch a pestaña nueva por completo y que todo quede embebido en la web sin salir nunca del dominio. Requiere identificar el iframe exacto del cotizador en el editor de Wix.

---

## 10. Preferencias de trabajo del usuario

- Responder **conciso y directo**, en español.
- Hacer **muchas preguntas de a una** para conocer datos de la empresa; armar planes de acción con revisiones de progreso.
- Usa mucho Google Sheets para registrar operaciones.

---

## 11. Historial de cambios de esta sesión (resumen)

1. Marca de agua de texto en todas las imágenes; unificación de formato JPG y corrección de color.
2. Carga correcta de galerías por producto.
3. Embed que ocupa todo el alto; tipografías más grandes (estilo MercadoLibre); título arriba + breadcrumb abajo.
4. Peso y Pallets debajo de la caja de cantidad (Topes y Cordones/Listones).
5. Carrito: "Agregar más productos" arriba; forzar mismo destino/forma de pago; cuotas en el total; teléfono junto a "Enviar por Email" (obligatorio).
6. Esquema de fletes por 4 zonas + caja de localidad con verificación.
7. Descuento 20% solo en LC60 (Cribada Rectangular), no en flete; badge "Más vendida"; Subtotal de LC60 ya con descuento aplicado.
8. Responsive móvil: grilla de categorías sin scroll horizontal (Green 3, Topes 2×2); pantalla 2 ocupa el ancho (Green 1 columna); inputs/botones táctiles (≥48px, font 16px anti-zoom iOS).
9. Móvil: tocar categoría abre el cotizador a pantalla completa (`?cat=`).
10. Resaltado de campos a completar (azul pulsante → verde).
11. Chip de precio por m² (redondeado) en Cribadas y Green.
12. Banner con cuenta regresiva de la promo (se había perdido del HTML; recreado), fin al 3/7/2026.
13. Actualización de precios −20% en todos menos LC60.
14. "Enviar por Email" automático con Web3Forms (sin abrir el correo del visitante).
15. Fix del Meta Pixel duplicado (desactivada la entrada "24-04-25 Pixel de Meta").
16. Verificación de GA4 (tráfico OK, conversiones en 0). Se marcó `phone_call_click` como conversión en GA4 y se agregó `generate_lead` (WhatsApp + Email) al cotizador. Pendiente publicar y limpiar `Pageview` duplicado.

---

## 14. Mejoras de interfaz (01/09/2026) — editadas en local, PENDIENTE PUBLICAR con GitHub Desktop

Revisión completa de las 4 pantallas en PC (1425×710) y móvil (375 px) y arreglos aplicados en `index.html`:

1. **Formato de montos unificado:** nueva función `fmt(n)` (punto de miles, sin decimales, `$5.857`). Reemplazó los 52 `toLocaleString()` sin locale, que en español mostraban `$5857` junto a `$25.185` y en navegadores en inglés `$5,857`.
2. **Botón de carrito global** `#cartBtn` (arriba a la derecha, todas las pantallas). Aparece solo con productos cargados y se oculta en el carrito. En móvil es solo ícono + cantidad. Se quitó el 🛒 chico que vivía dentro de la ficha (era el único acceso al carrito). `refreshCartBtn()` lo actualiza desde `updateCartCount()` y `showScreen()`.
3. **Aviso (toast) al "Agregar y seguir"**: `showToast()` sobre `#vphToast`, 2,6 s.
4. **"+ Agregar más productos" estaba invisible:** vivía dentro de `.screen-header`, que está oculto globalmente (`display:none !important`) desde que el título pasó arriba. Ahora va en su propia fila `#cartAddMore`.
5. **Carrito en PC a 2 columnas:** ítems a la izquierda con todo el alto, totales + envío a la derecha en `#cartSide`. `showScreen()` pone `display:grid` en línea para el carrito cuando `innerWidth >= 768` (no usar `!important` en CSS para esto: pisaba el `display:none` en línea y el carrito se veía en todas las pantallas). En móvil `#screen-cart` scrollea entero (antes la lista iba en una caja de ~110 px con botones Editar/Quitar cortados).
6. **Un solo bloque de precio en la ficha:** el precio por m² pasó a ser un renglón secundario (`.ref-m2`) dentro del bloque del precio contado por unidad; se eliminó la segunda caja y el `refOffM2`. La escalera de formas de pago queda como único comparador.
7. **Mensajes en línea en vez de `alert()`:** `showFieldError()/hideFieldError()` sobre `#qtyError` (cantidad vacía, con foco al primer input), `#cartError` (carrito vacío al enviar) y `#emailHint` (teléfono). No queda ningún `alert()`.
8. **Textos truncados:** nota de entrega en móvil hasta 3 renglones, franja de confianza envuelve (ya no se pierde "Te contactamos en menos de 24 hs"), descripción de ítems del carrito sin recorte, totales del carrito en móvil a 15 px para que "Bonificación contado (30,5% OFF)" entre en un renglón. Título móvil a 14 px con lugar para el botón de carrito.
9. **Accesibilidad básica:** tarjetas de categoría/producto y miniaturas con `role="button"`, `tabindex="0"`, `aria-label` y activación con Enter/Espacio (`makeKeyboardClickable()`); breadcrumb con `tabindex` solo en tramos clickeables; `:focus-visible` con contorno verde; `aria-label` en Editar/Quitar; `label for` + `inputmode="numeric"` en el teléfono.

Verificado en local (servidor estático en `localhost:8765`) en PC y móvil: navegación, toast, errores en línea, carrito con 2 ítems, teclado. Sintaxis de los scripts chequeada con `node --check`.

**Publicado y confirmado en producción el 02/09/2026** (commit `a628320`, deploy de Pages en <1 min).

---

## 15. Mejoras tomadas de MercadoLibre (02/09/2026) — editadas en local, PENDIENTE PUBLICAR

Se recorrió ML (listado "loseta cribada hormigón", ficha de la publicación de VASSALLO y carrito) midiendo tamaños: título de ficha 22 px, precio 28 px, cuerpo 13-14 px (nunca menos de 12), tarjeta de listado 240×240, miniaturas verticales de 56 px, botón de 48 px. Cambios aplicados en `index.html`:

1. **Listado con pestañas de categoría** (`#catTabs`, `renderCatTabs()`): se aterriza directo en "Losetas Cribadas" con pestañas para cambiar, sin pasar por la pantalla de categorías. `useTabs()` devuelve `true` siempre (la pantalla de categorías queda solo como respaldo). **Corrección importante al doc:** el "escape" que abría el cotizador en pestaña nueva en móvil embebido (sección 7) **ya no existe en el código** desde el modo encaje: `selectCategory()` navega dentro del embed, así que las pestañas aplican también en móvil embebido. `goToCategories()` lleva al listado y en él el breadcrumb se oculta.
2. **Precio por m² como principal en losetas** en las tarjetas del listado (tachado de lista /m², unidad y cuotas como líneas secundarias). Topes y cordones siguen por unidad.
3. **Ficha:** nombre del producto visible a 22 px en la columna central (`.detail-name`; el título global pasa a mostrar la categoría), precio de 30 px sin caja, "Lo que tenés que saber" con 3 datos + desplegable "Ver más características", y desplegables `#detailExtras`: **Para qué sirve**, **Cómo se coloca** y **Preguntas frecuentes**. Los textos de uso/colocación salen de la publicación de VASSALLO en ML y viven en el catálogo por categoría (`uso`, `colocacion`, `faq`); hoy solo cargados en "Losetas Cribadas". Las FAQ genéricas (cálculo de cantidad, entrega, pago) se arman en `renderDetail()`.
4. **Galería PC estilo ML:** miniaturas verticales de 60 px a la izquierda y foto principal de 398×522. **Galería móvil:** carrusel deslizable `#mobileGallery` (280 px de alto, scroll-snap) con contador "1/7"; la foto fija y las miniaturas se ocultan.
5. **Barra fija inferior en móvil** (`#mobileBar`): total estimado + "Pedir presupuesto" siempre visibles; `updatePrice()` la actualiza (muestra "Falta la cantidad" cuando el total es 0).
6. **Escalera de formas de pago en móvil colapsada:** una línea resumen (`#escSummary`: cuotas + contado) y botón "Ver todas las formas de pago" (`toggleEscalera()`). En PC sigue completa.
7. **Piso de 12 px** en todo el modo encaje (nota de entrega, ayuda de cantidad, desglose, ítems del carrito, etc.). Para que la tarjeta de compra siga entrando en 700 px se quitó la franja de confianza de la ficha (queda solo en el carrito). Botones principales a 48 px.
8. **Carrito vacío con salida:** ícono, texto y botón "Ver productos".

Verificado en local en PC (1425×710) y móvil (375 px): pestañas, ficha, desplegables, carrusel y contador, barra fija, error de cantidad desde la barra, carrito vacío. Sin errores de consola. Sintaxis chequeada con `node --check`.

Pendiente opcional: cargar `uso`/`colocacion`/`faq` para Losetas Green, Topes y Cordones (hoy esas fichas solo muestran las FAQ genéricas).

**Publicado el 02/09/2026 (commit `47446b8`) y verificado en vivo en PC y móvil.**

### Correcciones tras la revisión en paralelo (02/09/2026) — publicadas en commit `4afa853`
- **Historial:** `showScreen()` ahora hace `replaceState` cuando se repite la misma pantalla (cambiar de pestaña, abrir con `?cat=`); antes "atrás" desde la ficha volvía a la primera categoría.
- **`editCartItem()` reescrito:** restauraba la cantidad parseando el texto del ítem ("43 unidades", "12 m.l.") y fallaba en casi todos los casos (con punto de miles `parseFloat("1.000")` da 1; en losetas cargadas por unidades no existe `#qty-units` → TypeError; "unidad(es)" y "m.l." no matcheaban). Ahora usa `item.m2` / `item.baseUnits` / `item.quantity` según `product.type`, marca los campos como completos y sincroniza destino/pago. Probado en los 5 caminos (m² por m², m² por unidades, unidades, m.l., m.l. por unidades): mismo subtotal al editar.
- Pestañas: `<nav>` con `aria-current` en la activa (se quitó `role="tab"` sin tabpanel), foco que vuelve a la pestaña activa al usar teclado, padding para que se vea el contorno de foco.
- Accesibilidad menor: `role="region"` en el carrusel, `alt` de la foto principal con el nombre del producto. Concordancia "apto para tránsito pesado".

### Segunda tanda de correcciones (02/09/2026) — revisión con 5 lentes + verificación adversarial, PENDIENTE PUBLICAR

Se relanzó la revisión en paralelo sobre el árbol de trabajo (`git diff a628320`) porque la primera corrida se cortó por límite de sesión a mitad de la verificación. La segunda corrida completó las 65 pasadas (5 revisores + 3 verificadores por hallazgo) y confirmó 6 problemas reales; los otros 14 hallazgos se descartaron tras refutarse con el código real (falsos positivos: por ejemplo "el badge % OFF sin estilo" resultó que sí tiene estilo por herencia, "el input queda tapado por la barra fija" no reproduce porque el navegador hace scroll-into-view del input enfocado). Fixes aplicados en `index.html`:

1. **`editCartItem()` en Cordones/Listones cargados por UNIDADES restauraba los metros redondeados en el campo "Unidades"** (ej. CC10: 10 unidades cargadas → al editar el campo mostraba "4" y el subtotal cambiaba de $8.215 a $4.929 si se reconfirmaba). `item.quantity` guarda los METROS, no las unidades; ahora se reconvierte con `Math.round(item.quantity * product.per_ml)`. Verificado con los 5 tipos de cantidad: mismo subtotal antes/después de editar.
2. **`editingCartIndex` quedaba vivo al salir de la ficha en modo edición** por la miga "Categoría", el botón global "Ver carrito" o eligiendo otro producto del listado: el siguiente producto agregado pisaba (`cart[editingCartIndex] = newItem`) al ítem que se estaba editando en lugar de sumarse. Se limpia en `selectProduct()`, `goToProductsCategory()` y `goToCart()`; en el listener de `popstate` solo se restaura si el índice sigue apuntando al mismo producto.
3. **Cambiar destino/forma de pago mientras se edita un ítem no se propagaba al resto del carrito** (la guarda de `syncCartDestPay()` lo bloqueaba en modo edición): el carrito podía terminar con destinos distintos por ítem y un total que no correspondía a ninguno. Ahora, al confirmar la edición, `addToCart()` propaga destino/pago/localidad a todo el carrito (misma regla que `updateGlobalCartOptions()`).
4. **En PC, la tarjeta de compra podía superar los 700 px del embed y cortarse sin aviso** (destino con localidad, cuotas con desglose de bonificación, etc. — el botón "Agregar y seguir" quedaba tapado por el `overflow:hidden` de `#screen-detail`, sin scroll ni indicio). Ahora `.detail-purchase` tiene `max-height:646px; overflow-y:auto`: en el caso base no se ve scrollbar, y en los estados más largos scrollea por dentro. Probado con destino "A todo Argentina" + 3 cuotas + 200 m²: la tarjeta scrollea y ambos botones son alcanzables.
5. **Nota de entrega en PC recortaba la base de la segunda línea:** el `max-height:28px !important` no alcanzaba para 2 renglones a 12px (piso de legibilidad agregado en la tanda anterior). Subido a 34px.
6. **Miniaturas verticales en PC: el anillo de foco de teclado quedaba recortado** por el `overflow-x:hidden` del contenedor de 64px (el outline se dibuja 4px afuera del elemento). Contenedor a 70px con padding de 5px arriba/izquierda.

Verificado en local: los 5 caminos de edición del carrito (subtotal idéntico), propagación de destino/pago al editar, `editingCartIndex` correctamente en `null` tras salir por la miga o por "Ver carrito" (un producto nuevo se agrega, no pisa al que se estaba editando), "atrás" del navegador vuelve a la categoría correcta, tarjeta de compra con scroll interno en el peor caso, nota de entrega a 2 líneas completas, foco de miniaturas sin recortar. Sin errores de consola. Sintaxis chequeada con `node --check`.

---

## 16. Menú de categorías en móvil: de una fila con scroll horizontal a grilla 2×2 (02/09/2026) — PENDIENTE PUBLICAR

El usuario reportó que en móvil el menú de pestañas de categoría (`#catTabs`) obligaba a desplazar el dedo hacia la derecha para ver "Topes de Estacionamiento" y "Cordones y Listones" — mala experiencia. Medido: las 4 pestañas sumaban 775px contra ~339px de ancho disponible.

**Fix:** en el media query móvil (`max-width:767px`), `.cat-tabs` pasa de fila con `overflow-x:auto` a `display:grid; grid-template-columns:repeat(2,1fr)` — las 4 categorías quedan siempre a la vista, en 2 filas de 2, sin scroll horizontal. El texto largo ("Topes de Estacionamiento") pasa a 2 líneas dentro de su celda (`white-space:normal`).

**Efecto secundario encontrado y corregido:** la grilla 2×2 ocupa ~46px más de alto que la fila anterior, lo que reveló un bug preexistente (ya presente en producción, solo que más leve) en el listado de productos en móvil: `.products-grid` usaba `display:grid; grid-auto-rows:1fr` para que las tarjetas de una categoría "entraran todas sin scroll" en el alto fijo de 700px/100dvh. Cuando el contenido de las tarjetas (specs largas, sin badge) no entraba en ese alto, `align-items:center` las centraba dentro de una fila más baja que su contenido y el nombre del producto quedaba recortado arriba, tapado por la línea divisoria de la tarjeta anterior (visible en "Topes de Estacionamiento", que tiene 4 productos con 3-4 specs cada uno).

Se probó cambiar solo `grid-auto-rows` a `auto`, pero el navegador seguía calculando cada fila más baja que el alto real del contenido (159px en vez de ~195px) — es un comportamiento conocido de CSS Grid con filas `auto`: el "automatic minimum size" que gobierna cuánto puede crecer una fila `auto` no siempre refleja el contenido real cuando el ítem es a su vez un grid propio. La solución fue dejar de usar CSS Grid para esta lista: `.products-grid` en móvil ahora es `display:flex; flex-direction:column` (igual que ya se resuelve el listado del carrito), con `overflow-y:auto` para que la categoría con más productos scrollee en vez de comprimirse. Hubo que agregar explícitamente `justify-content:flex-start`, porque el `justify-content:center` del estilo base (pensado para centrar las columnas de 280px en PC, sin efecto bajo `display:grid` en el eje vertical) pasó a centrar verticalmente la lista completa bajo `display:flex`, dejando un hueco gris arriba cuando la categoría tenía pocos productos (ej. "Losetas Cribadas", 2 ítems).

Verificado en local en móvil (375×812): las 4 pestañas siempre visibles sin scroll horizontal; "Topes de Estacionamiento" (4 productos, la categoría más larga) renderiza las 4 tarjetas completas y legibles, con scroll vertical solo en esa lista; "Losetas Cribadas" (2 productos) no scrollea y no deja hueco arriba; navegación pestaña → producto → detalle funciona; sin errores de consola. PC no se tocó (sigue en grilla de 4 columnas) y se confirmó sin cambios visuales.

**Ajuste chico (mismo día):** el título grande de arriba (`#globalTitle`) repetía el nombre de la categoría ya resaltado en la pestaña activa — a pedido del usuario se oculta en la pantalla de listado (PC y móvil), en `updateBreadcrumb()`; las pestañas quedan como único encabezado. Sigue mostrándose en las demás pantallas (categorías, ficha de producto, carrito). Verificado que las pestañas suben a la parte superior sin dejar hueco.

## 16. Azul de MercadoLibre para "vínculos" (10/09/2026), verde para precios/ahorros

El usuario pidió usar el azul de MercadoLibre (`#3483FA`, el que ML usa en su caja de compra) en "todo lo que tenga vínculo". Se agregaron 3 variables nuevas a `:root`: `--azul-ml`, `--azul-ml-hover` (`#2968C8`), `--azul-ml-claro` (`#EAF2FF`).

**Criterio aplicado (mismo que usa ML): azul = acción/link, verde = precio/ahorro/estado.** Se pasaron a azul (25 usos, script puntual por número de línea en `Cosas de Claude/`, no quedó en el repo): botones primario/secundario (`.btn-primary/.btn-secondary`), botones Editar del carrito, el botón flotante "Ver carrito", las pestañas de categoría (`.cat-tab`), el breadcrumb, el CTA "Ver y cotizar →" de las tarjetas, el anillo de foco de teclado (`:focus-visible`) y el resalte de la tarjeta de producto al enfocar/pasar el mouse, el borde de la miniatura seleccionada en la galería, y los desplegables tipo link ("+ Ver más características", el ícono +/− de "Para qué sirve" etc., "Ver todas las formas de pago").

**Quedó en verde a propósito** (no es "vínculo", es precio/ahorro/confirmación, igual que en la referencia de ML donde el "OFF" es verde y el precio es negro): los badges "% OFF" (tarjetas, ficha, escalera), "Más vendida", el precio grande (ya era negro/`--tinta`), "por m² contado", "cuotas sin interés", la caja de "No pagás nada ahora", notas de destino/localidad, "Aplica a todo tu carrito", bonificación del carrito, el resaltado pulsante de campos incompletos (`.needs-action`/`.field-done`). El botón de WhatsApp mantiene su verde de marca (`--whatsapp`), no se tocó.

Verificado en local en PC y móvil: botones, pestañas, breadcrumb, CTA de tarjeta y foco de teclado en azul; badges OFF, "Más vendida" y bonificación en verde; WhatsApp intacto. Sin errores de consola.

**Otro ajuste chico (mismo día):** el usuario reportó que en móvil solo podía scrollear la página hacia abajo tocando y arrastrando cerca de los bordes laterales. Causa: `.mg-track` (el carrusel de fotos de la ficha, ancho completo, único elemento con scroll horizontal en toda la interfaz móvil) tenía `scroll-snap-type:x mandatory`, que hace que el navegador capture el gesto táctil apenas se toca esa franja — incluso si el usuario quería scrollear la página, no la foto — y solo lo soltaba cerca de los bordes (fuera del carrusel). Es un problema conocido de `scroll-snap-type:mandatory` en carruseles nativos (`overflow-x:auto`) dentro de una página que también scrollea verticalmente. Se bajó a `scroll-snap-type:x proximity`: el carrusel sigue encajando en cada foto al soltar el dedo, pero deja de "ganarle" al scroll vertical cuando el gesto no es claramente horizontal. Verificado que el carrusel sigue scrolleando/encajando correctamente (sin errores de consola); la disambiguación real de gestos táctiles no se puede probar 100% en este entorno (sin dispositivo físico) — pedirle al usuario que confirme en su celular después de publicar.


## 17. Deep link de las tarjetas de la home al cotizador + franja de reseñas (17/09/2026 y 07/10/2026)

**Estado:** todo en vivo. Lo de Wix se aplica por API sin publicar el sitio; lo de `index.html` ya fue publicado por el usuario.

### Deep link `?cat=` / `?prod=` (en `index.html`)
- Al final del handler `DOMContentLoaded`, `?cat=<categoría>` abre esa categoría y, si viene `&prod=<código>`, abre directo la ficha del producto (`selectProduct`). Ya no se saltea en móvil embebido.
- Nombres exactos de categoría: `Losetas Cribadas`, `Losetas Green`, `Topes de Estacionamiento`.

### Custom embed de Wix "Deep link imagenes hacia el cotizador" (id `768e11bf-c2e3-4210-8b99-7c001b92c67d`, rev 5)
- Las 6 tarjetas-imagen de la home (links a `#cotizador`) se detectan por el `alt` del `<img>`: `tarjeta-losetas-pasto` y `tarjeta-losetas-cribadas` → Losetas Cribadas; `tarjeta-losetas-piedritas` y `tarjeta-losetas-green` → Losetas Green; `tarjeta-topes-autos-camionetas` y `tarjeta-topes-camiones-buses` → categoría Topes de Estacionamiento **sin producto fijo** (decisión del usuario: hay 4 topes y ninguno es "el de autos" o "el de camiones").
- Al hacer clic se cambia el `src` del iframe del cotizador a `https://vpremoldeados-ai.github.io/cotizador-vph/?cat=...`.
- **Gotcha:** Wix monta el iframe recién cuando el visitante scrollea cerca (lazy-mount). El primer clic llegaba antes de que el iframe existiera y no hacía nada. Solución: `MutationObserver` + reintentos hasta 20 s.
- Si el rediseño de la home cambia las tarjetas, listar los `alt` en vivo (`a[href*="cotizador"] img`) antes de tocar el `MAP` del embed.

> **Actualización 07/10/2026 (tarde), desde la sesión del rediseño web:** el embed del deep link va por
> la **rev 10**. Suma: el catálogo «Elegí tu modelo» como UNA imagen (`catalogo-modelos-pc/-movil`, y
> sus versiones `-v3` con la BNV-40) donde el modelo se elige por la posición del toque (tabla `ZONAS`),
> el banner `BNV-40-banner-*` → `?cat=Bases para Módulos&prod=BNV40K`, y 11 fichas sueltas `ficha-*`.
> Detalle completo en el CLAUDE.md de `MEJORAS WIX\REDISEÑO WEB` (§6 bis y §7).

### Franja de reseñas (embed "CRO - Social proof band v4 (inline)", id `db4f507a-cbf3-4988-80f4-045cd49b2335`)
- **APAGADA (rev 12, 07/10/2026) a pedido de Marcelo, en PC y celular. No reactivarla sin que él lo pida.**
  Ya la había pedido sacar el 20/08; la rev 11 de esta sesión la había vuelto a prender por error de contexto.
  Las reseñas reales viven en la franja del widget de Google y en la franja de opiniones de la home.
- (Historial) La rev 11 la achicaba a ~30 px y la mostraba también en PC. Las cifras 4,8 / 150 / "Junio 2026"
  están escritas a mano en el embed.

## 18. Base Nivel BNV-40 — pestaña «Bases para Módulos» (07/10/2026)
- Categoría nueva con `BNV40K` (con kit de nivelación, $52.500) y `BNV40` (base sola, $25.000), por unidad,
  12 por pallet, 6 por módulo. Precios de la cotización a empresas del 01/10 (base $25.000 + kit $27.500).
- En el CRM ambos entran con el código del Tablero `BNV40` (`CRM_CODE_MAP`); el kit (`KNIV`) se agrega a mano.
- Fotos en `Fotos en Cotizador/Fotos cada producto/Bases para Modulos/BNV-40/`. No hay foto de la base sin
  herrajes: la ficha «sin kit» usa la misma y lo aclara en specs.
- Con 5 categorías: `.cat-tabs` hace `flex-wrap` y las pestañas son más compactas (entran las 5 a 980 px);
  en móvil la 5ª ocupa toda la fila (`.cat-tab:last-child:nth-child(odd)`).
- **Pendiente:** cargar el precio en el catálogo del Tablero (lista separada).

### Cómo editar embeds de Wix por API
- siteId `6f9e39de-6dde-49fe-9c97-d6709700e7ba`, endpoint `https://www.wixapis.com/embeds/v1/custom-embeds`. El PATCH exige `id` + `revision` actual (hacer GET antes) y el código va en `embedData.html`.
- Para verificar en el navegador hay que hacer recarga dura (`location.reload(true)`); una pestaña abierta sigue mostrando la versión vieja. Probar siempre en la URL plana, sin query params.

## 19. Cubos de apoyo CA-30 y CA-40 + BNV-40 con IVA (27/10/2026) — PENDIENTE PUBLICAR con GitHub Desktop
- Pestaña «Bases para Módulos»: se sumaron `CA30` (Cubo de Apoyo CA-30, $24.200, 60 kg, 24 por pallet) y `CA40` (Cubo de Apoyo CA-40, $39.325, 144 kg, 10 por pallet). Precios CON IVA (base $20.000 y $32.500 + IVA).
- BNV-40 pasó a precio CON IVA, como el resto de la web: con kit $63.525 (antes $52.500), sin kit $30.250 (antes $25.000). Spec del kit: «pintado» (ya no zincado). Peso base 52 kg.
- Fotos nuevas en `Fotos en Cotizador/Fotos cada producto/Bases para Modulos/CA-30` (1 render + 2 foto real retocada) y `CA-40` (1 render), mismo formato 1080×1080 que la BNV-40.
- CRM: `CA30`→`CA30`, `CA40`→`CA40` (mismos códigos que en el Tablero).


## 20. Fotos nuevas de obras (ALENO) en 6 productos (03/11/2026) — PENDIENTE PUBLICAR con GitHub Desktop
- Origen: `D:\Google Drive VPH\CLAUDE AI\IMAGENES Y VIDEOS DE PRODUCTOS\CORRALONES\ALENO\Fotos de obras\<producto>\` (~130 fotos). Se eligieron las mejores y no repetidas: 23 fotos nuevas, numeradas a continuación de las existentes y sumadas al final de `images:` en `index.html`.
- Cantidades nuevas: Cribada Rectangular (LC60) 8–12, Cribada Cuadrada (LC40) 7–10, Green Block (GB35) 8–10, Green Rombo (GR35) 7–8, Tope Cuadrado 100 (TEC100) 8–12, Tope Trapecio 50 (TET50) 7–10.
- Formato: JPG 1024×1024 (recorte cuadrado con encuadre elegido a mano), corrección automática (balance de blancos suave, niveles, gamma, luz en sombras, contraste, saturación), nitidez leve y marca de agua «www.vpremoldeados.com» centrada (blanco con contorno oscuro, ~59 % del ancho), calidad JPEG 84.
- Sin fotos nuevas: Green Círculo (solo 2 fuentes de 528 y 654 px, y una ya está en uso), Tope Circular 50 (la 01 ya está en uso; la 02 mide 392 px) y Tope Trapecio 100 (no hay carpeta fuente).
- Se descartaron fuentes con patente legible, de baja resolución (<750 px de lado corto) o con colores poco naturales; las demás siguen en la carpeta ALENO por si se quieren sumar.
- Ojo: las miniaturas de la ficha no cargan en diferido, así que más fotos = más peso al abrir un producto (≈300 KB cada una). Tope Cuadrado 100 quedó con 13 fotos.


## 21. Se elimina el Cubo de Apoyo CA-40 (05/11/2026) — PENDIENTE PUBLICAR con GitHub Desktop
- Pedido de Marcelo: sacar el producto `CA40` del cotizador. Se quitó de la pestaña «Bases para Módulos» (queda solo `CA30` además de las BNV-40), de `PRODUCT_LABELS` y de `CRM_CODE_MAP`.
- Las fotos `Fotos en Cotizador/Fotos cada producto/Bases para Modulos/CA-40/` quedaron en la carpeta sin usar (por si vuelve el producto); se pueden borrar.

- También el 05/11/2026 (pedido de Marcelo): se eliminó la Base Nivel BNV-40 (`BNV40K` con kit y `BNV40` sin kit) del catálogo, de `PRODUCT_LABELS` y de `CRM_CODE_MAP`. «Bases para Módulos» quedó con un único producto: `CA30`. Las fotos de `Bases para Modulos/BNV-40/` quedaron sin usar en la carpeta.
- Más tarde el mismo día (05/11/2026) Marcelo pidió **quitar la pestaña «Bases para Módulos» entera**: se eliminó la categoría del catálogo (con el `CA30`), de `PRODUCT_LABELS` y de `CRM_CODE_MAP`. El cotizador volvió a 4 categorías (Losetas Cribadas, Losetas Green, Topes de Estacionamiento, Cordones y Listones). Las fotos de `Bases para Modulos/` (BNV-40, CA-30, CA-40) quedaron sin usar en la carpeta y se pueden borrar. Si el producto vuelve, la historia de las secciones 18 y 19 explica cómo se había armado.
- Nota de entorno: la carpeta del proyecto ahora está en `D:\Google Drive VPH\03 MARKETING\MEJORAS WIX\cotizador-vph` (antes `CLAUDE AI\MEJORAS WIX`).


## 22. Publicado y verificado en vivo (05/11/2026) + reparación del repo en GitHub Desktop
- **Publicado y verificado en vivo** lo de las secciones 20 y 21: 23 fotos nuevas en 6 productos y baja de «Bases para Módulos» (BNV-40, CA-30 y CA-40). El cotizador quedó con 4 categorías; todas las fotos cargan sin errores.
- **La carpeta del proyecto se mudó** a `D:\Google Drive VPH\03 MARKETING\MEJORAS WIX\cotizador-vph`. Los repos `app-proyectos-tareas-mav` y `vph-tablero` también aparecen con advertencia en GitHub Desktop por el mismo motivo (sin reconectar).
- **Gotcha #3 — repo con objetos de git perdidos por Google Drive.** GitHub Desktop decía «Can't find "cotizador-vph"» aunque la carpeta existía. En su log aparecía `ENOENT: Git failed to execute` y `git status` fallaba con `unable to read tree`: faltaban objetos internos de `.git` (la sincronización de Drive los había perdido). Arreglo sin tocar los archivos de trabajo: `git fetch --refetch origin`, comprobar con `git fsck`, y en GitHub Desktop sacar la entrada rota (Remove) y volver a agregarla con «Add existing repository…». Si vuelve a pasar, probar eso antes de reclonar.
- Al hacer Pull apareció un conflicto en `index.html` con el commit remoto de precios del 02/11 (CA-30/CA-40). Se resolvió quedándose con la versión sin «Bases para Módulos» y se commiteó el merge.
- Para probar en local: `.claude/launch.json` apunta a un `server.js` en el scratchpad de la sesión (se perdió al cambiar la ruta del proyecto); hay que recrearlo si se quiere usar `preview_start`. Conviene no commitear ese archivo.
- **Otros repos reconectados en GitHub Desktop (05/11/2026)** tras la mudanza de carpetas: `vph-tablero` → `D:\Google Drive VPH\03 MARKETING\MEJORAS WIX\vph-tablero` (le faltaban objetos de git; se reparó con `git fetch --refetch origin` y borrando la ref remota rota `origin/claude/sweet-morse-4ebef3` + la caché `commit-graph`; queda 10 commits detrás del remoto, sin hacer Pull) y `app-proyectos-tareas-mav` → `D:\Google Drive VPH\06 PROYECTOS CLAUDE\APP PROYECTOS TAREAS MAV\mis-gestiones\app-proyectos-tareas-mav` (estaba sano). Existe una copia vieja y rota de `vph-tablero` en `CLAUDE AI\PROYECTO FINANZAS VPH 2026\Tablero VPH\vph-tablero` (último commit perdido): no usar, se puede borrar. `finanzas-web-app` sigue en `CLAUDE AI\PROYECTO FINANZAS MAV\...` y funciona.


## 23. Vuelve «Bases para Módulos» con solo el CA-30 (05/11/2026) — PENDIENTE PUBLICAR con GitHub Desktop
- Marcelo pidió volver a agregar **solo el Cubo de Apoyo CA-30**. Se restauró la categoría «Bases para Módulos» (5ª pestaña, al final) con un único producto `CA30`, y sus entradas en `PRODUCT_LABELS` y `CRM_CODE_MAP` (`CA30` → `CA30`).
- Precio: **$29.000** (minorista con IVA, el vigente desde el commit remoto del 02/11/2026; no el viejo de $24.200). 60 kg, 24 por pallet, fotos en `Bases para Modulos/CA-30/` (1.jpg y 2.jpg, que seguían en la carpeta).
- **Siguen eliminados** la Base Nivel BNV-40 (con y sin kit) y el Cubo de Apoyo CA-40.
- Con 5 pestañas, en móvil la 5ª ocupa toda la fila (regla CSS `.cat-tab:last-child:nth-child(odd)`, que se conservó).
- Probado en local (pestaña visible, ficha del CA-30 con foto y precio, sin errores de consola); falta publicar y verificar en vivo.


## 24. La Base Nivel sale también de la web de Wix (05/11/2026)
- Al sacar la BNV-40 del cotizador seguía apareciendo en la web de Wix: la ficha «Base Nivel» (familia «Módulos · 1 modelo») dentro de la imagen «Elegí tu modelo» (`catalogo-modelos-pc-v3` / `-movil-v3`) y el banner ancho `BNV-40-banner-web` / `-movil` (que llevaba a `?cat=Bases para Módulos&prod=BNV40K`).
- **Solución sin tocar el Editor:** nuevo custom embed **«Sacar Base Nivel BNV-40 de la web»** (id `d268f384-2c02-4294-aa61-a9f330cd4d7f`, `BODY_START`). (1) Oculta el banner (componente `comp-mur0nz8m` en PC, `comp-mur2qo51` en celular) y achica la fila de la grilla de la página que lo contiene (la franja pasa de 841 a 436 px en PC) para que no quede un hueco. (2) Cambia el `src` y el `alt` de la imagen del catálogo por la versión anterior sin Base Nivel, que sigue en Medios: PC `b9d03b_49b150bf…~mv2.jpg` (1960×1036) y celular `b9d03b_6a4f4367…~mv2.jpg` (1020×4287).
- Cambiar el `alt` a `catalogo-modelos-pc.jpg` / `-movil.jpg` es lo que hace que el embed «Deep link imagenes hacia el cotizador» (rev 11) use las zonas de toque de la versión SIN Base Nivel (las claves `-v3` no coinciden). **No renombrar ni tocar esas claves.**
- **Verificado en vivo** (carga limpia): PC y celular sin banner ni hueco; el toque en cada ficha detecta el modelo correcto (11/11 en PC; 8/8 en las probadas en celular) y el espacio vacío no hace nada.
- **Para deshacerlo:** poner `enabled:false` en ese embed y vuelve lo que tiene el Editor (catálogo v3 y banner). **Lo prolijo a futuro** es hacerlo en el Editor de Wix (reemplazar la imagen del catálogo por `catalogo-modelos-pc` / `-movil` y borrar el banner BNV-40) y entonces apagar el embed.
- La imagen del catálogo tiene `loading="lazy"`: en pruebas automáticas hay que scrollear hasta ella para que cargue.
- **Corrección a la sección 17:** la franja de reseñas **está APAGADA** (rev 12, 07/10/2026) a pedido de Marcelo; el «ahora está activa» de esa sección quedó desactualizado.


## 25. El catálogo de la web muestra el Cubo CA-30 en lugar de la Base Nivel (05/11/2026) — corrige la sección 24
- **Aclaración del pedido:** Marcelo no quería sacar «la base» del catálogo de la web sino que **apareciera el CA-30** (familia «Módulos · 1 modelo») donde estaba la Base Nivel. La sección 24 (volver a la versión sin módulos) quedó reemplazada por esto.
- **Imágenes nuevas v4**, subidas a Medios de Wix: `catalogo-modelos-pc-v4.jpg` (1960×1012, id `b9d03b_587f0d3bb797455cb43553aea901729e~mv2.jpg`) y `catalogo-modelos-movil-v4.jpg` (1020×5010, id `b9d03b_ec2a1dd780e44594bffee16d32710fe6~mv2.jpg`). Son la v3 con la ficha de «Módulos» cambiada por **«CUBO CA-30 · 30 × 30 × 30 cm»**: foto = recorte limpio del render `CA-30/1.jpg` (sin logo ni textos) sobre blanco, y textos en Archivo ExtraBold/Regular (fuentes en `REDISEÑO WEB\Fonts\PARA SUBIR A WIX`) con el mismo tamaño y posición que las otras fichas. Copias locales en `Cosas de Claude/catalogo-web-v4/`.
- **Cómo se generaron:** se tomó la v3 publicada, se midió la geometría de la ficha (PC: foto en x1556 y94 256×256, texto y354; celular: foto en x45 y2193 447×447, texto y2646), se pegó la foto nueva, se pintó el fondo gris #f2f2f2 y se renderizó el texto con Chrome headless + fuentes Archivo. Si se vuelve a cambiar la ficha, repetir ese procedimiento sobre la **v4** (no hay un script guardado en el repo).
- **Embed «Catalogo web: Cubo CA-30 en vez de Base Nivel (v4) + sacar banner BNV-40»** (id `d268f384-2c02-4294-aa61-a9f330cd4d7f`, rev 2): cambia en la página la imagen del catálogo v3 por la v4 conservando el recorte que aplica Wix (`/crop/.../fill/...`) y pone el `alt` `catalogo-modelos-*-v4`; oculta el banner BNV-40 como antes.
- **Embed «Deep link imagenes hacia el cotizador» → rev 12:** suma las zonas `catalogo-modelos-pc-v4` / `-movil-v4` (idénticas a las v3; la ficha de Módulos devuelve `CA30`) y `CAT.CA30 = 'Bases para Módulos'`, así que tocar la ficha abre `?cat=Bases para Módulos&prod=CA30`. Las claves v3/v2 se dejaron por compatibilidad.
- **Verificado en vivo** (carga limpia): PC y celular muestran la ficha del CA-30; toque simulado en cada ficha devuelve el modelo correcto (PC: CA30, GC35, TEC100, CC10 y el vacío no hace nada; celular: CA30, GC35, TEC100, CC10, LC60).
- **Lo prolijo a futuro:** en el Editor de Wix reemplazar las imágenes del catálogo por las v4 y borrar el banner BNV-40; después apagar el embed `d268f384…`.

## 26. Fotos nuevas del CA-30 (06/11/2026)
- A pedido de Marcelo se reemplazaron las fotos del CA-30 (`Fotos en Cotizador/Fotos cada producto/Bases para Modulos/CA-30/`): `1.jpg` = cubo de hormigón sobre fondo blanco (1024×1024), `2.jpg` = container azul apoyado sobre cubos (1535×1024). Las anteriores se borraron. Mismos nombres, así que `index.html` no cambió.
- Sin marca de agua (son renders). Si se quiere, agregarla.
- Publicado y verificado en vivo: galería con 2 miniaturas, el clic cambia a la foto del container sin deformar.
- Nota: el catálogo web v4 (sección 25) usa un recorte del `1.jpg` viejo ya incrustado en la imagen; no cambia solo.

## 27. Fotos del pallet del CA-30 (07/11/2026)
- Origen: `D:\Google Drive VPH\02 PRODUCTOS\BASE DE APOYO CA-30\Fotos\VASSALLO - Pallet_Cubo_CA-30_1.jpg` y `_2.jpg` (ya editadas; las otras de esa carpeta —IMG_5559/5560, PNG, Foto_Cubo— no se usaron).
- Salida: `Bases para Modulos/CA-30/3.jpg` y `4.jpg`, recorte cuadrado centrado 1024×1024 (`fit: cover`; se pierde algo de los costados del pallet), marca de agua `www.vpremoldeados.com` (Verdana bold 38.8, blanco con sombra, centrada) igual que el resto. Script: `pallet.js` en el scratchpad (copia de la marca de `engine.js` de la sesión de fotos ALENO).
- `index.html` (CA30): `images` = 1.jpg, 2.jpg, 3.jpg, 4.jpg (cubo, container, pallet 1, pallet 2).
- Publicado y verificado en vivo (las 4 imágenes cargan; GitHub Pages tardó unos segundos en dar 200 tras el push).

## 28. Se vuelve a agregar el Cubo de Apoyo CA-40 (02/12/2026)
- Pedido de Marcelo. Datos de `D:\Google Drive VPH\02 PRODUCTOS\BASE DE APOYO\BASE DE APOYO CA-40` (ficha técnica y armado de pallets en PDF + 5 fotos reales). Categoría «Bases para Módulos» con `CA30` y `CA40`; `CA40` también en `PRODUCT_LABELS` y `CRM_CODE_MAP`.
- `CA40`: precio **$60.743** (= «Precio minorista» del Tablero > Base de Datos > Productos, que es el precio contado con IVA; el cotizador muestra lista $87.420), 144 kg, **12 por pallet** (la ficha/armado de pallets dice 12; el Tablero aún dice 10 y 140 kg → conviene actualizar allá), cubo 400×400×400, chapa 300×300×5, 8 orificios de izaje.
- Fotos `Bases para Modulos/CA-40/`: 1–3 son las gráficas viejas (render con container, render del cubo, cubo real) y 4–7 son fotos reales nuevas (cuadradas 1024, marca `www.vpremoldeados.com`): cubos en pallet, cubo suelto, chapa superior, pallet completo (script `ca40.js`, mismo estilo que `pallet.js` de la sección 27).
- Commit falló una vez con `invalid object ... Cordon/1b.jpg`: Drive había perdido un objeto de `.git`; se arregló con `git fetch --refetch origin`, borrar `.git/objects/info/commit-graph*` y `git add` de ese archivo.
- Verificado en vivo: galería de 7 fotos, precio y cuotas OK.

## 29. Catálogo web v5: ficha «Cubo CA-40» (02/12/2026)
- La imagen «Elegí tu modelo» (embed, ver sección 25) pasa a **v5**: «MÓDULOS · 2 MODELOS» con CUBO CA-30 y CUBO CA-40. Copias en `Cosas de Claude/catalogo-web-v5/`.
- **PC**: no había lugar para una 7ª ficha en la fila → se rearmó el lienzo con las fichas recortadas de la v4 y todo el contenido reducido ~8% (escala 0,9176, mismo tamaño 1960×1012). Cordones y Listones quedó alineado bajo Módulos. **Celular**: el CA-40 va en la 2ª columna junto al CA-30 (misma altura 5010).
- Wix Media: v5 PC `b9d03b_ea81371843be4b168c257c6f8c02b82b~mv2.jpg`, v5 celular `b9d03b_f3c78cb74c2a4b03973b49294c1d8261~mv2.jpg`.
- Embed `d268f384-…` (rev 4, ahora «Catalogo web: Cubos CA-30 y CA-40 (v5)») cambia la imagen del Editor (v3 o v4) por la v5 y pone alt `catalogo-modelos-*-v5`. Embed `768e11bf-…` (rev 14): zonas `-v5` primero (PC medidas sobre la imagen; celular: CA40 en [51.47,43.71,95.88,55.81]) y `CAT.CA40`.
- Verificado en vivo (PC y celular): fichas visibles; toques simulados devuelven CA40, CA30, LC60, GC35, TET50, TEC100, L60, CC10 y nada en los huecos.
- Para regenerar: script `build-v5.js` (scratchpad; usa sharp + Chrome headless con Archivo ExtraBold/Regular de `REDISEÑO WEB\Fonts\PARA SUBIR A WIX`). 
- **Hecho definitivo (02/12/2026):** en el Editor de Wix (desde Lenovo Marcelo) se reemplazaron las 2 imágenes (PC y celular) por las v5, con alt `catalogo-modelos-pc-v5.jpg` / `catalogo-modelos-movil-v5.jpg`; Marcelo publicó el sitio y el embed `d268f384-…` quedó **APAGADO** (rev 5, `enabled:false`; no hace falta reactivarlo). Verificado en vivo en PC (alt v5, clic en CA-40 abre su ficha); en celular solo se verificó el HTML publicado (imagen y alt v5), sin prueba de toque real. El embed `768e11bf-…` (rev 14) sigue activo: es el que da los toques por zona.
