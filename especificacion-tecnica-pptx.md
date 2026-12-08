# Especificación técnica del patrón Nexos — para recrear sin el archivo adjunto

Este documento es una **especificación técnica completa y autocontenida**, extraída directamente del análisis del archivo real `Patrón de diapositivas Nexos.pptx` (Slide Master + 10 Slide Layouts nativos). Su propósito es que, en una conversación futura donde **no** se cuente con el archivo `.pptx` adjunto, sea posible recrear el mismo patrón visual y estructural desde cero — generando código `python-pptx`, HTML/slides, o cualquier otra estructura de diapositivas — con valores exactos en vez de aproximaciones.

Complementa (no reemplaza) `patron-diapositivas.md`, `direccion-de-arte.md`, `layouts.md`, `graficos-nativos.md`, `fuentes-de-imagenes.md` y `perfil-fotografico-nexos.md`. Cuando el `.pptx` real esté disponible, sigue siendo la fuente de verdad por encima de este documento (ver sección 8).

## 1. Lienzo

- **Tamaño de diapositiva:** 12192000 × 6858000 EMU = **33,867 × 19,05 cm** = 16:9 horizontal panorámico.
- Fórmula de conversión EMU → cm: `cm = EMU / 360000`. Para expresar cualquier posición como porcentaje del lienzo (útil en HTML/CSS): `%x = (offset_x_cm / 33.867) * 100`, `%y = (offset_y_cm / 19.05) * 100`.
- No hay notas ni elementos fuera del área 0,0–33,867,19,05 en ningún layout: todo el contenido fijo vive dentro del lienzo.

## 2. Paleta de color — valores HEX reales

Estos son los colores que efectivamente aparecen en el archivo, distinguiendo entre **colores de marca fijos** (escritos como `srgbClr` literal en el XML, iguales en cualquier tema) y **colores de tema** (`schemeClr`, calculados a partir del tema de PowerPoint — ver tabla de mapeo):

### 2.1 Colores de marca (valor fijo, no dependen del tema)

| Token | HEX | Uso |
|---|---|---|
| **Azul Nexos** | `#1766FF` | Fondo de Portada y de "Fondo azul" · numeración de lámina sobre fondos claros · acento primario de gráficos |
| **Azul oscuro** | `#00297A` | Fondo de "Fondo azul oscuro" · acento secundario de gráficos |

### 2.2 Colores de tema (PowerPoint los resuelve desde `theme1.xml`; tema base = "Office")

| Rol del tema | `schemeClr` | Valor base | Uso real en el patrón |
|---|---|---|---|
| Texto oscuro 1 | `dk1` | `#000000` (windowText) | no usado directamente en fondos/textos de marca |
| Fondo claro 1 | `lt1` | `#FFFFFF` (window) | blanco — fondo de "Fondo blanco", texto blanco (`bg1`) sobre fondos oscuros |
| Texto oscuro 2 | `dk2` | `#0E2841` | no usado directamente |
| Fondo claro 2 | `lt2` | `#E8E8E8` | base de "Fondo gris" (con `lumMod 95%`) y de "Fondo negro" (con `lumMod 10%`, resultando en **grafito ≈ `#171717`**, el tono oscuro de marca) |
| accent1–6 | — | `156082`/`E97132`/`196B24`/`0F9ED5`/`A02B93`/`4EA72E` | **no son los colores de marca**: son los accents genéricos del tema "Office" sin personalizar. El azul Nexos real NO es un accent de tema, está escrito como `srgbClr` fijo en cada fondo/forma que lo necesita. Importante al recrear el patrón: no asumir que "accent1" o el "azul" del tema es el azul Nexos — hay que usar el HEX fijo `#1766FF`. |

**Regla práctica para recrear esto sin el archivo:** no declarar el azul Nexos como color de tema — usar siempre el valor `RGBColor(0x17, 0x66, 0xFF)` (python-pptx) o `#1766FF` (CSS) de forma literal, igual que están en el archivo real.

### 2.3 Resumen de fondos de lámina (los "5 fondos oficiales")

