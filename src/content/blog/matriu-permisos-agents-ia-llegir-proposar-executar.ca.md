---
title: "Matriu de permisos per a agents d'IA: què poden llegir, proposar o executar"
description: "Una eina pràctica per definir l'autonomia d'un agent d'IA segons les dades, les accions, el risc, l'aprovació humana i la traçabilitat."
slug: "matriu-permisos-agents-ia-llegir-proposar-executar"
lang: "ca"
translationGroup: "ai-agent-permissions-matrix-read-propose-act"
category: "Eina per a agents d'IA"
date: 2026-12-11
relatedSlugs: ["agents-ia-pimes-actuar-eines", "checklist-proves-assistent-ia-abans-produccio", "automatitzar-bustia-compartida-ia-cas-practic", "alfabetitzacio-ia-empreses-que-documentar", "matriu-revisio-humana-automatitzacions-ia-bloquejar-revisar-mostrejar", "agent-gemini-google-workspace-business-pimes-revisar-activar"]
---

Un agent d'IA no hauria de rebre un únic permís genèric per “accedir a les eines”. Cal separar què pot consultar, què pot preparar, què pot modificar i què pot executar davant de tercers. Aquesta matriu permet definir l'autonomia per acció, no per producte: combina dades, impacte, aprovació humana, registre i recuperació. El resultat és un mapa de permisos que una pime pot utilitzar per dissenyar un pilot, revisar una proposta o limitar un agent que ja està en proves.

## Per què el rol d'usuari no és suficient

Connectar un agent al correu, al calendari o a una aplicació de gestió no explica què hi pot fer. “Accés al correu” pot significar llegir una safata concreta, cercar qualsevol missatge, crear un esborrany, enviar-lo o eliminar-lo. El risc canvia molt entre una acció i la següent.

