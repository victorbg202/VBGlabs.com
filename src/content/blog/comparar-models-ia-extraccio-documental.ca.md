---
title: "Com comparar dos models d’IA per extreure dades de documents"
description: "Una prova comparativa per triar un model d’IA documental amb els teus fitxers, errors per camp, temps de revisió i cost per document acceptat."
slug: "comparar-models-ia-extraccio-documental"
lang: "ca"
translationGroup: "compare-ai-models-document-extraction"
category: "Comparativa d'automatització amb IA"
date: 2027-01-01
relatedSlugs: ["extraccio-dades-documents-ia-guia-pimes", "mesurar-automatitzacio-ia-metriques-qualitat-cost"]
---

Per triar entre dos models d’IA que extreuen dades de documents, dona’ls els mateixos fitxers i compara les seves respostes amb dades comprovades per una persona. Compta els errors per camp i calcula què costa un document que ha passat la revisió. Si un model és barat per petició però obliga l’equip a corregir quantitats en cada albarà, aquest temps pot canviar la decisió.

## Prepara una mostra que s’assembli a la feina real

Tria un sol procés per començar: registrar albarans, llegir parts d’intervenció o preparar factures rebudes per revisar. Defineix quins camps necessita la sortida. En un albarà poden ser el número, el proveïdor i la data, a més de la referència, la quantitat i la unitat de cada línia. Acorda també quins errors obliguen a aturar l’exportació. Llegir malament una quantitat té un impacte diferent d’escriure una descripció amb un accent de menys.

Prepara fitxers dels formats habituals i inclou els casos que ja fan perdre temps: fotografies fosques, taules que continuen a la pàgina següent i camps absents. Fes servir documents autoritzats per a la prova i retira les dades que no siguin necessàries. Marca els valors correctes abans de veure què extreu cada model. Anota la pàgina i la línia quan un valor pugui correspondre a més d’un article.

Reserva alguns documents per a la prova final. Si fas servir una plantilla per ajustar les instruccions, guarda'n una altra per veure si el resultat es manté amb un format que el model no ha vist com a exemple. La [guia d’extracció documental amb IA](/blog/extraccio-dades-documents-ia-guia-pimes/) explica com preparar les entrades i les sortides.

## Dona a tots dos models la mateixa feina

Fixa l’esquema de sortida, els camps obligatoris i la instrucció per a una dada que no es pot llegir. Per exemple, pots demanar que el model deixi el camp buit i indiqui quina pàgina cal revisar. Mantén la mateixa preparació de fitxers i les mateixes regles de validació si vols aïllar l’efecte del model. Anota la versió del model i els ajustos de cada execució.

Si una proposta inclou el seu propi OCR o fa servir una resolució diferent, també la pots comparar. En aquest cas, compara els dos fluxos sencers i compta el cost de cada etapa. Prova primer uns quants documents per detectar problemes de format. Després fixa la configuració i executa la mostra reservada amb les dues opcions.

## Revisa els camps i les línies

Compta coincidències, valors que falten i valors incorrectes o afegits. Fes les comprovacions camp per camp. Google Cloud descriu aquesta manera de contrastar prediccions i anotacions de prova en la seva [guia d’avaluació de Document AI](https://docs.cloud.google.com/document-ai/docs/evaluate). Pots aplicar el mateix principi amb un full de càlcul i els models que ja utilitzes.

Acorda abans quan dues representacions són equivalents, com ara una data en dos formats. Conserva els zeros inicials d’un codi i comprova si una quantitat correspon a caixes o a unitats. En taules, verifica que cada valor s’hagi assignat a la línia correcta. Una quantitat que apareix al document esdevé un error si s’atribueix a l’article del costat.

Per a la decisió final, compta per separat els errors crítics que permetrien exportar una dada equivocada. Registra també els casos que el sistema envia correctament a revisió. En un document il·legible, identificar que cal una persona pot ser la sortida esperada.

## Calcula el cost per document acceptat

Suma el cost de preparar els fitxers, les peticions al model, els reintents i el temps de revisió. Divideix-lo pels documents que compleixen el criteri d’acceptació al final de la prova. Inclou el temps i les peticions dels casos que han quedat pendents o rebutjats en el numerador. Si no s’accepta cap document, informa del cost de la prova i del nombre de casos fallits.

En aquest **exemple fictici**, els dos fluxos processen els mateixos 30 documents. La revisió es valora a 24 € per hora. La columna de processament ja inclou els reintents. Els imports serveixen per mostrar el càlcul.

| Flux | Processament | Revisió | Documents acceptats | Cost per acceptat |
| --- | ---: | ---: | ---: | ---: |
| Model A | 6 € | 60 min · 24 € | 24 | 1,25 € |
| Model B | 12 € | 30 min · 12 € | 28 | 0,86 € |

El model B és més car en la fase de processament, però en aquesta mostra surt més econòmic per document acceptat. Abans de decidir, mira si algun dels dos deixa passar errors crítics i revisa en quins formats es concentren. Una mostra inicial et serveix per detectar patrons i preparar una prova més àmplia. La [guia de mètriques d’automatització amb IA](/blog/mesurar-automatitzacio-ia-metriques-qualitat-cost/) dona més context sobre com mesurar qualitat, cost i revisió.

Si tens documents que ara es transcriuen a mà, podem definir els camps amb el teu equip i fer una comparativa amb una mostra representativa abans d’escollir el model. [Automatitzacions amb IA de VBG Labs](/automatitzacions/).
