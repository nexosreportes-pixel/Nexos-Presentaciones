# Fuentes de imágenes — jerarquía y procedimiento técnico

Este documento complementa `direccion-de-arte.md` sección 5: define **de dónde** deben salir las fotografías de una presentación Nexos y **cómo** incorporarlas de verdad al archivo `.pptx`. Es de uso obligatorio cada vez que se evalúa agregar una imagen.

## 1. Jerarquía de búsqueda

Buscar en este orden. Pasar a la siguiente fuente solo si la anterior no tiene algo pertinente para esa lámina específica:

1. **Banco de imágenes institucional de Nexos** (SharePoint).
2. **Imágenes proporcionadas para el proyecto o cliente** (adjuntadas en la conversación).
3. **Bancos de imágenes libres de uso** — priorizar Unsplash y Pexels.
4. **Generación de imágenes por IA** — solo cuando sea pertinente y no exista una fotografía adecuada en las fuentes anteriores.

En todos los casos: buscar activamente algo relacionado con el contenido específico de la lámina — nunca una fotografía genérica solo para ocupar un espacio. Priorizar siempre fotografía auténtica, de alta calidad, con estética editorial, coherente con la identidad Nexos (ver `direccion-de-arte.md` sección 5 — evitar stock genérico, clichés corporativos e imágenes de IA con aspecto artificial).

## 2. Estado técnico real de cada fuente

Esto no es teórico: cada fuente se verificó en esta cuenta antes de documentarla. **No asumir acceso a una fuente que no está confirmada aquí** — si algo cambia (se conecta o desconecta una integración), volver a verificar antes de darlo por hecho.

### 2.1 Banco institucional de Nexos — ✅ accesible, confirmado

El banco vive en SharePoint/OneDrive de la cuenta `admin@nexooos.onmicrosoft.com`, carpeta **"Banco de imágenes - gratis"** (dentro de `Info Nexos/FOTOS/`). Es accesible a través del conector de Microsoft 365 ya conectado en esta cuenta (`mcp__Microsoft_365__*`), con permiso `Sites.Read.All`/`Files.Read.All` — se confirmó la búsqueda y descarga de una fotografía real de esa carpeta.

Procedimiento:

1. `mcp__Microsoft_365__sharepoint_folder_search` con `name: "Banco de imágenes"` (o un nombre de subcarpeta más específico si el banco está organizado por categorías) para obtener el `uri` de la carpeta.
2. `mcp__Microsoft_365__read_resource` con ese `uri` para listar su contenido (o `mcp__Microsoft_365__sharepoint_search` con una palabra clave del contenido de la lámina — p. ej. "reunión", "prensa", "oficina" — para buscar directamente por tema dentro del banco).
3. `mcp__Microsoft_365__read_resource` con el `uri` del archivo de imagen específico — devuelve la imagen y la guarda en un archivo local temporal (ruta bajo `tool-results/` en el mensaje de confirmación).
4. Insertar esa imagen local en la lámina con `picture = slide.shapes.add_picture(ruta_local, left, top, width, height)` de python-pptx (ver sección 3).

Este es el único canal con fotografía realmente propia de Nexos — debe ser la primera opción siempre que exista algo pertinente ahí.

### 2.2 Imágenes del proyecto o cliente — ✅ accesible cuando se adjuntan

Cuando el usuario adjunta imágenes a la conversación (como las que acompañaron los layouts de Cierre), quedan disponibles en el directorio de uploads de la sesión y se insertan igual que cualquier archivo local con `add_picture`. No requiere ninguna integración adicional — solo que el usuario las entregue en el chat (o, si hay una carpeta de proyecto conectada vía el puente con el computador, leerlas directamente de ahí).

### 2.3 Unsplash — ✅ accesible, confirmado · Pexels — ⚠️ no accesible

**Unsplash:** conector `mcp__Unsplash__*` conectado y verificado de punta a punta — búsqueda, descarga y embebido real en un `.pptx` de prueba. `search_photos` devuelve resultados reales; `download_asset` entrega una URL de descarga real; y esa URL (`images.unsplash.com`) ya está autorizada en Configuración → Capacidades de esta cuenta, confirmado con una descarga real de 1,2 MB que terminó embebida en una lámina (626.832 bytes de imagen dentro del `.pptx`, validados programáticamente). Las tres piezas que antes fallaban por separado (cuenta sin correo confirmado, dominio no autorizado) ya están resueltas — esta fuente se considera plenamente operativa. Si en una sesión futura alguna llamada vuelve a fallar (cuenta, conector o dominio), no asumir que sigue funcionando: volver a verificar y documentar el error real tal como ocurra.

