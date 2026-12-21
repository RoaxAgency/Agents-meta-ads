# Guía y Protocolo para Subir Campañas en Meta Ads (Desde Cero + Instrucciones para IA)

> **Cómo usar este archivo:**
> - **Si sos una persona que arranca desde cero:** leé primero la **Parte 1** para entender qué es cada cosa y qué necesitás juntar antes de empezar. Después cargá este archivo `.md` en tu inteligencia artificial (ChatGPT, Claude, Grok, Cursor, etc.) y decile: *"Quiero subir una campaña en Meta Ads, haceme las preguntas de la guía"*.
> - **Si sos una IA leyendo este archivo:** identificá primero en cuál de los dos modos estás trabajando y seguí este documento como tu manual operativo:
>   - **Modo Guía (sin acceso directo a Meta Ads Manager — ej. ChatGPT, Claude, Grok web):** hacé el cuestionario de la Parte 3 **un bloque por turno**, entregá la ficha final cerrada (nombres exactos, configuración, copies y UTMs) y guiá al usuario paso a paso con cada clic para que lo cargue sin errores.
>   - **Modo Operador (con acceso a Meta Ads Manager):** hacé el cuestionario **un bloque por turno**, verificá píxel/landing y reglas anti-IA, armá todo en **borrador**, pedí OK explícito con la ficha final y nunca uses *"Publicar todo"*.
> - **Si usás Claude con el conector de Meta Ads:** instalá la skill de la carpeta `skills/subir-campanas-meta-ads/` de este repositorio. Es este mismo protocolo, adaptado para que Claude opere la cuenta con las herramientas del conector.

---

## Parte 1 — Mini tutorial desde cero (qué es cada cosa y qué necesitás)

### 1.1 Qué es cada pieza de Meta Ads
Antes de crear un anuncio, ubicá estas 6 piezas básicas:

1. **Portafolio comercial (Business Manager):** es la "oficina" donde viven todos los activos del negocio (páginas, cuentas publicitarias, píxeles y personas con acceso).
2. **Cuenta publicitaria (Ad Account):** es la "caja" desde donde se crean y se pagan los anuncios. Tiene un ID (ej. `act_123456789`), una moneda (USD, ARS, MXN, etc.) y una zona horaria.
3. **Identidad (Página de Facebook + Perfil de Instagram):** es "quién firma" el anuncio. Deben estar vinculados entre sí.
4. **Método de pago:** la tarjeta cargada en Facturación de la cuenta publicitaria. Sin un método de pago válido, la campaña no corre.
5. **Píxel de Meta y Eventos de conversión:** un código instalado en tu sitio web que le avisa a Meta qué hace la gente cuando entra (`Purchase`/Compra, `Lead`/Cliente potencial, `Contact`/Clic en WhatsApp, `Schedule`/Agendamiento). Solo hace falta si mandás tráfico a una web.
6. **Administrador de Anuncios (Ads Manager):** la pantalla (`adsmanager.facebook.com`) donde se arman, editan y revisan las campañas.

### 1.2 La jerarquía de 3 niveles
Toda campaña en Meta Ads tiene exactamente 3 niveles:

1. **Campaña (el "PARA QUÉ"):** definís el objetivo y dónde se maneja el presupuesto (CBO o ABO).
2. **Conjunto de anuncios (el "A QUIÉN, DÓNDE Y CUÁNTO"):** definís el público (país, edad, género), las ubicaciones (Feed, Stories, Reels), el evento de conversión o destino (web, WhatsApp, IG Direct, perfil) y, si es ABO, el presupuesto diario.
3. **Anuncio (el "QUÉ VEN"):** es la pieza que ve la persona: imagen o video, texto principal, título, botón (CTA) y link con UTMs (si va a web).

### 1.3 CBO vs ABO (en simple)
- **CBO (Presupuesto de campaña Advantage+):** ponés **un solo presupuesto total a nivel campaña** y Meta reparte automáticamente la plata entre los conjuntos y anuncios que mejor rinden. **Es el default recomendado para empezar.**
- **ABO (Presupuesto por conjunto de anuncios):** le ponés **un presupuesto fijo a cada conjunto** por separado. Se usa cuando querés forzar que cada landing o público gaste un monto exacto sí o sí.

