---
name: graficar-analizar
description: "Usa Gráficos para consultar datos con SQL local, comprobar indicadores, diseñar y auditar interfaces de tableros y detectar cuándo conviene presentar o comparar información con esquemas, tablas, gráficas, mapas, diagramas o simulaciones. Entrega HTML, SVG editable, Excel, PDF, PNG o datos para video."
---

## Compatibilidad con Antigravity y Gemini

Esta adaptación conserva el procedimiento original. Las menciones a ChatGPT, Codex o herramientas específicas se entienden como capacidades opcionales, no como requisitos de esta plataforma. Utiliza solo funciones incluidas en la cuenta y recursos locales autorizados; no contrates servicios, no consumas créditos de terceros y no actives facturación. Si no puedes confirmar el costo o la licencia, omite la operación. No inventes herramientas, resultados ni pruebas.

Usa análisis de datos, HTML/SVG, Python o Node.js cuando estén realmente disponibles. No asumas GPT Images, Remote de Codex, conectores ni un visor integrado. Si no hay ejecución, entrega código, datos y especificación editable, nunca declares una gráfica renderizada o validada sin probarla.

**Mapeo operativo en Antigravity (Windows y Linux, cero cargos adicionales):**
- **Ejecución estándar con Node.js (`>= 24.10` LTS recomendado):**
  - Con `node` en `PATH`, `node scripts/graficos.mjs` y `node scripts/consultar-sql.mjs` (con `node:sqlite` integrado) funcionan directamente.
  - **Motores avanzados, Excel y PNG (`--runtime` / `--raster` / `--exceljs`):** cuando se instale el runtime local en `~/.gemini/antigravity/plugin_data/graficos/runtime` (Linux/macOS) o `%USERPROFILE%\.gemini\antigravity\plugin_data\graficos\runtime` (Windows), pasa esa carpeta en `--runtime` para `entradas-avanzadas.mjs` y `vista-especializada.mjs`, y la subcarpeta `node_modules/@napi-rs/canvas` en `--raster` para exportar PNG. Para `@duckdb/duckdb-wasm@1.32.0`, conserva `apache-arrow@^17.0.0` (`17.0.0`) por compatibilidad de inserción Arrow.
  - **Manim (`assets/manim/operacion.py`):** ejecútalo con el Python que tenga `manim` instalado (`python -m manim`).
- **Respaldo portátil sin Node.js (Python `>= 3.11` sin paquetes externos):** si `node` no está disponible, usa `python3 scripts/graficos.py --input <archivo> --out <carpeta>` (`python` en Windows) para generar `panel.html`, `datos.xlsx`, `resumen.pdf`, `grafica.svg`, `diagrama.svg`, `datos.csv`, `analisis.json` y `escena.json` desde JSON/CSV/TSV, y `python3 scripts/consultar-sql.py` para consultas SQLite de solo lectura.
- **Vista interactiva e imágenes de apoyo:** para vistas interactivas en el chat usa la habilidad integrada `generative_ui` cuando aporte valor, o abre los HTML generados con el subagente `browser`. Cuando una imagen ilustrativa de apoyo esté justificada y cubierta por la cuota de la cuenta sin cargos adicionales, usa el subagente integrado `image-generator` en lugar de GPT Images.

**Recursos pendientes:** Faltan cuatro imágenes originales de marca (dos pares de rutas). Los motores de Plotly y Three.js y el HTML de rebotes ya se recuperaron.


# Gráficos

Transforma datos o relaciones en una representación verificable. Trabaja en español de México, con el formato y estilo del encargo. Separa hallazgos observados, cálculo, supuesto e interpretación. Explica lo que puede deducirse con las fuentes disponibles.

## Ruta de trabajo en Chat, Work y Codex

