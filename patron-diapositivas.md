# Patrón de diapositivas (Slide Master) — integración PowerPoint nativa

Este documento complementa el README y describe el **Patrón de diapositivas** (Slide Master) real de PowerPoint que respalda este Design System: `Patrón de diapositivas Nexos.pptx`, provisto por el equipo. Su función es que cualquier presentación `.pptx` generada a partir de este sistema se construya **sobre esta plantilla nativa** — no sobre formas sueltas que imiten su apariencia — para que el archivo resultante se abra en PowerPoint de escritorio con un patrón y layouts completamente editables desde Vista → Patrón de diapositivas.

## 1. Por qué esto es distinto del resto del sistema

El resto de este Design System (tokens, componentes HTML de vista previa, `layouts.md`, `direccion-de-arte.md`) describe el lenguaje visual de Nexos para que Claude lo replique al construir una lámina desde cero. Este documento describe, en cambio, una **plantilla PowerPoint real** — con su propio Slide Master y 9 Slide Layouts nativos, placeholders de PowerPoint (título, imagen, cuerpo) y un campo de numeración automática — que debe usarse como **archivo base** al generar un `.pptx`, en vez de reconstruir el fondo, el logotipo y el pie de página con formas sueltas en cada lámina.

**Por qué importa:** si un `.pptx` se genera agregando formas y texto sueltos que *imitan* el fondo oficial, PowerPoint lo abre como una colección de objetos sin patrón real — nada aparece en Vista Patrón de diapositivas y cualquier ajuste de marca debe rehacerse lámina por lámina. Si en cambio cada lámina se agrega **a partir de uno de los 9 layouts nativos de esta plantilla**, PowerPoint conserva la relación real patrón → layout → lámina: el equipo puede abrir Vista Patrón de diapositivas y editar el logotipo, el pie o los colores una sola vez para que se propague a toda la presentación, exactamente como con cualquier plantilla corporativa de PowerPoint.

**El archivo de la plantilla** (`Patrón de diapositivas Nexos.pptx`) no puede almacenarse dentro de este Design System: el formato de archivos del sistema (ver `assets/`) acepta imágenes, video, PDF, fuentes y texto, pero no `.pptx`. El archivo fue entregado directamente en la conversación y debe mantenerse disponible por el equipo (en una carpeta compartida de Nexos) para adjuntarlo cada vez que se pida generar una presentación `.pptx` real con este Design System.

**Versión vigente del archivo:** la plantilla incorpora ahora la fotografía fija de portada descrita en la sección 5ter (antes solo tenía el layout Cierre con fotografía fija). Cada vez que se modifica el archivo de la plantilla en una conversación, debe entregarse de nuevo al equipo y reemplazar la copia que se usa como base para generar presentaciones — este documento describe siempre la versión más reciente conocida, pero quien genera un `.pptx` debe usar el archivo real más actualizado, no una copia antigua.

**Ubicación confirmada del archivo:** el equipo aloja la versión vigente en SharePoint, en `Info Nexos/MATERIAL DE DISEÑO/Plantillas/Patrón de diapositivas/Patrón de diapositivas Nexos.pptx` (cuenta `admin@nexooos.onmicrosoft.com`) — se verificó por ruta exacta (no solo por el enlace de compartir) que el archivo existe ahí. **Importante:** esto es solo una referencia de dónde vive la versión oficial, no una fuente desde la que generar presentaciones automáticamente. El conector de Microsoft 365 disponible en esta sesión (`mcp__Microsoft_365__read_resource`) solo puede leer el **texto extraído** de un `.pptx` alojado en SharePoint (lo convierte a PDF internamente), no sus bytes binarios reales — por lo tanto no entrega la estructura real de Slide Master/layouts/placeholders que `python-pptx` necesita para construir una lámina nueva. Mientras no exista una forma de descargar el archivo real desde esa ubicación, sigue siendo necesario que el equipo **adjunte el `.pptx` directamente en la conversación** cada vez que se vaya a generar una presentación con este Design System.

