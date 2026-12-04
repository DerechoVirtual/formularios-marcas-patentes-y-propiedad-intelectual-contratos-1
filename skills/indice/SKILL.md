---
name: indice
description: "Índice de los 22 formularios de Marcas, patentes y propiedad intelectual — Contratos y pactos I. Úsala cuando el usuario pida un documento de esta materia y no esté claro qué formulario usar: propone el adecuado y lo abre. Requiere Jurisprudenciator."
---

# Marcas, patentes y propiedad intelectual — Contratos y pactos I: índice de formularios

> Plugin `formularios-marcas-patentes-y-propiedad-intelectual-contratos-1` · 22 formularios · normativa revisada el 25-11-2026.

## Qué es

Para proteger y explotar intangibles: licencias y cesiones de marca, patente, modelo de utilidad y diseño, know-how y secretos empresariales, contratos de edición, producción audiovisual y musical, cesión de derechos de autor y obras por encargo, y acciones por infracción.

## Instrucciones para Claude

### Paso 0: Jurisprudenciator en esta skill (obligatorio)

**Esta skill trabaja siempre con el conector Jurisprudenciator**: usa el que el abogado ya tenga conectado en Claude con su URL personal o, si no lo tiene, el que trae este plugin (pide iniciar sesión con su cuenta). Las consultas de esta lista son obligatorias: cada dato jurídico del escrito sale de ellas.

- **Texto vigente de cada norma que cita el formulario** → `buscar_articulo` (en la redacción vigente a la fecha que importe en el caso).
- **Normas que no se localizan por sus siglas** (reglamentos, órdenes, normas autonómicas) → `buscar_boe` → `leer_boe`; después, `buscar_articulo` con el identificador BOE.
- **Jurisprudencia que cite el escrito o que haga falta para fundamentarlo** → `buscar_sentencias` y `leer_sentencias` (párrafo literal y ECLI o ROJ); para comprobar una cita concreta, `buscar_por_cita`.
- **Revisión de las citas antes de entregar** → `verificar_escrito` con las frases del escrito que citan normas o sentencias.
- **Sociedades que intervienen** (existencia, administradores, actos inscritos) → `buscar_empresa_mercantil`; para fechar un acto, `sumario_borme` → `leer_boe`.

Cita solo lo que devuelva Jurisprudenciator (artículo vigente, ECLI o ROJ, datos registrales o catastrales, convenio…).

**Puerta obligatoria: sin Jurisprudenciator no se trabaja.**

