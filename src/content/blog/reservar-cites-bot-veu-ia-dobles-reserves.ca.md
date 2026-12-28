---
title: "Reservar cites amb un bot de veu amb IA: com evitar dobles reserves"
description: "Guia per connectar un bot de veu amb IA a l’agenda, comprovar places, confirmar cites i recuperar operacions sense duplicar-les."
slug: "reservar-cites-bot-veu-ia-dobles-reserves"
lang: "ca"
translationGroup: "ai-voice-bot-appointment-booking"
category: "Guia pràctica d'IA"
date: 2026-12-28
relatedSlugs: ["bots-veu-ia-pimes-pilot-util-segur", "matriu-permisos-agents-ia-llegir-proposar-executar"]
---

Per reservar cites per telèfon amb un bot de veu amb IA, encarrega al bot que entengui què vol la persona i repeteixi els detalls. L’agenda i les regles del negoci han de decidir quines franges es poden oferir. Quan la persona n’accepta una, torna a comprovar-la, registra la cita i espera una confirmació del sistema abans de dir «ja la tens reservada». Aquest últim pas és el que separa una conversa fluida d’una reserva fiable.

## Defineix què es pot reservar

Comença amb un servei fàcil de descriure, una durada fixa i un recurs amb horari conegut. Per exemple, en una perruqueria fictícia, el pilot podria gestionar talls de 30 minuts amb una professional concreta. Els serveis amb durada variable o les cites de grup poden passar a recepció.

Converteix en regles els horaris d’obertura, els descansos, els marges entre cites i la durada del servei. Si una cita necessita una cabina i una persona, comprova totes dues disponibilitats. Defineix també l’antelació mínima i què cal fer quan la persona demana una franja que cau fora d’horari.

Durant la conversa, demana només el que et cal per reservar i contactar amb la persona quan sigui necessari. El bot pot trobar el tipus de servei en una petició lliure, però la durada i els recursos els ha de llegir d’un catàleg aprovat. La [guia per dissenyar un pilot de veu](/blog/bots-veu-ia-pimes-pilot-util-segur/) tracta l’abast, l’atenció en diversos idiomes i la derivació.

## De «demà a la tarda» a una franja concreta

El model ha d’interpretar l’expressió relativa amb el dia i la zona horària del negoci. Si algú diu «divendres a les sis», és millor confirmar la data completa i dir «a les sis de la tarda» abans de donar per entesa l’hora. Amb noms o números dubtosos, demana només la part que falta.

Una vegada resolts aquests detalls, el sistema consulta l’agenda. Per exemple, l’operació de [disponibilitat de Google Calendar](https://developers.google.com/workspace/calendar/api/v3/reference/freebusy/query) retorna els intervals ocupats dels calendaris consultats. A partir d’aquí, les regles calculen quines franges compleixen la durada, l’horari i els marges necessaris. Si la consulta retorna un error, el sistema no pot deduir que l’agenda és buida.

Ofereix un parell de franges i deixa que la persona triï. Abans de registrar la cita, repeteix el servei, el dia i l’hora. Si et corregeix un detall, torna a calcular les opcions que en depenen.

## Què passa si dues persones trien la mateixa hora?

Una consulta de disponibilitat descriu un instant. Entre la proposta i el «sí», algú pot haver ocupat la plaça a recepció, al web o en una altra trucada. La relectura abans de desar ajuda a detectar aquest canvi. Per evitar que dues confirmacions simultànies passin la mateixa comprovació, el registre ha de respectar l’exclusivitat de la franja.

Quan el sistema de reserves ja impedeix solapaments, fes que sigui ell qui accepti o rebutgi l’operació. Si l’has de construir, fes que el servei de reserves comprovi i assigni el recurs en una única operació i procura que tots els canals hi escriguin. Un bloqueig que només veu el bot no protegeix d’una alta manual directa al calendari.

**Exemple il·lustratiu.** El bot proposa dijous a les 17.30. Abans que la persona accepti, recepció assigna la franja. El sistema rebutja la reserva i torna alternatives vàlides. El bot diu «aquesta hora s’acaba d’ocupar» i ofereix les opcions actualitzades. La conversa continua des d’on era.

## Diferencia un conflicte d’una resposta que no arriba

Quan l’agenda confirma el registre, el bot pot comunicar la cita. Si l’agenda rebutja la franja, el bot pot cercar-ne una altra. Quan l’operació queda sense resposta, el resultat és desconegut: el calendari podria haver desat la cita abans de perdre’s la connexió.

Dona un identificador estable a cada intent acceptat i conserva’l si cal repetir la sol·licitud. En una integració amb Google Calendar, es pot assignar un [identificador d’esdeveniment propi](https://developers.google.com/workspace/calendar/api/guides/create-events) per evitar que el mateix intent generi dos esdeveniments després d’una fallada. Aquesta deduplicació s’aplica al mateix intent. La protecció contra el solapament de dues cites diferents correspon al sistema de reserves.

Abans de repetir una alta, consulta l’identificador i comprova si l’esdeveniment correspon al servei, l’hora i el recurs sol·licitats. Si no pots determinar el resultat durant la trucada, deixa un estat pendent amb el context imprescindible perquè recepció pugui resoldre’l. Una frase clara pot ser «Ara mateix no puc verificar la cita. Deixo la petició a recepció perquè te la confirmi», sempre que aquest canal estigui operatiu.

## Proves que val la pena fer amb l’agenda de prova

- Fes dues trucades alhora i accepta la mateixa franja. Comprova que només es crea una cita i que l’altra persona rep alternatives.
- Interromp la connexió després que el calendari desi l’esdeveniment. En recuperar-la, verifica que el mateix intent es reconcilia amb la cita existent.
- Prova un error de consulta de disponibilitat, una cita que travessa el descans i una expressió ambigua com «cap a les set».
- Canvia d’idioma a mitja trucada i comprova que es mantinguin el servei, la data i la franja.
- Penja mentre es desa la cita. Comprova l’estat real al registre i com en farà el seguiment l’equip si queda pendent.

Revisa junts l’àudio de prova i el resultat a l’agenda. Anota confirmacions sense cita, cites duplicades, conflictes detectats i casos pendents. Comença amb permisos limitats a les operacions que has provat. La [matriu de permisos per a agents d’IA](/blog/matriu-permisos-agents-ia-llegir-proposar-executar/) ajuda a separar consultes, propostes i accions.

Si la teva empresa rep cites per telèfon i vols provar un flux amb una agenda real, podem definir amb tu el servei pilot, les regles de disponibilitat i les proves de recuperació. [Automatitzacions amb IA de VBG Labs](/automatitzacions/).
