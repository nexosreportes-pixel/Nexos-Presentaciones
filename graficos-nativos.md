# Gráficos nativos de PowerPoint — regla técnica obligatoria

Esta regla es **obligatoria y permanente** para toda presentación `.pptx` que se genere con este Design System a partir de ahora. Reemplaza cualquier práctica anterior de construir gráficos "a mano".

## 1. El problema que esta regla corrige

Hasta ahora, cuando una lámina requería un gráfico de datos (barras, columnas, líneas, circular, etc.), se construía combinando formas sueltas: rectángulos para las barras, líneas para los ejes, cuadros de texto para las etiquetas. Esto permite controlar visualmente cada pieza, **pero el resultado no es un gráfico de PowerPoint**: no tiene datos asociados, no se puede abrir con "Editar datos", no aparece como objeto de gráfico en las herramientas de PowerPoint, y cualquier cambio de cifras obliga a rehacer las formas a mano.

**Esa práctica queda prohibida** para cualquier lámina que represente datos (barras, columnas, líneas, áreas, circular, anillos, dispersión u otro tipo de gráfico compatible con PowerPoint). La editabilidad individual de líneas y rectángulos no reemplaza ni equivale a un gráfico nativo — no importa cuán prolijo se vea el resultado.

## 2. Regla obligatoria

Todo gráfico de datos debe crearse como **un verdadero objeto de gráfico de PowerPoint** (`c:chart`, OOXML `chartml`), insertado con la herramienta de gráficos nativa — nunca simulado con formas, texto, imágenes o SVG.

Un gráfico nativo cumple, al abrir el `.pptx` resultante en PowerPoint de escritorio:

- Se selecciona como un objeto de **Gráfico**, con la cinta "Herramientas de gráficos" (Diseño/Formato) disponible.
- Tiene la opción **"Editar datos"**, que abre una hoja de cálculo de Excel embebida (`xlsx` real dentro del paquete `.pptx`, no una imagen de tabla).
- Cambiar un valor en esa hoja de cálculo **actualiza el gráfico automáticamente**.
- Se puede cambiar el tipo de gráfico, colores, ejes, leyenda y etiquetas desde las herramientas nativas de PowerPoint, sin romper el vínculo con los datos.

## 3. Cómo se implementa (python-pptx)

Este sistema genera `.pptx` con `python-pptx`, que sí soporta gráficos nativos reales — **esta es la única forma válida de insertar un gráfico de datos** en una presentación de este Design System:

```python
from pptx.chart.data import CategoryChartData
from pptx.enum.chart import XL_CHART_TYPE, XL_LEGEND_POSITION, XL_LABEL_POSITION
from pptx.util import Cm, Pt
from pptx.dml.color import RGBColor

chart_data = CategoryChartData()
chart_data.categories = ['2022', '2023', '2024', '2025']
chart_data.add_series('Proyectos activos', (38, 45, 52, 60))

graphic_frame = slide.shapes.add_chart(
    XL_CHART_TYPE.COLUMN_CLUSTERED,
    Cm(2.0), Cm(5.5), Cm(18.0), Cm(10.0),
    chart_data,
)
chart = graphic_frame.chart
```

`add_chart` crea el objeto `GraphicFrame` con el `chart` embebido **y** la hoja de cálculo Excel asociada dentro del paquete `.pptx` (`ppt/embeddings/Microsoft_Excel_Worksheet*.xlsx`) — esto es lo que PowerPoint abre con "Editar datos". No existe una ruta alternativa dentro de `python-pptx` que produzca el mismo resultado con formas o imágenes: **si una lámina necesita un gráfico de datos, el único método válido es `shapes.add_chart(...)`.**

Tipos de gráfico disponibles (`XL_CHART_TYPE`) y su equivalencia con los tipos mencionados en este Design System:

| Tipo solicitado | `XL_CHART_TYPE` |
|---|---|
| Barras (horizontales) | `BAR_CLUSTERED` / `BAR_STACKED` |
| Columnas (verticales) | `COLUMN_CLUSTERED` / `COLUMN_STACKED` |
| Líneas | `LINE` / `LINE_MARKERS` |
| Áreas | `AREA` / `AREA_STACKED` |
| Circular (pie) | `PIE` |
| Anillos (donut) | `DOUGHNUT` |
| Dispersión (scatter) | `XY_SCATTER` (usar `XyChartData`, no `CategoryChartData`) |

## 4. Aplicación del Design System al gráfico

Un gráfico nativo no viene con la identidad de Nexos por defecto — PowerPoint lo crea con su estilo genérico. Siempre, después de `add_chart`, se debe aplicar lo siguiente antes de dar por terminada la lámina:

