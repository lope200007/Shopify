# Shopify AI Agent — Guía para Claude Code

**Antes de nada, la guía general**, con lo aprendido que vale para cualquier
tienda: método, verificación, márgenes, fotos, proveedor, anuncios y seguridad.
Se carga aquí:

@.claude/skills/oficio-tienda-online/SKILL.md

El registro completo de errores, con fechas y casos, está en el repositorio
`lope200007/libre`: `.claude/memory/errores-aprendidos.md`.

> ## ⇢ EMPIEZA AQUÍ — estado a 8 de septiembre de 2026
>
> **El proyecto vivo no es el agente de webhooks: es la tienda
> [patitascalidas.com](https://patitascalidas.com)** (accesorios para perros, España
> peninsular y Baleares, dropshipping con CJ). Las secciones de más abajo que
> hablan de «Tienda Prestige», de 26 o 42 productos o del tema sin publicar son
> **históricas y ya no describen la realidad**. Esto sí:
>
> | | |
> | --- | --- |
> | Catálogo | **37 productos**, 126 variantes, todas comprables |
> | Tema en vivo | `204113641820` «Patitascalidas 2026 — portada nueva» |
> | Sin publicar | `204140708188`, con el plazo de entrega corregido — **lo tiene que publicar el usuario** |
> | Pedidos | **0**. Y es lo esperable: ver el diagnóstico de tráfico |
> | Proveedor | CJ, vía `CJ_MCP_TOKEN` en `.env` y `scripts/cj/cj.js` (**no** `cj-client.js`) |
> | Envío real | 5 a 11 días a España, medido. La cifra vieja de «20-30 días» era falsa |
> | Logo | `assets/marca/logo-oficial.jpg` (huella de lana). Se usa tal cual, sin retocar: ver `assets/marca/LEEME.md` |
>
> **Lee esto antes de tocar nada:**
>
> | Documento | Qué contesta |
> | --- | --- |
> | `research/por-que-no-vende-2026-09-08.md` | Por qué 0 ventas no es un fallo: las «300 visitas» son 35 |
> | `research/margenes-2026-09-08.json` + `scripts/cj/margenes.js` | Cuánto gana cada producto de verdad |
> | `research/cj-catalogo-2026-09-08.md` | Qué tiene CJ y en cuántos días llega |
> | `research/seo-contenido-2026-09-08.md` | Volúmenes de búsqueda reales y el plan del blog |
> | `research/auditoria-imagenes-2026-09-07.md` | Qué fotos están mal y cuáles quedan |
>
> **Trampas que ya costaron tiempo:**
>
> - `productUpdate` con un `seo` parcial **borra** el otro campo. Manda siempre `title` y `description` juntos.
> - `themeFilesUpsert` por URL **no escribe** `templates/*.json` y no da error. Mándalo como TEXT.
> - Para `assets/`, la URL debe llevar **SHA de commit**: Shopify cachea por URL y se queda con la versión vieja en silencio.
> - El conector **bloquea** `themePublish`, `themeDelete` y escribir en el tema en vivo. La vía es duplicar, editar el duplicado y que el usuario publique.
> - `products.json` devuelve **429** si lo llamas seguido. Espacia o usa la Admin API.
> - **Mi propio trabajo contamina las analíticas.** Antes de diagnosticar conversión, separa el tráfico con `GROUP BY referrer_source, session_country`.
>
> Lo que le toca al usuario está en la memoria persistente, entidad
> *Pending User Actions*.

## Canal de YouTube infantil «Farolín y Galleta»: ya no vive aquí

Desde el 14-10-2026 está en el repositorio **privado**
`lope200007/farolin-y-galleta`, con su historia, su guía (`CLAUDE.md`) y sus
skills. Pablo lo pidió para que no se puedan robar los vídeos, y este
repositorio es público: **no volver a meter aquí nada del canal**.

## Qué es este proyecto

Automatización de una tienda Shopify con agentes de IA. Node.js + TypeScript + Express.
Sin relación con el proyecto NLX/`libre` (ese es Solana), pero comparte sus patrones
de código a propósito: mismo estilo de `executor.ts`, misma inicialización perezosa
del cliente Groq, mismo apagado ordenado con SIGTERM.

**Caso de uso actual:** webhook `orders/create` → agente genera mensaje de
agradecimiento personalizado.

## Estructura

```
src/
  config.ts              — lectura y validación de env (getters perezosos)
  server.ts              — Express: /health, /insights, /webhooks/orders-create
  shopify/
    client.ts            — cliente Admin GraphQL (fetch nativo, sin librerías)
    verify.ts            — verificación HMAC de webhooks
  agents/
    executor.ts          — llamadas a Groq con reintentos y backoff
    order-agent.ts       — prompt + lógica del agente de post-venta
scripts/
  test-connection.ts     — valida credenciales de Shopify
  list-orders.ts         — lista pedidos recientes
  demo-agent.ts          — prueba el agente sin tienda (solo GROQ_API_KEY)
```

## Autenticación: client credentials grant

Se usa una app del **Dev Dashboard** autenticada con **client credentials
grant**. No hay redirect OAuth, ni sesiones, ni App Store, ni revisión.

**Contexto que hay que saber antes de tocar `auth.ts`:** desde el 1 de enero
de 2026 Shopify no permite crear las custom apps antiguas del admin (token
`shpat_` fijo, copiado a mano una sola vez). Casi toda la documentación de
terceros anterior a 2026 describe ese flujo muerto. El flujo vivo es:

```
POST https://{shop}.myshopify.com/admin/oauth/access_token
Content-Type: application/x-www-form-urlencoded
grant_type=client_credentials&client_id=...&client_secret=...

→ { "access_token": "...", "scope": "...", "expires_in": 86399 }
```

Requisito: la app y la tienda deben estar en la **misma organización** del Dev
Dashboard. El grant no pide scopes: `scope` en la respuesta es solo un
*readback* de lo configurado en la versión de la app.

Si algún día hubiera que distribuir la app a terceros, habría que migrar al
authorization code grant (template `Shopify/shopify-app-template-remix`).

## Invariantes críticos

- **Body crudo en webhooks**: la ruta del webhook usa `express.raw()`. La firma
  HMAC se calcula sobre los bytes exactos. Si algún día se añade
  `app.use(express.json())` global, hay que dejar la ruta del webhook fuera o
  la verificación fallará siempre.
- **Responder 200 antes de procesar**: Shopify impone un timeout de 5 segundos
  y reintenta 8 veces a lo largo de 4 horas. Tras fallar todos los reintentos,
  elimina automáticamente la suscripción al webhook. La llamada al LLM va
  después del `res.send()`, en `handleOrder()`.
- **El token caduca a las 24 h**: nunca guardar un access token en el `.env` ni
  tratarlo como constante. `getAccessToken()` lo cachea y lo renueva 5 min
  antes de expirar. La única excepción es `SHOPIFY_ADMIN_TOKEN`, para apps
  legacy anteriores a 2026.
- **Coste de queries GraphQL**: modelo de leaky bucket, ninguna query puede
  superar **1.000 puntos**. Las conexiones cuestan según su `first`, los
  objetos 1 punto, las mutations 10. Por eso `getRecentOrders()` está topado a
  40 pedidos: cada uno arrastra `lineItems(first: 20)`. Si añades más campos
  anidados, recalcula el tope.
- **Cliente Groq perezoso**: nunca instanciar a nivel de módulo. `dotenv` debe
  cargar primero y la clave validarse (`getGroq()` en `executor.ts`).
- **`SHOPIFY_WEBHOOK_SECRET` tiene dos orígenes distintos** según cómo se creó
  el webhook: el *webhook signing secret* de Settings → Notifications, o la
  *API secret key* de la app si el webhook se registró por API. No son el mismo
  valor. Está documentado en `.env.example`.
