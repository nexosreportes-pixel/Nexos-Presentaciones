# Biblioteca de layouts

Estructuras reutilizables para Claude Slides, sistematizadas desde el archivo de referencia Nexos 2026-2027. Todas usan el lienzo 16:9 (33,867 × 19,05 cm), el margen lateral `space-12` y las jerarquías tipográficas y colores oficiales del sistema. Para cada layout: estructura, jerarquía de contenidos y criterio de uso.

**Toda lámina de contenido parte de uno de los cinco fondos oficiales** (ver README, sección 2, y el componente *Fondo de lámina*): el logotipo arriba a la izquierda y el pie fijo (numeración + "análisis · estrategia · acción") abajo a la izquierda se ubican siempre en la misma posición, proporción y distancia al borde, cambiando solo de color según el fondo elegido. Los layouts descritos a continuación se diseñan **dentro** de esa base, nunca encima ni en lugar de ella. Portada, Portadilla y Cierre son la excepción: llevan su propia composición a lámina completa (ver sus layouts específicos).

Todos los tamaños de texto de esta página están medidos directamente en `slides_2.pptx`, no estimados.

## Portada
**Estructura:** fondo a lámina completa con fotografía + velo azul Nexos por encima; isotipo en versión blanca arriba a la izquierda, a tamaño portada (5,39 × 3,03 cm, bastante más grande que el logotipo estándar); título Jerarquía 1 (54 pt, negrita, blanco) en el tercio inferior izquierdo; bajo el título, lista vertical sin viñetas con las palabras clave en Aptos 16 pt, una por línea (p. ej. "análisis" / "estrategia" / "acción"); fecha o nombre de proyecto en Aptos 12 pt en la esquina inferior derecha.
**Jerarquía:** Título (J1) > lista de palabras clave > fecha/metadato.
**Uso:** única lámina de apertura de toda presentación.

## Portadilla / apertura de sección
**Estructura:** fondo azul Nexos sólido a lámina completa; "Capítulo 0X" en Jerarquía 3 (24 pt, negrita) arriba a la izquierda; título de sección en Jerarquía 2 (44 pt, negrita, blanco) centrado verticalmente en el tercio inferior.
**Jerarquía:** Número de capítulo > título de sección.
**Uso:** transición entre bloques temáticos mayores de la presentación.

## Índice o agenda
**Estructura:** título de lámina (J3, 24 pt) arriba; lista vertical de ítems numerados "01…09" en Aptos 14 pt negrita azul Nexos (`indice-numero`) a la izquierda, nombre de cada sección en Aptos 14 pt negrita grafito al centro, número de página en Aptos 14 pt regular a la derecha, separados por líneas finas en gris oscuro; fotografía vertical a la derecha ocupando aprox. un tercio del ancho.
**Jerarquía:** Número > nombre de sección > página.
**Uso:** lámina 2–3 de la presentación, resume el contenido a seguir.

## Resumen ejecutivo / mensajes clave
**Estructura:** título de lámina arriba; frase destacada (Jerarquía 6, 36 pt, negrita) ocupando el lado izquierdo como mensaje principal; a la derecha, lista de 3–5 puntos clave con subtítulo corto (Jerarquía 4, 20 pt, azul Nexos) + cuerpo corto (Jerarquía 5, 14 pt), cada uno acompañado de un icono pequeño en círculo.
**Jerarquía:** Frase destacada > subtítulo de punto clave > cuerpo de apoyo.
**Uso:** condensar hallazgos o mensajes centrales antes de profundizar (p. ej. "¿Quiénes somos?").

## Lámina centrada en texto
**Estructura:** título de lámina arriba; bloque de texto único o en dos columnas ocupando el ancho principal; subtítulos (J4) opcionales para segmentar párrafos; sin imagen protagónica.
**Jerarquía:** Título de lámina > subtítulos de bloque > cuerpo (J5).
**Uso:** desarrollar un argumento, contexto o antecedente que no requiere apoyo visual.

## Lámina centrada en imagen
**Estructura:** título de lámina arriba; fotografía a media o plena lámina (encuadre horizontal, sin distorsión); texto breve superpuesto solo si el contraste lo permite, o en una franja lateral de ancho fijo.
**Jerarquía:** Título de lámina > imagen > texto de apoyo (si existe).
**Uso:** reforzar un mensaje con evidencia visual (reuniones, equipo, contexto sectorial).