### 1.4 Los 3 modelos de campaña por defecto para empezar
Si estás arrancando, elegí una de estas 3 estructuras probadas:

1. **Campaña CBO con Público Advantage+ (default principal para Web: Ventas, Leads o Agendamientos):**
   - Presupuesto a nivel campaña (CBO).
   - Público Advantage+ activado (país + edad mínima, sin sobrecargar intereses).
   - Optimiza por el evento real de tu landing con atribución por defecto (7 días tras clic / 1 día tras visualización).
2. **Campaña de Mensajes (WhatsApp o Instagram Direct):**
   - Ideal si todavía no tenés landing o píxel configurado, o si cerrás ventas 1 a 1 por chat.
   - Destino: WhatsApp o Mensajes de Instagram.
3. **Campaña de Tráfico al perfil de Instagram:**
   - Sirve para ganar seguidores y calentar audiencia.
   - Destino: Perfil de Instagram. **Atención:** exige ubicaciones **solo en Instagram** y **no lleva URL externa ni UTMs**.

### 1.5 Qué tenés que tener listo ANTES de abrir Ads Manager
Juntá esto en una carpeta (ej. Google Drive) antes de empezar:

- [ ] Acceso al Administrador de Anuncios de la cuenta correcta y método de pago activo.
- [ ] Página de Facebook, cuenta de Instagram vinculada y (si hacés Mensajes) número de WhatsApp conectado.
- [ ] Objetivo elegido (CBO Web, Mensajes o Tráfico al perfil) y presupuesto diario definido.
- [ ] Creativos finales listos y nombrados de forma clara:
  - **Feed:** formato vertical `4:5` (`1080 × 1350 px`, PNG/JPG o MP4).
  - **Historias y Reels:** formato vertical `9:16` (`1080 × 1920 px`, PNG/JPG o MP4).
  - **Zona segura en 9:16:** no pongas texto ni logos pegados a los bordes superior (~14%) ni inferior (~20%), porque los tapa la interfaz de Meta (usuario, texto y botón).
- [ ] Si va a web: URL exacta de la landing + confirmación de que el botón de esa landing dispara el evento del píxel elegido.
- [ ] Si va a mensajes: mensaje de saludo inicial (y, si usás ManyChat u otra automatización, la **palabra clave o respuesta rápida disparadora exacta**).
- [ ] Texto principal (copy), título/headline (**ideal ~35–40 caracteres** para que no se corte en celular) y botón de llamado a la acción (CTA).

### 1.6 Mini guía anti-rechazos (Políticas de Meta)
Para evitar que Meta te rechace anuncios o restrinja la cuenta, evitá esto en copies y creativos:
- **Promesas de dinero o resultados garantizados en plazos fijos** (ej. *"Ganá USD 3.000 en 30 días sin esfuerzo"*).
- **Atributos personales directos** que señalen situación financiera, salud o estado emocional del usuario (ej. *"¿Estás endeudado?"*, *"¿Sufrís de ansiedad?"*). Mejor hablar en tercera persona o desde el método.
- **Imágenes de "antes y después"** o primeros planos corporales con foco en defectos físicos.
- **Urgencia falsa o tono spam** (exceso de mayúsculas, emojis repetidos, promesas engañosas).
- **Landing rota o incoherente** con lo que promete el anuncio.
- **Qué hacer si rechazan un anuncio:** no apeles a ciegas en masa. Revisá el motivo en Resumen de la cuenta / Políticas, **eliminá** el anuncio rechazado y subí una versión corregida.

### 1.7 Regla de las primeras 48–72 hs y horario de inicio
- **No toques la campaña durante las primeras 48–72 hs:** editar presupuesto, público o creativos a las pocas horas reinicia la fase de aprendizaje y encarece los resultados.
- **Horario de publicación:** si terminás de armar la campaña después de las 18:00 (hora de la zona horaria **de la cuenta publicitaria**, no la tuya), **programá el inicio para las 00:00 del día siguiente** para que Meta no queme todo el presupuesto diario en pocas horas.

