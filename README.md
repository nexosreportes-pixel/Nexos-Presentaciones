# Design System de Presentaciones Nexos

Sistema visual exclusivo para el diseño y la creación de presentaciones de **Nexos Comunicaciones** (consultora chilena de comunicación estratégica) en PowerPoint y en Claude Slides.

Este sistema **no es una nueva identidad**: formaliza y organiza los criterios gráficos que Nexos ya utiliza en sus presentaciones. Fue construido analizando el archivo de referencia `slides.pptx` (34 láminas, tema interno "Tema Nexos 2025"), el logotipo oficial, el set de iconos de marca y las tipografías Aptos/Aptos Display, cruzados con la especificación técnica entregada por el equipo. Donde hay diferencias, **priman las reglas técnicas de este documento**; para todo lo demás, prima la evidencia de las presentaciones actuales.

**Recalibrado con precisión milimétrica a partir de `slides_2.pptx`** (19 láminas, con sus capas de layout y master nativas de PowerPoint): todos los tamaños tipográficos, el tamaño y posición del logotipo, y las medidas del pie fijo de este documento se extrajeron directamente del XML de ese archivo (atributos `sz`, `off`, `ext` de cada forma) — no son una estimación visual. El objetivo es que cualquier lámina generada con este sistema se vea lo más parecida posible a ese archivo de referencia.

Es un sistema **hermano** del Design System de dashboards de Nexos (comparte paleta, logotipo y voz de marca) pero **independiente** en su propósito: aquí no se importan densidad de información, patrones de interacción ni convenciones de interfaz — solo lo que corresponde a una lámina de presentación.

## Dirección de arte: cómo usar este sistema

Este Design System fija la **identidad visual obligatoria** — tipografías, colores, logotipo, fondos y proporciones (secciones 1 a 7). No es una plantilla a rellenar mecánicamente: quien construya una presentación con este sistema debe actuar con criterio de diseñador editorial/director de arte, no distribuir texto de forma automática dentro de layouts fijos.

- Variar la composición de cada lámina según su contenido — evitar repetir siempre "título arriba, contenido abajo", convertir cada párrafo en tarjeta, usar siempre columnas simétricas, centrar todos los títulos, o resolver cada sección con la misma secuencia título/subtítulo/viñetas.
- Usar la tipografía de forma expresiva **dentro** de las jerarquías y tamaños oficiales (sección 4): contraste de escala, palabras destacadas, cifras grandes como elemento compositivo, ritmo mediante alineación y espacio en blanco.
- **La fotografía es un recurso fundamental, no opcional: evaluar proactivamente en toda presentación qué láminas se benefician de una imagen, sin esperar a que se pida explícitamente** — meta de referencia 30–50% de las láminas, alternando láminas textuales, diagramáticas y fotográficas. Imágenes documentales, de contexto real, de gran formato, relacionadas con el contenido específico de cada lámina — nunca genéricas ni de relleno, evitando stock genérico, clichés corporativos e imágenes de IA con aspecto artificial. Jerarquía de fuentes y cómo incorporarlas realmente al archivo (no solo por URL) en **`fuentes-de-imagenes.md`**.
- Aplicar principios de diseño editorial: ritmo, contraste, equilibrio asimétrico, espacio en blanco intencional, grilla flexible, variación de proporción, secuencia entre láminas, simplicidad.
- Mantener siempre la identidad Nexos (paleta, Aptos/Aptos Display, jerarquías oficiales, formato 33,867 × 19,05 cm, reglas de logotipo) sin que eso implique repetir la misma estructura en cada lámina.

Guía completa — con el menú de tipos de composición y el checklist de autorrevisión antes de entregar — en **`direccion-de-arte.md`** (pestaña Documentación de este sistema), base también de la skill `presentaciones-nexos`.

## Patrón de diapositivas PowerPoint (Slide Master)

Este sistema está respaldado por una plantilla PowerPoint real, `Patrón de diapositivas Nexos.pptx`, con su propio Slide Master y 9 layouts nativos (Portada Nexos, los cinco fondos de lámina, y tres layouts de guía de grilla de 6/8/10 columnas). **Todo archivo `.pptx` generado con este Design System debe construirse a partir de esa plantilla** — abriéndola con `python-pptx` y agregando láminas a partir de sus layouts por nombre — y no reconstruyendo el fondo, el logotipo y el pie con formas sueltas, para que el archivo final se abra en PowerPoint de escritorio con un patrón completamente editable desde Vista → Patrón de diapositivas.