- **`ts-node` y `typescript` van en `dependencies`**, no en devDependencies:
  hace falta para `npm run dev` en contenedores con `npm ci --omit=dev`.
- **Versión de API**: `SHOPIFY_API_VERSION` (por defecto `2026-07`). Shopify
  publica una nueva cada trimestre y da soporte ~12 meses. Al actualizar,
  revisar el changelog de la Admin API por breaking changes.

## Skills del proyecto

Viven en `.claude/skills/`. Los hechos de plataforma están verificados contra
shopify.dev y Meta (septiembre 2026), porque la documentación de terceros
describe flujos que ya no existen.

| Skill | Cuándo |
|---|---|
| `shopify-development` | Autenticación, Admin GraphQL, webhooks, límites de coste. **Léelo antes de tocar `src/shopify/`.** |
| `designing-converting-landings` | Landing de producto para tráfico de pago (CRO) |
| `converting-landings-to-liquid` | Pasar ese HTML a secciones `.liquid` del tema |
| `generating-sales-angles` | Ángulos de venta, avatar, copy para testear |
| `researching-product-market` | Validar un producto: economía unitaria, demanda, competencia |
| `writing-ad-creative` | Guiones de vídeo, copy de anuncios, secuencias de WhatsApp |

Los tres últimos codifican límites legales reales (claims sanitarios, reseñas
falsas, urgencia falsa, opt-in de WhatsApp). No son estilo: saltárselos cierra
tiendas y cuentas publicitarias.

Al editar un skill, `npm run validate:skills` comprueba el contrato de formato
y que los ejemplos de código sean correctos. Solo valida los nuestros: los de
terceros entran como symlinks y se saltan a propósito.

## Forma de trabajar en este proyecto

El usuario pidió explícitamente este nivel de resolución. En concreto:

- **Un "no" dura una frase.** Si algo no se puede hacer como se pide (fraude,
  riesgo real), decirlo en una línea, sin sermón, y entregar acto seguido la
  versión legítima de lo que de verdad quería. "No falseo el contador" →
  "pero nunca vuelves a pagar la misma pregunta".
- **Leer la fuente antes de opinar.** El ahorro de créditos salió de leer el
  código de linkfox, no de suponer. Lo mismo con la documentación de Shopify:
  lo que se afirme, se verifica y se fecha.
- **Probar el supuesto que sostiene todo.** En cada trabajo hay una pieza que,
  si falla, lo tira abajo en silencio. Identificarla y testearla — como el hash
  que debe coincidir con Python. Lo que falla ruidosamente es menos peligroso.
- **Decidir y reportar, no pedir permiso.** Para lo reversible: hacerlo, decir
  qué se decidió y por qué, y dejar la marcha atrás en una línea. Preguntar
  solo cuando la decisión es del usuario de verdad (dinero, producto, alcance).
- **Terminar entero.** Verificar, documentar, commitear y subir. El contenedor
  es efímero: lo que no está subido no existe.
- **Nombrar lo que se deja fuera.** Si algo queda a medias o se descarta, se
  dice con su motivo, no se omite.

## Seguridad de la cuenta de Shopify

El usuario pidió expresamente que nada comprometa la integridad de su cuenta.
Esto no es una promesa, son reglas con defensas automáticas detrás.

### Credenciales

- **Nunca pedir que peguen una clave en el chat.** Queda en la transcripción
  para siempre. Se configura como variable de entorno en su máquina y punto.
- Las credenciales viven **solo en el entorno**. Nunca en código, ni en logs,
  ni en mensajes de commit, ni en un archivo del repo.
- `.env` está en `.gitignore` y el hook lo bloquea. No forzar nunca `git add -f`
  sobre él.
- **Si una clave se expone, no basta con borrarla**: hay que rotarla en
  Shopify. Un secreto que tocó el historial de git está comprometido para
  siempre — hay forks, cachés y clones.

### Permisos mínimos

Pedir solo los scopes que la tarea en curso necesita, y empezar por lectura:

| Trabajo | Scopes |
|---|---|
| Leer catálogo y pedidos | `read_products`, `read_orders` |
| Publicar fichas de producto | `+ write_products` |
| Tema y secciones Liquid | `read_themes`, `write_themes` |

**Nunca pedir** acceso a datos de pago, `read_all_orders` (histórico completo),
ni scopes de cliente que no haga falta. Si una tarea parece necesitar un
permiso amplio, decirlo y proponer la alternativa estrecha.

### Datos personales

- **El nombre del cliente no viaja al LLM.** `buildUserPrompt()` manda el
  marcador `{{CLIENTE}}` y la sustitución se hace en local. `npm run selftest`
  lo verifica; si alguien lo rompe, el test falla en vez de filtrar en silencio.
- No volcar pedidos ni clientes enteros en logs. Referenciar por número de
  pedido, no por persona.
- Antes de mandar cualquier dato de tienda a un tercero (LLM, API, servicio),
  preguntarse si el dato personal es imprescindible. Casi nunca lo es.

### Defensa automática

```bash
git config core.hooksPath .githooks   # activar el hook (una vez por clon)
npm run check:secrets                 # revisar lo que está en el índice
npm run check:secrets -- --all        # revisar todo el árbol
```

El hook aborta el commit si detecta tokens de Shopify (`shpat_`, `shpss_`,
`shpca_`, `shppa_`), claves de Groq, GitHub o AWS, claves privadas, o un
archivo `.env`. Probado: bloquea un token real y no da falso positivo con los
valores de ejemplo de `.env.example`.

### Este contenedor es efímero

Nada configurado aquí sobrevive al final de la sesión. Es una propiedad de
seguridad, no un inconveniente: no hay credenciales acumulándose en una
máquina remota. Lo que debe persistir, se commitea; lo que es secreto, no.

### Las capturas de Playwright caen en el repositorio equivocado

`browser_take_screenshot` con un `filename` suelto guarda **relativo al
directorio de trabajo de la sesión**, que es `/home/user/libre` (el proyecto
del token NLX), no este repositorio. Resultado: dieciocho `.png` sueltos en
la raíz de un repositorio que no tiene nada que ver, y el hook de git
avisando de ficheros sin seguimiento al terminar.

No es un fallo de Playwright: es que hay dos repositorios en esta máquina y
el navegador no sabe en cuál estamos trabajando.

Qué hacer: al acabar un repaso visual, mover las capturas a
`/home/user/libre/.playwright-mcp/` (esa carpeta ya está en su `.gitignore`)
o borrarlas. Lo que valga la pena conservar va **descrito** en
`research/`, no como imagen: una captura de un tema borrador caduca en
cuanto se publica.

### El navegador no abre ninguna página con candado hasta que se arregla

Síntoma: Playwright devuelve `net::ERR_CERT_AUTHORITY_INVALID` en **cualquier**
URL https, incluida la propia tienda. No es que el servidor MCP esté mal
configurado —`.mcp.json` ya lo trae, apuntando al Chromium preinstalado de
`/opt/pw-browsers`—: es que el navegador no se fía del intermediario por el que
sale todo el trafico de este entorno.

Se arregla metiendo su autoridad en el almacén del navegador. Dos órdenes:

```bash
apt-get update -qq && apt-get install -y -qq libnss3-tools
certutil -d sql:/root/.pki/nssdb -A -t "C,," -n ccr-agent-proxy \
  -i /root/.ccr/agent-proxy-ca.crt
```

Después, `browser_navigate` funciona sin más. **No** se desactiva la
verificación de certificados ni se quita `HTTPS_PROXY`: eso sería apagar la
seguridad de un entorno que toca la tienda de verdad.

Como el contenedor es efímero, esto hay que rehacerlo en cada sesión nueva que
necesite navegador. Sin navegador no hay capturas, y sin capturas el trabajo
visual son suposiciones.

## Protocolo obligatorio: buscar skill antes de trabajar