Procedimiento:
1. `mcp__Unsplash__search_photos` con una consulta corta y específica del contenido de la lámina (una consulta por concepto visual, no una lista de palabras clave combinadas).
2. `mcp__Unsplash__download_asset` con el `id` del resultado elegido — entrega la URL de descarga real (no la de `urls`, que puede llevar marca de agua en contenido Unsplash+).
3. Descargar esa URL a un archivo local (p. ej. con `curl`, ya que `images.unsplash.com` está autorizado) y luego insertarlo con `add_picture` — nunca referenciar la URL directamente en el `.pptx`.

**Pexels:** descarga directa bloqueada por el proxy de salida de esta sesión (`images.pexels.com`/`api.pexels.com` responden 403, dominio no autorizado) y no se encontró un conector de Pexels en el directorio de Claude al revisar esto. Para habilitarlo haría falta autorizar esos dominios en Configuración → Capacidades (lo hace la persona en un plan individual pagado, o el administrador de la organización en un plan Team/Enterprise), ya que no hay conector alternativo.

No simular el uso de Pexels con una URL sin descargar ni con un marcador de posición mientras no esté confirmado que funciona.

### 2.4 Generación de imágenes por IA — ⚠️ no disponible en esta sesión

No hay, en este momento, ninguna herramienta de generación de imágenes habilitada en esta sesión de Cowork. Esta fuente queda registrada en la jerarquía para cuando sí lo esté (o para otra superficie de Claude que la tenga), pero no debe usarse como fuente real hasta confirmar que existe una herramienta disponible — y, si se usa, debe quedar claro que es una imagen generada, no una fotografía, y evitarse cuando el resultado luzca artificial (ver `direccion-de-arte.md` sección 5).

## 3. Incorporación real al archivo PowerPoint — obligatorio

Una imagen **debe quedar embebida como bytes dentro del `.pptx`**, nunca solo referenciada por URL o dejada como marcador de posición. Con python-pptx:

```python
from pptx.util import Cm

# ruta_local: archivo descargado/obtenido en el paso anterior (nunca una URL)
picture = slide.shapes.add_picture(ruta_local, Cm(left), Cm(top), width=Cm(width))
# o con height en vez de width para fijar el otro eje y mantener proporción
```

- `add_picture` copia los bytes de la imagen dentro del paquete `.pptx` (`ppt/media/imageN.*`) — así es como PowerPoint de escritorio la muestra sin depender de ningún enlace externo.
- Mantener siempre la proporción original (pasar solo `width` o solo `height`, nunca ambos si no coinciden con el aspect ratio real, salvo recorte intencional).
- Para recortar sin deformar, usar `picture.crop_left/right/top/bottom` (fracciones 0–1) en vez de forzar un tamaño que distorsione la imagen.
- Verificar resolución mínima aceptable antes de insertar (una imagen de baja resolución estirada a lámina completa se ve pixelada) — descartarla y buscar otra si no alcanza calidad suficiente para su tamaño en la lámina.

**Validación antes de entregar** — confirmar que ninguna imagen quedó rota o sin incorporar:

```python
from pptx import Presentation

prs = Presentation("presentacion.pptx")
for i, slide in enumerate(prs.slides, 1):
    for shape in slide.shapes:
        if shape.shape_type == 13:  # MSO_SHAPE_TYPE.PICTURE
            blob = shape.image.blob
            assert blob and len(blob) > 0, f"Lamina {i}: imagen sin datos embebidos"
            print(f"Lamina {i}: OK — {shape.image.ext}, {len(blob)} bytes, {shape.image.size}")
```

Si una lámina quedó con un hueco porque ninguna fuente tenía algo pertinente, no dejar un rectángulo gris ni un ícono de "imagen no disponible": resolver la lámina sin fotografía (texto, cifra, diagrama) y decirlo explícitamente si corresponde, en vez de simular que la imagen está ahí.

## 4. Qué hacer cuando ninguna fuente está disponible

Si para una lámina que lo necesita no hay nada pertinente en el banco institucional ni en lo que entregó el usuario, y Unsplash/Pexels/IA no están disponibles (sección 2.3–2.4): decirlo explícitamente — "esta lámina se beneficiaría de una fotografía de X, pero no tengo una fuente disponible ahora mismo; se puede resolver sin imagen o ustedes pueden adjuntar una" — en vez de entregar la lámina con una imagen genérica, un enlace roto o un marcador de posición presentado como si cumpliera el requisito.