Detalle completo de los 9 layouts, sus medidas reales, el campo automático de numeración y el procedimiento de generación: ver **`patron-diapositivas.md`** (pestaña Documentación de este sistema).

### Reglas obligatorias para todo `.pptx` y toda presentación Nexos

1. **El patrón se respeta íntegramente.** El `.pptx` se genera abriendo `Patrón de diapositivas Nexos.pptx` y agregando láminas desde sus layouts nativos, por nombre. No se modifica ni se reconstruye el Slide Master ni ningún layout. No se reemplazan sus fotos, logotipos, pie ni numeración, ni se tapan con formas o imágenes propias. El título de cada lámina va en el marcador de título del layout, con su posición, tamaño, fuente y color originales; el contenido se diseña en la zona libre del layout. El archivo debe abrirse en PowerPoint de escritorio con el patrón completo y editable desde Vista → Patrón de diapositivas.
2. **Toda presentación Nexos cierra siempre con la lámina de cierre.** La última lámina de toda presentación, sin excepción, es el layout **Cierre** del patrón (fotografía de cierre, logotipo arriba a la derecha, frase «Somos una consultora…» y datos de contacto), usado tal cual, sin editar sus textos ni sus imágenes. Se agrega siempre al final, aunque el usuario no lo pida. En Claude Slides se reproduce esa misma composición con los mismos textos e imágenes del layout, y también va última.
3. **Portada:** se usa el layout «Portada Nexos» con su fotografía; solo se completan el título y la fecha en sus marcadores.
4. **Si el archivo se descarga desde Claude Slides**, no incorpora el patrón de PowerPoint: para entregar un `.pptx` que respete el patrón se genera siempre desde la plantilla oficial.

## 1. Formato y lienzo

Toda presentación Nexos usa formato panorámico horizontal **16:9**:

| | |
|---|---|
| Ancho | 33,867 cm (13,33 in) |
| Alto | 19,05 cm (7,5 in) |
| Orientación | Horizontal |
| Proporción | 16:9 |

No se generan presentaciones verticales, cuadradas, A4 ni en otra proporción. Todas las grillas, márgenes, imágenes y componentes de este sistema están calculados sobre este lienzo.

**Grilla base:**
- Margen lateral: `space-12` (48px ≈ 1,33 cm) desde cada borde — mismo margen que usan el logotipo y el pie fijo del fondo de lámina (ver sección 2).
- Zona de logotipo + título de lámina: franja superior de `space-16` (64px) antes de que comience el cuerpo de contenido.
- Pie fijo: numeración + tagline en la posición exacta descrita en "Fondo de lámina" — no se rediseña por layout.
- Aprovechar el espacio horizontal: priorizar composiciones en columnas (2, 3 o 4) antes que bloques únicos centrados.

## 2. Fondo de lámina — obligatorio en toda lámina de contenido

Toda lámina de contenido (no portada, no portadilla, no cierre) se construye **sobre uno de los cinco fondos oficiales**, medido directamente en el XML de `slides_2.pptx` (layouts "Blanco Nexos", "Gris Nexos", "Azul Nexos", "Azul oscuro Nexos" y "Negro Nexos"). El logotipo y el pie fijo se ubican **siempre en la misma posición y proporción**, cambiando únicamente de color según el fondo. Esto es una regla fija del sistema, no una sugerencia: el layout de contenido se diseña *dentro* de esta base, nunca sobre ella.

**Elementos fijos (idénticos en las cinco variantes):**

| Elemento | Posición | Medida |
| --- | --- | --- |
| Logotipo | Esquina superior izquierda | Margen izquierdo `space-logo-left` (1 cm) · margen superior `space-logo-top` (0,21 cm) · ancho 2,13 cm, alto 1,2 cm |
| Numeración de lámina | Esquina inferior izquierda | Caja de 1,61 × 0,79 cm que empieza a 0,67 cm del margen izquierdo y ≈0,99 cm del borde inferior, texto centrado · estilo `pie-numero`: **Aptos Mono** 9 pt, regular |
| Tagline fijo "análisis · estrategia · acción" | A la derecha de la numeración, misma línea base | Caja de 4,70 × 0,48 cm que empieza a 2,09 cm del margen izquierdo · estilo `pie-tagline`: **Aptos SemiBold** 8 pt (no Aptos regular) |

El pie fijo usa **dos fuentes distintas de las jerarquías tipográficas habituales** (Aptos Mono para el número, Aptos SemiBold para el tagline) — es la única excepción a "solo Aptos/Aptos Display" del sistema, documentada así porque es exactamente lo que usa `slides_2.pptx`.