**Paleta de color** — usar únicamente los tokens de `tokens.json`, nunca los colores por defecto de PowerPoint:

- Serie categórica (varias series sin significado positivo/negativo): asignar en este orden `azul-nexos` (`#1766FF`) → `azul-oscuro` (`#00297A`) → `azul-claro` (`#C9DEFF`) → `gris-oscuro` (`#BFBFBF`) → `grafito` (`#171717`). No introducir colores fuera de la paleta oficial aunque haya más de 5 series — repetir con variación de opacidad antes que inventar un color nuevo.
- Dato semántico (resultado favorable/neutro/desfavorable, cumplimiento de metas): `positivo` (`#00D682`) / `atencion` (`#F7CB56`) / `negativo` (`#F25755`) — reservados exclusivamente para este uso, nunca decorativos ni como serie categórica genérica.

```python
for i, point_color in enumerate([RGBColor(0x17,0x66,0xFF), RGBColor(0x00,0x29,0x7A)]):
    series = chart.series[i]
    series.format.fill.solid()
    series.format.fill.fore_color.rgb = point_color
```

**Tipografía** — todo texto del gráfico (categorías, valores, leyenda, título) en `Aptos` (cuerpo) para etiquetas y ejes; si el gráfico lleva un título propio dentro del `chart` (poco frecuente: normalmente el título de la lámina ya cumple ese rol y el gráfico se inserta `chart.has_title = False`), usar `Aptos Display` siguiendo Jerarquía 4 (`subtitulo-20`). Etiquetas de datos y ejes en tamaño equivalente a `cuerpo-14` o `cuerpo-12` (nunca por debajo de 12 pt, mismo piso que el resto del sistema).

```python
chart.font.name = "Aptos"
chart.font.size = Pt(12)
```

**Fondos, ejes y leyenda:**

- El gráfico se inserta sobre uno de los cinco fondos oficiales de lámina (sección 2 del README) — el `GraphicFrame` no lleva fondo propio (`chart.plots[0].has_data_labels`, área de trazado sin relleno) para que el fondo de la lámina se vea a través.
- Ejes: línea fina en `gris-oscuro`, sin grosor decorativo; ocultar el eje que no aporte lectura cuando las etiquetas de datos ya muestran el valor (`chart.has_axis = False` según corresponda).
- Leyenda: `XL_LEGEND_POSITION.BOTTOM` o lateral, simple, sin marco ni sombra — igual criterio que el resto del sistema (sección 9 del README: sin sombras en ningún elemento).
- Etiquetas de datos: activarlas cuando el gráfico tenga pocos puntos y la lectura directa sea más clara que depender solo de los ejes (`plot.has_data_labels = True`, `data_labels.font...`).

**Prohibido en gráficos nativos** (igual que en el resto del sistema): efectos 3D, sombras, degradados decorativos, bordes gruesos de colores fuera de paleta, el estilo y la paleta por defecto de PowerPoint/Office sin reemplazar.

## 5. Validación obligatoria antes de entregar

No alcanza con que el gráfico se vea correcto. Antes de entregar cualquier `.pptx` con gráficos, verificar programáticamente que cada uno es un objeto de gráfico real con datos editables — no una aproximación visual:

```python
from pptx import Presentation

prs = Presentation("presentacion.pptx")
for i, slide in enumerate(prs.slides, 1):
    for shape in slide.shapes:
        if shape.has_chart:
            chart = shape.chart
            assert chart.chart_type is not None
            # el part del chart debe tener una hoja de calculo embebida
            wb_part = chart.part.chart_workbook.xlsx_part
            assert wb_part is not None, f"Lamina {i}: el grafico no tiene hoja de calculo asociada"
            print(f"Lamina {i}: OK — {chart.chart_type}, series: {len(chart.series)}")
```

Si este chequeo falla, o si el método usado para construir la lámina no pasó por `shapes.add_chart(...)`, **no se debe presentar el resultado como si cumpliera este requerimiento** — hay que decirlo explícitamente ("este gráfico se construyó con formas, no es un objeto de gráfico nativo de PowerPoint") en vez de entregarlo como si fuera editable desde PowerPoint.

## 6. Cuándo esta regla no aplica

- Infografías e iconografía de posicionamiento (círculos, óvalos con cifras, esquemas de relacionamiento — ver `layouts.md`, "Infografía / esquema de posicionamiento") no son gráficos de datos en el sentido de esta regla: siguen construyéndose con formas, porque no representan series de datos editables en una hoja de cálculo.
- Cifras destacadas sueltas en tarjetas (componente **Métrica destacada**) tampoco son un gráfico — son texto.
- Esta regla aplica específicamente a representaciones de **series de datos** (barras, columnas, líneas, áreas, circular, anillos, dispersión y combinaciones de estos tipos).