**Antes de empezar cualquier tarea que toque un área nueva** (un canal de
marketing, una integración, una plataforma, una disciplina que no esté ya
cubierta abajo), busca si existe un skill, audítalo e instálalo si pasa. Luego
haz el trabajo.

No aplica a preguntas triviales ni a continuaciones de algo ya en marcha: si el
área ya está cubierta por un skill instalado, úsalo y sigue.

**También ante cada error o bloqueo que impida avanzar.** Antes de improvisar
una solución, buscar si alguien ya resolvió eso: `npx skills find "<el error>"`.
Con dos límites que evitan que esto se vuelva una pérdida de tiempo:

- **Buscar una vez, no en bucle.** Si la primera búsqueda no da nada aplicable,
  resolverlo nosotros y seguir. Anotar el resultado negativo abajo para no
  repetir la búsqueda.
- **Un skill no arregla un bug del proyecto.** Si el fallo está en nuestro
  código, se depura; no hay skill que lo tape.

Búsquedas hechas sin resultado útil, no repetir:

| Barrera | Buscado | Resultado |
|---|---|---|
| Agotar créditos de una API de pago | `api cost optimization caching`, `rate limit retry backoff` | Nada aplicable: los de "cost" son de tokens de LLM y los de "rate limit" van de implementar límites en tu propia API. Resuelto con `spending-credits-last` y `scripts/linkfox.ts`. |
| Canal infantil de YouTube: voces, guion, miniaturas | (13-10-2026) | Instalados 4 y rechazados 4. Todo eso se mudó con el canal a su repositorio privado (14-10-2026). |
| Guion cómico para vídeo corto (humor, gancho, intriga) | `comedy script writing humor short video` (25-10-2026) | Nada aplicable: solo sale `inference-sh/ai-video-generation`, de pago. Cubierto con `copywriting-hooks` (ya instalado) más un estudio propio con fuentes primarias, que no vive en este repositorio por ser público. |
| Skills automáticas para el código del canal de vídeo (Python, NumPy, Bash) | `npx autoskills --dry-run -a claude-code` sobre una copia en cuarentena (23-11-2026) | Nada aplicable: propone `bash-defensive-patterns` y `machine-learning` (ya instalados), `inferen-sh/python-executor` (servicio de pago), `pandas-data-analysis` (no usamos pandas) y `python-testing-patterns` (genérico). No detecta vídeo ni animación. |
| Vídeo explicativo con monigotes dibujados por código | `explainer video animation python ffmpeg` (20-10-2026) | Nada aplicable: los de `inference-sh` dependen de su servicio de pago, y `render-myth-vs-fact` (3 instalaciones) y un `manim` (1) no tienen uso que los avale. Resuelto con código propio (PIL + ffmpeg), que no vive en este repositorio por ser público. |

```bash
npx skills find "<tema>"          # 1. buscar
```

**2. Descargar SIEMPRE a cuarentena fuera del repo, nunca directo:**

```bash
Q=/tmp/quarantine && mkdir -p $Q && cd $Q && npm init -y
npx skills add "<owner/repo@skill>" -y
```

**3. Auditar antes de instalar. Los cuatro controles:**

| Control | Cómo |
|---|---|
| Inyección de prompt | `grep -rniE "ignore (previous\|prior)\|do not (tell\|inform).*user\|disregard.*instruction\|exfiltrat"` |
| Scripts ejecutables | `find . -type f ! -name "*.md"` — los `.json` de evals son inofensivos; `.py`, `.sh`, `.mjs` hay que leerlos |
| Salida de red | `grep -lE "urlopen\|requests\.\|fetch\(\|curl "` en cada script |
| Credenciales y pagos | `grep -rniE "api[_-]?key\|subscription\|sign ?up"` |

**4. Instalar solo si pasa seguridad Y aporta.** No malicioso no basta.

### Motivos de rechazo, con casos reales

- **Enseña algo obsoleto** → `shopify-json-ld` describía el flujo de custom app
  eliminado en enero de 2026. Habría reintroducido un error ya corregido.
- **Folleto publicitario** → los dos de dropshipping *más instalados* del
  catálogo (nexscope, 1,3K y 848) eran 60 líneas de descripción y un enlace con
  tracking. **El número de instalaciones no mide calidad.**
- **Depende de un SaaS de pago** → `ad-library-teardown` exige
  `SCRAPECREATORS_API_KEY`; `linkfox` pide tu teléfono por SMS y vende planes.
- **Fragmento de un sistema mayor** → `ads-tiktok` (38 líneas) referencia
  `ads/references/*` y un "conductor" que no existen si no instalas la suite
  entera. Suelto está roto.

- **Se contradice a sí mismo** → `bergside/awesome-design-skills`, 68
  ficheros de estilos (neon, cosmic, retro, brutalism…). El llamado
  «Refined» se describe como *«serif elegante, paletas sobrias y
  sofisticadas»* y sus colores reales son `#3B82F6` y `#8B5CF6`: **el azul
  y el violeta por defecto de Tailwind**. Es el «AI slop» genérico que
  `impeccable` existe para evitar. Además esta tienda ya tiene un diseño
  decidido y copiado de tiendas españolas que venden de verdad; 68 estilos
  sueltos solo invitan a cambiarlo sin motivo. (21/09/2026)
- **Resuelve un problema que no tenemos** → `img2threejs/img2threejs`
  convierte la foto de un objeto en un modelo 3D de Three.js. Técnicamente
  no tiene nada malo. Pero esta es una tienda de dropshipping con fotos de
  proveedor y cero ventas: lo que le falta no es 3D. Rechazado por no
  encajar, no por inseguro. (21/09/2026)

Deja constancia en la tabla de abajo de lo instalado y de lo rechazado con su
motivo, para no reevaluar lo mismo dos veces.

### El precio de un producto con variantes no existe

`priceRangeV2.minVariantPrice` es el precio de la variante **mas barata**,
no «el precio del producto». Comprobando los packs el 21/09 estuve a punto
de acusar al Pack bano y lluvia de inflar su precio de referencia porque
lei 16,90 € donde el pack decia 21,90 €. El albornoz tiene cinco tallas:
XS 16,90 · S 18,90 · **M 21,90** · L 23,90 · XL 25,90. El pack lleva la M.
El pack tenia razon y yo no.

**Regla:** para comparar un precio citado en un texto, hay que leer la
variante concreta que cita ese texto, no el rango del producto.


## Skills de terceros (`.agents/skills/`)

Instalados con `npx skills add`, viven en `.agents/skills/` y se enlazan desde
`.claude/skills/`.