**Esta estructura — logotipo arriba a la izquierda, numeración + tagline abajo a la izquierda, resto del lienzo libre — es la referencia fija de toda lámina de contenido, no un layout entre otros.** Toda lámina generada con este sistema debe partir de este mismo fondo exacto (mismas posiciones, mismos tamaños, misma proporción de logotipo y pie). Lo único que puede variar lámina a lámina es el **color de fondo** (entre las cinco variantes de abajo — las más usadas son blanco, azul Nexos y grafito; gris claro y azul oscuro son variantes de apoyo) y, en consecuencia, el color del logotipo y del pie fijo para mantener contraste. La libertad de composición que describe `direccion-de-arte.md` se ejerce **dentro** de esta zona central libre — nunca moviendo, redimensionando o reproporcionando el logotipo ni el pie fijo.

**Las cinco variantes oficiales:**

1. **Blanco** (`#FFFFFF`) — logotipo versión *original* (isotipo a color + wordmark azul oscuro); numeración en azul Nexos; tagline en gris (`gris-oscuro` `#BFBFBF`). Fondo por defecto para la mayoría de las láminas de contenido.
2. **Gris claro** (`gris-claro` `#F3F4F6`) — mismo logotipo *original*; numeración en azul Nexos; tagline en un gris algo más oscuro que sobre blanco, para mantener contraste legible. Usar para alternar ritmo visual entre láminas de contenido consecutivas.
3. **Azul Nexos** (`azul-nexos` `#1766FF`) — logotipo versión *blanca*; numeración y tagline en un tono claro (blanco / azul muy claro), nunca en azul Nexos puro (se perdería contra el fondo). Usar para láminas de énfasis, cifras destacadas o cierres de bloque.
4. **Azul oscuro** (`azul-oscuro` `#00297A`) — logotipo versión *blanca*; numeración y tagline en un tono claro, igual criterio que sobre azul Nexos. Variante adicional para dar más profundidad cromática sin repetir siempre el mismo azul.
5. **Negro** (`grafito` `#171717`) — logotipo versión *blanca*; numeración en azul Nexos (se mantiene como acento, destaca con fuerza sobre el fondo oscuro); tagline en gris claro. Usar con moderación, para láminas de alto impacto.

Ver el componente **Fondo de lámina** para la vista previa exacta de las cinco variantes, y **Pie de lámina** para el detalle del componente de numeración + tagline.

## 3. Logotipo

El isotipo Nexos es un círculo incompleto formado por tres puntos (degradé celeste → azul Nexos → azul oscuro/grafito) junto al wordmark `nexos` en minúsculas, en **Aptos Display**.

- **Versión original** (isotipo a color + wordmark azul oscuro): uso por defecto sobre fondo blanco o gris claro.
- **Versión blanca** (isotipo y wordmark en blanco): uso exclusivo sobre fondo azul Nexos, azul oscuro, grafito o fotografías oscuras.
- **Área de protección**: dejar como mínimo el alto del isotipo como espacio libre alrededor del logotipo completo.
- **Ubicación estándar**: esquina superior izquierda, en la posición fija descrita en "Fondo de lámina" — seguido por el título de la lámina (Jerarquía 3) inmediatamente debajo.
- **Tamaño**: tres tamaños oficiales, nunca intermedios ni libres:
  - **Estándar** (fondo de lámina, toda lámina de contenido): ancho 2,13 cm, alto 1,2 cm.
  - **Portada**: ancho 5,39 cm, alto 3,03 cm — unas 2,5 veces más ancho que el estándar.
  - **Cierre**: ancho 4,65 cm, alto 2,62 cm, ubicado arriba a la derecha (único caso en que el logotipo no va a la izquierda).
- **Nunca**: deformar, rotar, recolorear fuera de las dos versiones oficiales, ni aplicar sobre fondos de bajo contraste, ni usar un tamaño que no sea uno de los tres anteriores.

Archivos disponibles en `assets/Logos/`.

## 4. Sistema tipográfico

Tipografías oficiales exclusivas: **Aptos Display** (títulos, encabezados, destacados) y **Aptos** (cuerpo, notas). No se incorporan otras familias. Si una presentación se abre en un entorno sin Aptos, usar una alternativa de sistema (Calibri/Arial) solo como solución temporal y reemplazar por la oficial apenas sea posible.