1. **Evalúa la solicitud y pregunta al inicio de cada encargo.** Antes de iniciar el trabajo sustantivo, el agente principal aplica la [preparación del encargo con EGM](references/revision-previa-egm.md#contexto-y-criterios-antes-de-empezar). Aplica la [evaluación inicial con criterios de EGM](references/revision-previa-egm.md#evaluación-inicial-y-primeras-preguntas) antes de formular la primera pregunta. Conserva lo acordado, identifica las decisiones que cambian el resultado y recomienda una ruta viable. Detecta automáticamente cómo se puede mostrar o comparar la información. Recomienda un estilo, una representación y una o dos herramientas disponibles, con una razón clara. Haz siempre una pregunta breve de elección o confirmación antes de producir, incluso si ya sabes el tema, el público o el formato. Usa esos datos para adaptar la propuesta sin volver a preguntar lo mismo. Cuando el tema exige investigar primero para poder recomendar una vista, comprueba las fuentes y haz la pregunta antes de convertirlas en material visual. Espera la respuesta. Si el usuario indica expresamente que avances sin preguntas, sigue esa indicación. Consulta [selección por finalidad y etapa](references/seleccion-herramientas.md).
2. **Comprueba los insumos.** Valida fuentes y cálculos. Cuando las cifras sean simuladas, identifica los parámetros y separa resultados del modelo y valores observados. Mantén una sola base verificada para las distintas salidas.
3. **Elige la vista y el motor.** Integra las respuestas y valida con EGM el plan de representación, datos, escala, filtros y salida antes de producir. Sigue [revisión independiente y afinación](references/revision-previa-egm.md#revisión-independiente-y-afinación). Si queda una decisión sustancial, resuélvela con una pregunta final antes de generar. Aplica [selección por finalidad y etapa](references/seleccion-herramientas.md). Elige un motor principal por vista y auxiliares solo cuando aporten interacción, claridad o acabado. Revisa qué puede ejecutar la sesión, conserva salidas accesibles y cambia a la alternativa compatible cuando falle una función.
4. **Prueba y entrega.** Prueba la vista, los controles y los formatos. Entrega datos, unidades y procedencia cuando se reutilicen en Creación audiovisual. Si ese complemento está disponible y el usuario pidió un video, úsalo para montaje y exportación. Distingue resultados verificados y capacidades pendientes.

Para indicadores, diagnóstico de variaciones, calidad de registros, diseño de tableros empresariales y revisión visual, aplica [inteligencia de negocios](references/inteligencia-de-negocios.md). Resuelve el encargo con datos y herramientas locales cuando sea posible. Si el usuario señala un informe real en otro producto, usa su complemento original solo si está disponible, la operación está autorizada y es compatible con la regla de cero créditos de terceros.

## Activar rutas especializadas por necesidad

- **Preparación y consulta.** Usa [SQL local](references/sql-local.md) si el usuario pide SQL o necesita cruzar, agrupar, filtrar o comprobar tablas mediante consultas reproducibles. Identifica esquema y granularidad antes de unir, valida resultados y conserva la consulta. Para operaciones sencillas, usa la ruta base.
- **Diseño de interfaz.** Usa [diseño de tableros y visualizaciones](references/diseno-frontend.md) al crear, mejorar o auditar una interfaz. Actívalo después de verificar los datos, o desde el principio si el encargo ya trae cifras aprobadas. Aplica solo las etapas necesarias. Mantén estilos e identidades aprobadas al corregir una interfaz existente. Omite esta ruta en consultas numéricas o conversiones sin cambios visuales.
- **Encargo mixto.** Primero prepara y verifica los datos. Después diseña la presentación a partir del resultado comprobado. Mantén etiquetas, unidades y filtros coherentes en ambas etapas.

Si la propuesta necesita un icono original, ilustración vectorial, animación por capas o modelo 3D editable, aplica [diseño de SVG y 3D desde una referencia](references/diseno-svg-3d.md). Define en el plan el tamaño mínimo, el archivo editable y la comprobación real según el formato.

## Verifica antes de graficar

1. Identifica fuente, fecha, variables, unidades, periodo, población, filtros y denominador. Confirma el nivel de cada fila. Revisa duplicados, faltantes, uniones y tipos numéricos. No ocultes exclusiones. Conserva el archivo de origen.
2. Elige modalidad por propósito. Usa tendencia para periodos ordenados, barras para comparaciones, mapa para ubicación, red para relaciones y 3D cuando aporte información espacial. Para comparar escenarios, identifica claramente las entradas hipotéticas. Valida totales y explora hasta los registros que sustentan cada agregado.
3. Si el encargo pide varias salidas, genera todas a partir de un cálculo comprobado y conserva la configuración, los datos usados y su procedencia. Incluye texto alternativo o tabla equivalente en los elementos gráficos y unidades en los ejes.

## Presentaciones informativas y formatos

- Aplica [diseño de materiales gráficos y presentaciones](references/diseno-de-presentaciones.md) en cualquier formato visual. Usa formas suaves, íconos compuestos por concepto central, barras con escala y longitud intactas al redondearlas y atribuciones al pie con «Fuente:». En diapositivas, añade notas del orador en lenguaje de secundaria. Usa el estilo Aesthetic de generación Z cuando el usuario lo pida.

- Para una ficha sencilla, abre con un título y la respuesta, condición o dato principal. Mantén visibles solo los bloques que ayuden a entender, comparar o decidir. Usa preguntas directas como encabezados cuando orienten y elige una secuencia, lista o tabla solo si aclara la información. Reutiliza el formato de ficha para síntesis similares y conserva los avisos que cambien la interpretación.
- Verifica las fuentes durante el trabajo. En la pieza muestra atribuciones solo cuando sean necesarias para interpretar o comprobar datos, cuando el usuario las pida o cuando el uso de un recurso lo exija. En ese caso, usa una línea breve junto al dato o una referencia agrupada si cubre varios datos. Deja la procedencia adicional en el mensaje de entrega cuando aporte valor. Evita secciones de fuentes por defecto y filas de enlaces secundarios. Incluye una acción enlazada solo si forma parte del encargo.

Aplica [el diseño de fichas informativas](references/diseno-frontend.md#fichas-informativas) en encargos sencillos.

- En toda numeración visible que redactes o generes, usa números sin ceros de relleno a la izquierda. Enumera listas, pasos, capítulos, escenas, figuras, rótulos y conteos como 1, 2, 3. Para avances usa 1/7, 2/7, 3/7. Si el número tiene decimales, escribe 1.5 en lugar de 01.5 y conserva el cero necesario de 0.5. Conserva el 0 si es un valor real, así como fechas, horas, códigos, identificadores, citas y formatos técnicos que deban mantener su grafía. Omite numeraciones decorativas. Comprueba los números visibles en el resultado final, incluidos los integrados en gráficos, imágenes, SVG, video o documentos. Si detectas ceros de relleno a la izquierda, corrígelos y vuelve a revisar la salida.

- En todo material basado en una investigación, verifica el diseño, los colores y la familia tipográfica en la fuente original o en su guía oficial. Adapta esos elementos al canal, al tamaño y al público. Si hay varias fuentes, propón la identidad principal según su papel y confirma el criterio si cambia la presentación. Evita atribuir tipografía, colores o recursos que no se pudieron confirmar y conserva una sola familia tipográfica.

- Aplica [imágenes de apoyo con GPT Images](references/imagenes-de-apoyo.md) en cada presentación informativa, estadística o textual. Cuando haya una función visual clara y la herramienta integrada esté disponible, genera e incorpora una imagen alusiva en una posición y tamaño que acompañen la información.

- En toda presentación gráfica, estadística o textual, incorpora iconos con función en secciones, controles o notas pertinentes. Elige sencillos o compuestos según lo que aclaren. Usa iconos selectivos, evita estampar el mismo patrón en todas las secciones y conserva etiquetas.
- Revisa la vista terminada y elimina repeticiones cercanas del mismo nombre, cifra o mensaje. Si un selector ya muestra la entidad elegida, el resultado muestra la tasa y el contexto sin volver a poner su nombre.
- Usa el ancho útil para organizar la presentación y compacta huecos grandes. Justifica los párrafos de contenido al ancho de su columna. Conserva la alineación apropiada de títulos, controles y cifras. Verifica la composición en escritorio y móvil.
- Si la fuente principal es una institución, organismo de gobierno o empresa, incluye por defecto un logotipo oficial comprobado cuando sea apropiado para el uso. Colócalo una sola vez como atribución, sin confundirlo con la marca del autor ni insinuar respaldo. Si no hay un activo verificable y corresponde atribuir la información en la pieza, basta con el nombre de la fuente.

- Prefiere esquemas, secuencias visibles y tablas para organizar información. Usa títulos claros, separación y color con sentido. Usa una sola familia tipográfica en toda la pieza, incluidas las fuentes de datos y notas. Crea jerarquía con tamaño, peso y espaciado. Coloca el título principal primero; omite antetítulos y etiquetas decorativas. Integra el contexto necesario debajo del título o junto a los datos. Emplea recuadros para ejercicios o avisos concretos, iconos sencillos para acciones o pasos que se entiendan mejor con ellos e iconos compuestos para temas o relaciones que ameriten detalle. Conserva el contenido y la identidad aprobados al editar.
- Mantén visible la información seleccionada sin desplegables que oculten secciones o detalles. Cuando se presenten datos con varias variables, ofrece filtros accesibles y opción de restablecerlos. Mantén visibles las unidades y el alcance de la selección junto con la procedencia necesaria para interpretar o comprobar los datos.
- Si el formato está abierto, pregunta en la misma interacción si prefiere HTML editable o PDF final. Recomienda HTML durante las ediciones. En escritorio, trabaja sobre un sitio local editable cuando tengas acceso a archivos. En web o celular, si no puedes editar esos archivos, entrega un HTML autónomo descargable. Si se pide PDF, prepáralo sobre la presentación final y comprueba cada página. Respeta otros formatos ya solicitados.

## Ejecución autónoma

- Gráficos no depende de Data, Visualize, cuentas de cartografía ni servicios de render. Usa bibliotecas locales permitidas o los ejecutables y recursos instalados en el entorno. Nunca uses claves, saldo, pruebas facturadas, telemetría o APIs externas que consuman créditos.
- Antes de ejecutar en escritorio o nube, comprueba acceso a los archivos, escritura de resultados y disponibilidad del ejecutable. La ruta base usa Node.js 18 o posterior, sin paquetes. El HTML incorpora código y datos, se abre sin red, y permite filtros coordinados, consulta de registros, escenarios lineales, mapa con geometría o coordenadas aportadas, diagramas y una superficie 3D de demostración cuando se solicita.
- Lee [uso y contrato](references/uso.md). Adapta campos, nivel de agregación, precisión y estilo; no copies las cifras del ejemplo a una entrega. Para preparar una salida, ejecuta `node scripts/graficos.mjs --input <archivo> --out <carpeta>` desde esta carpeta, ajusta formatos con `--formats` y verifica los resultados. Los directorios y archivos adjuntos se resuelven según el entorno real.
- Para casos especializados consulta [motores y costos](references/motores.md). Usa [la escena de rebotes](assets/rebotes.html) para comprobar Rapier, Three.js, Postprocessing, Anime.js, PixiJS y Pixi Filters en una simulación con controles. Decide si cada motor aporta a la vista solicitada. Los formatos de datos y el análisis tienen su propia ruta.
- Para pasos de una operación, anima con Manim si está instalado. Consulta [matemáticas](references/matematicas.md). Para un manipulable usa Plotly.js, Three.js o controles HTML y prueba al cambiar un parámetro con valores típicos y extremos.

## Ejecución desde web y celular

- Identifica los archivos y los motores que realmente funcionan en la sesión. Si hay Node.js, usa el flujo completo del complemento. Si la superficie ofrece herramientas nativas de datos o documentos, úsalas para calcular y generar los formatos solicitados cuando la ruta de Node.js falte. Verifica que los resultados se puedan abrir o descargar en la superficie de entrega.
- Cuando no haya ejecución de código, ofrece [Explorador portátil](assets/explorador-portatil.html) para abrir un CSV, TSV o JSON local, explorar los datos con controles táctiles y exportar CSV o SVG. Entrega HTML autónomo siempre que sea viable. Para gráficos 3D, prueba WebGPU y WebGL 2 según el equipo y conserva una vista 2D si ambos faltan.
- Si el pedido requiere SQL avanzado, Manim, una biblioteca local o un archivo que el navegador no pueda generar, entrega los resultados comprobables y el insumo editable para continuar. Cuando esté disponible, usa Remote de Codex para seguir desde el celular en la computadora vinculada. Mantén la regla de cero créditos de terceros.

## Calidad de entrega

- Cuando pidan crear, mejorar o revisar un SVG, usa [el flujo de SVG y revisión visual](references/revision-svg.md). Conserva la relación entre los datos comprobados y la geometría del gráfico. Abre [Revisión SVG](assets/revision-svg.html) para comparar a tamaño real, ensayar una edición y exportar una vista previa sin red.
- Reabre el HTML y prueba un filtro, el detalle, una descarga y una interacción táctil o de teclado. Si se incluye 3D, prueba WebGPU cuando el navegador y la escena lo permitan, WebGL 2 en el recorrido compatible y la opción 2D si ninguna ruta 3D se puede usar.
- En Excel comprueba datos, fórmulas, formatos y edición del gráfico cuando su tipo esté soportado. En PDF, PNG o SVG comprueba texto, proporciones, ejes, leyendas, cortes y contraste. Comprueba que cifras y unidades coincidan entre archivos y que la representación no dependa de una escala engañosa.
- Mantén visibles las restricciones y los resultados no confirmados. Si una ruta especializada no se puede ejecutar, entrega una salida compatible con el encargo y señala lo que queda por validar.
- En auditorías de información, abre las fuentes originales y comprueba todo el contexto necesario. Una fuente citada por el usuario o listada en la configuración indica procedencia; hace falta abrirla y verificarla para confirmar las afirmaciones.
