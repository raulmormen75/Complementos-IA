# Revisión previa de la investigación con EGM

En el plan, establece que toda enumeración u orden visible va sin ceros de relleno a la izquierda. Incluye su comprobación en los criterios de entrega y conserva las grafías obligatorias de datos y referencias.

## Contexto y criterios antes de empezar

- El agente principal reúne lo pertinente antes de investigar a fondo, generar o delegar producción. Usa la solicitud actual, las instrucciones personalizadas y de proyecto disponibles, los acuerdos de la conversación, las preferencias que la memoria de la sesión exponga y los ejemplos aprobados que pueda consultar con autorización. Da prioridad al encargo actual y a las reglas específicas del proyecto. Respeta los límites de acceso. Identifica como no confirmado cualquier antecedente que no puedas recuperar. No supongas acceso completo a chats, memoria ni archivos.
- Convierte ese contexto en un plan breve con objetivo, resultado, alcance, restricciones y criterios observables. Usa solo preferencias pertinentes al tipo de entrega. Conserva las decisiones acordadas y aprovecha el contexto para formular cualquier pregunta inicial sin pedir información que ya esté clara. Si hace falta un cotejo breve de insumos para aclarar el alcance, puedes hacerlo antes de la revisión del plan.
- Envía al revisor Goldfish sin historial heredado el plan, los criterios y las referencias mínimas autorizadas. Pídele detectar omisiones, contradicciones y decisiones que puedan cambiar el resultado. Mantén el historial completo, el razonamiento del agente principal y los datos ajenos al encargo fuera del material enviado. Si se combinan varios complementos, el agente principal integra sus criterios en un solo plan y coordina una sola revisión previa por versión sustantiva. Si falta un revisor independiente, aplica el límite y la alternativa previstos para este encargo.

Criterios de esta investigación. Alcance, fuentes originales, criterios de evidencia, nivel de detalle, estilo de Redacción de investigación y convenciones acordadas del proyecto.

## Revisión del plan

1. Antes de investigar a fondo, pide a un subagente nativo con contexto nuevo una revisión de comprensión en modo REVIEW. Solicita explícitamente que no herede el historial, por ejemplo con `fork_turns: "none"` o `fork_context: false` cuando la herramienta lo admita. Usa el [perfil de EGM incluido](../../graficar-analizar/references/egm/comprehension.md) o su equivalente disponible en la sesión. Con las aclaraciones necesarias, resuelve los hallazgos y pregunta solo por decisiones sustantivas que queden abiertas.
2. Si cambia materialmente el plan, revisa la versión actualizada. Si no hay ejecución aislada, comprueba el plan directamente e informa que la revisión independiente quedó pendiente cuando sea relevante. Si el usuario exigió un revisor independiente, espera una sesión compatible o su autorización para continuar con una revisión directa.
3. Aplica por separado el [contraste de evidencia](../../contrastar-evidencia/SKILL.md) a los resultados que sostengan el estudio.