## 2. El lienzo y las fuentes

Mismo formato que el resto del sistema: **33,867 × 19,05 cm** (12192000 × 6858000 EMU), 16:9 horizontal. El tema de PowerPoint define `Aptos Display` como fuente principal (`+mj-lt`) y hereda `Aptos` para el cuerpo — coherente con la sección 4 del README.

## 3. Los 10 layouts nativos

Nombres exactos tal como están en el archivo (usar el nombre literal al generar: `prs.slide_layouts`, buscando por `layout.name`):

| # | Nombre del layout | Fondo | Placeholders / elementos fijos | Equivalente en este Design System |
|---|---|---|---|---|
| 1 | **Portada Nexos** | Azul Nexos sólido (`#1766FF`), con fotografía fija de portada en duotono azul a lámina completa (ver sección 5ter) | Fotografía fija a lámina completa (no es un placeholder) · placeholder de **título** (texto libre) · cuadro de texto con el tagline en lista vertical · placeholder de **cuerpo** para fecha/proyecto · logotipo blanco — los cuatro últimos siempre por encima de la fotografía | Componente **Portada** |
| 2 | **Fondo blanco** | Blanco | Logotipo versión original · placeholder de **título** · numeración de lámina (campo automático) · tagline fijo | Fondo de lámina — variante Blanco |
| 3 | **Fondo gris** | Gris claro (blanco con `lumMod 95%`) | Igual estructura que Fondo blanco | Fondo de lámina — variante Gris claro |
| 4 | **Fondo azul** | Azul Nexos sólido | Igual estructura, logotipo y texto en blanco | Fondo de lámina — variante Azul Nexos |
| 5 | **Fondo azul oscuro** | Azul oscuro sólido | Igual estructura, logotipo y texto en blanco | Fondo de lámina — variante Azul oscuro |
| 6 | **Fondo negro** | Grafito (tono oscuro del tema) | Igual estructura, logotipo blanco, numeración en azul Nexos | Fondo de lámina — variante Negro |
| 7 | **Grilla 6 columnas** | Guía de alineación de 6 columnas (líneas finas grises) a lámina completa | Sin placeholders de contenido; es una lámina de trabajo | Nuevo — ver sección 5 |
| 8 | **Grilla 8 columnas** | Guía de alineación de 8 columnas | Sin placeholders de contenido | Nuevo — ver sección 5 |
| 9 | **Grilla 10 columnas** | Guía de alineación de 10 columnas | Sin placeholders de contenido | Nuevo — ver sección 5 |
| 10 | **Cierre** | Azul Nexos sólido, con fotografía en duotono azul a lámina completa | Frase de cierre fija (texto de marca, no placeholder) · fotografía estática a lámina completa (no es un placeholder) · isotipo blanco arriba a la izquierda · fila de 7 datos de contacto (teléfono, móvil, correo, LinkedIn, YouTube, sitio web, dirección) con icono oficial + texto, 4 de ellos con hipervínculo real | Componente **Cierre de presentación** |

Los layouts 2 a 6 (todas las variantes de fondo de contenido) comparten exactamente la misma estructura y posición de logotipo, título y pie — solo cambia el color de fondo y el color de los elementos fijos para mantener contraste, igual que describe el componente **Fondo de lámina** de este sistema.

## 4. Elementos fijos del patrón — medidas reales del archivo

Estas son las medidas **tal como están en el archivo de plantilla**, extraídas de su XML. Se documentan aquí de forma independiente a los tokens del resto del sistema porque, en algunos casos, difieren de los valores ya establecidos en `tokens.json`/README — ver sección 6 ("Diferencias a resolver").