**Los tamaños de las siete jerarquías corresponden a valores medidos directamente en `slides_2.pptx`** (atributo `sz` de cada run de texto), no a una estimación ni a una escala aplicada sobre la especificación técnica original — es la fuente de verdad más precisa disponible para que las láminas generadas se vean lo más parecidas posible al archivo de referencia (ver también el componente *Escala tipográfica* y `tokens.json → type`):

| Jerarquía | Uso | Fuente | Tamaño | Estilo |
|---|---|---|---|---|
| 1 · Título de portada | Título principal de la lámina 1 | Aptos Display | 54 pt | Negrita |
| 2 · Título de portadilla | Apertura de capítulo/sección | Aptos Display | 44 pt | Negrita |
| 3 · Título de lámina | Título de cada lámina de contenido | Aptos Display | 24 pt | Negrita |
| 4 · Subtítulos de bloque | Título de tarjeta/módulo/punto clave, en azul Nexos | Aptos | 20 pt (p. ej. "Trayectoria") / 16 pt (secundario) | Regular |
| 5 · Cuerpo de texto | Párrafos, listas, descripciones | Aptos | 16 pt (legibilidad) a 12 pt (denso); interlineado 1,3 | Regular |
| 6 · Frase destacada | Declaraciones de propósito, mensajes centrales ("¿Quiénes somos?", "Nuestro propósito", cierre) | Aptos Display | 36 pt — tamaño único, no un rango | Negrita, en grafito o blanco |
| 7 · Notas y fuentes | Notas, fuentes, pies de imagen | Aptos | 8–10 pt | Regular |

Reglas generales:
- No alterar los tamaños definidos ni mezclar más de 3 tamaños distintos en una misma lámina.
- Mantener jerarquía reconocible entre título, subtítulo, cuerpo y nota incluso al cambiar de layout.
- Nunca bajar el cuerpo de texto de 12 pt para forzar contenido: reorganizar, sintetizar o dividir en más láminas.
- La numeración de pasos/capítulos (01, 02…) usa Aptos Display Light 40 pt en azul Nexos; la numeración de ítems en láminas de índice/agenda usa Aptos 14 pt negrita azul Nexos (`indice-numero`).
- El pie fijo (numeración de lámina + tagline) es la única excepción tipográfica del sistema: usa Aptos Mono y Aptos SemiBold en vez de Aptos/Aptos Display — ver sección 2.
- **No se aceptan textos en mayúsculas sostenidas** (ni escritos así en el contenido ni aplicados por estilo `text-transform: uppercase`), en ninguna jerarquía ni componente — títulos, subtítulos, cuerpo, notas, numeración, etiquetas o tagline. Usar siempre mayúscula/minúscula normal (tipo oración o nombre propio, según corresponda); solo las siglas que son así en su origen (CChC, KPI) se escriben en mayúscula porque así se escriben, no por estilo tipográfico.
- **El tracking/espaciado entre caracteres siempre es `Normal`** (`letter-spacing: normal` / 0) en las siete jerarquías y en todos los componentes — no se aplica letter-spacing expandido ni condensado en ningún texto, incluyendo títulos grandes, numeración y el pie fijo.

## 5. Paleta cromática

Códigos HEX oficiales — reproducir exactamente, no sustituir por tonos similares (ver `tokens.json → color` para los tokens completos).

**Principales**
| Color | HEX | Uso |
|---|---|---|
| Azul Nexos | `#1766FF` | Color de marca. Títulos destacados, acentos, iconografía, fondos de portada/cierre. |
| Blanco | `#FFFFFF` | Fondo base y espacio visual. |
| Grafito | `#171717` | Texto principal y alto contraste. |
| Gris claro | `#F3F4F6` | Fondos secundarios, superficies, separación de contenidos. |

**Secundarios**
| Color | HEX | Uso |
|---|---|---|
| Gris oscuro | `#BFBFBF` | Líneas, bordes, divisores. |
| Azul claro | `#C9DEFF` | Fondos destacados, superficies suaves. |
| Azul oscuro | `#00297A` | Contrastes y profundidad. |

**Semánticos (solo para datos y estados)**
| Color | HEX | Significado |
|---|---|---|
| Verde | `#00D682` | Positivo — resultados favorables, avance, cumplimiento. |
| Amarillo | `#F7CB56` | Neutro / atención — estados intermedios, seguimiento. |
| Rojo | `#F25755` | Negativo — resultados desfavorables, riesgos. |

