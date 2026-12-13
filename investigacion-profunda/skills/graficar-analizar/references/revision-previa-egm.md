# Planeación inicial y revisión independiente con EGM

## Evaluación inicial y primeras preguntas

1. Antes de preguntar, revisa el pedido inicial con criterios de comprensión de EGM. Identifica qué resultado pide el usuario, para quién, qué acuerdos ya existen, qué insumos o capacidades necesita la sesión y qué supuestos o decisiones faltantes cambiarían la entrega. La evaluación la hace el agente principal y forma parte de entender el encargo.
2. En Gráficos, identifica si conviene comparar, explicar, explorar variables o mostrar territorio. Propón una representación, formato y herramientas compatibles. Pregunta por la elección visual o la interacción que realmente cambie la vista, con los datos verificados cuando hagan falta para decidir.
3. Formula la consulta inicial con opciones concretas y una recomendación breve. Si el encargo ya está definido, confirma de forma breve la propuesta de presentación sin repetir preguntas contestadas. Si el usuario pide avanzar sin preguntas, aplica esa indicación, declara solo los supuestos importantes e integra lo acordado en el plan. Usa una evaluación proporcional al encargo y prepara un plan común cuando intervengan ambos complementos.

## Revisión independiente y afinación
1. Con las respuestas del usuario, redacta un plan autocontenido y proporcional al encargo antes de generar el resultado. Incluye objetivo, insumos que hacen falta, alcance, decisiones ya confirmadas, herramientas compatibles con la sesión y criterios para comprobar el resultado. Incorpora solo los materiales pertinentes y autorizados. Si el encargo combina varios complementos, revisa un mismo plan una vez y agrega los criterios de cada uno.
2. Comprueba que el anfitrión permita crear un agente nativo sin conversación heredada. Solicita contexto nuevo explícitamente, por ejemplo `fork_turns: "none"` o `fork_context: false` si el esquema disponible lo admite. Usa el revisor de comprensión de EGM en modo REVIEW. Si el complemento EGM está accesible, usa su perfil de comprensión. En un anfitrión web con aislamiento nativo, puedes darle al revisor el [perfil original empaquetado](egm/comprehension.md). Envíale el plan y los materiales pertinentes, sin el historial, el razonamiento del autor ni las respuestas que el plan debe explicar. Si la sesión permite archivos compartidos, da rutas verificadas al plan y a los materiales. En otro caso, pasa solo su contenido al revisor. Pide que identifique qué falta, la ubicación y por qué puede afectar el resultado. Prohíbe editar o producir al revisor.
3. Espera su dictamen real y verifica que haya podido consultar los materiales. Resuelve con la evidencia y los acuerdos los huecos que puedas. Si queda una decisión sustancial que solo el usuario puede tomar, haz una pregunta final breve con una recomendación y la diferencia entre las opciones. Espera su respuesta antes de producir, salvo que haya pedido seguir sin preguntas. Si la revisión deja el plan listo, pasa a producir sin solicitar otra confirmación. Si una respuesta cambia el objetivo, alcance o criterio de aceptación, vuelve a revisar el plan actualizado. Mantén vigentes todas las elecciones que el usuario ya hizo.
4. Si falta aislamiento nativo, el revisor no responde, o carece de acceso a materiales indispensables, indica que la revisión independiente queda pendiente. Puedes hacer un control directo y preparar insumos, pero distingue ese control del dictamen independiente. Antes de producir sin la revisión, ofrece continuar en una sesión compatible o pide al usuario que decida si quiere seguir con una revisión directa. No inventes capacidades, dictámenes ni llamadas.

## Criterios para este complemento

Pregunta visual, fuente de datos y alcance, variables, denominadores, escala, filtros, accesibilidad y formato de salida.

## Procedencia

Se incluye sin cambios el perfil de comprensión de [Elephant-Goldfish Model](https://github.com/google/elephant-goldfish-model), versión 0.1.1, bajo [Apache 2.0](egm/LICENSE). Corresponde a la revisión de comprensión previa al trabajo. La disponibilidad depende de la sesión y de sus agentes nativos.