- **Logotipo en layouts de fondo (2–6):** ancho 2,015 cm, alto 0,668 cm · margen izquierdo 1,269 cm · margen superior 0,506 cm.
- **Logotipo en Portada:** ancho 5,988 cm, alto 3,368 cm · posición 0,705 cm desde la izquierda, 0,646 cm desde arriba.
- **Numeración de lámina (campo automático):** caja de 1,607 × 0,788 cm, comienza a 0,666 cm del margen izquierdo y ≈0,995 cm del borde inferior · **Aptos Mono 9 pt** · azul Nexos sobre fondos blanco/gris/negro, tono claro sobre azul/azul oscuro (idéntico criterio al ya documentado en README sección 2).
- **Tagline "análisis · estrategia · acción" (pie fijo):** caja de 4,699 × 0,477 cm, comienza a 2,088 cm del margen izquierdo · **Aptos SemiBold 8 pt**, gris (`bg1` con `lumMod 75%`).
- **Título de lámina (layouts 2–6):** caja de 19,31 × 1,082 cm, comienza a 1,081 cm del margen izquierdo y 1,387 cm del borde superior · **20 pt, negrita**, grafito sobre fondos claros / blanco sobre fondos oscuros.
- **Título de Portada:** 54 pt, negrita, blanco, en el tercio inferior izquierdo — coincide con Jerarquía 1 del README.
- **Tagline y fecha de Portada:** 16 pt y 12 pt respectivamente — coincide con lo ya documentado.

**La numeración de lámina es un campo nativo de PowerPoint** (`‹Nº›`, tipo `slidenum`), no un número escrito a mano: se actualiza automáticamente si se reordenan, agregan o quitan láminas. Esto es exactamente el comportamiento esperado por el componente **Pie de lámina** de este sistema, ahora con la garantía de que es un campo real y no un texto estático.

## 5. Layouts de grilla (6/8/10 columnas) — nuevo tipo de lámina

La plantilla incluye tres layouts adicionales no documentados previamente en `layouts.md`: **Grilla 6 columnas**, **Grilla 8 columnas** y **Grilla 10 columnas**. No llevan placeholders de contenido ni fondo de marca — son láminas de **guía de alineación**: una cuadrícula de líneas finas grises a lámina completa, usada como referencia visual para componer con una grilla consistente (ver el principio "grilla flexible" de `direccion-de-arte.md`, sección 6).

Uso recomendado: duplicar la lámina de grilla correspondiente como referencia temporal al diagramar una composición compleja (por ejemplo, una lámina de 2 a 4 columnas o una comparación), y eliminarla antes de entregar el archivo final — no es un fondo de contenido y no debe quedar en la presentación entregada. No reemplaza ni compite con los cinco fondos oficiales de la sección 2 del README: estos layouts son una herramienta de trabajo, no una variante de marca.

## 5bis. Layout "Cierre"

La plantilla original entregada tenía 9 layouts y **no incluía un layout nativo de Cierre** (la última lámina se armaba con formas sueltas que imitaban el fondo oficial, perdiendo la relación patrón → layout → lámina). Se agregó un 10º layout, **Cierre**, con el diseño final definido y aprobado por el propio equipo de Nexos sobre un primer borrador — esta sección documenta esa versión final, ya integrada en `Patrón de diapositivas Nexos.pptx`.