Reglas de aplicación: los colores semánticos se usan **únicamente** cuando hay una razón informativa (nunca como decoración ni como sustituto del azul Nexos); mantener la misma asociación color–significado en toda la presentación; combinar siempre con etiqueta o texto, nunca depender solo del color; asegurar contraste suficiente entre fondo, texto y gráficos.

## 6. Biblioteca de layouts

Estructuras reutilizables observadas y sistematizadas desde `slides.pptx` y `slides_2.pptx`. Cada una respeta el lienzo 16:9, las jerarquías tipográficas y la paleta oficial, y se construye **sobre uno de los cinco fondos oficiales** (sección 2) con el logotipo y el pie fijo siempre en su posición. El detalle de grilla, jerarquía de contenido y criterios de uso de cada layout está en la sección **Biblioteca de layouts** (`layouts.md`) de este sistema; algunos están además disponibles como vista previa interactiva en **Componentes** (*Portada*, *Portadilla*).

Tipos cubiertos: Portada · Portadilla / apertura de sección · Índice o agenda · Resumen ejecutivo · Mensajes clave y conclusiones · Lámina centrada en texto · Lámina centrada en imagen · Composición de 2–4 columnas · Gráficos y visualización de datos · Tablas comparativas · Calendario / línea de tiempo · Diagrama de proceso (pasos numerados) · Infografía / esquema de posicionamiento · Conclusiones y recomendaciones · Cierre de presentación.

## 7. Biblioteca de componentes gráficos

Disponibles con vista previa interactiva en la pestaña **Componentes**:

| Componente | Qué es | Cuándo usarlo |
|---|---|---|
| Fondo de lámina | Las 5 variantes oficiales de fondo (blanco, gris claro, azul Nexos, azul oscuro, negro) con logotipo y pie fijo en su posición exacta | Base obligatoria de toda lámina de contenido — ver sección 2 |
| Portada | Lámina de apertura: fondo fotográfico + velo azul, isotipo blanco a tamaño portada (5,39×3,03 cm), título Jerarquía 1 (54 pt) | Primera lámina de toda presentación |
| Portadilla | Lámina de apertura de capítulo: fondo azul Nexos sólido, número de capítulo (J3, 24 pt) + título Jerarquía 2 (44 pt) | Transición entre secciones temáticas |
| Métrica destacada | Tarjeta de esquinas muy redondeadas (radius-lg, 5,62×5,30 cm) con cifra 54 pt regular y etiqueta 20 pt debajo, alternando fondo blanco/azul Nexos/grafito | Grillas de cifras clave (KPIs, hitos, datos "Nuestro propósito") |
| Paso numerado | Numeración grande "01, 02…" en Aptos Display Light 40 pt + título y cuerpo de texto | Procesos, líneas de tiempo, posicionamiento, planes de trabajo |
| Pie de lámina | Numeración de lámina (Aptos Mono 9 pt) + tagline "análisis · estrategia · acción" (Aptos SemiBold 8 pt) en su posición fija | Pie de toda lámina de contenido (no en portada/portadilla/cierre) |
| Paleta de color | Muestras de los 10 colores oficiales con su HEX y uso | Referencia rápida al diseñar |
| Escala tipográfica | Las 7 jerarquías + etiquetas/numeración en vivo | Referencia rápida al diseñar |

Cada componente define su estructura, tipografía, color, espaciado y condición de uso en su propia guía — ver la pestaña Componentes.

## 8. Visualización de datos

> **Regla obligatoria — gráficos nativos de PowerPoint.** Todo gráfico de datos (barras, columnas, líneas, áreas, circular, anillos, dispersión u otro tipo compatible) debe crearse como un objeto de gráfico **nativo** de PowerPoint (`shapes.add_chart(...)` en python-pptx), con su hoja de cálculo de Excel embebida y editable desde "Editar datos". **Está prohibido simular un gráfico de datos con formas, líneas, texto, imágenes o SVG** — la editabilidad individual de esas piezas no reemplaza la funcionalidad de un gráfico nativo. Ver `graficos-nativos.md` para el procedimiento completo, el mapeo de tipos de gráfico, la aplicación de la paleta/tipografía de este sistema al gráfico y el chequeo de validación obligatorio antes de entregar cualquier `.pptx` con gráficos.

