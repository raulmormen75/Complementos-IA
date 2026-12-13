# Del concepto visual al SVG editable y al 3D

Referencia de OpenAI: [SVG & 3D Design en ChatGPT Learn](https://learn.chatgpt.com/es-419/guides/svg-3d-design). La guía demuestra el flujo con GPT-6.2 Astra y GPT Image. En cualquier modelo, aplica los pasos que la sesión pueda ejecutar y comprueba por separado acceso a generación, navegador y render.

## Elegir el medio antes de generar

- Aclara el uso, el tamaño mínimo, los fondos y qué quedará editable. Si ya hay referencia autorizada, parte de ella. Reutiliza un icono de la biblioteca del proyecto cuando comunique bien la acción.
- Para un icono o una ilustración vectorial, trabaja con formas, curvas y planos de color. Si falta una referencia y resolvería una decisión visual, pide a GPT Images integrado, si está disponible dentro del plan, una imagen con silueta clara, pocas texturas y límites fáciles de reproducir; en su defecto usa un boceto. Para una pieza que solo necesita un mapa de bits, entrega el ráster directamente. Si el encargo requiere transparencia, revisa los bordes sobre fondo claro y oscuro.
- Para un icono en dos temas, comparte geometría y cambia la paleta. Comprueba silueta y contraste al tamaño más pequeño, en la interfaz o escena donde se usará. En una familia, conserva peso, esquinas y tratamiento de rellenos o líneas. Revisa identificadores de máscaras y degradados cuando se inserten varios SVG en la misma página.

## Construir, probar y entregar

- Dibuja primero la silueta, las proporciones y los solapes. Separa los grupos con nombres estables; conserva texto editable cuando corresponda. Compara con la referencia a igual escala y encuadre. Reabre el archivo guardado, prueba un cambio representativo y revisa otra vez el conjunto. Para iconos o ilustraciones web, usa como objetivo que el SVG sin compresión no pese más que el PNG realmente exportado a las mismas dimensiones. Si hay conflicto con la fidelidad, los datos o la edición solicitada, explica la diferencia.
- Anima con parámetros independientes para geometría, color y tiempo. Prueba el inicio, un estado intermedio y el cierre. Conserva los grupos vectoriales y la configuración. Usa la misma familia tipográfica aprobada y revisa recortes en el tamaño real.
- Para un recurso 3D visual, decide si hace falta una referencia que aclare la forma, la unión de piezas, la luz o el material. Si se necesita una malla editable o un render con materiales detallados, prefiere Blender cuando esté operativo y respeta el proyecto existente. Modela volumen y puntos de contacto reales. Revisa una segunda vista para detectar piezas flotantes y texturas deformadas. Hornea los materiales que el formato de intercambio pueda representar, reabre el archivo exportado en el visor de destino y verifica geometría, escala y materiales. Entrega el proyecto editable y una vista previa cuando correspondan.
- Si el encargo pide una pieza funcional, usa CAD paramétrico compatible, como CadQuery si ya está disponible. Trabaja con medidas y tolerancias verificadas. Una imagen conceptual orienta el aspecto. Valida en el archivo exportado unidades, aberturas, espesores y encajes que se puedan comprobar. Conserva la fuente paramétrica y entrega STEP o STL solo según lo pedido y lo probado. Indica por separado si queda pendiente una comprobación física.

Usa SVG & 3D Design como habilidad complementaria cuando la sesión la tenga disponible. Esta referencia basta para seguir la ruta aplicable sin depender de que el otro complemento se cargue. Conserva la regla de cero créditos de terceros.

## En Gráficos

Para diapositivas y otros materiales gráficos, aplica [diseño de íconos e imágenes](diseno-de-presentaciones.md#íconos-e-imágenes). Plantea un ícono compuesto para cada concepto central, con una figura principal, detalles que comuniquen significado y contornos suaves. Lleva estas indicaciones al encargo de SVG & 3D Design. Comprueba el resultado en el tamaño final del material.

- Separa la capa de datos de la ilustración. Calcula con datos comprobados toda posición, área, altura, etiqueta y color que represente un valor. No extraigas números, límites territoriales ni geometría medida del arte conceptual.
- Usa SVG para marcas y diagramas editables, Three.js para inspección interactiva de un modelo o una escena, y el motor estadístico o cartográfico existente cuando se trate de datos o territorio. Reserva Blender para preparar recursos 3D ilustrativos que lo ameriten. Si el visor no ejecuta 3D, ofrece la vista 2D y la tabla cuando correspondan. En movimiento interactivo, conserva una vista estática o respeta la preferencia de movimiento reducido.
- En la revisión previa con EGM, define qué codifica datos, qué es ilustrativo, qué debe poder editarse y qué se probará en la salida. En el HTML comprueba filtros y cambios de tema en escritorio y una pantalla estrecha. Si se entrega PDF o Excel, revisa la representación adecuada al formato.
