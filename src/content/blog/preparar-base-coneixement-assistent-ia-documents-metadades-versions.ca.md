---
title: "Com preparar una base de coneixement per a un assistent d'IA: documents, metadades i versions"
description: "Guia pràctica per ordenar documents, fragments, metadades, permisos i versions abans de connectar-los a un assistent d'IA amb RAG."
slug: "preparar-base-coneixement-assistent-ia-documents-metadades-versions"
lang: "ca"
translationGroup: "prepare-ai-assistant-knowledge-base-documents-metadata-versions"
category: "Guia pràctica d'IA"
date: 2026-12-21
relatedSlugs: ["rag-pimes-assistent-ia-documents", "rag-context-llarg-fine-tuning-assistents-ia", "checklist-proves-assistent-ia-abans-produccio", "mesurar-automatitzacio-ia-metriques-qualitat-cost"]
---

Per preparar una base de coneixement per a un assistent d'IA, no comencis pujant tota la carpeta compartida. Delimita primer quines preguntes ha de resoldre, tria les fonts vigents, assigna un responsable a cada document i conserva metadades de versió, permisos i procedència. Després divideix el contingut en fragments que mantinguin el significat, indexa només el que cada perfil pot consultar i prova la recuperació abans de valorar la resposta final de la IA.

## La base de coneixement no és una còpia de totes les carpetes

Un assistent amb RAG busca fragments relacionats amb una pregunta i els aporta al model per redactar la resposta. Si l'índex conté esborranys, duplicats i documents contradictoris, la cerca pot recuperar qualsevol d'ells amb aparença d'autoritat.

Comença amb un objectiu concret: per exemple, respondre dubtes interns sobre devolucions, localitzar instruccions d'instal·lació o consultar condicions d'un catàleg. La guia de [RAG per a pimes](/blog/rag-pimes-assistent-ia-documents/) ajuda a decidir si aquest enfocament encaixa. Aquí ens centrem en la feina documental que ve després.

Defineix també el perímetre amb preguntes reals:

- qui utilitzarà l'assistent i per a quina tasca;
- quines fonts poden sustentar una resposta;
- quines preguntes ha de derivar a una persona;
- quina informació no ha d'entrar a l'índex;
- quina font preval si dues versions discrepen.

Una col·lecció petita i coherent és millor pilot que milers d'arxius “per si de cas”.

## 1. Fes un inventari abans d'indexar

Crea una fila per document o font. No cal una eina complexa; un full de càlcul pot ser suficient per començar.

| Camp | Pregunta pràctica |
| --- | --- |
| Identificador | Com distingirem aquesta font encara que canviï el nom del fitxer? |
| Títol i tipus | És un manual, procediment, tarifa, FAQ o política? |
| Responsable | Qui confirma el contingut i aprova els canvis? |
| Estat | Esborrany, vigent, substituït o arxivat? |
| Versió i vigència | Des de quan és aplicable i quina versió reemplaça? |
| Audiència | Quins equips o rols poden consultar-lo? |
| Sensibilitat | Conté dades personals, contractuals o confidencials? |
| Origen | On és el document original que una persona pot obrir? |
| Actualització | Quin esdeveniment obliga a revisar-lo? |

No facis que la IA inventi aquests camps a partir del text si són controls del negoci. El responsable, la vigència i els permisos han de venir d'una font fiable i editable.