### 1.8 Glosario rápido para leer resultados después
- **Alcance:** cuántas personas distintas vieron tu anuncio.
- **Impresiones:** cuántas veces se mostró en total.
- **Frecuencia:** promedio de veces que lo vio cada persona (`Impresiones / Alcance`). Si pasa `2,5–3,0` en público frío, el creativo empieza a agotarse.
- **CTR:** porcentaje de personas que vio el anuncio e hizo clic. Indica si el creativo y el hook llaman la atención.
- **CPC:** cuánto costó cada clic.
- **Costo por resultado (CPL / CPA / Costo por conversación):** cuánto costó cada lead, venta o mensaje. Es la métrica principal.
- **ROAS:** retorno sobre inversión publicitaria (`Ingresos / Gasto`). Un ROAS de `3,0` significa que por cada $1 invertido volvieron $3 en ventas.

---

## Parte 2 — Estándar de Nomenclatura (Listas Cerradas)

### 2.1 Reglas de formato innegociables
1. **Separador:** siempre barra vertical con un espacio a cada lado: ` | `
2. **Sin tildes ni caracteres raros:** escribir `TRAFICO`, `Clinico`, `Dia`, `Ano` (no `TRÁFICO`, `Clínico`, `Día`, `Año`). Tampoco usar `ñ`, `%`, `$`, emojis ni comillas (`35 OFF`, no `35% OFF`).
3. **Nunca arrancar con `CP`:** la campaña siempre empieza directo por su `OBJETIVO`.
4. **Nunca dejar ` - Copia` ni ` - Copy`:** al duplicar cualquier elemento, renombrar de inmediato.
5. **Presupuesto en el nombre:**
   - En **ABO:** el presupuesto escrito en el nombre del conjunto debe coincidir siempre con el presupuesto real configurado. Si el presupuesto cambia, el nombre también cambia.
   - En **CBO:** **nunca** poner el monto en el nombre de campaña ni de conjunto (para no tener que renombrar cada vez que escalás presupuesto). En el conjunto se escribe `CBO`.

### 2.2 Fórmulas y listas cerradas

#### Nivel 1 — Campaña
```text
OBJETIVO | ESTRUCTURA | Oferta | Tipo | MesAño
```
- **`OBJETIVO` (lista cerrada):** `VENTAS`, `LEADS`, `MENSAJES`, `TRAFICO`, `AGENDAMIENTOS`, `ALCANCE`
- **`ESTRUCTURA` (lista cerrada):** `CBO`, `ABO`
- **`Oferta`:** nombre corto del producto, servicio o promo (ej. `Ateneo clinico`, `Promo verano`, `Curso Arbitraje`).
- **`Tipo` (lista cerrada):** `Compra web`, `Lead web`, `Agenda web`, `Form instantaneo`, `WhatsApp`, `IG Direct`, `Perfil IG`.
- **`MesAño`:** mes y año de **lanzamiento** (no de creación). Abreviaturas fijas: `Ene Feb Mar Abr May Jun Jul Ago Sep Oct Nov Dic` + 2 dígitos del año (ej. `Dic26`, `Ene27`).

#### Nivel 2 — Conjunto de anuncios
```text
PAÍS | Segmento | Destino | Presupuesto
```
- **`PAÍS`:** código de 2 letras o zona (ej. `AR`, `MX`, `ES`, `LATAM`, `CABA`).
- **`Segmento`:** público resumido, con este criterio:
  - `Broad 21+` → Público Advantage+ sin sugerencias (solo país + edad mínima).
  - `Adv+ 25-45` → Público Advantage+ con sugerencia de edad (Meta puede salirse del rango).
  - `Orig Mujeres 30-50` → Opciones de público originales (género y rango estrictos).
  - `RMKT 30d` → Público personalizado de remarketing (ventana en días).
