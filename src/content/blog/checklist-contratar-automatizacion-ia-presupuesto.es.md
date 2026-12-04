---
title: "Checklist para contratar una automatización con IA antes de pedir presupuesto"
description: "Qué debe definir una pyme para comparar propuestas de automatización con IA: proceso, datos, permisos, pruebas, costes y mantenimiento."
slug: "checklist-contratar-automatizacion-ia-presupuesto"
lang: "es"
translationGroup: "ai-automation-buying-checklist-before-quote"
category: "Checklist de automatización con IA"
date: 2026-12-04
relatedSlugs: ["ficha-proceso-una-pagina-antes-automatizar", "ia-o-reglas-matriz-decidir-automatizacion", "calculadora-coste-automatizacion-ia-caso", "checklist-pruebas-asistente-ia-antes-produccion"]
---

Antes de pedir presupuesto para una automatización con IA, una pyme debería poder explicar qué resultado necesita, qué datos entran, qué decisiones puede proponer la IA y qué acciones siguen necesitando a una persona. No tienes que elegir el modelo ni diseñar la arquitectura. Sí debes delimitar el problema, las excepciones, los permisos, las pruebas y la forma de medir el coste. Esta checklist te ayudará a preparar un encargo comparable y a detectar propuestas demasiado vagas.

## Un presupuesto útil empieza antes de hablar de modelos

“Queremos añadir IA al proceso comercial” no permite calcular el alcance. Puede significar resumir consultas, cualificar oportunidades, buscar información interna, redactar correos o actualizar una herramienta. Cada opción utiliza datos, permisos y controles diferentes.

El proveedor puede ayudar a descubrir el proceso, pero no debería inventar el objetivo del negocio. Empieza por la [ficha de proceso de una página](/es/blog/ficha-proceso-una-pagina-antes-automatizar/): entrada, resultado, responsable, pasos, excepciones y volumen. Con esa base, varias propuestas podrán responder al mismo problema.

## Las 12 preguntas que debe responder el encargo

### 1. ¿Qué resultado observable debe mejorar?

Describe un resultado de negocio, no una capacidad técnica. “Preparar una ficha revisable por cada consulta recibida” es más útil que “utilizar un agente de IA”. Añade una referencia actual: tiempo de primera revisión, porcentaje de casos incompletos, correcciones o coste por caso terminado.

### 2. ¿Qué inicia el flujo y cuándo se considera terminado?

Indica el canal de entrada —correo, formulario, documento, llamada o registro— y la salida exacta. Define también qué ocurre con los duplicados, las entradas incompletas y los errores de conexión. Si nadie sabe cuándo un caso está “terminado”, tampoco se podrá validar la automatización.

### 3. ¿Qué casos habituales y excepciones existen?

Prepara ejemplos anonimizados de casos normales, ambiguos, incorrectos y fuera de alcance. Una demostración con tres entradas perfectas no representa el trabajo real. El presupuesto debe contemplar qué hará el sistema cuando falte información, existan dos interpretaciones o no responda un servicio externo.

### 4. ¿Qué parte necesita IA y qué parte son reglas?

La IA encaja en tareas de interpretación: clasificar lenguaje variable, resumir, extraer información o preparar un borrador. Las reglas sirven para comprobaciones exactas: formatos, límites, permisos, cálculos y destinos. La [matriz para decidir entre IA y reglas](/es/blog/ia-o-reglas-matriz-decidir-automatizacion/) evita que un modelo decida lo que el código puede comprobar.

Pide que la propuesta separe ambas capas. Así sabrás qué parte es probabilística y cuál es determinista.

### 5. ¿Qué datos puede utilizar y cuáles no?

Prepara un inventario mínimo: origen, responsable, datos personales o confidenciales, conservación y personas que necesitan acceso. No entregues una base completa “por si acaso”. Define los campos imprescindibles y anonimiza las muestras cuando sea posible.