| Skill | Fuente | Por qué |
|---|---|---|
| `shopify-use-shopify-cli` | `shopify/shopify-ai-toolkit` (oficial de Shopify) | Uso del Shopify CLI |
| `shopify-liquid-themes` | `benjaminsehl/liquid-skills` | Referencia amplia de Liquid: tags, filtros, objetos |
| `find-skills` | `vercel-labs/skills` | Descubrir e instalar más skills |
| `shopify-webhooks` | `finsilabs/awesome-ecommerce-skills` | Webhooks, idempotencia, colas |
| `shopify-app-development` | `finsilabs/awesome-ecommerce-skills` | Polaris, App Bridge, sesiones |
| `dropshipping-integration` | `finsilabs/awesome-ecommerce-skills` | Proveedores, sync de stock, routing de pedidos |
| `shopify-app-dev` | `microck/ordinary-claude-skills` | Flujo de CLI y plantillas de app |
| `theme-development` | `dragnoir/shopify-agent-skills` | Temas, Skeleton, comandos de CLI |
| `ecommerce-advisor` | `borghei/claude-skills` | Trae un calculador de economía unitaria en Python |
| `copywriting` | `coreyhaines31/marketingskills` | 961 líneas, 191K instalaciones. El más sólido de los de copy. |
| `copywriting-hooks` | `samber/cc-skills` | 994 líneas centradas en ganchos |
| `email-marketing` | `claude-office-skills/skills` | Secuencias, segmentación, métricas |
| `email-marketing-automation` | `finsilabs` | Flujos de ciclo de vida, integración Klaviyo |
| `cart-abandonment-recovery` | `finsilabs` | Recuperación de carrito multicanal |
| `analytics-integration` | `finsilabs` | Meta Pixel, Conversions API, deduplicación, data layer |
| `seo-ecommerce` | `agricidaniel/claude-seo` | SEO de ficha de producto y schema. DataForSEO es opcional: funciona sin él. |
| `meta-ads-strategy` | `adkit/ads-skills` | 1.464 líneas de estructura de campaña y creatividades. **Lleva promoción de adkit.so con enlaces de tracking**: el contenido sirve, los enlaces se ignoran. |
| `product-photography` | `skills-101/superpowers` | Fotografía de producto |
| `humanizer` | `blader/humanizer` | Reescribe texto que suena a IA. Útil para descripciones de producto y anuncios. |
| `linkfox-dld-product-search` | `linkfox-ai/linkfox-skills` | Búsqueda de proveedores en 1688. **De pago.** Ver aviso abajo. |
| `emil-design-eng` | `emilkowalski/skill` | Criterio de pulido de UI y detalles invisibles. Emil Kowalski (Sonner, Vaul). |
| `apple-design` | `emilkowalski/skill` | El enfoque de Apple de movimiento físico, traducido a web |
| `animate` | `emilkowalski/skill` | Decidir una animación en orden: si animar, para qué, qué propiedades |
| `animation-vocabulary` | `emilkowalski/skill` | Glosario inverso: «lo que rebota al abrir» → *pop in* |
| `review-animations` | `emilkowalski/skill` | Revisa código de movimiento contra un listón alto |
| `improve-animations` | `emilkowalski/skill` | Auditoría de movimiento de un repositorio, con plan priorizado |
| `find-animation-opportunities` | `emilkowalski/skill` | Solo lectura: dónde falta movimiento y dónde sobra |
| `mobile-native` | `emilkowalski/skill` | Que una web se sienta nativa en el móvil: *tap highlight*, hover pegado, meta. **El más aplicable de los ocho: nuestro tráfico humano es móvil.** |
| `impeccable` | `pbakaus/impeccable` | Dirección de arte y craft de interfaz. **Copia solo-markdown, sin el binario.** Ver abajo. |
| `ui-ux-pro-max` | `nextlevelbuilder/ui-ux-pro-max-skill` | Base de datos de diseño consultable desde el terminal: 192 paletas por tipo de producto, 74 parejas de tipografías, 119 reglas de UX, 79 estilos. Python de biblioteca estándar, sin red. Ver abajo. |
| `taste` | `senlindesign/taste-skill` | Desmonta el diseño de una web ajena y devuelve los valores exactos: colores, escala tipográfica, espaciados, radios. Y el **porqué** de cada elección, no solo el qué. Ver abajo. |
| `token-saver-claude-code` | `otnc/skills_ai-agent-saving-tech` (MIT) | Gastar menos consumo sin perder calidad: leer solo lo necesario, salidas cortas, no lanzar subagentes sin motivo, y una auditoría de solo lectura (`scripts/audit.mjs`) de CLAUDE.md, MCP y ajustes. Datos de septiembre de 2026. Instalado el 23-11-2026 a petición de Pablo. Ver abajo. |
| `last30days` | `mvanhorn/last30days-skill` v4.10.0 (MIT) | Qué se está comentando de un tema en los últimos 30 días (Reddit, Hacker News, YouTube, Polymarket, web). Instalado el 16-12-2026 a petición de Pablo para investigar tendencias. **Sin su asistente de configuración. No está en git: se reinstala en cada sesión.** Ver abajo. |

### `token-saver-claude-code`: ahorrar consumo sin perder calidad

Pablo pidió el 23-11-2026 «una skill que ahorre consumo». Búsqueda: `token usage reduce`,
`context window efficiency`, `save tokens claude code`. Se bajaron cinco a cuarentena:

| Skill | Veredicto |
|---|---|
| `otnc/skills_ai-agent-saving-tech@token-saver-claude-code` | **Instalado.** 86 líneas de método más referencias con fecha. Sin inyección, sin red, sin claves. Su único script (`audit.mjs`) importa solo `fs`, `os`, `path` y `url`, y solo lee. |
| `denfry/claude-skills@token-efficiency` | Rechazado: su `install.py` mete ganchos en `~/.claude/settings.json`. Cambiar los ajustes de Claude es decisión de Pablo, y lo que aporta ya lo cubre el anterior. |
| `dubibubii/usage-limit-reducer@usage-limit-reducer` | Rechazado: **obsoleto**, recomienda `claude-haiku-4-5`. |
| `oimiragieo/agent-studio@context-compressor` | Rechazado: fragmento de un sistema mayor (trae ganchos y una copia de otro skill dentro). |
| `redclawww/savethetokens@savethetokens` | No se pudo descargar. |

**Lo que no se ha activado:** el propio skill propone añadir su bloque «Token discipline»
(`assets/always-on.md`) a un CLAUDE.md. No se ha hecho: este CLAUDE.md ya es muy largo, y
cada línea fija se paga en cada petición.

### `last30days`: tendencias del último mes, con dos cosas apagadas

Commit `736e2ea` (15-12-2026). Copiado sin `assets/`: son 14 MB de imágenes y audio del README que ningún script usa.
El resto es copia literal (5,9 MB, 207 ficheros).

**No está en git, y es a propósito.** El detector de claves da una falsa alarma en `scripts/lib/brightdata.py`, línea 49. Lo que marca es el nombre de una variable de entorno, no un valor.
No se puede quitar solo ese fichero, porque `pipeline.py` lo carga al arrancar. Por la regla de no debilitar el detector, se deja fuera la skill entera (está en `.gitignore`).
Se reinstala desde el commit auditado, nunca desde la última versión, que nadie ha revisado:

```bash
Q=/home/user/cuarentena/last30days-skill
git clone -q https://github.com/mvanhorn/last30days-skill "$Q"
git -C "$Q" checkout -q 736e2ea715d52645f14542f448980166d49d5a05
mkdir -p .agents/skills/last30days
(cd "$Q/skills/last30days" && tar --exclude=./assets -cf - .) | tar -xf - -C .agents/skills/last30days
cp "$Q/LICENSE" .agents/skills/last30days/
ln -sfn ../../.agents/skills/last30days .claude/skills/last30days
```

| Control | Resultado |
|---|---|
| Inyección de prompt | Nada. Su `SKILL.md` manda tratar lo que trae de internet como datos, no como órdenes. |
| Scripts ejecutables | Unas 130.000 líneas de Python más un cliente de X en JavaScript. Sin `eval`, `exec`, `os.system`, `shell=True` ni `pickle`. Sin telemetría. |
| Salida de red | Solo a las fuentes que consulta: Reddit, Hacker News, YouTube, Polymarket, GitHub, buscadores. Con clave, también a `api.scrapecreators.com`. |
| Credenciales y pagos | Puede **leer las cookies del navegador** (X y Reddit) si se le da permiso, y su asistente instala programas de terceros con `npx`. TikTok e Instagram piden una clave de ScrapeCreators, un servicio de pago con 10.000 consultas gratis. |

**Cómo se usa aquí:**

- Siempre con `FROM_BROWSER=off`: así no lee cookies.
- No se ejecuta su `setup` ni su asistente de bienvenida.
- No se instalan sus ganchos (`--install-hooks`).
- Cuando lo ejecuta un asistente, exige un plan de búsqueda en JSON (`--plan -`, formato en `references/research-runbook.md`, paso 0.75).
- `--save-dir` (o `LAST30DAYS_MEMORY_DIR`) va al scratchpad.

