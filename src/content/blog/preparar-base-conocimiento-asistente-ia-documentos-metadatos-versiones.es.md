---
title: "Cómo preparar una base de conocimiento para un asistente de IA: documentos, metadatos y versiones"
description: "Guía práctica para ordenar documentos, fragmentos, metadatos, permisos y versiones antes de conectarlos a un asistente de IA con RAG."
slug: "preparar-base-conocimiento-asistente-ia-documentos-metadatos-versiones"
lang: "es"
translationGroup: "prepare-ai-assistant-knowledge-base-documents-metadata-versions"
category: "Guía práctica de IA"
date: 2026-12-21
relatedSlugs: ["rag-pymes-asistente-ia-documentos", "rag-contexto-largo-fine-tuning-asistentes-ia", "checklist-pruebas-asistente-ia-antes-produccion", "medir-automatizacion-ia-metricas-calidad-coste"]
---

Para preparar una base de conocimiento para un asistente de IA, no empieces subiendo toda la carpeta compartida. Delimita qué preguntas debe resolver, elige las fuentes vigentes, asigna un responsable a cada documento y conserva metadatos de versión, permisos y procedencia. Después, divide el contenido en fragmentos que mantengan su significado, indexa únicamente lo que cada perfil pueda consultar y prueba la recuperación antes de valorar la respuesta final de la IA.

## La base de conocimiento no es una copia de todas las carpetas

Un asistente con RAG busca fragmentos relacionados con una pregunta y se los facilita al modelo para redactar la respuesta. Si el índice contiene borradores, duplicados y documentos contradictorios, la búsqueda puede recuperar cualquiera de ellos con apariencia de autoridad.

Empieza con un objetivo concreto: responder dudas internas sobre devoluciones, localizar instrucciones de instalación o consultar condiciones de un catálogo. La guía de [RAG para pymes](/es/blog/rag-pymes-asistente-ia-documentos/) ayuda a decidir si este enfoque encaja. Aquí nos centramos en el trabajo documental que viene después.

Define también el perímetro con preguntas reales:

- quién utilizará el asistente y para qué tarea;
- qué fuentes pueden sustentar una respuesta;
- qué preguntas debe derivar a una persona;
- qué información no debe entrar en el índice;
- qué fuente prevalece cuando dos versiones discrepan.

Una colección pequeña y coherente es mejor piloto que miles de archivos añadidos “por si acaso”.

## 1. Haz un inventario antes de indexar

Crea una fila por documento o fuente. No necesitas una plataforma compleja; una hoja de cálculo puede ser suficiente para empezar.

| Campo | Pregunta práctica |
| --- | --- |
| Identificador | ¿Cómo distinguiremos esta fuente aunque cambie el nombre del archivo? |
| Título y tipo | ¿Es un manual, procedimiento, tarifa, FAQ o política? |
| Responsable | ¿Quién confirma el contenido y aprueba los cambios? |
| Estado | ¿Es borrador, vigente, sustituido o archivado? |
| Versión y vigencia | ¿Desde cuándo se aplica y qué versión reemplaza? |
| Audiencia | ¿Qué equipos o perfiles pueden consultarlo? |
| Sensibilidad | ¿Contiene datos personales, contractuales o confidenciales? |
| Origen | ¿Dónde está el documento original que una persona puede abrir? |
| Actualización | ¿Qué acontecimiento obliga a revisarlo? |

No hagas que la IA infiera estos campos desde el texto si son controles del negocio. El responsable, la vigencia y los permisos deben proceder de una fuente fiable y editable.

