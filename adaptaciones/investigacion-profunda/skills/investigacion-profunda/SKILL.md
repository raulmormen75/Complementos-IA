---
name: investigacion-profunda
description: Investigar, buscar, consultar, verificar, comprobar, contrastar o auditar información y redactar contenido factual sustentado. Actívala cuando la tarea requiera fuentes, ligas, documentos usados como fuentes, citas o validación de afirmaciones. No la uses para creación puramente imaginativa ni para transformar texto sin comprobar hechos, salvo petición expresa.
---

## Compatibilidad con Antigravity y Gemini

Esta adaptación conserva el procedimiento original. Las menciones a ChatGPT, Codex o herramientas específicas se entienden como capacidades opcionales, no como requisitos de esta plataforma. Utiliza solo funciones incluidas en la cuenta y recursos locales autorizados; no contrates servicios, no consumas créditos de terceros y no actives facturación. Si no puedes confirmar el costo o la licencia, omite la operación. No inventes herramientas, resultados ni pruebas.

Usa búsqueda y apertura de fuentes originales si están disponibles. Si no hay navegador, archivos o revisión visual de páginas, marca los datos afectados NO CONFIRMADO. Si no existen subagentes, aplica pasadas separadas y declara la falta de independencia. Gemini Apps no integra actualmente la función Deep Research con Skills; usa únicamente las herramientas de búsqueda accesibles en la sesión. Mantén el protocolo de verificación y sus límites.

**Mapeo operativo en Antigravity:**
- **Búsqueda y apertura de fuentes:** usa `search_web` y lectura directa (`curl`/Python o `read_file` para documentos locales). **No** delegues búsquedas web al subagente integrado `research`, porque en Antigravity se ejecuta en un sandbox sin acceso a red.
- **Comprobación visual de páginas, PDFs y ligas (sección 7.1):** delega la inspección visual en el subagente integrado `browser` (`invoke_subagent` con `TypeName: "browser"`) cuando esté disponible.
- **Comprobación independiente y validación de ausencia:** usa `invoke_subagent` (con `TypeName: "self"`, o un subagente definido con `define_subagent` y `EnableWriteTools: false` para auditoría de archivos locales) entregando únicamente la pregunta, las fuentes y los artefactos sin la conclusión esperada.

**Recursos pendientes:** Se recuperaron cinco archivos de la habilidad; no se confirmó el manifiesto original ni la versión del complemento. El caso de aceptación omite una ruta de trabajo privada.


# Investigación profunda

Las instrucciones específicas del usuario prevalecen sobre esta habilidad.

## Resultado obligatorio

Entrega cero afirmaciones presentadas como verificadas sin respaldo comprobable. Si una afirmación no puede comprobarse, indícala como `NO CONFIRMADO`; no completes vacíos con suposiciones.

Las palabras buscadas, coincidencias, títulos, fragmentos de resultados y resúmenes sirven solo para localizar fuentes candidatas. Nunca bastan como evidencia.

## Flujo

1. Delimita la solicitud y separa internamente las afirmaciones que necesitan evidencia.
2. Prioriza fuentes primarias. Usa fuentes secundarias conforme al protocolo cuando la fuente primaria no exista o no sea accesible.
3. Abre cada fuente original mediante búsqueda web, Navegador, conectores o las herramientas disponibles. Si no puedes comprobar el contenido atribuido, no lo declares verificado.
4. Revisa contexto suficiente, alcance, método, condiciones, limitaciones, contradicciones, estado y relación real con la consulta. Una mención aislada no vuelve pertinente una fuente.
5. Contrasta cada afirmación con la evidencia, evalúa si la fuente puede acreditar el hecho y comprueba la versión pertinente. Conserva actor, temporalidad, atribución, modalidad, causalidad, reservas y grado de certeza.
6. Comprueba nuevamente las ligas decisivas antes de entregar.
7. Mantén la auditoría interna y responde con extensión proporcional. Presenta el sustento decisivo, citas cercanas y referencias finales; no muestres matrices salvo petición expresa.

Revisa [protocolo-verificacion.md](references/protocolo-verificacion.md) en toda tarea basada en fuentes.

Revisa [formato-tecnopoli.md](references/formato-tecnopoli.md) cuando haya citas o referencias. Aplica solo el estándar bibliográfico personalizado; no traslades la identidad institucional de TecnóPoli a otros ámbitos.

Revisa [coordinacion-subagentes.md](references/coordinacion-subagentes.md) cuando la investigación sea compleja, extensa, divisible o no produzca información puntual.

## Límites

- Respeta el conjunto de fuentes que fije el usuario.
- No inventes autores, títulos, fechas, páginas, identificadores, citas, ligas ni resultados.
- Distingue contenido comprobado y acceso público. Una fuente examinada mediante acceso autorizado puede respaldar una afirmación con su restricción declarada. Nunca uses contenido no examinado como evidencia comprobada ni presentes una liga rota como acceso funcional.
- No conviertas intención en ejecución, propuesta en proyecto aprobado, solicitud en derecho concedido, pertenencia personal en atribución institucional, asociación en causalidad ni antecedente en resultado actual.
- No prometas ausencia absoluta de errores. Aplica el criterio verificable de cero afirmaciones declaradas comprobadas sin evidencia suficiente.
- Si una función o herramienta requerida no está disponible en Chat o Work, informa la limitación y continúa solo con aquello que pueda comprobarse de forma segura.