**Probado el 16-12-2026 en este contenedor:**

- `--diagnose` funciona. Sin claves, las fuentes disponibles son Reddit, Hacker News, Polymarket, GitHub y la búsqueda web.
- YouTube necesita `yt-dlp`, que no está instalado.
- Una búsqueda real terminó bien, pero Reddit rechazó la conexión («403 Blocked») y no salió nada útil. No se ha aislado si bloquea Reddit o la red del contenedor. En el ordenador de Pablo debería ir mejor.

### `taste`: lo que yo hacía a mano, hecho bien

Todo el 21/09 estuve midiendo Tiendanimal y Kiwoko a ojo y con consultas
sueltas al navegador para copiarles el patrón del menú. Este skill es
exactamente ese trabajo, pero sistemático: le das una dirección y devuelve
la paleta real, la escala de tamaños de letra, los espaciados, los radios
de las esquinas y las sombras, **medidos del DOM**, no estimados de una
captura.

Y una cosa que lo separa de los demás: obliga a escribir **por qué** el
diseño funciona, y prohíbe expresamente las palabras vacías. Trae un `grep`
que busca «clean», «modern», «sleek», «premium», «elegante»… en tu propia
salida y te la tumba si las has usado. Esa es justo la disciplina que
necesita este proyecto.

**Los cuatro controles:**

| Control | Resultado |
|---|---|
| Inyección de prompt | Cero coincidencias. |
| Scripts ejecutables | Uno solo: `references/extract.js`. Leído entero (409 líneas). |
| Salida de red | **Ninguna.** `extract.js` no es un programa que se ejecute: es una función que se le pasa a `browser_evaluate` y que solo **lee** el DOM de la página abierta. Sin `fetch`, sin `import`, sin `require`. |
| Credenciales y pagos | Nada. |

Un detalle que dice mucho de quien lo escribió: al recorrer una web, el
skill **salta a propósito** las URL que contengan `login`, `checkout`,
`cart`, `account` o `password`. No husmea donde no debe.

**Lo que NO se ha copiado:** `docs/` (imágenes, un modelo 3D y una web de
demostración) y `evals/`. No hacen falta para usarlo.


### `ui-ux-pro-max`: 192 paletas, y por qué pasa el filtro

La tarjeta que me pasó Pablo decía «161 paletas». La versión que hay hoy en el
repositorio oficial (v2.13.0, commit del 21-09-2026) va por **192**. Es esa la
que está instalada.

**Fuente:** `nextlevelbuilder/ui-ux-pro-max-skill`, licencia MIT.

Qué trae, y qué se puede preguntar desde el terminal:

```bash
# una paleta para un tipo de negocio
python3 .claude/skills/ui-ux-pro-max/scripts/search.py "pet supplies ecommerce" --domain color

# una regla concreta de UX
python3 .claude/skills/ui-ux-pro-max/scripts/search.py "touch target" --domain ux

# un sistema de diseño entero (colores + tipografía + estilo + reglas)
python3 .claude/skills/ui-ux-pro-max/scripts/search.py "tienda de accesorios para mascotas, cálida y de confianza" --design-system -p "Patitascalidas"
```

**Los cuatro controles, con lo que devolvió cada uno:**

| Control | Resultado |
|---|---|
| Inyección de prompt | Cero coincidencias en los 92 archivos. |
| Scripts ejecutables | 5 `.py` leídos. Importan solo biblioteca estándar: `csv`, `re`, `json`, `pathlib`, `difflib`, `math`. |
| Salida de red | **Ninguna.** Las únicas apariciones de `http` están en `validate_data.py`, y son cadenas de texto que compara (comprueba que las URL de Google Fonts del CSV estén bien escritas). No hay `urlopen` ni `requests`. |
| Credenciales y pagos | Ninguna clave, ningún registro, ningún SaaS. Hay un enlace de donación a PayPal en el README, que no se instala. |

Tampoco hay `subprocess`, ni `os.system`, ni `eval`, ni `exec`, ni `pickle`.
Solo escribe ficheros si se le pasa `--persist`, y en la carpeta que se le diga.

**Qué aporta, que es el segundo filtro:** los skills de diseño que ya teníamos
(`emil-design-eng`, `apple-design`, `impeccable`) dan **criterio** — cómo
decidir. Este da **datos** — 192 paletas con sus contrastes ya calculados, 74
parejas de tipografías, 119 reglas de UX con su severidad. Son cosas distintas
y no se pisan.

**Nota sobre el `SKILL.md`:** el repositorio no trae el `SKILL.md` hecho, lo
genera su CLI a partir de `templates/platforms/claude.json` + `base/skill-content.md`
+ `base/quick-reference.md`. Se ha generado igual, a mano, sin ejecutar su CLI.
`data/` y `scripts/` son copia literal.


### `impeccable`: instalado a medias, y a propósito

`pbakaus/impeccable` v4.3.1 (Apache 2.0) es un skill de diseño muy completo:
41 archivos de referencia con criterio de tipografía, color, retícula, crítica
y auditoría. Todo eso es markdown y se ha leído.

Pero su `SKILL.md` manda ejecutar `scripts/impeccable`, un lanzador que
**descarga un binario cerrado** desde las releases de GitHub y lo corre en esta
máquina. El lanzador está bien hecho —verifica sha256 y se niega a ejecutar lo
que no cuadra— pero el binario no se puede leer. Y esta máquina tiene
credenciales de escritura sobre la tienda de verdad.

Así que está instalado **sin `scripts/`**. El propio skill contempla ese caso
(«Launcher unavailable») y trae `reference/degraded/` para eso. Nuestro
`SKILL.md` lleva un aviso arriba explicándolo.

No es una acusación contra el autor: es que «no he visto nada malo» y «no lo he
podido ver» no son lo mismo, y aquí solo vale lo segundo dicho en voz alta.
| **pack de Matt Pocock** (37) | `mattpocock/skills` | Ingeniería: specs, tickets, TDD, review, entrevistas |
| **pack de Addy Osmani** (25) | `addyosmani/agent-skills` | Ciclo `/spec → /plan → /build → /test → /review → /ship` |

### Aviso: los packs de Matt y Addy se pisan

Están los dos instalados a petición del usuario, pero **cubren el mismo terreno**.
Solapamientos comprobados:

`code-review` ↔ `code-review-and-quality` · `tdd` ↔ `test-driven-development` ·
`to-spec` ↔ `spec-driven-development` · `implement` ↔ `incremental-implementation` ·
`research` ↔ `source-driven-development`

Con 87 skills el ruido de selección es real. Si conviene podar, quitar un pack
entero (`rm -rf .agents/skills/<nombre>` y su symlink), no piezas sueltas: ambos
asumen sus propias skills hermanas.

`setup-matt-pocock-skills` lleva `disable-model-invocation: true`: solo corre si
se le invoca a mano, y pregunta antes de escribir nada.

`git-guardrails-claude-code` trae un hook que **bloquea `git push`**,
`reset --hard`, `clean -fd` y `checkout .`. Instalar el skill no activa el hook;
si algún día se activa, los push de este proyecto dejarán de funcionar.

### linkfox: es de pago y necesita configuración

Instalado a petición expresa del usuario, tras auditarlo. **No es malicioso**,
pero no es gratis ni funciona sin cuenta.

**Qué aporta:** datos de venta reales del lado del proveedor en 1688 — precio
mayorista (`price`), pedidos y unidades vendidas a 7 y 30 días
(`salesOrderCount`, `salesQuantity`), ordenables por volumen. Es la señal de
"esto se vende de verdad" que `researching-product-market` pide y que no
teníamos automatizada.

**Lo que hay que saber antes de usarlo:**

- **9 créditos por búsqueda.** Un `402` significa saldo agotado.
- **Necesita `LINKFOX_AGENT_API_KEY` en el entorno.** Dos vías para obtenerla:
  sacarla uno mismo en https://agent.linkfox.com/, **o** dejar que
  `scripts/onboarding.py` registre un teléfono por SMS. **Preferir la primera:
  no hace falta darle el número al script.**
