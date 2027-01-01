---
title: "Cómo comparar dos modelos de IA para extraer datos de documentos"
description: "Compara dos modelos de IA documental con los mismos archivos. Mide los errores por campo y el coste real por documento aceptado."
slug: "comparar-modelos-ia-extraccion-documental"
lang: "es"
translationGroup: "compare-ai-models-document-extraction"
category: "Comparativa de automatización con IA"
date: 2027-01-01
relatedSlugs: ["extraccion-datos-documentos-ia-guia-pymes", "medir-automatizacion-ia-metricas-calidad-coste"]
---

Para elegir entre dos modelos de IA que extraen datos de documentos, prueba ambos con los mismos archivos y coteja lo que devuelven con una referencia revisada a mano. Mide los errores por campo y suma el tiempo de corrección al coste de procesar los documentos. Una extracción barata puede salir cara si alguien tiene que volver a comprobar todas las cantidades antes de llevarlas a Excel.

## Empieza con los documentos que recibe tu equipo

Acota la prueba a un proceso, como pasar albaranes a una hoja de cálculo o preparar facturas recibidas para revisar. Escribe qué datos necesita quien usa el resultado. En un albarán suelen importar el proveedor y el número, además de la referencia, la cantidad y la unidad de cada línea. Decide qué errores deben bloquear la exportación. Pasar de 4 cajas a 4 unidades cambia lo que entiende el equipo de almacén, aunque el número coincida.

Incluye formatos frecuentes y casos que ya dan problemas: fotos torcidas, tablas de varias páginas, referencias casi iguales o campos que a veces vienen vacíos. Usa documentos autorizados para la prueba y elimina datos que no hagan falta. Antes de ejecutar los modelos, anota la salida correcta y, para campos difíciles, de qué página y línea procede.

Separa los ejemplos que usarás para ajustar las instrucciones de los documentos de la prueba final. Si todos los documentos reservados usan la misma plantilla, la puntuación dirá poco sobre qué ocurre cuando cambia el formato. La [guía de extracción de documentos con IA](/es/blog/extraccion-datos-documentos-ia-guia-pymes/) explica cómo preparar el flujo de entrada y la salida.

## Mantén las comparaciones en igualdad de condiciones

Pide los mismos campos y el mismo formato de salida. Especifica qué debe devolver el modelo cuando no pueda leer una cifra o cuando falte una página. Una posibilidad es dejar vacío el valor dudoso e indicar por qué se ha enviado a revisión. Si quieres comparar solo los modelos, usa la misma preparación del archivo y las mismas validaciones después de extraer. Guarda la versión y los ajustes de ambos.

Algunas propuestas combinan su propio OCR y un modelo de IA. Si las comparas tal como se usarían, estás comparando dos flujos completos. Registra los pasos que ejecuta cada uno y sus costes. Haz una prueba pequeña para comprobar que ambos reciben los documentos y entregan una salida que puedas corregir. Congela la configuración antes de abrir el conjunto de prueba.

## Comprueba el valor y a qué línea pertenece

Para cada campo, marca si coincide con lo esperado, si falta, si está mal o si se ha extraído un dato que no existía. Este enfoque de comparar predicciones con anotaciones es el que describe [Google Cloud en su guía de evaluación de Document AI](https://docs.cloud.google.com/document-ai/docs/evaluate). Puedes llevar a cabo la comprobación en una hoja aunque utilices otros modelos.

Define de antemano qué diferencias de formato se aceptan. Dos fechas pueden representar el mismo día, pero quitar un cero inicial de una referencia puede cambiar el identificador. En una tabla, verifica que la cifra esté en la línea de producto correcta. Cuenta aparte los errores críticos que el sistema habría dejado pasar. Anota también las derivaciones acertadas: si el original no se lee, enviarlo a revisión puede ser justo lo que necesitas.

## Compara el coste por documento aceptado

Suma preparación, peticiones al modelo, reintentos y revisión humana. Divide el coste total de la prueba, incluidos los casos fallidos, por los documentos que al final cumplen tus criterios de aceptación. Si ninguno pasa, informa del gasto y del resultado de la prueba sin calcular un coste unitario.

Este **ejemplo ficticio** usa 30 documentos por flujo, con tiempo de revisión valorado a 24 € por hora. El coste de procesar incluye los reintentos.

| Flujo | Procesamiento | Revisión | Documentos aceptados | Coste por aceptado |
| --- | ---: | ---: | ---: | ---: |
| Modelo A | 6 € | 60 min · 24 € | 24 | 1,25 € |
| Modelo B | 12 € | 30 min · 12 € | 28 | 0,86 € |

En el ejemplo, el modelo B cuesta más al procesar, pero necesita menos revisión y deja más documentos aceptados. Aun así, antes de elegir mira los errores críticos de cada uno y en qué formatos aparecen. Si un modelo funciona bien con PDF y falla en fotos, puedes empezar con el primer grupo y preservar la revisión del segundo. La [guía para medir una automatización con IA](/es/blog/medir-automatizacion-ia-metricas-calidad-coste/) ofrece más criterios para seguir el coste y la calidad del piloto.

Si en tu empresa todavía se copian datos a mano, podemos preparar una prueba con tus tipos de documento y acordar con el equipo qué debe cumplir un resultado antes de exportarlo. [Automatizaciones con IA de VBG Labs](/es/automatizaciones/).
