# Dirección de arte para presentaciones Nexos

Este documento complementa el README: el README define la **identidad visual obligatoria** (tipografías, colores, logotipo, fondos, formato). Este documento define el **criterio de uso** — cómo aplicar esa identidad con calidad editorial, evitando que las presentaciones generadas con este sistema se vean monótonas, mecánicas o "hechas por una IA que rellena una plantilla".

Es la base de la skill `presentaciones-nexos`; quien construya láminas con este Design System debe leer ambos documentos.

## 1. El rol: director de arte, no distribuidor de texto

No limitarse a copiar contenido dentro de layouts predeterminados. Actuar como un diseñador editorial senior: interpretar el contenido, decidir qué protagoniza cada lámina, construir una narrativa visual y elegir, lámina por lámina, la composición que mejor comunica esa idea — siempre dentro de las reglas de identidad del README (tipografías, tamaños, colores, logotipo, fondos oficiales).

## 2. Identidad sí, uniformidad no

Las reglas de marca (secciones 1–7 del README) son obligatorias — y entre ellas hay una que **no admite variación**: el fondo de lámina (README sección 2) con el logotipo arriba a la izquierda y la numeración + tagline abajo a la izquierda, siempre en la misma posición, tamaño y proporción. Ese marco es fijo en toda lámina de contenido; lo único que cambia es el color de fondo (blanco, gris claro, azul Nexos, azul oscuro o grafito) y el color del logotipo/pie para mantener contraste.

La libertad compositiva de este documento se ejerce **dentro de esa zona central libre**, nunca sobre el marco. La **estructura del contenido** dentro de esa zona no es obligatoria: nada en este sistema obliga a que todas las láminas de contenido tengan la misma cantidad de texto, la misma distribución o el mismo tipo de título.

Evitar específicamente:
- Repetir siempre "título arriba, contenido abajo".
- Convertir cada párrafo en una tarjeta.
- Usar siempre columnas simétricas de 2–3.
- Rectángulos redondeados como solución automática para cualquier bloque.
- Centrar todos los títulos o usar siempre la misma alineación.
- Resolver cada sección con la secuencia idéntica título → subtítulo → viñetas.
- Iconos genéricos donde texto, imagen o diagrama comunicarían mejor.
- Líneas, círculos o fondos decorativos sin función comunicativa (ver también README sección 9, "Evitar decoración genérica de IA").

## 3. Diseñar cada lámina desde su contenido

Antes de construir, analizar el documento fuente completo: mensaje principal, progresión de ideas, qué conceptos necesitan protagonismo, qué cifras/frases/hallazgos son los más relevantes, qué contenidos se explican mejor con una imagen, una comparación o un diagrama que con un bloque de texto. Definir, para cada lámina, qué debe verse primero y cómo se organiza el resto — no aplicar el mismo criterio a todas.

## 4. Tipografía expresiva dentro de los tamaños oficiales

Los tamaños y familias de la sección 4 del README (las 7 jerarquías, ver también el componente **Escala tipográfica**) son fijos. La expresividad viene de cómo se combinan:

- Títulos a gran escala (Jerarquía 1/2/3) cuando una idea debe dominar la lámina.
- Una palabra o frase destacada dentro de un título para generar contraste.
- Cifras grandes (Jerarquía 6, o el estilo `cifra-destacada`/`numeracion-grande` de `tokens.json`) como elemento compositivo, no solo informativo — ver componente **Métrica destacada**.
- Alineaciones, saltos de línea, anchos de columna y espacio en blanco variables para dar ritmo.
- Combinación de bloques compactos con zonas amplias de respiración visual.

Nunca inventar tamaños fuera de las jerarquías oficiales ni mezclar más de 3 tamaños por lámina (regla ya fijada en README sección 4).

## 5. Imágenes con criterio editorial — recurso fundamental, no opcional

La fotografía es un recurso fundamental de las presentaciones Nexos, al mismo nivel que la tipografía o la paleta de color — **no un extra que se agrega solo si el usuario lo pide explícitamente**. Evaluar de forma proactiva, en todo proyecto, qué láminas se benefician de una fotografía: no esperar una instrucción explícita para incorporarlas.

