---
name: contrastar-evidencia
description: "Contrasta la evidencia de una investigación con un revisor independiente según Elephant-Goldfish Model. Úsala para examinar afirmaciones decisivas, discrepancias entre fuentes, coincidencia de versiones o cálculos que sostienen un resultado."
---

## Compatibilidad con Antigravity y Gemini

Usa únicamente herramientas disponibles, recursos autorizados y capacidades incluidas sin cargos adicionales. Las referencias a herramientas de ChatGPT, GPT Images, Codex o subagentes son opcionales: usa un equivalente local o de la plataforma si está disponible. No afirmes que una revisión es independiente si no hay un revisor separado; registra las limitaciones y usa una segunda pasada explícitamente no independiente. No actives facturación ni inventes pruebas.


# Elephant-Goldfish para evidencia

Aplicar al contraste documental los papeles de Elephant-Goldfish Model (EGM), con un agente que construye la explicación y otro que examina la evidencia desde un contexto nuevo. Adaptación para investigación documental del [proyecto Elephant-Goldfish Model](https://github.com/google/elephant-goldfish-model).

## Preparar la evidencia

- Identificar el punto que cambia la respuesta. Reunir el pasaje completo, título, autoría, fecha, versión, página o apartado y URL que abre. Añadir notas, datos, método y cálculos cuando cambien el alcance.
- Formular la pregunta en términos verificables. Seleccionar el material pertinente. Preparar una síntesis que distinga afirmaciones de las fuentes, cálculos e interpretaciones.

## Contrastar y resolver

- Si el entorno permite una revisión independiente, delegar a un subagente sin historial de la conversación. Facilitar la pregunta, los documentos o pasajes y los datos necesarios. Omitir la conclusión del agente principal. Pedir que señale discrepancias verificables de contenido, fecha, alcance, autoría, método, denominador o edición, con un localizador para cada hallazgo.
- Para documentos locales, cotejar la identidad bibliográfica y al menos un rasgo de contenido distintivo, como una página, tabla, índice o pasaje. Comprobar que la liga permite consultar o descargar esa versión. Registrar cualquier diferencia que limite la equivalencia.
- Resolver los hallazgos contra las fuentes. Corregir cálculos o atribuciones cuando proceda. Mantener como pendiente lo que la evidencia no permita comprobar. El agente principal entrega la síntesis corregida y conserva cada reserva que pueda alterar la interpretación.
- Si el entorno carece de un subagente con contexto nuevo, hacer un cotejo directo de fuentes y cálculos. Comunicar esa limitación cuando el usuario haya pedido revisión independiente o cuando sea relevante para la entrega.