El [perfil d'IA generativa del NIST](https://www.nist.gov/publications/artificial-intelligence-risk-management-framework-generative-artificial-intelligence) recomana documentar la dependència de fonts de dades i la procedència del contingut. En una base RAG, això significa poder remuntar cada fragment al document, la versió i la ubicació originals.

## 2. Neteja sense perdre estructura

Abans de dividir documents, elimina elements que afegeixen soroll: capçaleres repetides, peus de pàgina, menús de navegació, marques d'aigua textuals o pàgines buides. Revisa també l'extracció de text dels PDF escanejats.

Però netejar no significa convertir-ho tot en un bloc pla. Conserva:

- títol, subtítols i jerarquia de seccions;
- taules amb la seva capçalera i unitats;
- llistes numerades quan l'ordre és important;
- avisos, excepcions i notes associades al pas correcte;
- pàgina, secció o àncora que permeti obrir l'origen.

Una taula separada de la seva capçalera o una excepció allunyada de la regla pot canviar el significat. Per a gràfics, esquemes o captures importants, decideix si cal una descripció validada o si la consulta ha de mostrar directament el document original.

## 3. Divideix per idees, no només per mida

La segmentació —o *chunking*— converteix cada document en peces recuperables. La documentació de [Microsoft sobre segmentació per a RAG](https://learn.microsoft.com/en-us/azure/search/vector-search-how-to-chunk-documents) explica que els fragments eviten truncaments i poden millorar la precisió de la cerca quan un document tracta diversos temes. La seva guia d'arquitectura recomana que cada fragment conservi, idealment, una idea o concepte coherent.

No hi ha una mida universal. Utilitza aquestes regles de partida:

1. Talla preferentment en títols, apartats o paràgrafs complets.
2. Mantén junts una regla i les seves condicions o excepcions.
3. No separis una fila de taula de les columnes que li donen significat.
4. Repeteix una mica de context només quan la idea travessa el límit.
5. Afegeix a cada fragment el títol del document i la secció pare.
6. Compara diverses mides amb les preguntes reals del pilot.

Fragments massa petits poden perdre el context; fragments massa grans poden barrejar temes i recuperar massa text irrellevant. La decisió correcta és la que troba el passatge que sosté la resposta, no la que produeix més vectors.

## 4. Utilitza metadades per filtrar abans de cercar

Les metadades no són només decoració per a la citació. Permeten reduir l'espai de cerca segons l'usuari i el cas. La documentació oficial d'[Azure AI Search sobre filtres](https://learn.microsoft.com/en-us/azure/search/search-filters) descriu l'ús de camps no vectorials per aplicar criteris, inclosos filtres de seguretat. Google Cloud també documenta [filtres de recuperació basats en metadades](https://docs.cloud.google.com/gemini/platform/build/rag-engine/use-metadata-search).

Per a una pime, un esquema mínim pot incloure:

| Metadada | Exemple d'ús |
| --- | --- |
| `source_id` | Tornar al document original |
| `title` i `section` | Mostrar una citació comprensible |
| `version` i `valid_from` | Excloure versions substituïdes |
| `status` | Recuperar només contingut vigent |
| `department` | Limitar la cerca a l'àrea rellevant |
| `allowed_roles` | Aplicar permisos abans de recuperar |
| `language` | Prioritzar la versió adequada |
| `sensitivity` | Excloure contingut no admès pel cas d'ús |

Els noms exactes depenen de la plataforma. El principi és estable: filtra la col·lecció abans de donar context al model. Una instrucció com “no mostris documents de direcció” no substitueix un control d'accés tècnic.

## 5. Tracta les versions com un flux, no com un camp

Guardar `versió 3` no resol què passa quan arriba la 4. Defineix el cicle complet:

1. El responsable aprova la nova font.
2. El sistema la processa en una zona de prova.
3. Es comproven text, fragments, metadades i permisos.
4. S'executen preguntes de regressió contra la versió nova.
5. Es publica el nou índex o conjunt de fragments.
6. La versió anterior queda exclosa de la cerca, però conserva traçabilitat.
7. Es registra data, responsable i resultat de la reindexació.

Evita sobreescriure silenciosament el document anterior. Si una resposta canvia, necessitaràs saber quina font estava activa. La [checklist de proves d'un assistent d'IA](/blog/checklist-proves-assistent-ia-abans-produccio/) inclou casos amb versions en conflicte, permisos i citacions verificables.

## 6. Separa tres proves diferents

Quan una resposta falla, identifica en quina capa ho ha fet:

- **Ingesta:** el text, la taula o la metadada no s'ha extret bé.
- **Recuperació:** la cerca no ha trobat el fragment correcte o ha inclòs una versió antiga.
- **Generació:** el fragment era correcte, però la resposta l'ha interpretat o citat malament.

Per a cada pregunta de prova, guarda la font esperada, el fragment que la sosté i si l'assistent ha de respondre o abstenir-se. Mesura primer si el passatge correcte apareix entre els resultats recuperats. Només després avalua la redacció. La guia per [mesurar una automatització amb IA](/blog/mesurar-automatitzacio-ia-metriques-qualitat-cost/) ajuda a separar fonamentació, errors crítics, revisió i cost.

## Exemple: procediments d'atenció al client

Imaginem una empresa amb una política general de devolucions, excepcions per família de producte i instruccions internes. El pilot no hauria d'indexar correus antics i totes les carpetes del departament.

Podria començar amb deu documents aprovats. Cada fragment conserva producte, mercat, data de vigència, rol autoritzat i enllaç a l'original. Les condicions generals i les excepcions queden en fragments separats però relacionats per metadades. Quan una pregunta no identifica el producte o recupera dues normes incompatibles, l'assistent no decideix: demana la dada que falta o deriva el cas.

És un exemple il·lustratiu, no un resultat de client. El valor del pilot és comprovar si la base recupera la norma correcta i evidencia els buits documentals.

## Checklist abans de connectar el model

- [ ] El cas d'ús i les preguntes estan delimitats.
- [ ] Cada font té identificador, responsable, estat i vigència.
- [ ] Esborranys, duplicats i versions substituïdes estan exclosos.
- [ ] La conversió conserva seccions, taules i referència a l'original.
- [ ] Els fragments mantenen idees, condicions i excepcions coherents.
- [ ] Les metadades permeten filtrar rol, estat, idioma i sensibilitat.
- [ ] Els permisos s'apliquen abans de la recuperació.
- [ ] Existeix un procés de publicació, reindexació i retirada.
- [ ] Les proves separen ingesta, recuperació i generació.
- [ ] Hi ha una persona responsable de revisar incidències i contingut caducat.

Una base de coneixement útil no és la que conté més documents, sinó la que recupera una font autoritzada, vigent i verificable per a la pregunta correcta. Si vols ordenar el cas d'ús, les fonts, els permisos i les proves abans d'invertir en una plataforma, la [consultoria d'IA](/consultoria/) de VBG Labs pot definir un pilot acotat. Quan la base ja està governada, una [automatització amb IA](/automatitzacions/) pot sincronitzar fonts, reindexar canvis, aplicar filtres i registrar les respostes.

## Fonts

- [NIST: Artificial Intelligence Risk Management Framework — Generative AI Profile](https://www.nist.gov/publications/artificial-intelligence-risk-management-framework-generative-artificial-intelligence)
- [Microsoft Learn: Chunk large documents for RAG and vector search](https://learn.microsoft.com/en-us/azure/search/vector-search-how-to-chunk-documents)
- [Microsoft Learn: Filters in Azure AI Search](https://learn.microsoft.com/en-us/azure/search/search-filters)
- [Google Cloud: Filter with metadata search](https://docs.cloud.google.com/gemini/platform/build/rag-engine/use-metadata-search)