## Composición de 2 a 4 columnas
**Estructura:** título de lámina arriba; franja horizontal con 2, 3 o 4 columnas de igual ancho separadas por `space-6`, cada una en una tarjeta `radius-md` con borde fino; icono en círculo arriba a la derecha de la tarjeta + subtítulo (J4, 20 pt, azul Nexos) + cuerpo (J5, 16 pt); fila de imágenes a ancho completo al pie, una por columna.
**Jerarquía:** Título de lámina > subtítulo de columna > cuerpo.
**Uso:** comparar servicios, pilares, equipos o categorías paralelas (ver "¿Qué hacemos?").

## Gráficos y visualización de datos
**Estructura:** título de lámina y subtítulo del gráfico (J4) a la izquierda o arriba; gráfico (barras, líneas o donut) ocupando el área principal con paleta oficial; bloque de texto de apoyo (J5) junto al gráfico explicando el hallazgo; nota/fuente (J7) al pie.
**Jerarquía:** Título > subtítulo de gráfico > datos > texto de apoyo > fuente.
**Uso:** presentar cifras, tendencias o resultados cuantitativos.

## Tablas comparativas
**Estructura:** título de lámina arriba; tabla a ancho completo, encabezado en azul Nexos o grafito con texto blanco, filas alternadas blanco/gris claro, última columna opcional para enlace o estado (chip de color semántico).
**Jerarquía:** Encabezado de columna > celdas de dato.
**Uso:** comparar perfiles, ejecutivos, medios, opciones o criterios.

## Calendario / línea de tiempo
**Estructura:** título de lámina arriba; grilla de 5–7 columnas (días/semanas) con encabezado en azul claro; celdas en `radius-md` con número de día/semana y contenido breve; hitos o notas destacadas en tarjetas azul Nexos al pie.
**Jerarquía:** Encabezado de columna > número de día/semana > contenido de celda.
**Uso:** calendarios editoriales, cronogramas, planes de trabajo tipo Gantt.

## Diagrama de proceso (pasos numerados)
**Estructura:** título de lámina arriba; franja de 3–4 tarjetas `radius-lg` en fila, cada una con numeración grande (01, 02… 40 pt) en Aptos Display Light azul Nexos, subtítulo (J4) y cuerpo (J5); barra de título de proceso en píldora azul Nexos puede cruzar bajo la fila de tarjetas.
**Jerarquía:** Número de paso > subtítulo > cuerpo.
**Uso:** etapas de un proceso, plan de comunicaciones, modelo de trabajo, posicionamiento.

## Infografía / esquema de posicionamiento
**Estructura:** título de lámina arriba; composición libre con formas geométricas (círculos, óvalos) en azul Nexos/azul claro conteniendo cifras o conceptos; líneas conectoras finas; texto de apoyo distribuido alrededor en bloques cortos.
**Jerarquía:** Concepto/cifra central > texto de apoyo periférico.
**Uso:** mapas de relacionamiento, diagnósticos generales, esquemas de voceros o audiencias.

## Conclusiones y recomendaciones
**Estructura:** similar a resumen ejecutivo pero orientada a cierre de bloque: frase destacada o lista numerada de recomendaciones, con énfasis en verbos de acción.
**Jerarquía:** Frase destacada / numeración > cuerpo de recomendación.
**Uso:** cerrar una sección con próximos pasos o hallazgos accionables.

## Cierre de presentación
**Estructura:** fondo a lámina completa en azul Nexos (fotografía con velo o sólido); frase destacada (Jerarquía 6, 36 pt, negrita, blanco) alineada a la izquierda, ocupando hasta 6 líneas; pie con datos de contacto (teléfono, correo, dirección, redes) en Aptos 12 pt blanco distribuidos en una fila, cada uno con su icono pequeño; isotipo blanco arriba a la derecha, a tamaño cierre (4,65 × 2,62 cm).
**Jerarquía:** Frase de cierre > datos de contacto.
**Uso:** última lámina de toda presentación.
**Disponible como layout nativo de PowerPoint** ("Cierre", 10º layout del patrón de diapositivas) — ver `patron-diapositivas.md`, sección 5bis.

## Grilla de columnas (guía de alineación)
**Estructura:** cuadrícula de líneas finas grises a lámina completa, en variantes de 6, 8 o 10 columnas — sin logotipo, pie ni ningún elemento de marca. Proviene de los layouts nativos "Grilla 6/8/10 columnas" del patrón de diapositivas PowerPoint (ver `patron-diapositivas.md`); las tres guías están disponibles como imágenes en el grupo de assets **Guías de grilla**.
**Jerarquía:** no aplica — es una herramienta de trabajo, no una lámina de contenido.
**Uso:** referencia temporal para alinear una composición compleja (comparaciones, 2 a 4 columnas, grillas de tarjetas) antes de diagramarla sobre uno de los cinco fondos oficiales. Se elimina siempre antes de entregar el archivo final — nunca queda como lámina de la presentación.