La guía de la [AEPD sobre asistentes y agentes de IA](https://www.aepd.es/inforgrafias/infografia-asistentes-agentes-ia.pdf) propone cinco preguntas prácticas: qué puede ver, recordar y hacer el agente, dónde envía los datos y si afecta a terceras personas. Inclúyelas en el encargo y exige respuestas concretas.

### 6. ¿Qué puede leer, recordar y hacer en nombre del negocio?

No agrupes todos los permisos bajo “acceso al ERP” o “acceso al correo”. Separa leer, crear, modificar, enviar y eliminar. Una automatización que prepara un borrador no necesita necesariamente permiso para enviarlo; una que consulta disponibilidad no debería cambiar precios.

### 7. ¿Qué acciones exigen aprobación humana?

Distingue salidas informativas, propuestas de acción y acciones con consecuencias externas. Enviar un correo, confirmar una reserva, modificar un importe o rechazar una solicitud no tienen el mismo riesgo.

La primera versión puede funcionar en modo propuesta: la IA prepara, una persona compara con la evidencia y aprueba. La pantalla de aprobación debe mostrar la acción, el destinatario y los datos exactos; un botón genérico de “aceptar” ofrece poco control.

### 8. ¿Cómo mostrará evidencias y cómo se abstendrá?

Una respuesta plausible no basta. Si el sistema extrae un valor, debe mostrar el documento, fragmento o registro que lo respalda. Si redacta una respuesta desde una base de conocimiento, conviene conservar la fuente utilizada.

Define también qué hará cuando no tenga información suficiente: dejar el campo vacío, pedir un dato o enviar el caso a revisión. El perfil de riesgo de IA generativa del [NIST](https://www.nist.gov/publications/artificial-intelligence-risk-management-framework-generative-artificial-intelligence) incluye la confabulación entre los riesgos que deben medirse y gestionarse; un texto convincente no sustituye la evidencia.

### 9. ¿Qué límites, permisos y mecanismos de parada tendrá?

Pide credenciales separadas, privilegios mínimos, límites de volumen y un método claro para suspender el flujo. Las entradas externas —correos, documentos o páginas web— deben tratarse como datos no fiables.

La guía de [OWASP sobre inyección de prompts](https://cheatsheetseries.owasp.org/cheatsheets/LLM_Prompt_Injection_Prevention_Cheat_Sheet.html) recomienda validar fuera del modelo los argumentos de las herramientas, aplicar el mínimo privilegio y exigir aprobación para acciones sensibles. Un filtro de palabras o un segundo modelo no sustituyen estos controles.

### 10. ¿Con qué pruebas se aceptará el proyecto?

Reserva ejemplos para evaluar que sean distintos de los usados para configurar. Incluye idiomas, formatos, casos límite, entradas incompletas y fallos de integración. Acordad de antemano qué errores son tolerables y cuáles bloquean el despliegue.

La [checklist de pruebas de un asistente de IA](/es/blog/checklist-pruebas-asistente-ia-antes-produccion/) añade casos de fuentes, abstención, permisos, datos sensibles y recuperación. El entregable debería incluir los resultados, no solo una demostración.

### 11. ¿Cuál es el coste completo por caso útil?

Separa implantación, licencias, consumo del modelo, otras API, infraestructura, revisión humana y mantenimiento. Pide límites y alertas para evitar consumos inesperados. Un precio bajo por millón de tokens no indica cuánto cuesta un expediente que acaba correctamente.

Utiliza la [calculadora de coste por caso de una automatización con IA](/es/blog/calculadora-coste-automatizacion-ia-caso/) con tres escenarios: volumen bajo, esperado y alto. Incluye reintentos, casos derivados a revisión y tiempo de corrección.

### 12. ¿Qué se entrega y quién mantiene el sistema?

El presupuesto debe enumerar integraciones, flujos, configuración, documentación, panel de métricas, pruebas, formación y soporte. También debe explicar quién controla cuentas, credenciales y datos; qué pasa si cambia un modelo o una API; y cómo se exporta la configuración si termina la relación.

## Matriz rápida para comparar propuestas

Puntúa cada criterio con **0** si no aparece, **1** si es genérico y **2** si es concreto y verificable.

| Criterio | Pregunta de control |
| --- | --- |
| Objetivo | ¿Define un resultado y una línea base? |
| Alcance | ¿Delimita entradas, salidas y casos excluidos? |
| Datos | ¿Explica origen, uso, conservación y accesos? |
| IA y reglas | ¿Separa interpretación y validación exacta? |
| Evidencia | ¿Muestra de dónde sale cada dato o respuesta? |
| Supervisión | ¿Identifica aprobaciones y responsable de excepciones? |
| Permisos | ¿Limita lectura, escritura, envío y eliminación? |
| Pruebas | ¿Incluye un lote representativo y criterios de aceptación? |
| Coste | ¿Calcula implantación, consumo, revisión y mantenimiento? |
| Continuidad | ¿Define monitorización, parada, exportación y soporte? |

Una puntuación alta no elige automáticamente al mejor proveedor, pero hace visibles los vacíos. Si una propuesta no concreta datos, permisos, pruebas o coste total, todavía no es comparable.

## Plantilla breve para adjuntar a la petición de presupuesto

Copia esta estructura y complétala para una sola familia de casos:

1. **Proceso y problema actual:** qué ocurre hoy y quién participa.
2. **Resultado esperado:** salida concreta que debe quedar preparada.
3. **Volumen y canales:** casos por semana o mes y origen de las entradas.
4. **Ejemplos:** casos habituales, ambiguos, erróneos y fuera de alcance.
5. **Datos:** fuentes permitidas, datos sensibles y conservación necesaria.
6. **Acciones:** qué puede proponer, ejecutar y qué necesita aprobación.
7. **Integraciones:** herramientas actuales y tipo de acceso disponible.
8. **Pruebas:** métricas, errores críticos y criterios de aceptación.
9. **Coste:** escenarios de volumen, límites y componentes incluidos.
10. **Entrega:** documentación, formación, monitorización, soporte y salida.

Esta plantilla no sustituye el análisis técnico, de protección de datos o jurídico que pueda necesitar el caso.

Si quieres convertir esta checklist en un alcance y un presupuesto realistas, VBG Labs puede analizar el proceso, separar IA y reglas y diseñar una [automatización con IA](/es/automatizaciones/) con evidencias, revisión humana, límites de coste y criterios de aceptación. El primer paso no es dar más autonomía al modelo, sino decidir qué resultado debe ayudar a producir y bajo qué controles.

## Referencias técnicas

- [NIST: AI Risk Management Framework](https://www.nist.gov/itl/ai-risk-management-framework).
- [NIST: Generative AI Profile](https://www.nist.gov/publications/artificial-intelligence-risk-management-framework-generative-artificial-intelligence).
- [AEPD: asistentes y agentes de IA — “Que la IA actúe por ti, no sin ti”](https://www.aepd.es/inforgrafias/infografia-asistentes-agentes-ia.pdf).
- [OWASP: LLM Prompt Injection Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/LLM_Prompt_Injection_Prevention_Cheat_Sheet.html).