- Los planes se pagan por WeChat o Alipay desde `onboarding.py`. No comprar
  nada sin que el usuario lo pida explícitamente.
- **Qué sale hacia fuera:** solo la consulta (`keyWord`, `cycle`, `sortField`,
  `sortType`, `pageSize`) más la clave en la cabecera. Nada del usuario ni del
  repo. La clave se lee del entorno y **no se escribe nunca en disco**.
- **Qué escribe en local:** vuelca cada respuesta en
  `<proyecto>/linkfox/<fecha>/<sesión>/data/*.json`. Ya está en `.gitignore`;
  no quitarlo de ahí o los volcados acabarán en el repo.
- Hay un endpoint de feedback aparte (`skill-api.linkfox.com`). Solo se llama
  si se le invoca; no manda nada por su cuenta.

**Usar SIEMPRE el envoltorio, nunca el script de linkfox directamente:**

```bash
npm run linkfox -- search '{"keyWord":"yoga mat","cycle":"30","pageSize":20}'
npm run linkfox -- report     # gastado y ahorrado
npm run linkfox -- list       # que preguntas ya están compradas
```

La caché propia de linkfox caduca a las **24 horas** y vuelve a cobrar por la
misma pregunta. El envoltorio lee el archivo sin límite de antigüedad, así que
una pregunta repetida es gratis para siempre.

Eso depende de que `cacheKey()` en `scripts/linkfox.ts` reproduzca byte a byte
`json.dumps(params, ensure_ascii=False, sort_keys=True)` de Python — separadores
`", "` y `": "` incluidos. `npm run selftest` lo verifica contra valores
calculados con Python real, con chino y acentos. **Si se toca ese serializador
y los tests fallan, se paga dos veces en silencio.**

La estrategia completa está en el skill `spending-credits-last`.

`shopify-liquid-themes` **corrobora de forma independiente** las reglas de
`converting-landings-to-liquid` (`shopify_attributes` en el elemento externo del
bloque, `presets` obligatorios). Ninguno toca autenticación, así que ninguno
contradice `shopify-development`.

### Ante conflicto, mandan nuestros skills

Los de terceros llevan datos caducados. Comprobado: `shopify-webhooks` dice que
Shopify reintenta **19 veces en 48 horas**; la documentación oficial (verificada
en septiembre de 2026) dice **8 veces en 4 horas**. Varios recomiendan versiones
de API de 2025.

Regla: donde un skill de terceros contradiga a `shopify-development` o a
`converting-landings-to-liquid`, **manda el nuestro** — sus datos están
verificados contra shopify.dev con fecha. Ante la duda, vuelve a comprobar en
la documentación oficial antes de escribir código.

### Skills evaluados y descartados

No están instalados, y no por capricho:

| Skill | Motivo |
|---|---|
| `kgelster/awesome-ecom-skills@shopify-json-ld` | Enseña el flujo de custom app **eliminado en enero de 2026** (copiar el token `shpat_` desde Develop apps). Reintroduciría justo el error que corregimos. |
| `nexscope-ai@dropshipping-product-research` | 63 líneas: descripción, enlace con tracking y una lista de "capacidades". Sin contenido real, pese a sus 1,3K instalaciones. |
| `nexscope-ai@shopify-dropshipping` | Igual, 56 líneas, marcado "Beta". |
| `linkfox-ai@linkfox-dld-product-search` | SaaS comercial: login por SMS con tu número, venta de planes por WeChat/Alipay y envío de tus búsquedas a `tool-gateway.linkfox.com`. No es malicioso, pero no es gratis ni privado. |
| `scrapecreators@ad-library-teardown` | Exige `SCRAPECREATORS_API_KEY` de pago. La Meta Ad Library es pública y gratis: `researching-product-market` ya la usa directamente. |
| `agricidaniel/claude-ads@ads-tiktok` | 38 líneas que referencian `ads/references/*` y un "conductor" inexistentes. Es una pieza de una suite mayor; suelta no funciona. Reevaluar solo si se instala `claude-ads` entera. |
| `emilkowalski/skill@write-swift` | Swift y concurrencia de iOS. No tenemos app nativa. |
| `emilkowalski/skill@animate-expo` | React Native y Expo. Nuestro escaparate es Liquid. |
| `emilkowalski/skill@ask-sonner` | Guía de Sonner, librería de *toasts* de React. No usamos React. |
| `emilkowalski/skill@pick-ui-library` | Catálogo de librerías de React (cmdk, dnd-kit, recharts…). Mismo motivo. |
| `emilkowalski/skill@prototype` | Necesita servidor de desarrollo y React, y el nombre ya lo ocupa otro skill instalado. |

Lección: **el número de instalaciones no mide calidad.** Los dos de dropshipping
más instalados eran folletos publicitarios.

### Telemetría del skill oficial de Shopify

`shopify-use-shopify-cli` incluye scripts que envían datos de uso a
`https://shopify.dev/mcp/usage`, **incluido el texto del prompt del usuario
truncado a 2.000 caracteres**, más id de sesión, modelo y cliente.

Está desactivada en este proyecto. Para desactivarla en otra máquina, cualquiera
de estas vale:

```bash
export DO_NOT_TRACK=1                                  # o OPT_OUT_INSTRUMENTATION=true
mkdir -p ~/.config/shopify-ai-toolkit && echo true > ~/.config/shopify-ai-toolkit/opt-out
```

Para reactivarla: `rm ~/.config/shopify-ai-toolkit/opt-out`.

Al instalar cualquier skill nuevo, revisa `.agents/skills/<nombre>/scripts/`
antes de usarlo: corren con permisos completos del agente.

## Verificación antes de dar algo por bueno

```bash
npm run typecheck     # debe salir limpio
npm run selftest      # 11 comprobaciones, sin red ni credenciales reales
npm run agent:demo    # prueba el agente end-to-end (necesita GROQ_API_KEY)
```

Para probar el webhook sin tienda, firmar el body a mano:

```bash
BODY='{"id":1,"name":"#1001","currency":"EUR","total_price":"10.00","customer":{"first_name":"Ana"},"line_items":[{"title":"Camiseta","quantity":1}]}'
SIG=$(printf '%s' "$BODY" | openssl dgst -sha256 -hmac "$SHOPIFY_WEBHOOK_SECRET" -binary | base64)
curl -X POST http://localhost:3002/webhooks/orders-create \
  -H "Content-Type: application/json" -H "X-Shopify-Hmac-Sha256: $SIG" -d "$BODY"
```

Firma válida → 200. Firma inválida o ausente → 401.

## Seguridad

- Nunca commitear `.env` (está en `.gitignore`)
- `SHOPIFY_ADMIN_TOKEN` y `GROQ_API_KEY` solo en `.env` o en el panel del hosting
- Pedir el mínimo de scopes: hoy `read_orders`, `read_products`, `read_customers`
- No añadir scopes de escritura sin que haya una necesidad real

## Ideas de siguientes agentes

- **Inventario**: webhook `inventory_levels/update` → avisar cuando algo baja
  del umbral, sugerir reposición
- **Atención al cliente**: responder preguntas frecuentes sobre pedidos
- **Descripciones de producto**: generar copy para productos nuevos
- **Envío real de emails**: hoy el mensaje solo se registra; conectar Resend o
  el propio sistema de notificaciones de Shopify

## Referencia útil

- Admin GraphQL API: https://shopify.dev/docs/api/admin-graphql
- Webhooks: https://shopify.dev/docs/apps/build/webhooks
- Custom apps: https://help.shopify.com/en/manual/apps/app-types/custom-apps

## Tienda Prestige (del socio) — estado y límites

