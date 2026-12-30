---
title: "Claude estrena respostes que es poden reprendre: què canvia per a les automatitzacions amb IA"
description: "La beta de Claude permet reprendre algunes respostes llargues. Quan convé provar-la, com gestionar els intents i què mesurar."
slug: "claude-respostes-reprenibles-automatitzacions-ia"
lang: "ca"
translationGroup: "claude-resumable-messages-ai-automation"
category: "Actualitat d'IA aplicada"
date: 2026-12-30
relatedSlugs: ["mesurar-automatitzacio-ia-metriques-qualitat-cost", "matriu-permisos-agents-ia-llegir-proposar-executar"]
---

Anthropic va llançar el **22 de desembre de 2026** la beta de *Resumable Messages* per a l’API de Claude. Si una resposta llarga s’atura en una pausa compatible, l’aplicació pot reprendre el mateix torn amb el testimoni que retorna l’API. Per a una pime que genera informes llargs amb IA, pot valer la pena provar-ho si ara sovint ha de tornar a generar feina a mig fer. [Notes de llançament d’Anthropic](https://platform.claude.com/docs/en/release-notes/overview#december-22-2026).

## Què es reprèn amb aquesta beta

La unitat de treball és un torn de l’assistent, que ara es pot repartir entre diverses peticions. Segons la [documentació de Resumable Messages](https://platform.claude.com/docs/en/build-with-claude/resumption), el límit de sortida, el temps màxim del servidor o una pausa del torn poden donar lloc a un testimoni de represa. La integració torna a enviar el testimoni i els blocs complets que ha rebut, i el model continua. L’API torna a emetre els blocs que havien quedat a mitges. En una interfície que mostra el text a mesura que es genera, cal controlar que aquest fragment només aparegui una vegada.

És una funció de la Messages API. Abans d’incloure-la en un pilot, comprova la taula de compatibilitat per al model, la plataforma i les opcions que utilitzes. Algunes peticions no retornen cap testimoni, i un tall abans de rebre’l no ofereix un punt des d’on reprendre aquella pausa. La documentació indica que el testimoni caduca al cap de **24 hores** i que cal conservar el més recent. Si un informe queda pendent tot el cap de setmana, necessites una manera de recuperar la feina fora d’aquesta finestra. [Límits i bones pràctiques de la beta](https://platform.claude.com/docs/en/build-with-claude/resumption#best-practices).

## Un informe que s’atura abans d’acabar

Imaginem una empresa de manteniment que prepara un resum mensual a partir de parts de feina ja revisats. Demana al model que redacti incidències repetides, accions pendents i preguntes per a la reunió. Els recomptes els calcula el sistema a partir del registre. El model en prepara l’explicació amb referències als parts.

Si la generació s’atura a mitja secció i arriba un testimoni vàlid, l’aplicació pot conservar els blocs complets i reprendre el torn. El resultat continua sent un esborrany fins que es comproven les seccions, les fonts i les xifres. Si falta el testimoni o ha caducat, es pot tornar a generar només la secció pendent si els documents, les instruccions i l’estat del treball s’han guardat per separat.

Per a un flux que ja divideix els informes en seccions breus i desa cadascuna, aquesta segona via pot ser suficient. La beta té més sentit quan el model necessita mantenir el fil d’una resposta llarga i el cost de tornar a començar és rellevant. L’exemple és il·lustratiu.

## Separa el torn del model de les accions de l’empresa

La represa indica on ha quedat la generació. Si el flux també desa documents, crea tasques o avisa algú, registra cada acció en l’aplicació amb un identificador estable i el resultat comprovat. Un informe pot continuar encara que la tasca de seguiment ja existeixi. Abans de crear-la, consulta el registre d’accions o el sistema de destinació.

Una primera prova pot acabar en una carpeta d’esborranys. Guarda per separat els documents d’entrada, les seccions validades i l’estat de cada acció. Limita qui pot accedir a les dades temporals necessàries per reprendre el torn. Si s’arriba al límit de temps o de cost, deixa una feina pendent amb un responsable. La [matriu de permisos per a agents d’IA](/blog/matriu-permisos-agents-ia-llegir-proposar-executar/) ajuda a decidir quan el model pot consultar, proposar o executar.

## Com decidir si compensa

Compara el flux actual i la beta amb la mateixa mostra d’informes. Inclou casos ordinaris, un informe que sovint queda tallat i una prova en què la represa no disposa de testimoni. Mesura quants informes arriben complets a revisió, quants minuts necessita l’equip per corregir-los i què costa cada informe acceptat. Inclou les peticions de represa: Anthropic indica que compten la sortida anterior com a entrada. [Consideracions de cost de la beta](https://platform.claude.com/docs/en/build-with-claude/resumption#considerations).

Posa un màxim de represes per torn abans de la prova i verifica que l’esborrany incomplet es pugui recuperar. Si les pauses són rares, pots mantenir el flux actual. Si les interrupcions són freqüents i la prova redueix les repeticions sense augmentar les correccions, tens base per ampliar-la. La [guia de mètriques d’una automatització amb IA](/blog/mesurar-automatitzacio-ia-metriques-qualitat-cost/) recull mesures de qualitat, cost i treball de revisió.

Si tens informes o processos documentals amb IA que queden a mitges, podem revisar on es perd la feina i comparar una represa amb un flux per seccions i punts de control. [Automatitzacions amb IA de VBG Labs](/automatitzacions/).

## Fonts

- [Anthropic: notes de la plataforma Claude, 22 de desembre de 2026](https://platform.claude.com/docs/en/release-notes/overview#december-22-2026)
- [Anthropic: Resumable Messages, disponibilitat, límits i cost](https://platform.claude.com/docs/en/build-with-claude/resumption)