**Estructura del layout Cierre:**
- Fondo sólido **azul Nexos** (`#1766FF`), con la fotografía a lámina completa superpuesta en duotono azul (`accent4`, tinte 45%, saturación 400%, 50% de opacidad) — a diferencia de los demás fondos de contenido, el Cierre usa su propio tratamiento fotográfico, no el fondo sólido plano.
- Frase de cierre fija (no editable por lámina): "Somos una consultora cuyo propósito es ser una herramienta efectiva de adaptación al cambio, para que nuestros clientes cumplan sus objetivos y contribuyan de mejor forma a su entorno." — Jerarquía 6 (36 pt, negrita, blanco), en el tercio superior izquierdo. **No es un placeholder de título**: es texto fijo del layout, igual para toda presentación Nexos (la frase de cierre de la marca no cambia de un documento a otro).
- Isotipo blanco **arriba a la izquierda** (no a la derecha, a diferencia del borrador inicial basado en el archivo de referencia) — este es el criterio final del equipo para esta lámina.
- Fila de 7 datos de contacto al pie, cada uno con su icono oficial (Material Symbols, blanco, ~0,86 × 0,86 cm) + texto en Aptos 12 pt blanco: teléfono fijo, teléfono móvil, correo (`mailto:nexos@nexos.cl`), LinkedIn ("Nexos", enlaza a la página de empresa), red social ("@Nexoschile", enlaza al canal de YouTube), sitio web ("nexos.cl", enlaza a nexos.cl) y dirección en dos líneas (enlaza a Google Maps). Los 4 datos con enlace (correo, LinkedIn, YouTube, web, dirección) llevan hipervínculo real de PowerPoint en el texto y/o el icono.

**Fuente de los assets:** los 7 iconos y la fotografía de fondo son los archivos oficiales que entregó el equipo (iconos Material Symbols en blanco, PNG), incorporados tal cual al patrón, sin reprocesarlos.

**Uso:** igual que especifica `layouts.md` sección "Cierre de presentación" — **siempre la última lámina de toda presentación Nexos**. Se agrega con `layout = next(l for l in prs.slide_masters[0].slide_layouts if l.name == "Cierre")` y luego `prs.slides.add_slide(layout)` — no requiere completar ningún placeholder: la frase, la fotografía, el isotipo, los 7 datos de contacto y sus enlaces ya vienen fijos en el layout. Si en algún momento se necesita una fotografía distinta a la oficial para una lámina de cierre puntual, se reemplaza la imagen de esa forma directamente en la lámina generada (no es un placeholder de imagen).

## 5ter. Layout "Portada Nexos" — fotografía fija de portada

Al igual que el layout **Cierre** (sección 5bis), el layout **Portada Nexos** usa una **fotografía fija de marca**, no un placeholder editable lámina por lámina: la portada de toda presentación Nexos debe llevar siempre la misma fotografía oficial de portada, nunca una imagen distinta elegida por quien genera el archivo.

Esta sección documenta la versión final, ajustada y entregada directamente por el equipo de Nexos (Nicolás Mistretta) desde PowerPoint de escritorio sobre un primer borrador — mismo criterio histórico que el layout Cierre (sección 5bis): se documenta aquí la versión final tal como quedó en el archivo, no el borrador inicial.

**Estructura:**
- Fondo sólido **azul Nexos** (`#1766FF`) como respaldo, con la fotografía oficial de portada superpuesta a lámina completa. En la versión final del archivo, el efecto de color azul se logra con la fotografía ya incorporada con su propia transparencia (variable según zona de la imagen, aplicada directamente en el archivo de imagen, no como un efecto `a:duotone` separado en el XML): al mostrarse sobre el fondo azul Nexos sólido, el resultado visual es el mismo que un duotono azul — la fotografía se ve siempre en tonos azul Nexos, nunca con sus colores/grises originales. Esto se confirmó renderizando el archivo final: el color resultante en pantalla corresponde al azul Nexos oficial (`#1766FF`) modulado por la textura de la fotografía.
- La fotografía es la **primera forma del layout** (debajo de todo en el orden z): el logotipo blanco, el título, el tagline ("análisis · estrategia · acción") y la fecha/proyecto se dibujan siempre **encima** de ella.
- No es un placeholder de PowerPoint (no tiene `ph type="pic"`): es una fotografía fija incorporada directamente al layout, igual criterio que la fotografía del Cierre. Si en el futuro se necesita cambiar la fotografía oficial de portada, se reemplaza esta imagen directamente en el archivo de la plantilla (no se deja como una elección libre al generar cada `.pptx`) — y se debe volver a verificar visualmente (renderizar y revisar) que el resultado siga viéndose en azul Nexos, ya que el efecto depende de cómo quede compuesta la imagen final sobre el fondo azul, no de un valor fijo configurable desde este documento.
- Dimensiones: a lámina completa, 33,867 × 19,05 cm (12192000 × 6858000 EMU), igual que el resto de fondos a sangre de este sistema.