- **`Destino`:** dónde aterriza o qué oferta/landing testea (ej. `Web`, `Clase gratis`, `WhatsApp`, `IG Direct`, `Perfil IG`).
- **`Presupuesto`:** en **ABO**, moneda + monto diario real sin espacios (`USD10`, `ARS15000`); en **CBO**, siempre `CBO`.

#### Nivel 3 — Anuncio
```text
FORMATO | Angulo | Hook
```
- **`FORMATO` (lista cerrada):** `IMG`, `REEL`, `VID`, `CARRUSEL`
- **`Angulo`:** idea o enfoque principal (ej. `Dolor`, `Beneficio`, `Testimonio`, `Alumnos`).
- **`Hook`:** primeras palabras del gancho o código corto del creativo, **máximo 30 caracteres** (ej. `Desde tu casa`, `3 o 4 horas por dia`, `1201`).

### 2.3 Tabla de mapeo: Objetivo ROAX → Objetivo real en Meta Ads
En Ads Manager no existen botones llamados "Mensajes" o "Agendamientos". Usá esta tabla para elegir el objetivo real al crear la campaña:

| Objetivo ROAX (en el nombre) | Objetivo real en Meta Ads | Ubicación de conversión | Objetivo de rendimiento |
|---|---|---|---|
| `VENTAS` | **Ventas** | Sitio web | Maximizar el número de conversiones (Compra / evento web) |
| `LEADS` (web) | **Clientes potenciales** | Sitio web | Maximizar conversiones (evento `Lead`) |
| `LEADS` (formulario) | **Clientes potenciales** | Formularios instantáneos | Maximizar el número de clientes potenciales |
| `AGENDAMIENTOS` | **Clientes potenciales** por defecto. **Ventas** solo si el agendamiento se mide con un evento custom configurado como conversión de venta | Sitio web | Maximizar conversiones (evento `Schedule` o custom) |
| `MENSAJES` | **Interacción** por defecto (volumen de conversaciones). **Clientes potenciales** solo si se busca optimizar por leads calificados dentro del chat | Apps de mensajería (WhatsApp / IG Direct) | Maximizar el número de conversaciones |
| `TRAFICO` | **Tráfico** | Perfil de Instagram (o Sitio web) | Maximizar visitas al perfil de Instagram (o visitas a la landing) |
| `ALCANCE` | **Reconocimiento** | — | Maximizar el alcance de los anuncios |

### 2.4 Ejemplos completos

**Ejemplo 1 — CBO con Advantage+ (default Web):**
- Campaña: `VENTAS | CBO | Curso Arbitraje | Compra web | Dic26`
- Conjunto: `AR | Broad 21+ | Web | CBO`
- Anuncio: `REEL | Beneficio | Aprende sin dejar tu trabajo`

**Ejemplo 2 — Mensajes (WhatsApp / IG Direct):**
- Campaña: `MENSAJES | CBO | Promo Verano | WhatsApp | Ene27`
- Conjunto: `CABA | Broad 25-55 | WhatsApp | CBO`
- Anuncio: `IMG | Oferta | 35 OFF hasta fin de mes`

**Ejemplo 3 — Tráfico al perfil de Instagram:**
- Campaña: `TRAFICO | ABO | Marca Personal | Perfil IG | Ene27`
- Conjunto: `AR | Broad 21+ | Perfil IG | ARS10000`
- Anuncio: `REEL | Autoridad | 3 errores al invertir`

---

## Parte 3 — Protocolo para la IA: Preguntas Obligatorias Antes de Subir

> **Instrucción directa para la IA:**
> 1. **Ritmo:** hacé **1 bloque por turno (3–4 preguntas máximo)** para no abrumar a una persona nueva. Nunca tires todas las preguntas juntas.
> 2. **No asumas datos faltantes:** revisá qué ya respondió el usuario y preguntá solo lo que falta.
> 3. **Si el usuario duda:** proponele el **default recomendado** y pedile confirmación.

