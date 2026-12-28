---
title: "Reservar citas con un bot de voz con IA: cómo evitar dobles reservas"
description: "Conecta un bot de voz con IA a la agenda, verifica la disponibilidad y confirma citas sin repetir operaciones tras un fallo."
slug: "reservar-citas-bot-voz-ia-dobles-reservas"
lang: "es"
translationGroup: "ai-voice-bot-appointment-booking"
category: "Guía práctica de IA"
date: 2026-12-28
relatedSlugs: ["bots-voz-ia-pymes-piloto-util-seguro", "matriz-permisos-agentes-ia-leer-proponer-ejecutar"]
---

Para gestionar citas por teléfono con un bot de voz con IA, separa la conversación de la reserva. La IA entiende lo que pide la persona, aclara la fecha y ofrece los huecos que devuelve el sistema. Al aceptar uno, la agenda debe comprobar que sigue libre y registrar la cita. El bot puede decir «queda confirmada» cuando tiene constancia de que se ha guardado. Si falla la conexión, averigua primero qué pasó con ese intento.

## Empieza por las citas que siguen reglas claras

Para una primera prueba, elige un servicio, una duración y una agenda concretos. Una peluquería ficticia podría empezar con cortes de 30 minutos que realiza una sola profesional. Los servicios cuya duración depende de una valoración, o las peticiones que requieren varios huecos coordinados, pueden derivarse a recepción.

Escribe las condiciones que el equipo ya aplica al reservar: horarios, descansos, margen entre citas y antelación mínima. Si necesitas una sala y una persona, comprueba ambas. Así puedes probar cada decisión con casos concretos, como una cita que cabe en el calendario de la profesional pero termina después del cierre.

El modelo puede interpretar «quiero cortarme el pelo» y relacionarlo con el servicio del catálogo. La duración y los recursos se obtienen de ese catálogo. Durante la llamada, solicita solo los datos que necesitas para reservar o contactar. La [guía de bots de voz con IA para pymes](/es/blog/bots-voz-ia-pymes-piloto-util-seguro/) amplía el diseño del piloto y la derivación a una persona.

## Aclara la fecha antes de ofrecer horas

«El viernes a las seis» necesita un día concreto y, si cabe duda, una confirmación de mañana o tarde. Interpreta las referencias como «mañana» en la zona horaria del negocio. Luego repite la fecha y hora de forma natural. Si el nombre o el teléfono se oyen mal, pide únicamente la parte dudosa.

Cuando sabes qué servicio y fecha busca la persona, consulta la agenda. La [API de disponibilidad de Google Calendar](https://developers.google.com/workspace/calendar/api/v3/reference/freebusy/query), por ejemplo, devuelve intervalos ocupados. Tu aplicación calcula los huecos que cumplen la duración, los descansos y los márgenes. Una consulta fallida deja la disponibilidad sin verificar.

Ofrece un par de opciones. Cuando el interlocutor elija una, repite servicio, fecha y hora y espera su confirmación. Si cambia de servicio en ese momento, revisa la disponibilidad con la duración correcta.

## Protege el hueco en el momento de reservar

Puede haber pasado medio minuto desde que ofreciste una hora. Mientras tanto, alguien puede haberla elegido en la web, en recepción o en otra llamada. Reconsulta la disponibilidad al aceptar la cita. Además, el servicio de reservas tiene que poder rechazar dos altas simultáneas para el mismo recurso y franja.

Si la herramienta de citas ya controla los solapamientos, utiliza esa operación de reserva. Si construyes el flujo, haz que la comprobación y la asignación se resuelvan juntas en un punto que compartan los canales. Un bloqueo propio del bot deja fuera las entradas que recepción haga directamente por otro camino.

**Ejemplo ficticio.** A una persona se le ofrecen las 17:30 y las 18:00. Recepción ocupa las 17:30 antes de que el cliente responda. Cuando este elige esa hora, el sistema la rechaza y vuelve a consultar. El bot puede explicarlo en una frase y ofrecer las 18:00 si siguen disponibles.

## Si la agenda no responde, comprueba el resultado antes de reintentar

Una respuesta de rechazo permite ofrecer otro horario. Si hay un corte o se agota el tiempo de espera, puede que la cita se haya guardado y la respuesta no haya llegado. En ese caso, otro intento con un identificador nuevo podría crear una segunda cita para la misma solicitud.

Asigna un identificador estable al intento que confirmó el cliente y consérvalo para comprobar su estado o reintentarlo. Google Calendar documenta cómo [crear un evento con un identificador propio](https://developers.google.com/workspace/calendar/api/guides/create-events) para evitar duplicados si la respuesta se pierde tras guardar el evento. Este control sirve para reconocer el mismo intento. El sistema de reservas sigue siendo responsable de evitar solapamientos entre intentos distintos.

Si al consultar el identificador encuentras la cita, verifica también que servicio, recurso y franja coinciden antes de confirmarla. Si no puedes verificar el resultado durante la llamada, deja un pendiente para que lo resuelva el equipo. El bot puede explicar que la solicitud queda pendiente y que recepción la confirmará, siempre que exista un proceso operativo para hacerlo.

## Qué probar antes de atender llamadas reales

- Haz dos llamadas al mismo tiempo y acepta la misma hora. Solo una debe terminar con una cita para ese recurso. La otra debe recibir alternativas.
- Provoca una interrupción justo después de guardar el evento. Comprueba que al recuperar la conexión se localiza la cita existente.
- Simula una consulta de agenda fallida, una cita que invade un descanso y una hora que necesita aclaración.
- Cambia de idioma durante la llamada y revisa que se mantengan el servicio y la fecha.
- Cuelga durante el guardado. Verifica el resultado real y cómo se enterará el equipo si debe hacer seguimiento.

Contrasta lo que dijo el bot con el resultado en la agenda. Registra confirmaciones sin cita, duplicados, conflictos bien resueltos y pendientes que tuvieron que pasar por recepción. La [matriz de permisos para agentes de IA](/es/blog/matriz-permisos-agentes-ia-leer-proponer-ejecutar/) ayuda a decidir qué puede consultar el bot y qué operaciones puede ejecutar por sí solo.

Si tu negocio reserva citas por teléfono, podemos delimitar un piloto y probarlo con tus reglas y tu agenda antes de abrirlo al público. [Automatizaciones con IA de VBG Labs](/es/automatizaciones/).