**Fuente del asset:** fotografía entregada directamente por el equipo de Nexos en la conversación (plano cenital en blanco y negro de personas trabajando con laptop, cuaderno y documentos sobre una mesa de madera) — coherente con el perfil fotográfico documentado en `perfil-fotografico-nexos.md` (planos cenitales, manos como protagonistas, contexto de trabajo real, tratamiento editorial, nunca stock genérico).

**Uso:** se agrega igual que cualquier otro layout — `layout = next(l for l in prs.slide_masters[0].slide_layouts if l.name == "Portada Nexos")`, `prs.slides.add_slide(layout)` — y no requiere completar ningún placeholder de imagen porque ya no existe: solo se completan el título y, si corresponde, la fecha/proyecto.

## 6. Diferencias a resolver frente a los valores ya documentados

Esta plantilla es una fuente real y autoritativa, pero algunas de sus medidas **no coinciden** con valores ya fijados en este Design System en revisiones anteriores. Se documentan aquí sin modificarlos — por instrucción explícita, esta actualización **conserva** las definiciones y criterios vigentes — para que el equipo decida si deben alinearse en una futura revisión:

| Elemento | Valor vigente en este Design System | Valor en `Patrón de diapositivas Nexos.pptx` |
|---|---|---|
| Logotipo estándar (fondo de lámina) | 2,13 × 1,2 cm · margen 1 / 0,21 cm | 2,015 × 0,668 cm · margen 1,269 / 0,506 cm (= medidas originales de `slides_2.pptx`, previas al último ajuste) |
| Logotipo de Portada | 5,39 × 3,03 cm | 5,988 × 3,368 cm |
| Título de lámina (Jerarquía 3) | 24 pt | 20 pt (definido a nivel de layout en la plantilla) |

El resto de las medidas del patrón (numeración, tagline, título/tagline/fecha de Portada, colores por variante de fondo) coincide con lo ya documentado.

## 7. Cómo generar un `.pptx` real a partir de este patrón

Al generar una presentación PowerPoint con este Design System, el archivo debe construirse **a partir de la plantilla**, no desde cero:

1. Abrir `Patrón de diapositivas Nexos.pptx` con `python-pptx` (`Presentation("Patrón de diapositivas Nexos.pptx")`) como base de la nueva presentación — nunca crear un `Presentation()` vacío y reconstruir el fondo con formas.
2. Elegir el layout por su **nombre exacto** (tabla de la sección 3): `layout = next(l for l in prs.slide_masters[0].slide_layouts if l.name == "Fondo blanco")`.
3. Agregar la lámina con `prs.slides.add_slide(layout)` — esto hereda automáticamente el fondo, el logotipo, el pie fijo y el campo de numeración del layout, sin volver a dibujarlos.
4. Completar **solo** los placeholders de contenido (título, cuerpo) y agregar el contenido propio de la lámina (texto, tablas, gráficos, imágenes) como formas nuevas, respetando la grilla y los márgenes ya fijos del layout.
5. No tocar, mover ni duplicar manualmente el logotipo, la numeración, el tagline ni las fotografías fijas de Portada o Cierre: ya vienen heredadas del layout y se actualizan solas.
6. Guardar y entregar el `.pptx` resultante — al abrirlo en PowerPoint de escritorio, Vista → Patrón de diapositivas mostrará el patrón y los 9 layouts completos y editables, igual que en el archivo de origen.

Este flujo es el que garantiza que el archivo "funcione correctamente al abrirlo en PowerPoint de escritorio y permita utilizar, editar y mantener los diseños desde la vista Patrón de diapositivas", tal como lo requiere este sistema.