També convé separar la capacitat del model del permís real. L'agent pot saber redactar una resposta, però això no implica que hagi de poder enviar-la. Pot detectar una data en un document, però no necessàriament modificar el calendari. La guia d'[agents d'IA connectats a eines](/blog/agents-ia-pimes-actuar-eines/) explica l'arquitectura general; aquesta matriu serveix per convertir-la en decisions concretes.

## Els cinc nivells d'autonomia

Utilitza aquests nivells per a cada acció del procés. Un mateix agent pot tenir nivell 2 per al correu i nivell 0 per a facturació.

| Nivell | Què fa l'agent | Exemple | Control mínim |
| --- | --- | --- | --- |
| **0. Sense accés** | No rep la dada ni pot cridar l'eina | No veu nòmines ni credencials | Separació tècnica i prova de denegació |
| **1. Consulta** | Llegeix fonts autoritzades, sense canvis | Cerca una política interna | Filtre de fonts, identitat i registre de consulta |
| **2. Proposta** | Prepara una sortida sense aplicar-la | Redacta un correu o proposa una cita | Evidència visible i revisió humana |
| **3. Acció reversible** | Aplica canvis limitats que es poden desfer | Afegeix una etiqueta o crea una tasca | Límits, registre, notificació i desfer |
| **4. Acció amb impacte extern** | Envia, confirma, publica o modifica dades sensibles | Envia un pressupost o confirma una reserva | Aprovació explícita, validació fora del model i pla de recuperació |

El nivell 4 no significa “autonomia total”. Significa que l'acció té conseqüències externes o és difícil de revertir. En molts processos, el disseny correcte serà mantenir-la sempre sota aprovació humana.

## La matriu de permisos que has d'omplir

Fes una fila per acció, no una fila per aplicació. “Gmail” és massa ampli; “llegir correus de suport rebuts durant els darrers 30 dies” és verificable.

| Camp | Pregunta que has de respondre |
| --- | --- |
| **Acció exacta** | Què consulta, crea, modifica, envia o elimina? |
| **Dades i abast** | Quines carpetes, camps, dates, clients o documents pot utilitzar? |
| **Nivell** | Consulta, proposta, acció reversible o acció externa? |
| **Condicions** | Quan està permès i quins casos queden exclosos? |
| **Aprovació** | Qui revisa què i amb quina informació visible? |
| **Validacions** | Quines comprovacions exactes es fan fora del model? |
| **Límits** | Quantes accions, quin import, quins destinataris o quin horari? |
| **Registre** | Quina entrada, font, decisió, usuari i resultat es conserven? |
| **Recuperació** | Com s'atura, es desfà o es deriva el cas? |

No agrupis accions diferents en una sola fila. Llegir un contacte i actualitzar-lo necessiten permisos, proves i recuperació diferents.

## Com puntuar el risc abans de concedir autonomia

Valora cada acció de 0 a 2 en cinc dimensions:

- **sensibilitat de les dades:** pública, interna o personal/confidencial;
- **abast:** un cas, un conjunt limitat o accés ampli;
- **impacte extern:** cap, comunicació interna o conseqüència per a clients i proveïdors;
- **reversibilitat:** fàcil, parcial o difícil de desfer;
- **detectabilitat:** l'error es veu abans, poc després o pot quedar ocult.

No cal convertir-ho en una fórmula universal. La puntuació serveix per comparar accions del mateix procés i detectar on falten controls. Com a criteri de partida:

- **0–2 punts:** es pot provar en consulta, amb registre;
- **3–5 punts:** millor treballar en mode proposta o amb canvis reversibles;
- **6–8 punts:** aprovació humana obligatòria i límits estrictes;
- **9–10 punts:** redissenya l'acció, redueix l'abast o mantén-la fora de l'agent.

Una acció amb dades especialment sensibles o impacte legal pot exigir més control encara que la suma sigui baixa. La matriu ajuda a conversar; no substitueix una anàlisi jurídica o de protecció de dades.

## Exemple: agent d'IA per a una bústia compartida

Imaginem un agent que ajuda a gestionar consultes comercials. No cal donar-li el mateix nivell a tot el flux.

| Acció | Nivell inicial | Aprovació i límits |
| --- | --- | --- |
| Llegir missatges de `consultes@` | 1 | Només missatges nous; exclou carpetes personals |
| Classificar motiu i urgència | 2 | Mostra el text que justifica la proposta |
| Extreure nom, empresa i necessitat | 2 | Camps editables i font visible |
| Crear una tasca al CRM | 3 | Sense canviar etapa ni valor; evita duplicats |
| Preparar una resposta | 2 | Esborrany amb dades utilitzades i avisos |
| Enviar la resposta | 4 | Aprovació d'una persona i destinatari confirmat |
| Eliminar o arxivar el missatge | 0 al pilot | Fora d'abast fins que el procés estigui validat |

Aquest disseny ja aporta valor: ordena l'entrada i prepara feina sense convertir un error de classificació en un correu enviat. El [cas pràctic de la bústia compartida](/blog/automatitzar-bustia-compartida-ia-cas-practic/) mostra com combinar IA, regles i revisió sense activar l'enviament automàtic.

## Quatre controls que no s'han de delegar al mateix model

### 1. Identitat i abast de les dades

El sistema ha de filtrar fonts segons l'usuari i el cas abans d'enviar context al model. No confiïs que una instrucció de text impedeixi accedir a una carpeta o a un client.

### 2. Arguments de les eines

Valida destinataris, identificadors, imports, formats i límits amb codi o regles deterministes. L'agent pot proposar els valors; una capa separada ha de comprovar si són admissibles.

### 3. Aprovació de l'acció exacta

La persona ha de veure què passarà: destinatari, contingut, registre afectat i dades utilitzades. Un botó genèric d'“aprovar” sense aquests detalls crea una falsa sensació de control.

### 4. Registre i aturada

Conserva l'entrada, les fonts, la proposta, les validacions i el resultat de l'acció. Defineix qui pot suspendre credencials o aturar la cua. El [perfil de risc d'IA generativa del NIST](https://www.nist.gov/publications/artificial-intelligence-risk-management-framework-generative-artificial-intelligence) recomana documentar l'ús, monitorar els sistemes i establir processos de resposta davant d'incidents. L'[AEPD resumeix per a assistents i agents](https://www.aepd.es/infografias/infografia-asistentes-agentes-ia.pdf) cinc preguntes útils: què poden veure, recordar i fer, on envien dades i si afecten tercers.

## Com portar la matriu a un pilot

1. Tria una sola família de casos i descriu el resultat útil.
2. Enumera totes les lectures i accions, inclosos errors, reintents i derivacions.
3. Assigna nivell, risc, límits i responsable a cada fila.
4. Comença un nivell per sota del que voldries automatitzar.
5. Prepara casos normals, ambigus, incomplets i maliciosos.
6. Mesura correccions, derivacions, errors i temps de revisió.
7. Amplia un permís només quan les proves justifiquin aquell canvi concret.

La [checklist de proves per a assistents d'IA](/blog/checklist-proves-assistent-ia-abans-produccio/) ajuda a validar fonts, permisos, abstenció i recuperació. Documenta també el responsable, les eines i les regles internes amb la guia d'[alfabetització en IA per a empreses](/blog/alfabetitzacio-ia-empreses-que-documentar/).

Si vols convertir aquesta matriu en un pilot amb abast, permisos i criteris de prova, la [consultoria d'IA](/consultoria/) de VBG Labs pot ajudar-te a definir-lo. Quan les accions ja estan delimitades, una [automatització amb IA](/automatitzacions/) pot implementar credencials mínimes, validacions, aprovació humana, registres i mecanismes d'aturada des del disseny.

