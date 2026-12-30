---
title: "Cómo medir una automatización con IA: 8 métricas de calidad, coste y control"
description: "Guía práctica para saber si una automatización con IA funciona: calidad, errores críticos, abstención, revisión humana, evidencias, tiempo, coste y fiabilidad."
slug: "medir-automatizacion-ia-metricas-calidad-coste"
lang: "es"
translationGroup: "measure-ai-automation-quality-cost-metrics"
category: "Guía práctica de IA"
date: 2026-12-07
relatedSlugs: ["claude-respuestas-reanudables-automatizaciones-ia", "checklist-pruebas-asistente-ia-antes-produccion", "calculadora-coste-automatizacion-ia-caso", "checklist-contratar-automatizacion-ia-presupuesto", "ia-o-reglas-matriz-decidir-automatizacion", "matriz-revision-humana-automatizaciones-ia-bloquear-revisar-muestrear"]
---

Una automatización con IA funciona cuando produce un resultado útil, mantiene los errores dentro de un límite asumible, cumple el tiempo y el coste previstos y deriva bien las excepciones. Que el modelo responda de forma convincente en una demostración no basta. Hay que medir el proceso completo, desde la entrada hasta la acción validada. Estas ocho métricas permiten comparar el piloto con el trabajo actual y decidir si conviene ampliarlo, corregirlo o detenerlo.

## Empieza por el resultado, no por la precisión del modelo

“El modelo acierta un 92%” aporta poco si no sabemos qué se evaluó. Puede resumir bien y omitir una condición importante; extraer nueve campos correctamente y fallar justo en el importe; o redactar un buen borrador que después exige quince minutos de revisión.

Define primero la unidad de trabajo: una consulta cualificada, una factura preparada para revisar, una respuesta basada en documentos o una cita propuesta. Después concreta cuándo se considera terminado el caso y qué errores lo invalidan. La [ficha de proceso de una página](/es/blog/ficha-proceso-una-pagina-antes-automatizar/) ayuda a documentar entrada, resultado, responsable y excepciones.

