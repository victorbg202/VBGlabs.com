---
title: "Extracció de dades de documents amb IA: guia pràctica per a pimes"
description: "Com convertir PDF, imatges i formularis variables en dades estructurades amb IA, regles, evidència i revisió humana."
slug: "extraccio-dades-documents-ia-guia-pimes"
lang: "ca"
translationGroup: "ai-document-data-extraction-small-business-guide"
category: "Guia pràctica d'IA"
date: 2026-11-30
relatedSlugs: ["comparar-models-ia-extraccio-documental", "albarans-excel-ia-cas-practic", "automatitzar-factures-rebudes-ia-revisio-humana", "ia-o-regles-matriu-decidir-automatitzacio", "checklist-proves-assistent-ia-abans-produccio", "automatitzar-bustia-compartida-ia-cas-practic", "calculadora-cost-automatitzacio-ia-cas"]
---

L'extracció de dades de documents amb IA permet transformar PDF, imatges escanejades i formularis variables en camps estructurats que una empresa pot revisar i utilitzar. Un sistema fiable no es limita a “llegir el document”: classifica el tipus, extreu només les dades necessàries, conserva l'evidència, aplica regles exactes i envia les excepcions a una persona. La IA interpreta; les regles validen; l'equip decideix què pot avançar.

## OCR, IA documental i automatització no són el mateix

Un OCR converteix píxels en text. És útil, però no sempre sap si `30/11/2026` és la data d'emissió, una data de servei o el límit d'una oferta. Tampoc resol per si sol una taula partida entre dues pàgines o dos camps amb noms diferents però el mateix significat.

La IA documental afegeix comprensió de l'estructura: pot classificar un fitxer, identificar camps, relacionar etiquetes i valors o reconstruir taules. La documentació oficial de [Google Document AI](https://docs.cloud.google.com/document-ai/docs/overview) descriu precisament aquestes capes de classificació, divisió i extracció estructurada. Però obtenir un JSON encara no completa el procés.

L'automatització comença quan aquesta sortida es valida i es connecta amb una cua, una carpeta, un ERP o una aplicació. Si el sistema no sap què fer amb un camp absent, una lectura dubtosa o un document desconegut, només ha traslladat la feina manual a un altre lloc.

## Quan té sentit extreure dades amb IA

El cas encaixa quan arriben documents de manera repetida, els formats varien i les dades alimenten un pas posterior. Per exemple:

- albarans de proveïdors amb dissenys diferents;
- ordres de treball i informes de servei;
- sol·licituds, formularis o certificats;
- comandes rebudes per PDF;
- justificants, contractes o fitxes tècniques.

No cal que el volum sigui enorme. Sí que ha d'existir una feina repetible, un resultat observable i una persona responsable de les excepcions. Si tots els documents segueixen una plantilla fixa, potser n'hi ha prou amb un parser o unes regles. La [matriu per decidir entre IA i regles](/blog/ia-o-regles-matriu-decidir-automatitzacio/) ajuda a separar interpretació i comprovacions deterministes.

## Defineix la sortida abans de triar el model

El primer document important no és un PDF de mostra, sinó el contracte de sortida: què ha de retornar el sistema i per a què s'utilitzarà.

| Element | Pregunta que cal respondre |
| --- | --- |
| Tipus documental | Quines categories admetem i quines rebutgem? |
| Camps | Quins valors necessita realment el pas següent? |
| Format | Data ISO, moneda, unitat, identificador o text lliure? |
| Obligació | Quin camp és imprescindible i quin pot quedar buit? |
| Evidència | A quina pàgina i zona apareix cada valor? |
| Validació | Quines regles ha de superar? |
| Excepció | Qui revisa el cas i quines accions pot fer? |

Extreure tot “per si de cas” encareix la revisió i augmenta l'exposició de dades. És millor començar pels camps que desencadenen una acció concreta. La [fitxa de procés d'una pàgina](/blog/fitxa-proces-una-pagina-abans-automatitzar/) serveix per documentar entrada, resultat, responsable i excepcions.

## Un flux fiable, pas a pas

### 1. Captura el fitxer i el seu context

Conserva l'original, el nom, el canal d'entrada, la data de recepció i un identificador únic. Si arriba per correu, guarda la relació amb el missatge i els adjunts. Aquesta traçabilitat permet comparar la dada proposada amb la font i evitar processar dues vegades el mateix document.

### 2. Comprova que es pot processar

Abans de cridar cap model, valida format, mida, nombre de pàgines, protecció amb contrasenya i qualitat mínima. Separa fitxers corruptes, pàgines girades o documents que contenen diversos expedients. “No processable” és un resultat vàlid; inventar una sortida no ho és.

### 3. Classifica abans d'extreure

Cada categoria necessita camps i regles diferents. Un informe de servei no s'ha de tractar com un albarà. La classificació també ha d'admetre `desconegut`: forçar cada entrada dins d'una categoria coneguda oculta errors.

### 4. Extreu valors amb evidència

Per cada camp, conserva el valor normalitzat, el text original, la pàgina i, si el motor ho permet, la zona del document. Això redueix el temps de revisió i fa possible investigar errors.