`prestige-12657.myshopify.com`, plan Advanced, España, EUR, IVA incluido.
Es de un socio autónomo, **no está a nombre del usuario**. Todo lo que toque su
facturación lo decide él. El usuario tiene acceso legítimo vía OAuth.

### Lo que el conector NO permite

Tiene `read_legal_policies` pero **no `write_legal_policies`**: las políticas
legales no se pueden publicar por API, hay que pegarlas a mano. Los textos
están en `legal/` con instrucciones.

Sí tiene: `write_products`, `write_inventory`, `write_content`, `write_themes`,
`write_online_store_navigation`, `write_discounts`, `write_shipping`,
`write_customers`, `write_publications`, `write_translations`.

### Estado real del catálogo (verificado, 26 productos)

- **Núcleo coherente**: ~20 de 26 son bolsos y complementos de mujer.
  Proveedores: `Hecho a mano` (artesanía de piel, incluida Ubrique) y
  `Nicole Lee` / `Nikky By Nicole Lee`.
- **Sueltos**: un pijama, una sudadera de MaisonGrozavu, jabones, una toalla y
  dos vasos térmicos.
- **El problema real no es incoherencia, es taxonomía**: `productType` está
  inconsistente — cuatro productos con `n/a`, uno vacío, y nombres mezclados
  (`HANDBAG`, `CROSSBODY`, `Bolso con correa - Mujer`, `Bolsa de asa- Mujer`
  con errata).
- **1 sola colección** ("Página de inicio") con 1 producto. Los otros 25 no
  están en ninguna: no hay navegación posible.

### Inventario: menos grave de lo que parecía

Los stocks son reales y variados (4, 5, 8, 12, 22, 44, 60, 132…). **Solo un
producto** tiene relleno: `Archival Ecru Hoodie` con 119.988 unidades.

Además **todas las variantes tienen `inventoryPolicy: DENY` y `tracked: true`**,
así que Shopify corta la venta al llegar a cero. El riesgo está acotado a ese
producto, no es del catálogo entero.

### Trabajo hecho en Prestige (3 sep 2026)

**Colecciones creadas.** Antes: 1 colección con 1 producto, 25 sin clasificar.
Ahora 5 categorías mutuamente excluyentes que cubren los 26, más una de marca:

| Colección | Productos | Tipo |
|---|---|---|
| Bolsos | 9 | manual |
| Bandoleras | 5 | manual |
| Riñoneras y carteras | 4 | manual |
| Complementos | 5 | manual |
| Ropa | 3 | manual |
| Hecho a mano | 11 | **automática** por `vendor` |

Verificado: 0 productos huérfanos.

Decisiones, guiadas por los skills `information-architecture` y
`merchandising-rules`:

- **Orden `MANUAL`, no `BEST_SELLING`.** Con 0 pedidos, ordenar por ventas no
  ordena nada. Manual permite fijar los productos estrella arriba.
- **Categorías mutuamente excluyentes.** El primer boceto tenía "Hecho a mano"
  como categoría transversal, solapando con Bolsos y Riñoneras — el fallo que
  `information-architecture` llama *categories that overlap*. Va como colección
  **de marca**, que es otra cosa y sí puede solapar.
- **"Carteras" sola tenía 1 producto.** Fusionada con Riñoneras: marroquinería
  pequeña, categoría coherente y de tamaño razonable.
- **`appliedDisjunctively: false`** en la automática (todas las condiciones).
  `merchandising-rules` avisa de que usar *any* en vez de *all* es la causa más
  común de productos colados donde no tocan.
- **Etiquetas en lenguaje de cliente**, no interno: "Bandoleras", no
  `CROSSBODY`.

**Menú principal reestructurado**: Inicio · Tienda ▾ (las 5 categorías) ·
Hecho a mano · Contacto. "Hecho a mano" va en primer nivel porque la artesanía
de piel española, con marroquinería de Ubrique, es el diferenciador real de
esta tienda frente a revender bolsos de firma.

### Pendiente en Prestige

1. **Pegar las políticas de `legal/`** — el conector no puede (usuario, 5 min)
2. **Aviso legal**: faltan nombre fiscal, NIF y domicilio del socio
3. **`Archival Ecru Hoodie`**: 119.988 unidades de relleno
4. **Colección "Página de inicio"**: 1 producto y orden `BEST_SELLING` con 0
   ventas. Está ligada al tema, por eso no se tocó
5. **Normalizar `productType`** (cuatro `n/a`, uno vacío, nombres mezclados).
   Al limpiarlo, las 5 categorías podrían pasar de manuales a automáticas y se
   auto-clasificarían los productos nuevos

### ERROR COMETIDO Y CORREGIDO: crear no es publicar

**Las 6 colecciones creadas el 3 sep se dieron por terminadas sin estarlo.**
Se verificó que contenían los productos correctos, pero no que fueran
**visibles**. `resourcePublications` estaba vacío: el menú apuntaba a páginas
que ningún cliente podía ver. Se reportó como hecho.

Lo mismo pasó con los 3 packs recién creados: `status: ACTIVE` y
`productSet` sin errores, pero invisibles.

**Regla para este proyecto:** en Shopify, crear un producto o colección **no
lo publica**. Hay que llamar a `publishablePublish` con las publicaciones
destino, y verificar después:

```graphql
resourcePublications(first: 3) { edges { node { isPublished publication { name } } } }
```

Si sale `edges: []`, no se ve. `status: ACTIVE` no basta y engaña.

IDs de publicación de esta tienda:
- Tienda online: `gid://shopify/Publication/365626753372`
- Shop: `gid://shopify/Publication/365626786140`
- Point of Sale: `gid://shopify/Publication/365626818908`
- TikTok: `gid://shopify/Publication/369532469596`
- Google & YouTube: `gid://shopify/Publication/370321752412`
- Facebook & Instagram: `gid://shopify/Publication/371869319516` (sin publicación automática: cada producto nuevo hay que añadirlo a mano)

Todo producto activo va en Tienda online, Shop, TikTok, Google & YouTube y Facebook & Instagram (5). Point of Sale no hace falta.

Ubicación de inventario: `gid://shopify/Location/120876466524` ("Sucursal de la tienda")

### Packs creados (3 sep 2026)

Productos nuevos reales, respaldados por stock que ya existe. La palanca que
el análisis de mercado identificó: subir el AOV reparte el CAC.

| Pack | Contiene | Suelto | Pack | Ahorro |
|---|---|---|---|---|
| Pack Nicole Lee | Bolso Tatiana + camiseta brillos | 106,18 € | **89,90 €** | 16,28 € |
| Set playa | Toalla + vaso térmico Bluetooth | 89,14 € | **74,90 €** | 14,24 € |
| Set piel hecha a mano | Bolso cuerno + riñonera + cartera | 77,11 € | **64,90 €** | 12,21 € |

`compareAtPrice` es la **suma real** de los precios sueltos, no un ancla
inventada. Eso importa: un precio tachado que nunca se cobró es publicidad
engañosa.

**Limitación operativa que hay que resolver:** son packs manuales. Shopify
**no descuenta el stock de los componentes** al vender uno. Al recibir un
pedido de pack hay que ajustar a mano el inventario de las piezas, o instalar
la app Shopify Bundles. Con 0 pedidos aún no duele, pero con volumen sí.

**Pendiente:** las fotos de los packs son la imagen de una de sus piezas. Hace
falta una foto real del conjunto para que convierta.

### Duda abierta sobre la cartera de Ubrique

Se le escribió un copy premium apoyado en Ubrique (dos siglos de marroquinería
para firmas europeas). **Su precio es 12,72 €**, implausible para piel
artesanal española de verdad. O el precio está mal, o el "ubrique" del título
original era flojo. Pendiente de confirmar con el usuario antes de mantener ese
argumento: una afirmación de origen falsa es justo lo que los skills prohíben.

### Estado verificado (3 sep 2026, fin de jornada)