En marzo de 2026, el NIST destacó que las evaluaciones previas no sustituyen al seguimiento en condiciones reales: tras el despliegue aparecen entradas nuevas, comportamientos no deterministas y consecuencias que no siempre se ven en un entorno controlado. Por eso recomienda [monitorizar el sistema desplegado](https://www.nist.gov/publications/challenges-monitoring-deployed-ai-systems-center-ai-standards-and-innovation), no solo el modelo.

## Prepara casos de prueba antes de ajustar el sistema

Reúne una muestra representativa de casos reales, anonimizados cuando sea necesario. Incluye entradas habituales, casos difíciles, información incompleta, formatos inesperados y ejemplos fuera de alcance. Reserva una parte que no se utilice para modificar prompts o reglas: será el conjunto de prueba.

Cada caso debería incluir:

- la entrada original y el resultado esperado;
- los criterios que debe cumplir;
- los errores críticos y los tolerables;
- la respuesta correcta cuando falte información;
- el tiempo y esfuerzo humanos actuales.

La documentación de Google sobre evaluación de IA generativa distingue entre métricas deterministas, útiles cuando existe una respuesta exacta, y rúbricas, adecuadas para valorar calidad o seguimiento de instrucciones. También trata la [fundamentación respecto a una fuente](https://docs.cloud.google.com/gemini-enterprise-agent-platform/models/determine-eval) como una métrica específica. No hace falta usar esa plataforma para aplicar la idea: cada requisito necesita una forma observable de aprobar o fallar.

## Las 8 métricas que conviene seguir

### 1. Porcentaje de casos completados correctamente

Es la métrica principal: casos que alcanzan el resultado útil divididos entre los casos procesados. “Completado” no significa que el modelo haya devuelto texto o JSON. Significa que la salida cumple los criterios del proceso y puede avanzar.

Separa el resultado por tipo de caso, canal, idioma, proveedor o formato. Una media global puede ocultar que el flujo funciona con formularios web, pero falla con correos abiertos, o que trata bien facturas digitales y mal los escaneos.

### 2. Tasa de errores críticos

No todos los fallos tienen el mismo impacto. Una frase mejorable no equivale a enviar un mensaje al destinatario equivocado, inventar un dato contractual o asociar un importe al proveedor incorrecto.

Clasifica los errores antes de las pruebas:

- **crítico:** puede provocar una acción incorrecta, exponer datos o perjudicar a una persona;
- **mayor:** impide completar el caso o exige rehacer gran parte del trabajo;
- **menor:** se corrige rápido sin cambiar la decisión.

Mide cada categoría por separado. Un solo error crítico puede justificar mantener la aprobación humana aunque la calidad media sea alta.

### 3. Abstención y derivación correctas

Una buena automatización no tiene que resolverlo todo. Debe reconocer cuándo falta información, cuándo el caso queda fuera de alcance y quién tiene que revisarlo.

Cuenta cuatro resultados: resuelto correctamente, derivado correctamente, resuelto cuando debía derivarse y derivado sin necesidad. Los dos últimos muestran riesgos distintos: exceso de confianza y exceso de prudencia. La [checklist de pruebas para asistentes de IA](/es/blog/checklist-pruebas-asistente-ia-antes-produccion/) incluye casos para validar abstención, permisos, fuentes y recuperación ante fallos.

### 4. Revisión y corrección humana

Registra cuántos casos se revisan, cuánto dura la revisión y qué se modifica. “Hay una persona en el circuito” no es una métrica: importa saber si solo confirma una evidencia clara o reconstruye la respuesta.

Separa, por ejemplo:

- aprobación sin cambios;
- corrección menor;
- corrección sustancial;
- rechazo o reprocesamiento.

Si aumenta la aprobación, pero no disminuye el tiempo de revisión, quizá la interfaz muestra poca evidencia o obliga a comprobar demasiadas pantallas.

### 5. Evidencia y fundamentación

En extracción documental o RAG, mide si cada afirmación o campo importante apunta a una fuente correcta. No valores únicamente si la respuesta parece plausible. Comprueba si utiliza el documento adecuado, si el fragmento sostiene realmente la conclusión y si se abstiene cuando la fuente no permite contestar.

El [perfil de riesgos de IA generativa del NIST](https://www.nist.gov/publications/artificial-intelligence-risk-management-framework-generative-artificial-intelligence) aconseja verificar fuentes y citas antes del despliegue y durante la monitorización. Conserva la versión de la fuente: la base de conocimiento también cambia.

### 6. Tiempo total hasta el resultado útil

Mide desde que entra el caso hasta que queda preparado, revisado o enviado. Incluye colas, reintentos, espera de integraciones y revisión humana. La latencia del modelo es solo una parte.

Compara la mediana y los casos más lentos con el proceso anterior. Un sistema que procesa en segundos, pero deja las excepciones dos días en una cola, no ha mejorado el tiempo de respuesta real.

### 7. Coste por caso útil

Suma consumo del modelo, otras API, infraestructura, licencias, supervisión, corrección y mantenimiento. Divide el total entre los casos que terminan con un resultado válido, no entre todas las llamadas ejecutadas.

Incluye reintentos y casos fallidos. La [calculadora del coste por caso de una automatización con IA](/es/blog/calculadora-coste-automatizacion-ia-caso/) permite comparar escenarios de volumen bajo, esperado y alto. El precio por token es una entrada; el coste por resultado es la decisión de negocio.

### 8. Fiabilidad operativa y cambios

Registra errores de conexión, colas bloqueadas, duplicados, límites de consumo, tiempo de inactividad y cambios de versión. Separa los fallos del modelo de los fallos del flujo. Si un proveedor no responde, el sistema debe conservar el caso y reanudarlo sin duplicar acciones.

Compara periódicamente las métricas por tipo de entrada. Una caída puede venir de un modelo nuevo, un prompt, una modificación de los documentos o una nueva forma de trabajar del equipo. Sin versiones y registros, todas esas causas se convierten en “hoy la IA funciona peor”.

## Un cuadro de mando pequeño es suficiente

No necesitas empezar por una plataforma compleja. Una tabla semanal o mensual puede recoger:

| Indicador | Resultado | Umbral | Tendencia | Responsable |
| --- | ---: | ---: | --- | --- |
| Casos completados |  |  |  |  |
| Errores críticos |  |  |  |  |
| Derivaciones correctas |  |  |  |  |
| Minutos de revisión |  |  |  |  |
| Casos con evidencia válida |  |  |  |  |
| Tiempo total |  |  |  |  |
| Coste por caso útil |  |  |  |  |
| Errores operativos |  |  |  |  |

Acuerda los umbrales antes del piloto. Evita moverlos después para que el resultado parezca aceptable. Define también quién recibe la alerta, quién puede detener el flujo y qué condición permite ampliar el alcance.

## Cómo decidir si ampliar, corregir o detener

Amplía solo si el conjunto de prueba y los casos reales mantienen los errores críticos dentro del límite, la revisión es asumible y el coste por resultado tiene sentido. Corrige cuando el problema se concentra en una categoría, una fuente o una regla. Detén o rediseña cuando nadie puede definir el resultado correcto, las excepciones no tienen responsable o el ahorro depende de ignorar el tiempo de revisión.

No hace falta reducir todos los criterios a una sola puntuación. Un 90% global puede ser excelente para preparar borradores internos e inaceptable para ejecutar acciones irreversibles. El riesgo de la acción determina el umbral y el nivel de aprobación.

Si quieres convertir un proceso concreto en un piloto medible, la [consultoría de IA](/es/consultoria/) de VBG Labs puede definir casos de prueba, métricas, umbrales y coste completo. Cuando el resultado ya está validado, una [automatización con IA](/es/automatizaciones/) puede incorporar registros, revisión humana, alertas y mecanismos de parada desde el diseño.

## Referencias técnicas

- [NIST: Challenges to the monitoring of deployed AI systems, 6 de marzo de 2026](https://www.nist.gov/publications/challenges-monitoring-deployed-ai-systems-center-ai-standards-and-innovation).
- [NIST: Artificial Intelligence Risk Management Framework — Generative AI Profile](https://www.nist.gov/publications/artificial-intelligence-risk-management-framework-generative-artificial-intelligence).
- [Google Cloud: Define your evaluation metrics](https://docs.cloud.google.com/gemini-enterprise-agent-platform/models/determine-eval).

