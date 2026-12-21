# Protocolo para subir campañas en Meta Ads (con IA)

Una guía en español para subir campañas en Meta Ads sin errores, que también funciona como manual operativo para tu inteligencia artificial.

Sirve para dos cosas:

1. **Aprender desde cero:** qué es cada pieza de Meta Ads, qué juntar antes de abrir Ads Manager y cómo evitar rechazos.
2. **Delegar la carga en una IA:** la IA te hace las preguntas por bloques, arma la ficha final con nombres exactos, y te guía clic por clic o, si tiene acceso a tu cuenta, deja todo armado en borrador para que lo apruebes.

Creado por **Adrián Mendoza**, fundador de **Roax Agency** · [@soyadrian.mendoza](https://www.instagram.com/soyadrian.mendoza/)

---

## Qué hay en este repositorio

```text
.
├── README.md
├── guia/
│   └── guia-subida-campanas-meta-ads.md      ← la guía completa (para personas y para cualquier IA)
├── skills/
│   └── subir-campanas-meta-ads/
│       └── SKILL.md                          ← versión para Claude que opera la cuenta
├── CHANGELOG.md
└── LICENSE
```

| Archivo | Para quién | Qué hace |
|---|---|---|
| `guia/guia-subida-campanas-meta-ads.md` | Personas y cualquier IA (ChatGPT, Claude, Grok, Gemini, Cursor) | Tutorial desde cero, nomenclatura, cuestionario, configuración por defecto, reglas anti-IA de Meta y checklist |
| `skills/subir-campanas-meta-ads/SKILL.md` | Claude con el conector de Meta Ads o con navegador | El mismo protocolo, adaptado para que Claude opere la cuenta: detecta qué herramientas tiene, arma en borrador y publica solo lo aprobado |

---

## Cómo usarlo

### Opción 1: con cualquier IA (modo guía)

1. Descargá `guia/guia-subida-campanas-meta-ads.md`.
2. Subilo al chat de tu IA (ChatGPT, Claude, Grok, Gemini, etc.).
3. Escribile: *"Quiero subir una campaña en Meta Ads, haceme las preguntas de la guía"*.
4. La IA te pregunta por bloques, te muestra la ficha final y te guía paso a paso en Ads Manager.

### Opción 2: con Claude operando tu cuenta (modo operador)

Necesitás Claude con el **conector de Meta Ads** activado, o con una herramienta de navegador (por ejemplo Claude in Chrome).

**En la app de Claude (claude.ai / desktop):**
1. Descargá la carpeta `skills/subir-campanas-meta-ads/` y comprimila en un `.zip` (con `SKILL.md` adentro).
2. En Claude, andá a la sección de skills y subí el `.zip`. Si no ves la opción, puede depender del plan o de la configuración de tu organización.
3. Pedile: *"Subí una campaña en Meta Ads para [cliente]"*.

**En Claude Code:**
```bash
git clone https://github.com/RoaxAgency/Agents-meta-ads.git
mkdir -p ~/.claude/skills
cp -r Agents-meta-ads/skills/subir-campanas-meta-ads ~/.claude/skills/
```

---

## Reglas que la IA no rompe

- **Solo lectura hasta tu OK.** No crea, edita, pausa ni publica nada sin aprobación explícita.
- **Borrador primero.** Todo se arma en borrador o pausado.
- **Un OK por acción.** Aprobar el borrador no es aprobar la publicación.
- **Nunca "Publicar todo".** Publica solo la campaña, los conjuntos y los anuncios de esta tarea.
- **Anti-IA de Meta apagado.** Sin mejoras automáticas de creativos, textos generados ni upsells de presupuesto.
- **Lo viejo se apaga al final.** Solo después de ver la campaña nueva publicada y sin errores.

---

## Nomenclatura en una línea

```text
Campaña:   OBJETIVO | ESTRUCTURA | Oferta | Tipo | MesAno      → VENTAS | CBO | Curso Arbitraje | Compra web | Dic26
Conjunto:  PAIS | Segmento | Destino | Presupuesto             → AR | Broad 21+ | Web | CBO
Anuncio:   FORMATO | Angulo | Hook                             → REEL | Beneficio | Aprende sin dejar tu trabajo
```

Detalle completo y listas cerradas en la guía, Parte 2.

---

## Aviso

Meta cambia nombres de botones, objetivos y opciones con frecuencia. Si algo no coincide con lo que ves en Ads Manager, priorizá lo que muestra la plataforma y abrí un *issue* para actualizar la guía. Esta guía no es asesoría oficial de Meta.

## Contribuir

¿Encontraste un error o algo cambió en Meta? Abrí un *issue* o mandá un *pull request* con el cambio y una línea explicando por qué.

## Licencia

[CC BY 4.0](LICENSE): podés usarla, adaptarla y compartirla, incluso comercialmente, citando la fuente.