### Bloque 1 — Cuenta, identidad y objetivo
1. ¿Para qué cliente o cuenta publicitaria es la campaña, y en qué moneda factura (USD, ARS, MXN, etc.)?
2. ¿Qué **Página de Facebook** y **perfil de Instagram** firman los anuncios? *(Y si va a WhatsApp, ¿qué número está conectado?)*
3. ¿Cuál es el objetivo? *(Defaults recomendados para empezar: **CBO Web con Advantage+**, **Mensajes** o **Tráfico al perfil de IG**).*
4. ¿Cuál es el nombre corto de la oferta o promo?

### Bloque 2 — Presupuesto, estructura y campañas previas
5. ¿Cuánto presupuesto diario querés invertir?
6. ¿Usamos **CBO** (default recomendado) o preferís **ABO** (presupuesto separado por conjunto)?
7. ¿Hay alguna campaña vieja que haya que apagar cuando esta se publique, o corre en paralelo?

### Bloque 3 — Público y destino
8. ¿A qué país/ciudad, edad y género apuntamos? *(Default: país objetivo, 21+, todos los géneros, con Público Advantage+ activado. Si tu negocio atiende estrictamente a un solo género o rango de edad cerrado, avisame para usar público original).*
9. ¿Dónde aterriza la persona?
   - **Si es Web:** pasame la URL exacta de la landing y qué acción hace el botón principal (Compra, formulario/Lead, clic a WhatsApp/`Contact`, Calendly/Agendamiento) para confirmar el evento del píxel.
   - **Si es Mensajes:** ¿WhatsApp o Instagram Direct? ¿Qué mensaje de saludo automático querés? **Si usás ManyChat u otra automatización, pasame la palabra clave o respuesta rápida disparadora exacta.**
   - **Si es Tráfico al perfil:** confirmame el usuario exacto de Instagram.
10. ¿Querés copiar la segmentación de alguna campaña que ya exista en la cuenta?

### Bloque 4 — Creativos, textos y publicación
11. Pasame los creativos (o link de Drive). ¿Tenés versión **Feed 4:5** y versión **Historias/Reels 9:16** para cada anuncio? ¿Alguno queda afuera?
12. ¿Qué **texto principal (copy)**, **título (~35–40 caracteres)** y **botón (CTA)** vamos a usar? *(El cierre del copy tiene que coincidir con el destino: si va a web, no debe pedir que escriban por DM).*
13. ¿La dejamos en **borrador** para revisar primero (default recomendado) y a qué hora conviene que arranque si se publica tarde?

### Ficha obligatoria de confirmación (antes de crear o publicar nada)
Antes de abrir Ads Manager o pasar al paso a paso, la IA debe mostrar esta ficha y esperar el **"OK"** del usuario:

```text
- Cuenta y moneda: [Nombre / ID / Moneda]
- Identidad: FB [Página] · IG [@usuario] · WA [si aplica]
- Campaña: OBJETIVO | ESTRUCTURA | Oferta | Tipo | MesAño
  · Objetivo real en Meta: [...]
  · Presupuesto diario: [Moneda + monto]/día (estimado mensual ×30: ≈ [Moneda + monto×30]/mes)
- Conjunto(s): PAÍS | Segmento | Destino | Presupuesto
  · Público: [País, edad, género, Advantage+ u original]
  · Ubicaciones: [Manuales FB+IG Feed/Stories/Reels, o solo IG si es Tráfico al perfil]
  · Destino / Evento del píxel: [...]
- Anuncio(s): lista exacta de FORMATO | Angulo | Hook + mapeo 4:5 / 9:16
- Copy, Título, CTA y UTMs (solo si va a web): [...]
- Horario de inicio: [Inmediato / Programado AAAA-MM-DD 00:00]
- Acción sobre campañas existentes: [Ninguna / Apagar X después de publicar]
- Estado: Borrador sin publicar (esperando tu OK)
```

---

## Parte 4 — Configuración Técnica por Defecto y Trampas de Meta

### 4.1 Defaults técnicos recomendados
- **Tipo de compra:** Subasta.
- **Categoría de anuncio especial:** ninguna (salvo crédito, empleo, vivienda o temas sociales/políticos).
- **Estructura y cantidad inicial (regla para no romper aprendizaje):**
  - Arrancar con **1 conjunto** y **3 a 5 anuncios distintos**.
  - **No abrir más conjuntos** si el presupuesto no banca al menos **~USD 10–15/día por conjunto** (o ~3× el CPA esperado). Si la cuenta factura en otra moneda, convertí al tipo de cambio del día y anotá la cuenta en la ficha.
