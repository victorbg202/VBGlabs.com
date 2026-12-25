---
title: "Albaranes a Excel con IA: caso práctico para comprobar cada línea"
description: "Cómo automatizar el paso de albaranes a Excel con IA, revisar cantidades y unidades, conservar el original y evitar filas duplicadas."
slug: "albaranes-excel-ia-caso-practico"
lang: "es"
translationGroup: "ai-delivery-notes-to-excel"
category: "Caso práctico de automatización con IA"
date: 2026-12-25
relatedSlugs: ["extraccion-datos-documentos-ia-guia-pymes", "matriz-revision-humana-automatizaciones-ia-bloquear-revisar-muestrear", "medir-automatizacion-ia-metricas-calidad-coste"]
---

Para pasar albaranes a Excel con IA, crea una zona de revisión entre los documentos de entrada y el libro que usa el equipo. La IA propone los datos de cabecera y las líneas de producto. Las reglas detectan inconsistencias y una persona contrasta las cantidades dudosas con el PDF o la foto. Cada fila aprobada conserva una referencia a su página de origen. El objetivo es ahorrarse la transcripción sin que una lectura incorrecta termine en el registro de recepciones.

## Qué necesita el libro de Excel

Imagina un pequeño comercio que recibe albaranes de varios proveedores y quiere consultar las entregas por fecha, referencia y proveedor. Algunos documentos llegan como PDF y otros como fotos. Para probar el flujo basta con un libro que agrupe entregas y detalle los artículos. La actualización del inventario y el cruce con facturas pueden abordarse después.

| Hoja | Una fila por… | Columnas de partida |
| --- | --- | --- |
| Albaranes | Documento aprobado | ID interno, proveedor, número original, fecha y enlace restringido al archivo |
| Líneas | Posición del albarán | ID del albarán, posición, referencia, descripción, cantidad, unidad y página |

Mantén las propuestas de la IA en una cola separada. La persona que revisa necesita ver el albarán completo y confirmar que están todas sus líneas antes de incorporarlas al libro. Guarda números de albarán y referencias como texto para conservar ceros iniciales, guiones y otros caracteres que forman parte del identificador original.

## Un albarán ficticio con dos líneas

El albarán **A-0042** recoge una entrega de material de embalaje. En la segunda línea, el primer dígito apenas se distingue en la foto. La IA escribe «2» donde el original dice «12». Ambos valores cumplen la regla de que la cantidad sea un número positivo, así que hay que contrastarlos con la imagen.

| Línea | Referencia | Propuesta de la IA | Resultado de la revisión |
| --- | --- | --- | --- |
| 1 | BX-01 | 6 cajas | Confirmar el valor y la unidad |
| 2 | ET-02 | 2 unidades | Corregir a 12 unidades tras comprobar el original |

Registra la propuesta inicial, la corrección y quién la aprobó. Si el dígito sigue siendo ilegible, deja la línea pendiente y pide una copia mejor. Para convertir seis cajas en piezas necesitarías una equivalencia aprobada para esa referencia. Mientras tanto, registra las seis cajas tal y como figuran en el documento.

En albaranes de varias páginas, revisa las cabeceras repetidas y los subtotales intercalados. Asigna a cada línea su página y posición para distinguir una fila repetida por el extractor de dos entregas legítimas del mismo artículo. Una referencia idéntica puede aparecer varias veces en el mismo albarán.

## Qué delegar a la IA y qué validar con reglas

Para un PDF con texto extraíble, empieza con lectura directa. Para una foto o un escaneo, prueba OCR o un modelo que analice imágenes. La IA resulta especialmente útil cuando los proveedores cambian la estructura de la tabla o el lugar donde aparecen las unidades. La [guía de extracción documental con IA](/es/blog/extraccion-datos-documentos-ia-guia-pymes/) amplía las opciones de lectura y extracción.

Pide una salida estructurada con cabecera y líneas. Para cada cantidad y unidad, guarda la página y el fragmento que el modelo propone como evidencia. Permite devolver un campo vacío. Aplica después controles que puedas explicar al equipo:

- Exige que el proveedor y el número de albarán estén identificados.
- Comprueba el formato de las cantidades y conserva la cadena original si puede haber dudas con comas o puntos.
- Usa un catálogo aprobado para vincular referencias del proveedor a códigos internos.
- Envía devoluciones, unidades desconocidas y líneas con evidencias incompletas a revisión.
- Comprueba si hay filas omitidas y revisa las descripciones partidas entre dos páginas.

El perfil de IA generativa del NIST es una referencia voluntaria para documentar riesgos y evaluar el sistema. En este caso, puedes aplicar ese enfoque guardando los errores por campo y comparando las salidas con una muestra anotada a mano. [Referencia: NIST AI 600-1](https://www.nist.gov/publications/artificial-intelligence-risk-management-framework-generative-artificial-intelligence).

## Evita las filas duplicadas al exportar

Un albarán puede llegar por correo y volver a aparecer en una carpeta compartida. Comprueba si ya se procesó el mismo archivo. Si llega otra copia, cruza proveedor y número normalizado. Si coincide el identificador pero el contenido cambia, deja el caso pendiente para distinguir una rectificación de un duplicado o un número reutilizado.

Asigna un ID estable al documento y otro a cada posición aprobada. Repetir la exportación debería producir las mismas filas. Para un piloto sencillo, genera el libro completo a partir del registro validado y sustituye la versión anterior solo cuando el fichero nuevo esté listo. Guarda las anotaciones manuales fuera del libro generado si necesitas conservarlas entre exportaciones.

## Checklist de aceptación del piloto

- [ ] Prueba fotos, PDF y albaranes de varias páginas de distintos proveedores.
- [ ] Comprueba contra el original proveedor, fecha, referencia, cantidad y unidad.
- [ ] Repite la entrada de un archivo, prueba una copia renombrada y simula una exportación interrumpida.
- [ ] Cuenta líneas sobrantes, líneas perdidas, unidades incorrectas y cantidades corregidas.
- [ ] Compara el tiempo total de extracción, revisión y corrección con la transcripción manual.
- [ ] Define quién revisará los pendientes y cuándo se detendrá la exportación.

Si la muestra revela que un proveedor concentra los errores, empieza por sus formatos antes de incorporar otros. Para decidir qué salidas requieren aprobación, consulta la [matriz de revisión humana de automatizaciones con IA](/es/blog/matriz-revision-humana-automatizaciones-ia-bloquear-revisar-muestrear/).

Si tu equipo transcribe albaranes cada semana, podemos preparar un piloto con documentos representativos y un Excel que encaje con vuestro trabajo. [Automatización documental con IA de VBG Labs](/es/servicios/automatizacion-documental-ia/).