| Fondo | Color de fondo | Texto/logo/numeración |
|---|---|---|
| Blanco | `#FFFFFF` | Grafito `#171717` |
| Gris claro | `#E8E8E8` con `lumMod 95%` (blanco grisáceo muy sutil, visualmente ≈ `#F3F4F6`) | Grafito `#171717` |
| Azul Nexos | `#1766FF` | Blanco `#FFFFFF` |
| Azul oscuro | `#00297A` | Blanco `#FFFFFF` |
| Negro (grafito) | `#E8E8E8` con `lumMod 10%` (resultado visual ≈ `#171717`, grafito) | Blanco `#FFFFFF`, numeración en azul Nexos `#1766FF` |

## 3. Tipografía

- **Fuente de encabezados (`+mj-lt`, "major font" del tema):** `Aptos Display`.
- **Fuente de cuerpo (`+mn-lt`, "minor font" del tema):** `Aptos`.
- **Fuente de numeración de lámina:** `Aptos Mono`.
- **Fuente del tagline fijo:** `Aptos SemiBold` (el símbolo separador "·" entre palabras usa la fuente por defecto, no SemiBold).
- Cuando un texto en el archivo no declara `<a:latin>` explícito, hereda la fuente menor (`Aptos`) — esto incluye, por ejemplo, el párrafo grande de la frase de cierre (36 pt, pero en `Aptos`, no en `Aptos Display`, aunque funcione como un titular).

### Escala tipográfica real observada en el patrón

| Elemento | Tamaño | Peso | Fuente |
|---|---|---|---|
| Título de Portada | 54 pt | Negrita | hereda mayor (Aptos Display) — blanco |
| Frase fija de Cierre | 36 pt | Negrita | Aptos (hereda menor) — blanco |
| Título de lámina (Fondo blanco/gris/azul/azul oscuro/negro) | 20 pt | Negrita | hereda mayor (Aptos Display) |
| Tagline de Portada ("análisis/estrategia/acción") | 16 pt | Regular | Aptos — blanco |
| Datos de contacto del Cierre | 12 pt | Regular | Aptos — blanco |
| Fecha/proyecto de Portada | 12 pt | Regular | hereda menor — blanco, alineado a la derecha |
| Numeración de lámina | 9 pt | Regular | Aptos Mono |
| Tagline fijo de fondos de contenido | 8 pt | Regular | Aptos SemiBold |

No hay ningún texto del patrón por debajo de 8 pt ni por encima de 54 pt.

## 4. Los 10 layouts — geometría y color exactos

Todas las posiciones están en **cm**, medidas desde la esquina superior izquierda del lienzo (33,867 × 19,05 cm). `L/T/W/H` = left/top/width/height.

### 4.1 Portada Nexos

- **Fondo:** sólido `#1766FF`.
- **Fotografía fija de portada:** `L=0 T=0 W=33,867 H=19,05` (lámina completa). Es una forma fija (no placeholder), primera en el orden z — queda detrás de logo/título/tagline/fecha. Ver `patron-diapositivas.md` sección 5ter para el tratamiento de color.
- **Logotipo (blanco):** `L=0,705 T=0,646 W=5,988 H=3,368`.
- **Tagline vertical** ("análisis" / "estrategia" / "acción", una palabra por línea): `L=1,433 T=15,374 W=5,387 H=2,394` · 16 pt, Aptos, blanco, alineado abajo (`anchor="b"`).
- **Placeholder de título:** `L=1,433 T=10,614 W=21,956 H=3,682` · lista de estilo: 54 pt negrita, blanco.
- **Placeholder de fecha/proyecto:** `L=28,528 T=16,818 W=4,053 H=1,155` · 12 pt, blanco, alineado a la derecha, anclado al centro vertical.

### 4.2 Fondo blanco / Fondo gris / Fondo azul / Fondo azul oscuro / Fondo negro

Los cinco comparten exactamente la misma geometría; solo cambian el color de fondo y el color de los elementos fijos (ver tabla 2.3).