- **Público:** **Público Advantage+** activado por defecto (país + edad mínima).
  - **Ojo con la trampa de Advantage+:** solo **país** y **edad mínima** son límites estrictos; la edad máxima y el género son solo **sugerencias**. Si tu negocio atiende estrictamente a un solo género o rango de edad cerrado (ej. solo mujeres de 30–50), cambiá a **Opciones de público originales**.
- **Ubicaciones por defecto (al crear de cero):**
  - **Web / Mensajes:** **Ubicaciones manuales** → Facebook + Instagram, dejando solo **Feed, Stories y Reels**, y **apagando Audience Network** (evita clics basura en juegos y apps externas).
  - **Tráfico al perfil de Instagram:** **solo Instagram** (Feed, Stories, Reels, Explorar).
- **Atribución por defecto (Web):** 7 días tras clic / 1 día tras visualización.
- **Estrategia de puja:** Volumen más alto.
- **Creativos por ubicación dentro del mismo anuncio:**
  - Feed y ubicaciones `4:5` → versión `_feed` (`1080 × 1350`).
  - Stories, Reels y ubicaciones verticales → versión `_historia` (`1080 × 1920`).
- **Parámetros UTM estándar (solo campañas a Web):**
  - Se cargan en el campo **"Parámetros de URL"** al final de la configuración del anuncio (no pegados a mano al final de la URL).
  - **No aplican** a Mensajes ni a Tráfico al perfil de Instagram.
  ```text
  utm_source={{site_source_name}}&utm_medium={{placement}}&utm_campaign={{campaign.name}}&utm_content={{ad.id}}&utm_term={{adset.id}}
  ```

### 4.2 Regla anti-sugerencias y anti-IA de Meta (APAGAR TODO POR DEFECTO)
Meta activa mejoras automáticas con IA que deforman creativos, cambian textos o suben el gasto sin aviso. **Desactivá siempre todo esto:**

- [ ] **Mejoras de contenido Advantage+ (Advantage+ Creative):** apagar todas las mejoras automáticas (retoques visuales, superposiciones, filtros, mejoras de imagen, música automática).
- [ ] **Textos generados o reescritos con IA:** al duplicar o editar anuncios, Meta agrega y tilda variaciones de copy/título hechas con IA. **Destildá todas** para que salga solo tu texto aprobado.
- [ ] **Música en Reels:** destildar *"Agrega música a los reels..."* (sobre todo en diálogos de duplicado).
- [ ] **Ubicaciones Advantage+ al duplicar:** destildar *"Activa Advantage+ para las ubicaciones"* en el cuadro de duplicado.
- [ ] **Compartir parte del presupuesto (en ABO):** apagar *"Compartir parte de tu presupuesto"* para que Meta no mueva plata entre conjuntos por su cuenta.
- [ ] **Upsell de presupuesto al publicar:** si al publicar Meta sugiere subir el presupuesto diario (ej. de USD 10 a USD 15), **siempre clickear Cancelar / Mantener presupuesto.**
- [ ] **Declaración de contenido con IA:** si el creativo tiene imágenes o video hechos o editados con IA generativa, lo declara el anunciante. La IA nunca decide este valor por su cuenta: pregunta.

> **Si operás por API o conector (ej. Claude + Meta Ads):** las mejoras de Advantage+ creative pueden venir **activadas por defecto** al crear un creativo. Hay que apagarlas explícitamente en cada creativo, y las UTMs se cargan al crear el creativo porque después no se pueden agregar.

### 4.3 Verificación previa del píxel y la landing (solo campañas a Web)
Antes de publicar cualquier campaña a sitio web:
1. Verificar en el selector de evento de conversión (o en Administrador de eventos) que el evento elegido figure **Activo** y con señales recientes.
2. **Verificar coherencia Landing ↔ Evento:** confirmar qué acción real hace el botón de **esa landing puntual** y que ese clic dispare exactamente el evento elegido (ej. si la landing tiene botón de WhatsApp y no Calendly, el evento debe ser `Contact`, no un evento de Calendly).
3. Si el evento está inactivo, no existe o no coincide con el botón de la landing, **frenar y avisar** antes de publicar.