Els motors comercials retornen puntuacions de confiança, però no són una garantia. Microsoft explica que la confiança d'una paraula i la d'un parell clau-valor poden ser diferents i recomana [interpretar-les i avaluar-les amb dades del cas real](https://learn.microsoft.com/en-us/azure/ai-services/document-intelligence/concept/accuracy-confidence). Utilitza la confiança per encaminar casos, no com a substitut d'una comprovació.

### 5. Valida amb regles fora del model

Les dates possibles, els identificadors, les sumes, els catàlegs coneguts i les coincidències amb registres interns s'han de comprovar de manera determinista. També convé detectar camps contradictoris: un total correcte no compensa una referència de comanda inexistent.

### 6. Envia les excepcions a una cua útil

La cua ha d'explicar el motiu: “falta número d'ordre”, “data futura”, “dues lectures possibles” o “categoria desconeguda”. La persona revisora ha de poder confirmar, corregir, reclassificar o rebutjar. Les correccions s'han de conservar per mesurar patrons, no per prometre que el sistema aprendrà automàticament.

### 7. Executa només l'acció autoritzada

Després de validar, el flux pot preparar un registre, canviar el nom d'un fitxer o generar un esborrany d'importació. No hauria d'aprovar pagaments, acceptar condicions contractuals ni prendre decisions sensibles perquè hagi llegit un document amb confiança alta.

## Tracta el document com una entrada no fiable

Un PDF o una imatge poden contenir instruccions dirigides al model, fins i tot text ocult. L'[OWASP LLM Prompt Injection Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/LLM_Prompt_Injection_Prevention_Cheat_Sheet.html) recomana separar les dades externes de les instruccions, limitar permisos, validar arguments fora del model i exigir aprovació per a accions de risc.

En un extractor, això significa que el component que llegeix documents no necessita permís per enviar correus, modificar registres o accedir a secrets. La seva feina és proposar dades estructurades. Les accions posteriors passen per regles i permisos independents.

També cal assumir que un model generatiu pot produir una dada plausible però falsa. El [perfil de riscos de IA generativa del NIST](https://www.nist.gov/publications/artificial-intelligence-risk-management-framework-generative-artificial-intelligence) inclou aquesta confabulació entre els riscos que s'han de mesurar i gestionar. Per això l'original i l'evidència no són detalls tècnics: formen part del control.

## Exemple: ordres de treball d'una empresa de manteniment

Imaginem una empresa que rep ordres de treball, albarans i informes de servei. El pilot classifica cada fitxer i, per a les ordres de treball, proposa client, ubicació, equip, data sol·licitada i referència. Les regles comproven que el client existeix, que la data és vàlida i que la referència no està duplicada.

Els casos consistents queden preparats per revisar; els documents desconeguts o amb camps crítics absents entren en una cua amb la zona exacta que cal mirar. El pilot no crea una visita definitiva ni factura res. Primer mesura si la classificació, els camps i les excepcions són prou fiables.

## Com provar el pilot sense autoenganyar-se

Prepara una mostra representativa amb formats habituals i difícils: escanejos, fotografies, taules, diverses pàgines, camps buits, idiomes diferents i documents fora d'abast. Separa els casos de configuració dels de prova perquè no s'avaluï el sistema amb els mateixos exemples utilitzats per ajustar-lo.

Mesura, com a mínim:

- classificació correcta per tipus documental;
- exactitud camp per camp, prioritzant els crítics;
- percentatge de documents enviats a revisió i motiu;
- correccions humanes i falsos casos “vàlids”;
- temps de revisió i cost per document útil;
- errors de la integració i casos sense responsable.

La [checklist de proves d'un assistent d'IA](/blog/checklist-proves-assistent-ia-abans-produccio/) aporta casos de permisos, abstenció, fonts i fallades que també són útils aquí.

## Quan no automatitzaria encara

No començaria si ningú pot definir els camps, les excepcions o la decisió posterior; si els originals no es poden conservar; o si una lectura incorrecta executaria una acció irreversible. Tampoc si el problema real és que cada equip utilitza un procés diferent.

Una bona extracció documental amb IA no elimina el criteri: fa visible què ha llegit el sistema, què ha comprovat i què necessita una persona. Si vols convertir una família concreta de documents en un flux revisable, el servei d'[automatització documental amb IA](/serveis/automatitzacio-documental-ia/) de VBG Labs pot definir camps, evidència, regles, cua d'excepcions i integració amb les eines que ja utilitzes.

## Referències tècniques

- [Google Cloud: Document AI overview](https://docs.cloud.google.com/document-ai/docs/overview).
- [Microsoft: interpretació de precisió i confiança en Document Intelligence](https://learn.microsoft.com/en-us/azure/ai-services/document-intelligence/concept/accuracy-confidence).
- [NIST: Generative AI Profile](https://www.nist.gov/publications/artificial-intelligence-risk-management-framework-generative-artificial-intelligence).
- [OWASP: LLM Prompt Injection Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/LLM_Prompt_Injection_Prevention_Cheat_Sheet.html).