El [perfil de IA generativa del NIST](https://www.nist.gov/publications/artificial-intelligence-risk-management-framework-generative-artificial-intelligence) recomienda documentar la dependencia de fuentes de datos y la procedencia del contenido. En una base RAG, eso significa poder remontar cada fragmento al documento, la versión y la ubicación originales.

## 2. Limpia sin perder la estructura

Antes de dividir los documentos, elimina elementos que añaden ruido: cabeceras repetidas, pies de página, menús de navegación, marcas de agua textuales o páginas vacías. Revisa también la extracción de texto en los PDF escaneados.

Sin embargo, limpiar no significa convertirlo todo en un bloque plano. Conserva:

- título, subtítulos y jerarquía de secciones;
- tablas con sus cabeceras y unidades;
- listas numeradas cuando el orden sea importante;
- avisos, excepciones y notas junto al paso correcto;
- página, sección o ancla que permita abrir el origen.

Una tabla separada de su cabecera o una excepción alejada de la regla puede cambiar el significado. Para gráficos, esquemas o capturas importantes, decide si hace falta una descripción validada o si la consulta debe mostrar directamente el documento original.

## 3. Divide por ideas, no solo por tamaño

La segmentación —o *chunking*— convierte cada documento en piezas recuperables. La documentación de [Microsoft sobre segmentación para RAG](https://learn.microsoft.com/en-us/azure/search/vector-search-how-to-chunk-documents) explica que los fragmentos evitan truncamientos y pueden mejorar la precisión de la búsqueda cuando un documento trata varios temas. Su guía de arquitectura recomienda que cada fragmento conserve, idealmente, una idea o concepto coherente.

No existe un tamaño universal. Utiliza estas reglas como punto de partida:

1. Corta preferentemente por títulos, apartados o párrafos completos.
2. Mantén juntas una regla y sus condiciones o excepciones.
3. No separes una fila de tabla de las columnas que le dan significado.
4. Repite algo de contexto únicamente cuando la idea cruce el límite.
5. Añade a cada fragmento el título del documento y la sección superior.
6. Compara varios tamaños con las preguntas reales del piloto.

Los fragmentos demasiado pequeños pueden perder contexto; los muy grandes pueden mezclar temas y recuperar texto irrelevante. La opción correcta es la que encuentra el pasaje que sustenta la respuesta, no la que genera más vectores.

## 4. Utiliza metadatos para filtrar antes de buscar

Los metadatos no sirven solo para mostrar una cita. Permiten reducir el espacio de búsqueda según el usuario y el caso. La documentación oficial de [Azure AI Search sobre filtros](https://learn.microsoft.com/en-us/azure/search/search-filters) describe el uso de campos no vectoriales para aplicar criterios, incluidos filtros de seguridad. Google Cloud también documenta [filtros de recuperación basados en metadatos](https://docs.cloud.google.com/gemini/platform/build/rag-engine/use-metadata-search).

Para una pyme, un esquema mínimo puede incluir:

| Metadato | Ejemplo de uso |
| --- | --- |
| `source_id` | Volver al documento original |
| `title` y `section` | Mostrar una cita comprensible |
| `version` y `valid_from` | Excluir versiones sustituidas |
| `status` | Recuperar solo contenido vigente |
| `department` | Limitar la búsqueda al área relevante |
| `allowed_roles` | Aplicar permisos antes de recuperar |
| `language` | Priorizar la versión adecuada |
| `sensitivity` | Excluir contenido no admitido por el caso de uso |

Los nombres exactos dependerán de la plataforma. El principio es estable: filtra la colección antes de aportar contexto al modelo. Una instrucción como “no muestres documentos de dirección” no sustituye un control de acceso técnico.

## 5. Trata las versiones como un flujo, no como un campo

Guardar `versión 3` no resuelve qué ocurre cuando llega la 4. Define el ciclo completo:

1. El responsable aprueba la nueva fuente.
2. El sistema la procesa en una zona de pruebas.
3. Se comprueban texto, fragmentos, metadatos y permisos.
4. Se ejecutan preguntas de regresión contra la nueva versión.
5. Se publica el índice o conjunto de fragmentos actualizado.
6. La versión anterior queda excluida de la búsqueda, pero conserva su trazabilidad.
7. Se registran fecha, responsable y resultado de la reindexación.

Evita sobrescribir silenciosamente el documento anterior. Si una respuesta cambia, necesitarás saber qué fuente estaba activa. La [checklist de pruebas de un asistente de IA](/es/blog/checklist-pruebas-asistente-ia-antes-produccion/) incluye casos con versiones en conflicto, permisos y citas verificables.

## 6. Separa tres pruebas diferentes

Cuando una respuesta falle, identifica en qué capa ocurrió:

- **Ingesta:** el texto, la tabla o el metadato no se ha extraído correctamente.
- **Recuperación:** la búsqueda no ha encontrado el fragmento adecuado o ha incluido una versión antigua.
- **Generación:** el fragmento era correcto, pero la respuesta lo ha interpretado o citado mal.

Para cada pregunta de prueba, guarda la fuente esperada, el fragmento que la sustenta y si el asistente debe responder o abstenerse. Mide primero si el pasaje correcto aparece entre los resultados recuperados. Solo después evalúa la redacción. La guía para [medir una automatización con IA](/es/blog/medir-automatizacion-ia-metricas-calidad-coste/) ayuda a separar fundamentación, errores críticos, revisión y coste.

## Ejemplo: procedimientos de atención al cliente

Imaginemos una empresa con una política general de devoluciones, excepciones por familia de producto e instrucciones internas. El piloto no debería indexar correos antiguos y todas las carpetas del departamento.

Podría empezar con diez documentos aprobados. Cada fragmento conserva producto, mercado, fecha de vigencia, perfil autorizado y enlace al original. Las condiciones generales y las excepciones quedan en fragmentos separados pero relacionados mediante metadatos. Cuando una pregunta no identifica el producto o recupera dos normas incompatibles, el asistente no decide: pide el dato que falta o deriva el caso.

Es un ejemplo ilustrativo, no un resultado de cliente. El valor del piloto está en comprobar si la base recupera la norma correcta y hace visibles los vacíos documentales.

## Checklist antes de conectar el modelo

- [ ] El caso de uso y las preguntas están delimitados.
- [ ] Cada fuente tiene identificador, responsable, estado y vigencia.
- [ ] Borradores, duplicados y versiones sustituidas están excluidos.
- [ ] La conversión conserva secciones, tablas y referencia al original.
- [ ] Los fragmentos mantienen ideas, condiciones y excepciones coherentes.
- [ ] Los metadatos permiten filtrar por perfil, estado, idioma y sensibilidad.
- [ ] Los permisos se aplican antes de la recuperación.
- [ ] Existe un proceso de publicación, reindexación y retirada.
- [ ] Las pruebas separan ingesta, recuperación y generación.
- [ ] Una persona es responsable de revisar incidencias y contenido caducado.

Una base de conocimiento útil no es la que contiene más documentos, sino la que recupera una fuente autorizada, vigente y verificable para la pregunta correcta. Si quieres ordenar el caso de uso, las fuentes, los permisos y las pruebas antes de invertir en una plataforma, la [consultoría de IA](/es/consultoria/) de VBG Labs puede definir un piloto acotado. Cuando la base ya está gobernada, una [automatización con IA](/es/automatizaciones/) puede sincronizar fuentes, reindexar cambios, aplicar filtros y registrar las respuestas.

## Fuentes

- [NIST: Artificial Intelligence Risk Management Framework — Generative AI Profile](https://www.nist.gov/publications/artificial-intelligence-risk-management-framework-generative-artificial-intelligence)
- [Microsoft Learn: Chunk large documents for RAG and vector search](https://learn.microsoft.com/en-us/azure/search/vector-search-how-to-chunk-documents)
- [Microsoft Learn: Filters in Azure AI Search](https://learn.microsoft.com/en-us/azure/search/search-filters)
- [Google Cloud: Filter with metadata search](https://docs.cloud.google.com/gemini/platform/build/rag-engine/use-metadata-search)