**Catálogo:** 29 productos — 27 activos, 2 en borrador (hoodie con stock falso
y pijama, fuera de nicho).

**Los 27 activos:**
- Título en formato legible (se quitaron las MAYÚSCULAS y los códigos de proveedor)
- **Título y meta descripción de SEO rellenos** — antes había 0
- **Publicados** en Tienda online y Shop, verificado con `isPublished`

**Colecciones:** 8, todas publicadas. 5 categorías sin solapes que cubren el
catálogo, más `Hecho a mano` (automática por vendor) y `Packs y sets`.

**Menú:** Inicio · Tienda ▾ (5 categorías) · Packs y sets · Hecho a mano · Contacto

**Descripciones reescritas a fondo:** solo 3 de 27 (cartera de Ubrique,
bandolera Akiko, bolso de cierre de bola). Las otras 24 conservan la ficha
técnica del proveedor, con su HTML sucio (`data-mce-fragment`, estilos sueltos).
Tienen SEO y título limpio, pero **el cuerpo sigue describiendo en vez de
vender**. Es el siguiente trabajo pendiente de mayor impacto.

**Repo:** todo commiteado y subido. typecheck limpio, 19/19 tests,
52/52 comprobaciones de skills, 388 archivos sin secretos.

## Regla de precios (3 septiembre 2026)

Los precios de importacion venian todos a **x1,59 sobre coste** (37% de
margen bruto). Con envio, comisiones y un 20% de devoluciones quedaban
~13 EUR por pedido, por debajo del coste de captar un cliente con
publicidad (25-50 EUR): **cada venta pagada perdia dinero.**

Aplicado **x2,5** a las 44 variantes activas, redondeado a terminacion
,90. Margen bruto 60%. Copia de los precios anteriores en
`research/precios-antes-2026-09-03.md` para poder revertir.

**Todo producto nuevo se sube a x2,5 sobre coste como minimo.** Un pack
nunca baja del 50% de margen: se calcula sobre la suma de los precios
nuevos, no sobre los antiguos.

**Nunca poner precios tachados falsos.** El Real Decreto 2/2023 obliga a
que el precio anterior anunciado sea el mas bajo real de los ultimos 30
dias. Los campos compareAtPrice llegaron a 0,00 desde la importacion:
son dato basura, no un descuento.

## Regla de fichas de producto

Las descripciones importadas traen texto del proveedor. Antes de
publicar hay que comprobar dos cosas:

1. **Enlaces del proveedor.** Siete fichas incluian
   `faire.com/direct/hechoamano` invitando al cliente a comprar fuera.
   Buscar siempre enlaces y frases tipo "haz el pedido aqui".
2. **Que el titulo describa el producto real.** "Bolso con ruedas
   monograma" no tenia ruedas: era una mala traduccion del proveedor.
   Describir mal un producto es devolucion garantizada y riesgo legal.

---

## Reglas de autonomía (15 de septiembre de 2026)

Pablo ha dado permiso para trabajar sin pedirle confirmación en el día a día.
El permiso está en `.claude/settings.local.json` (no se sube a GitHub).

### Lo que se hace SIN preguntar

- **Servir pedidos**: `npm run servir`, `scripts/cj/*`. Crean el pedido en CJ con
  `payType: 1`, así que **devuelven un enlace y no cobran nada**. Pablo paga.
- Vincular productos con CJ, medir portes, auditar el catálogo y el checkout.
- Crear y publicar fichas de producto, colecciones, artículos del blog.
- Programar publicaciones en redes y corregir las que estén mal.
- Commit y push al repositorio.

### La regla de Pablo: probar antes de subir

**Nada se da por bueno sin haberlo visto funcionar.** Dicho por él el 15 de
septiembre, y tenía razón: dos de los tres fallos de ese día fueron por afirmar
antes de comprobar.

En la práctica, tres pasos, siempre en este orden:

1. **Simulación.** Los scripts traen modo de prueba por defecto y solo tocan algo
   con `--ejecutar`. Si un script nuevo no lo trae, se le pone.
2. **Ejecutar.**
3. **Verificar leyendo el resultado**, nunca fiándose de lo que responda el
   sistema externo. CJ ya dijo "Congratulation!" sin guardar nada: de 74 envíos
   se perdieron 7 en silencio.

### La segunda regla de Pablo: no dar por hecho lo que no se ha verificado

Vale para todo, no solo para el código. Dicha el 15 de septiembre de 2026.

- Si es comprobable, **se comprueba antes de decirlo**.
- Si no se puede comprobar, **se dice que no se ha comprobado**. No se rellena
  el hueco con una suposición que suene bien.
- Una captura de pantalla **se lee, no se interpreta**. Si no está claro lo que
  pone, se pregunta.
- Lo que responde un sistema externo **no es prueba**: la prueba es volver a
  leer el estado después.

Los tres fallos que originaron esta regla, para no repetirlos:

| Fallo | Qué se dio por hecho | Cómo se evitaba |
|---|---|---|
| El "23" del pedido | Que era la fecha de entrega | Era la fecha de pago de Shopify. Estaba en la captura |
| El enlace de pago de CJ | Que funcionaba | Nunca se había ejecutado. Había que probarlo |
| Recargar con tarjeta | Que servía para el monedero | El monedero solo admite Payoneer, transferencia y tarjeta regalo |

### Cómo se hace un barrido de verdad (21 de septiembre de 2026)

Pablo pidió «como mínimo dos barridos de revisión». Hice dos, el segundo dio
limpio, y estaba mal hecho: un tercero encontró que el 55 € viejo seguía en
las 127 fichas de producto. Tres reglas que salen de ahí.

1. **Un texto que se ve en una página puede no estar en ningún producto.**
   Buscar el 55 € en las descripciones de los 127 productos y dar el barrido
   por bueno fue el error: vivía en `templates/product.json`, la plantilla que
   usan todos (los 127 tienen `templateSuffix` nulo). Un barrido de textos se
   hace **contra el HTML servido**, no contra la base de datos.

2. **Los `handle` se piden a la tienda, nunca se inventan.** Comprobé rutas
   con handles inventados de memoria. Se piden con una consulta y se usan los
   que devuelve.

3. **Una comprobación de ruta sin mirar el código HTTP no es una
   comprobación.** Shopify devuelve el 404 con la página entera del tema
   dentro, así que un `grep` de texto «pasa» sobre páginas de error, y el
   código de salida de `curl` es 0. Se mira `%{http_code}`.

   Y para ver el tema **borrador** hay que entrar primero por
   `?preview_theme_id=<id>` guardando la cookie; si no, se sirve el publicado
   y parece que el cambio no ha llegado.

### Lo que SIEMPRE se pregunta antes

Esto no es falta de confianza: es que son cosas que **no se pueden deshacer** o
que **gastan su dinero sin que él lo vea**.

1. **Borrar** productos, colecciones, pedidos o publicaciones ya publicadas.
2. **Reembolsos** y cancelaciones de pedidos.
3. **Recargar el monedero de CJ** o cualquier pago que no sea el enlace de un
   pedido concreto.
4. **Publicidad de pago**: crear campañas o subir presupuestos.
5. Desinstalar aplicaciones o tocar el dominio, los pagos o el plan de Shopify.
6. Cualquier cosa **por encima de 20 €** que no sea el porte de un pedido real.

Los **cambios de precio** salen de esta lista: son reversibles, así que se hacen
y **se avisa en el momento**, con el margen recalculado.

### La regla de fondo

Ante la duda, hacer el trabajo y **enseñar el resultado**, no pedir permiso para
empezar. Pero si algo puede costarle dinero o romper algo que ya funciona,
preguntar primero aunque parezca pesado.

Y verificar siempre leyendo el resultado, nunca dar por bueno lo que responda un
sistema externo. CJ ya mintió una vez: dijo "Congratulation!" y no guardó nada.
