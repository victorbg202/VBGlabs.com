---
title: "Claude estrena respuestas reanudables: qué cambia para las automatizaciones con IA"
description: "La beta de Claude permite continuar algunas respuestas largas. Descubre cuándo probarla, qué guardar y cómo comparar el coste."
slug: "claude-respuestas-reanudables-automatizaciones-ia"
lang: "es"
translationGroup: "claude-resumable-messages-ai-automation"
category: "Actualidad de IA aplicada"
date: 2026-12-30
relatedSlugs: ["medir-automatizacion-ia-metricas-calidad-coste", "matriz-permisos-agentes-ia-leer-proponer-ejecutar"]
---

Anthropic lanzó el **22 de diciembre de 2026** *Resumable Messages*, una beta de la API de Claude que permite continuar determinadas respuestas largas. Si el servidor pausa la generación y devuelve un token de reanudación, la aplicación puede seguir con el mismo turno. Es una opción para equipos que ya generan informes extensos con IA y tienen que rehacerlos cuando se quedan a medias. [Notas de la plataforma Claude del 22 de diciembre](https://platform.claude.com/docs/en/release-notes/overview#december-22-2026).

## Qué recupera Claude

Un turno puede ocupar varias peticiones. Según la [documentación de Resumable Messages](https://platform.claude.com/docs/en/build-with-claude/resumption), el límite de salida, el tiempo de espera del servidor o una pausa del turno pueden producir un token de reanudación. La integración devuelve ese token con los bloques completos. Claude vuelve a emitir desde el principio cualquier bloque incompleto, de modo que, si el lector ya ha visto parte del texto, la interfaz debe evitar mostrarlo dos veces.

La beta pertenece a la Messages API. Para probarla, comprueba la combinación de modelo, plataforma y opciones que utiliza tu integración. Algunas peticiones terminan sin token, así que conviene conservar una alternativa para esos casos y para los cortes antes de recibirlo. Anthropic indica que el último token caduca en **24 horas**. Si se supera ese plazo, habrá que reconstruir la parte pendiente con el estado guardado por la aplicación. [Disponibilidad y buenas prácticas de la beta](https://platform.claude.com/docs/en/build-with-claude/resumption#best-practices).

## Ejemplo: un informe de mantenimiento que se corta

Imagina una pyme que revisa sus partes de trabajo y prepara cada mes un informe con incidencias repetidas, tareas pendientes y preguntas para la reunión. El sistema obtiene los recuentos de los registros y Claude redacta la explicación, con referencias a los partes. Antes de distribuir el informe, alguien contrasta los datos y comprueba que no falten secciones.

Si la respuesta se detiene a mitad del apartado de incidencias y llega un token válido, se puede continuar el turno conservando los bloques completos. Si el token no llega o vence, la aplicación puede regenerar ese apartado a partir de los documentos y las instrucciones guardados. El resto de secciones ya revisadas permanece disponible. Es un escenario ficticio para comparar diseños.

Si tu automatización ya genera y guarda apartados independientes con buenos resultados, el segundo enfoque puede bastar. La beta es más interesante cuando la respuesta necesita mantener un hilo largo y empezar de cero supone un coste o una demora relevantes.

## La aplicación sigue llevando la cuenta de lo que ha hecho

Reanudar la generación recupera el estado del turno. Cuando el flujo también crea tareas o envía avisos, cada acción necesita su propio registro. Si el informe se queda a medias después de crear una tarea, comprueba si ya existe antes de intentar darla de alta otra vez. Para ello, puedes asignar a cada acción un identificador de negocio estable y guardar el resultado confirmado.

Para un primer piloto basta una carpeta de borradores y una revisión humana. Conserva por separado las fuentes, los apartados aceptados y el estado de las acciones. Restringe el acceso al material temporal que guarda la integración para poder reanudar. Si el proceso agota el tiempo o el presupuesto, deja el trabajo pendiente con un responsable y conserva lo que ya se pueda aprovechar. La [matriz de permisos para agentes de IA](/es/blog/matriz-permisos-agentes-ia-leer-proponer-ejecutar/) ayuda a delimitar qué puede consultar, proponer y ejecutar un agente.

## Mide el coste por informe aceptado

Prueba el flujo actual y la beta con los mismos documentos. Incluye un informe ordinario, uno que suela cortarse y otro que deba recuperarse sin token. Mira cuántos informes completos llegan a revisión, cuánto tarda el equipo en corregirlos y cuánto cuesta cada informe aceptado. Cada petición de continuación cuenta la salida anterior como entrada, según la [documentación de costes de Anthropic](https://platform.claude.com/docs/en/build-with-claude/resumption#considerations).

Fija un máximo de reanudaciones y comprueba qué ocurre al alcanzarlo. Si la mayoría de informes ya terminan, puedes seguir con el flujo actual. Si normalmente se repiten peticiones largas, compara si la beta reduce ese trabajo manteniendo la calidad y el coste dentro de lo previsto. La [guía para medir una automatización con IA](/es/blog/medir-automatizacion-ia-metricas-calidad-coste/) ofrece métricas de calidad, coste y revisión que puedes adaptar.

Si ya generas informes con IA y pierdes trabajo cuando se interrumpen, podemos revisar el flujo y medir qué opción encaja, incluida la generación por secciones. [Automatizaciones con IA de VBG Labs](/es/automatizaciones/).

## Fuentes

- [Anthropic: notas de la plataforma Claude, 22 de diciembre de 2026](https://platform.claude.com/docs/en/release-notes/overview#december-22-2026)
- [Anthropic: Resumable Messages, disponibilidad, límites y coste](https://platform.claude.com/docs/en/build-with-claude/resumption)