- **Logotipo:** `L=1,269 T=0,506 W=2,015 H=0,668`.
- **Placeholder de título:** `L=1,081 T=1,387 W=19,298 H=1,082` · 20 pt negrita.
- **Numeración de lámina (campo automático `slidenum`):** `L=0,666 T=18,055 W=1,607 H=0,788` · 9 pt Aptos Mono, alineado a la derecha, anclado al centro vertical. Texto de campo real (`‹Nº›`), no un número escrito a mano.
- **Tagline fijo horizontal** ("análisis  ·  estrategia  ·  acción", una sola línea con el punto medio "·" como separador): `L=2,088 T=18,198 W=4,699 H=0,477` · 8 pt Aptos SemiBold.

### 4.3 Grilla 6 / 8 / 10 columnas

- **Imagen de guía de alineación** (PNG a lámina completa, líneas finas grises que marcan 6, 8 o 10 columnas): `L=0 T=0 W=33,867 H=19,05`. Es una imagen (asset `guia-grilla-6/8/10-columnas.png`), no vectores de PowerPoint dibujados en vivo.
- Llevan además, duplicados dos veces por una inconsistencia menor del archivo (no afecta el resultado visual, ambos ocupan el mismo lugar): una numeración de lámina (`L=15,917 T=18,1 W=2,032 H=0,788`) y un texto fijo "nexos.cl" (`L=28,379 T=18,126 W=4,183 H=0,598`, 8 pt Aptos Mono, blanco).
- Sin placeholders de contenido — son láminas de trabajo, se eliminan antes de entregar el archivo final (ver `patron-diapositivas.md` sección 5).

### 4.4 Cierre

- **Fondo:** sólido `#1766FF`, con fotografía fija a lámina completa en tratamiento azul Nexos superpuesta encima: `L=0 T=0 W=33,867 H=19,05` (primera en el orden z).
- **Isotipo blanco** (arriba a la izquierda): `L=0,626 T=0 W=4,652 H=2,617`.
- **Frase de cierre fija** (36 pt negrita, blanco, Aptos): `L=1,216 T=2,921 W=17,234 H=12,568` — texto literal: *"Somos una consultora cuyo propósito es ser una herramienta efectiva de adaptación al cambio, para que nuestros clientes cumplan sus objetivos y contribuyan de mejor forma a su entorno."*
- **7 datos de contacto** (12 pt, Aptos, blanco, cada uno con su ícono blanco de 0,864 × 0,864 cm inmediatamente a la izquierda del texto, en una fila a ≈16,7 cm del borde superior):

| Dato | Texto | Posición aprox. (L,T,W,H) cm | Ícono (L,T) |
|---|---|---|---|
| Teléfono fijo | +56 2 2439 8600 | 1,984 / 16,698 / 4,014 / 0,952 | 1,059 / 16,751 |
| Teléfono móvil | +56 9 8827 7993 | 6,619 / 16,698 / 3,787 / 0,952 | 5,862 / 16,751 |
| Correo (enlace `mailto:`) | nexos@nexos.cl | 11,757 / 16,698 / 3,765 / 0,952 | 10,945 / 16,729 |
| LinkedIn (enlace externo) | Nexos | 16,58 / 16,663 / 2,193 / 0,952 | 15,729 / 16,751 |
| YouTube (enlace externo) | @Nexoschile | 19,738 / 16,698 / 3,737 / 0,952 | 18,88 / 16,751 |
| Sitio web (enlace externo) | nexos.cl | 24,002 / 16,698 / 2,193 / 0,952 | 23,115 / 16,751 |
| Dirección (enlace Google Maps, 2 líneas) | Antonio de Pastrana 3045, Vitacura, Santiago de Chile. | 27,339 / 16,532 / 6,112 / 1,282 | 26,544 / 16,751 |

Siempre la última lámina de toda presentación Nexos, sin placeholders que completar.

## 5. Componentes y reglas que no se ven en la geometría del layout pero son obligatorias

Estas reglas viven en otros documentos del Design System; se resumen aquí para que esta especificación sea autocontenida, pero el detalle completo está en el archivo citado:

- **Gráficos de datos:** siempre un objeto de gráfico nativo de PowerPoint (`shapes.add_chart` en python-pptx, nunca formas sueltas simulando barras/líneas). Paleta de serie categórica en orden: `#1766FF` → `#00297A` → `#C9DEFF` → `#BFBFBF` → `#171717`. Semántico: positivo `#00D682` / atención `#F7CB56` / negativo `#F25755`. Fuente Aptos en ejes/etiquetas, mínimo 12 pt. Ver `graficos-nativos.md`.
- **Fuentes de imágenes, en orden de prioridad:** banco institucional de Nexos (SharePoint) → imágenes del proyecto/cliente → bancos libres (Unsplash confirmado operativo; Pexels sin acceso) → generación por IA solo si no hay nada mejor. Toda imagen debe quedar embebida como bytes reales en el `.pptx` (`add_picture`), nunca como URL ni placeholder. Ver `fuentes-de-imagenes.md`.
- **Perfil fotográfico:** planos cenitales o en ángulo, manos y gestos como protagonistas, contexto de oficina/trabajo real, luz natural suave, profundidad de campo con fondo desenfocado, paleta neutra con acento azul, alta formalidad + naturalidad (nunca posado tipo stock). Al elegir entre varias fotos candidatas para una fuente externa, priorizar coherencia estética con este perfil, no solo pertinencia temática. Ver `perfil-fotografico-nexos.md`.
- **Nunca** usar sombras, degradados decorativos, efectos 3D, ni el estilo por defecto de PowerPoint/Office sin reemplazar en ningún elemento del sistema.
- **Nunca** simular una fotografía con una forma de relleno sólido o un ícono de "imagen no disponible" — si no hay imagen pertinente de ninguna fuente, resolver la lámina sin imagen y decirlo explícitamente.

## 6. Cómo recrear esto en python-pptx cuando el archivo SÍ está disponible

```python
from pptx import Presentation
from pptx.util import Cm, Pt
from pptx.dml.color import RGBColor

prs = Presentation("Patrón de diapositivas Nexos.pptx")  # nunca Presentation() vacío
master = prs.slide_masters[0]
layout = next(l for l in master.slide_layouts if l.name == "Fondo blanco")  # nombre EXACTO
slide = prs.slides.add_slide(layout)  # hereda fondo, logo, pie, numeración automáticamente
slide.shapes.title.text_frame.text = "Título de la lámina"
# agregar solo el contenido propio de la lámina a partir de aquí
```

## 7. Cómo recrear esto SIN el archivo (HTML u otra estructura), a partir de esta especificación

Cuando no haya `.pptx` disponible, construir el lienzo como un rectángulo de proporción 33,867:19,05 (≈1,7778:1, igual que 16:9) y posicionar cada elemento fijo con las coordenadas en cm de la sección 4, convertidas a porcentaje del lienzo con las fórmulas de la sección 1 (o a la unidad que use el formato de destino, manteniendo la misma proporción). Aplicar los colores de la sección 2 de forma literal (HEX), nunca inventando una paleta ni usando los "accents" genéricos de un tema por defecto. Aplicar la escala tipográfica de la sección 3 tal cual — no inventar tamaños intermedios.

Esto permite recrear el patrón razonablemente fiel en una presentación de Google Slides, un artifact HTML, un PDF generado a mano, etc. — con la salvedad de que **ningún formato fuera de PowerPoint nativo reproduce el Slide Master real** (placeholders editables, herencia patrón→layout→lámina, campo de numeración automático): esas propiedades solo existen cuando se parte del `.pptx` real.

## 8. Vigencia de este documento

Esta especificación se extrajo del archivo real el 25 de noviembre de 2026 (versión con la fotografía fija de Portada ya incorporada — ver `patron-diapositivas.md` secciones 5bis y 5ter). Si el equipo vuelve a modificar el archivo de la plantilla (por ejemplo, ajustando otra vez algo en PowerPoint de escritorio), **esta especificación puede quedar desactualizada** en los valores exactos — cuando el `.pptx` real esté disponible en una conversación, siempre es la fuente de verdad por encima de este documento, y conviene volver a extraer y actualizar esta especificación a partir de él.