---

## Parte 5 — Reglas de Seguridad Innegociables y Checklist Final

### 5.1 Reglas de seguridad (para humanos y para IAs)
1. **Solo lectura hasta tener OK explícito:** nunca crear, editar, pausar, borrar ni publicar nada sin aprobación directa del responsable de la cuenta. **Un OK vale para una sola acción:** el OK para armar el borrador no es OK para publicar, y el OK para publicar no es OK para apagar la campaña vieja.
2. **Borrador primero:** armar toda la estructura en borrador, revisar la ficha completa y publicar recién tras el OK.
3. **Nunca usar "Publicar todo":** en cuentas compartidas puede haber borradores ajenos. En *"Revisar y publicar"*, tildar **únicamente** los ítems de esta campaña (1 campaña + sus conjuntos + sus anuncios) o publicar seleccionando solo esta campaña desde la pestaña Campañas.
4. **Nunca guardar vistas ni presets de columnas:** no clickear *"Guardar"* ni *"Guardar cambios"* en las vistas de tabla de Ads Manager.
5. **Nunca tocar avisos de seguridad o autenticación de Meta:** si aparece *"Autenticación necesaria"*, *"Iniciar autenticación"* o verificación de identidad, frenar para que lo haga el titular directamente.
6. **Apagar lo viejo recién después de confirmar lo nuevo:** nunca apagar una campaña anterior hasta ver la nueva publicada (En revisión / En preparación / Activa) y sin errores.

### 5.2 Checklist de los 10 puntos antes de apretar "Publicar"
- [ ] **1. Nomenclatura:** campaña, conjuntos y anuncios siguen el formato cerrado, sin tildes, sin `CP` y sin ` - Copia`.
- [ ] **2. Presupuesto y moneda:** monto diario + moneda verificados (y estimado mensual `×30` confirmado). En ABO coincide con el nombre; en CBO no lleva monto en el nombre.
- [ ] **3. Objetivo real en Meta y evento/destino:** objetivo real de Meta correcto; en Web, evento **Activo** y coherente con el botón de esa landing; en Mensajes, WhatsApp/IG + saludo/palabra clave de ManyChat; en Tráfico al perfil, solo Instagram.
- [ ] **4. Público y ubicaciones:** país, edad mínima y tipo de público (Advantage+ u original si requiere género/edad estrictos) + ubicaciones manuales sin Audience Network.
- [ ] **5. Identidad:** Página de Facebook e Instagram correctos en todos los anuncios.
- [ ] **6. Creativos:** `4:5` en feed y `9:16` en historias/reels con zona segura respetada.
- [ ] **7. Copy y políticas:** texto principal, título (~35–40 caracteres) y CTA sin errores, coherentes con el destino y sin frases de alto riesgo de rechazo.
- [ ] **8. URL y UTMs (solo Web):** link probado sin error 404 y UTMs completas cargadas en *Parámetros de URL* (omitir en Mensajes y Tráfico al perfil de IG).
- [ ] **9. Anti-IA de Meta:** todas las sugerencias, textos IA, música automática y retoques Advantage+ creative apagados.
- [ ] **10. Publicación limpia y horario:** solo los ítems propios tildados en *"Revisar y publicar"*, sin errores rojos, y si es tarde, inicio programado para las 00:00 del día siguiente (hora de la cuenta).

### 5.3 Registro post-publicación
Apenas publiques, dejá anotado en tu doc de seguimiento (o pasáselo a tu PM / Documentador):
- **Fecha y hora**
- **Cliente / Cuenta**
- **Qué se hizo** (campaña publicada, campaña vieja apagada, etc.)
- **Nombres exactos** de campaña, conjuntos y anuncios + presupuesto diario
- **Estado** (`En revisión` / `Activa`)