**Meta de referencia: 30–50% de las láminas con fotografía**, siempre que el contenido y la naturaleza de la presentación lo permitan (una presentación muy técnica o de puras cifras puede quedar por debajo; una institucional o de contexto puede ir por encima). Alternar láminas textuales, diagramáticas y fotográficas — evitar una presentación visualmente monótona donde todo se resuelve con texto, tarjetas y formas.

Usar fotografía documental/editorial, de contextos reales (personas, territorios, infraestructura) relacionada específicamente con el contenido de cada lámina — nunca una imagen genérica solo para llenar un espacio vacío. De gran formato, en secuencias para mostrar proceso o evolución, o integrada con texto, según lo que pida cada lámina — ver el menú de soluciones de composición fotográfica en la sección 7bis.

Evitar: stock genérico, imágenes corporativas de "apretón de manos", clichés visuales, e imágenes de IA con aspecto artificial — salvo que el contenido lo requiera explícitamente y no exista una fotografía adecuada (ver jerarquía de fuentes).

**De dónde sacar las imágenes y cómo incorporarlas realmente al archivo `.pptx` (no solo referenciarlas): ver `fuentes-de-imagenes.md`** — documento técnico obligatorio, con el estado real de acceso a cada fuente (banco institucional de Nexos, imágenes del proyecto, bancos libres, generación por IA) verificado en esta cuenta.

## 6. Principios de diseño editorial

- **Ritmo:** alternar láminas densas con láminas sintéticas; momentos de explicación con momentos de impacto visual.
- **Contraste:** escala, peso tipográfico, color, proporción y espacio para marcar prioridades.
- **Equilibrio:** las composiciones asimétricas son válidas cuando aportan jerarquía sin perder claridad — no todo necesita estar centrado o distribuido en partes iguales.
- **Espacio en blanco:** no ocupar toda la superficie disponible; el vacío da protagonismo y mejora la legibilidad.
- **Grilla flexible:** una estructura de alineación consistente que organiza, no que obliga a dividir todo en partes iguales.
- **Proporción variable:** combinar bloques de texto, imágenes, cifras y gráficos de tamaños distintos.
- **Secuencia:** pensar cómo se relaciona cada lámina con la anterior y la siguiente — continuidad y variación, no páginas independientes.
- **Simplicidad:** una composición puede ser potente con pocos elementos; priorizar claridad e intención sobre densidad decorativa.

## 7. Menú de composiciones (posibilidades, no plantillas obligatorias)

Usar según la función de cada lámina, siempre sobre uno de los cinco fondos oficiales (README sección 2) y los componentes existentes como punto de partida, no como límite:

- Lámina tipográfica: una frase o concepto como protagonista (ver Jerarquía 6 / componente a partir de **Resumen ejecutivo** en `layouts.md`).
- Composición asimétrica texto + imagen de gran formato.
- Cifra o dato ocupando una parte importante del espacio (**Métrica destacada**).
- Columnas de distinto ancho (no siempre simétricas) — ver "Composición de 2 a 4 columnas" en `layouts.md`.
- Imágenes a sangre o de gran escala cuando el contenido lo justifique.
- Comparaciones visuales entre dos o más escenarios.
- Diagramas y esquemas diseñados para explicar una relación específica.
- Secuencias de pasos o etapas (**Paso numerado**).
- Idea central con elementos secundarios alrededor.
- Láminas de transición muy sintéticas (**Portadilla**).
- Láminas analíticas con información organizada con precisión, sin perder legibilidad.

No forzar un tipo de composición cuando el contenido no lo pide, ni sumar elementos solo por variedad.

## 7bis. Soluciones de composición fotográfica

No toda lámina con imagen se resuelve igual — elegir la solución según el contenido y la función de esa fotografía en la narrativa:

- **Página completa (a sangre):** la fotografía ocupa toda la lámina, con un velo de color de marca si hace falta contraste para el texto superpuesto (mismo criterio que **Portada**/**Cierre**) — para momentos de mayor impacto visual o transición.
- **Composición dividida:** la lámina se parte en dos zonas — fotografía en una mitad o tercio, texto/datos en el resto — para láminas que necesitan imagen y contenido con el mismo protagonismo.
- **Imagen integrada con texto:** texto superpuesto directamente sobre la fotografía (con velo o zona de contraste suficiente), cuando la imagen y el mensaje deben leerse como una sola pieza.
- **Recorte (cutout) o imagen enmarcada:** fotografía recortada a una forma o encuadrada dentro de un bloque de la grilla, conviviendo con otros elementos de la lámina sin dominarla por completo.
- **Secuencia fotográfica:** 2–4 imágenes relacionadas en una misma lámina, para mostrar evolución, proceso, variedad de contextos o comparación.
- **Fondo fotográfico sutil:** fotografía de baja protagonismo visual, muy atenuada u oscurecida, como textura de fondo bajo contenido principalmente textual — usar con moderación, nunca como recurso por defecto.

Elegir uno por lámina según su contenido — no repetir siempre la misma solución fotográfica a lo largo de la presentación, igual criterio que con los layouts de texto (sección 2).

## 8. Transformar texto en comunicación visual sin alterar su significado

Se puede reorganizar, sintetizar y mejorar la distribución del texto fuente, pero nunca perder datos, condiciones, matices o conclusiones importantes, ni inventar cifras, citas o conclusiones no respaldadas por el documento. No convertir automáticamente todo párrafo en viñetas ni todo concepto en una tarjeta — identificar qué merece una explicación desarrollada, una frase destacada, una cifra protagonista, una comparación, un esquema, una imagen o una conclusión sintética, y resolverlo con la forma visual adecuada a cada caso.

## 9. Estrategia antes de construir

Antes de diseñar las láminas, definir: la narrativa y estructura de la presentación; qué mensajes tienen más protagonismo; en qué momentos conviene una imagen; qué contenidos necesitan diagrama, cifra o comparación; qué variedad de composiciones dará ritmo a la secuencia; y qué mantendrá la coherencia visual entre todas las láminas (paleta, tipografía, fondos, logotipo — README secciones 2–5). Luego diseñar cada lámina según esa estrategia, no resolver todo el documento con un único layout repetido.

## 10. Autorrevisión antes de entregar

Revisar el resultado como lo haría un director de arte evaluando el trabajo de un diseñador:

- ¿Se ve como el estilo Nexos o como una plantilla corporativa genérica?
- ¿Las composiciones varían con intención, lámina a lámina?
- ¿La jerarquía es clara en cada lámina?
- ¿Se usa la tipografía para construir composiciones interesantes, no solo para mostrar texto?
- ¿Se evaluó proactivamente dónde incorporar fotografía (no solo si el usuario la pidió), apuntando a ~30–50% de las láminas, alternando láminas textuales/diagramáticas/fotográficas?
- ¿Las imágenes aportan valor, están relacionadas con el contenido específico de su lámina y bien integradas — nunca genéricas ni de relleno?
- ¿Las imágenes quedaron realmente incorporadas (bytes embebidos) en el `.pptx`, no solo referenciadas por URL? Ver `fuentes-de-imagenes.md`.
- ¿Hay demasiadas tarjetas, cajas, columnas o elementos decorativos repetidos?
- ¿Alguna lámina podría resolverse de forma más simple y potente?
- ¿La secuencia tiene ritmo visual?
- ¿Se respetaron las reglas oficiales del README (fondos, logotipo, tipografía, paleta, formato)?

Si varias láminas se sienten demasiado parecidas entre sí, revisar sus composiciones antes de entregar — con decisiones de diseño fundamentadas, no cambios arbitrarios.

## Criterio final

El objetivo no es una presentación que aplique correctamente este Design System — eso es el mínimo. El objetivo es una presentación diseñada con criterio profesional: que se sienta hecha por alguien que interpreta el contenido y construye una narrativa visual propia para cada caso, manteniendo siempre la identidad Nexos (README) y evitando la monotonía (este documento).