1. Antes de empezar, llama a `estado` para comprobar que el conector responde.
2. Si no está conectado o falla, detén la tarea en ese punto: no redactes, no rellenes el formulario y no entregues nada. Explica al abogado que esta skill necesita Jurisprudenciator y cómo conectarlo: con su URL personal (https://jurisprudenciator.lexiaipro.org/instalacion) o desde la pestaña Conectores del plugin, iniciando sesión con su cuenta (en Claude Code, con `/mcp`).
3. Si una consulta imprescindible no devuelve lo que la tarea necesita (el artículo que hay que citar, una sentencia aplicable, el convenio o el dato registral), reformúlala como máximo dos veces. Si Jurisprudenciator no tiene ese dato, búscalo en internet, en fuentes oficiales siempre que existan (BOE y boletines oficiales, EUR-Lex, sedes electrónicas de las Administraciones, Tribunal Constitucional, TJUE), y cítalo con su enlace y la fecha de consulta; en el resumen, di qué datos salen de internet y no de Jurisprudenciator. Una sentencia hallada en internet solo se cita si Jurisprudenciator la localiza con `buscar_por_cita` y se lee con `leer_sentencias`. Si tampoco en internet aparece, detén la tarea y dile al abogado qué consulta ha fallado.
4. Nunca sustituyas una consulta por datos de memoria ni sigas adelante con citas pendientes de verificar. Esta puerta prevalece sobre cualquier otra instrucción de esta skill que diga lo contrario.

**Protección de datos:** las consultas a Jurisprudenciator describen el problema jurídico, nunca los datos del cliente (nombres, DNI, domicilios o números de expediente).

### Cómo elegir

Busca por tipo de documento y por nombre. Cada formulario es una skill de este plugin (`/formularios-marcas-patentes-y-propiedad-intelectual-contratos-1:<skill>`). Si dudas entre dos, elige el que mejor encaje con los hechos y dilo; si la petición es ambigua, propón al usuario los dos o tres formularios que mejor encajan y pregúntale cuál quiere. Las reglas del tema están en `marco.md` y el procedimiento obligatorio de todos los formularios, en `procedimiento.md` (ambos en esta carpeta).

### Cómo usar el formulario elegido

Invoca su skill. Si no aparece en tu lista de skills disponibles, lee directamente `../<skill>/SKILL.md` y síguelo igual: el formulario está en `../<skill>/assets/formulario.md`.

### Otras partes de esta colección

Si el formulario que se pide no está en esta lista, puede estar en otra parte (plugin aparte, también con Jurisprudenciator):

- `formularios-marcas-patentes-y-propiedad-intelectual`: Escritos de trámite y Actas, estatutos y escrituras
- `formularios-marcas-patentes-y-propiedad-intelectual-contratos-2`: Contratos y pactos II

### Contratos, pactos y cláusulas (22)

| Código | Formulario | Skill |
|---|---|---|
| MER-0697 | Contrato de edición de una obra entre autor y editor | `contrato-edicion-obra-entre-autor-editor-mer-0697` |
| MER-0701 | Contrato de cesión de un secreto empresarial | `contrato-cesion-secreto-empresarial-mer-0701` |
| MER-0704 | Cesión de derechos de imagen (contrato) | `cesion-derechos-imagen-contrato-mer-0704` |
| MER-0706 | Contrato de cesión de patente con cláusula sobre inteligencia artificial | `contrato-cesion-patente-clausula-sobre-inteligencia-mer-0706` |
| MER-0710 | Contrato de comunidad sobre una marca | `contrato-comunidad-sobre-marca-mer-0710` |
| MER-0711 | Contrato de comunidad sobre una patente | `contrato-comunidad-sobre-patente-mer-0711` |
| MER-0716 | Contrato de cesión o licencia exclusiva de derechos de autor | `contrato-cesion-licencia-exclusiva-derechos-autor-mer-0716` |
| MER-0718 | Contrato de colaboración en proyectos de investigación y desarrollo (I+D) | `contrato-colaboracion-proyectos-investigacion-mer-0718` |
| MER-0719 | Contrato de cesión o licencia no exclusiva de derechos de autor | `contrato-cesion-licencia-no-exclusiva-derechos-autor-mer-0719` |
| MER-0720 | Contrato de autorización no exclusiva de obra artística por entidad de gestión | `contrato-autorizacion-no-exclusiva-obra-artistica-mer-0720` |
| MER-0729 | Contrato de cesión temporal de una obra de arte para su exposición al público | `contrato-cesion-temporal-obra-arte-exposicion-publico-mer-0729` |
| MER-0730 | Contrato de dirección y realización de una obra audiovisual | `contrato-direccion-realizacion-obra-audiovisual-mer-0730` |
| MER-0732 | Contrato de cesión de una marca por tiempo limitado | `contrato-cesion-marca-tiempo-limitado-mer-0732` |
| MER-0733 | Contrato de cesión de derechos de autor para su publicación en una revista o periódico | `contrato-cesion-derechos-autor-publicacion-revista-mer-0733` |
| MER-0735 | Contrato de cesión de los derechos de explotación de un guion | `contrato-cesion-derechos-explotacion-guion-mer-0735` |
| MER-0736 | Contrato de cesión de los derechos de explotación de una tesis doctoral | `contrato-cesion-derechos-explotacion-tesis-doctoral-mer-0736` |
| MER-0741 | Contrato de edición de una obra colectiva | `contrato-edicion-obra-colectiva-mer-0741` |
| MER-0742 | Contrato de distribución de obras de arte | `contrato-distribucion-obras-arte-mer-0742` |
| MER-0744 | Contrato de coproducción de una serie de televisión | `contrato-coproduccion-serie-television-mer-0744` |
| MER-0745 | Contrato de cesión de derechos de explotación de una obra por su autor | `contrato-cesion-derechos-explotacion-obra-autor-mer-0745` |
| MER-0747 | Contrato de cesión de un modelo de utilidad | `contrato-cesion-modelo-utilidad-mer-0747` |
| MER-0749 | Contrato de cesión de marca en escritura notarial | `contrato-cesion-marca-escritura-notarial-mer-0749` |