- Usar la paleta oficial para diferenciar categorías (azul Nexos, azul claro, azul oscuro, gris claro, gris oscuro) y reservar verde/amarillo/rojo exclusivamente para valores positivos, neutros o negativos.
- Priorizar claridad sobre complejidad decorativa: sin efectos 3D, sin sombras ni degradados que dificulten la lectura.
- Gráficos de barras, circulares (donut) y líneas siguen el estilo observado en el archivo de referencia: trazos limpios, etiquetas de datos legibles, leyenda simple bajo o al lado del gráfico, títulos de gráfico en Jerarquía 4.
- Tablas: encabezado en azul Nexos o grafito con texto blanco/negrita, filas alternadas en blanco/gris claro, texto en Jerarquía 5 (12–16 pt).
- Calendarios/timelines: celdas en `radius-md`, encabezado de columna en azul claro, hitos destacados en azul Nexos.

## 9. Reglas de uso para el equipo

- Toda lámina de contenido lleva el fondo de lámina oficial (sección 2), con el logotipo y el pie fijo sin modificar su posición, tamaño ni color relativo al fondo elegido.
- Si el contenido no cabe con las jerarquías y tamaños definidos, **sintetizar, reorganizar o dividir en más láminas** — nunca reducir tipografía bajo el piso de 12 pt ni amontonar información.
- No repetir el mismo layout de forma consecutiva si existen alternativas en la biblioteca; variar columnas, tarjetas y callouts como en el archivo de referencia.
- Mantener presencia reconocible del azul Nexos en el conjunto de la presentación sin necesidad de saturar cada lámina.
- Evitar decoración genérica de IA: sin barras de acento bajo títulos, sin franjas de color decorativas en los bordes, sin degradados morado-azul, sin iconos en tarjetas con emoji.
- **No usar sombras (`box-shadow`/`drop-shadow`) en ningún elemento** — ni en tarjetas, ni en botones, ni en imágenes ni en texto. La separación entre elementos se logra con color de fondo, espaciado y bordes, nunca con elevación simulada.
- No es obligatorio usar siempre los archivos del set de iconos de `assets/Iconos/`: son una referencia del estilo gráfico de Nexos (línea fina, azul Nexos `#1766FF`, estilo Material Symbols outline). Cuando una lámina necesite un ícono que no esté en esa selección, generar uno nuevo que respete ese mismo estilo — nunca iconografía genérica, con relleno pesado, a color o de otro lenguaje visual.
- No repetir la misma estructura de lámina de forma mecánica a lo largo de toda la presentación — ver `direccion-de-arte.md` para el criterio completo de variación de composición, uso expresivo de la tipografía e imágenes con dirección editorial.
- **Todo gráfico de datos se inserta como objeto de gráfico nativo de PowerPoint, nunca construido con formas/texto/imágenes** — regla obligatoria, ver sección 8 y `graficos-nativos.md`. Si el método de generación usado no permite crear un gráfico nativo con datos editables, no se debe presentar un gráfico construido con formas como si cumpliera este requisito: hay que decir explícitamente que no fue posible.

## 10. Checklist de validación

0. ¿El `.pptx` usa el patrón oficial sin modificarlo (layouts nativos, marcadores de título originales) y la **última lámina es el layout Cierre**?
1. ¿Todas las láminas están en 16:9, 33,867 × 19,05 cm?
2. ¿Toda lámina de contenido usa uno de los cinco fondos oficiales, con logotipo y pie fijo en su posición exacta?
3. ¿Se usan exclusivamente Aptos y Aptos Display?
4. ¿Las 7 jerarquías tipográficas respetan tamaño y uso?
5. ¿Los colores corresponden exactamente a los HEX oficiales?
6. ¿Los layouts y componentes son coherentes con las presentaciones de referencia de Nexos?
7. ¿El resultado se percibe como una extensión natural de lo que Nexos ya produce — no como una identidad nueva?
8. ¿Todo gráfico de datos es un objeto de gráfico nativo de PowerPoint (con hoja de cálculo editable), y no una simulación con formas, texto o imágenes?

---

Fuentes de este sistema: `slides.pptx` (presentación de referencia Nexos 2026-2027, 34 láminas), `slides_2.pptx` (19 láminas, fuente de verdad para tamaños tipográficos, logotipo y pie fijo — medidos directamente en su XML), logotipo oficial (`logo nexos_original.png`, `logo nexos_blanco.png`), tipografías Aptos/Aptos Display, set de iconos Nexos, `estilo de fondo slides.pdf` (variantes de fondo de lámina medidas al pixel), la especificación técnica "Design System de Presentaciones Nexos" entregada por el equipo, y las "Instrucciones de dirección de arte para la presentación" (criterio editorial, condensadas en `direccion-de-arte.md`).