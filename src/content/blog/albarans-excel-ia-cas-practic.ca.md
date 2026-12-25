---
title: "Dels albarans a Excel amb IA: un cas pràctic amb revisió de cada línia"
description: "Com automatitzar el pas d'albarans a Excel amb IA, amb un exemple de dues línies, control de duplicats i comprovació de quantitats i unitats."
slug: "albarans-excel-ia-cas-practic"
lang: "ca"
translationGroup: "ai-delivery-notes-to-excel"
category: "Cas pràctic d'automatització amb IA"
date: 2026-12-25
relatedSlugs: ["extraccio-dades-documents-ia-guia-pimes", "matriu-revisio-humana-automatitzacions-ia-bloquejar-revisar-mostrejar", "mesurar-automatitzacio-ia-metriques-qualitat-cost"]
---

Per passar albarans a Excel amb IA, fes que el model proposi la capçalera i les línies del document. Desa les propostes en una cua de revisió i publica al full de treball només les dades que hagin passat les comprovacions. Cada fila ha de poder tornar a la pàgina del PDF o de la foto original. Així, quan una quantitat queda sota la columna equivocada, es pot detectar i corregir abans que arribi al registre de recepcions.

## El punt de partida: una carpeta i dos fulls

Imaginem un petit negoci que rep albarans en PDF i fotografies de paper. Vol consultar què ha rebut per proveïdor, referència i dia. El circuit acaba en un llibre d'Excel verificat. Les actualitzacions d'estoc, la conciliació amb factures i els avisos a proveïdors queden fora del pilot.

Utilitzarem dos fulls amb funcions diferents:

| Full | Una fila per… | Camps imprescindibles |
| --- | --- | --- |
| Albarans | Document aprovat | Identificador intern, proveïdor, número original, data i enllaç amb accés restringit a l'arxiu |
| Línies | Posició del document | Identificador de l'albarà, posició, referència, descripció, quantitat, unitat i pàgina |

La cua provisional va separada dels fulls que fa servir el negoci. Això permet revisar l'albarà sencer abans que cap línia aparegui a l'informe. Conserva el número original i les referències com a text. Si Excel converteix `0042` en `42`, pots perdre part de l'identificador del proveïdor.

## Un exemple amb dues línies

Prenem un albarà fictici, **A-0042**, d'un proveïdor de materials d'embalatge. A la primera línia hi ha sis caixes d'un article. A la segona, la foto mostra dotze unitats, però el model proposa dues unitats perquè no distingeix el primer dígit.

| Línia | Referència | Proposta de la IA | Decisió de revisió |
| --- | --- | --- | --- |
| 1 | BX-01 | 6 caixes | Confirmar amb el document |
| 2 | ET-02 | 2 unitats | Comprovar la pàgina i corregir a 12 unitats |

La revisió conserva la proposta inicial, el valor corregit i qui l'ha aprovat. La quantitat del document continua sent de sis caixes. Per convertir-les a peces caldria una equivalència validada per a aquella referència. Si el primer dígit segueix sense llegir-se, es deixa pendent i es demana una còpia millor.

Amb albarans de diverses pàgines, comprova que hi siguin totes abans d'aprovar. Assigna a cada fila la seva pàgina i posició, i vigila les capçaleres repetides, els subtotals i les línies que continuen a la pàgina següent. Un número amb el format esperat encara pot pertànyer a una altra columna.

## Què fa la IA i què comprova l'automatització

La IA identifica una taula quan canvia el format del proveïdor i associa els fragments visibles als camps esperats. Per a PDF amb text pots començar amb extracció directa. Per a fotos o escanejos pots provar OCR o un model que analitzi imatges. La [guia d'extracció documental amb IA](/blog/extraccio-dades-documents-ia-guia-pimes/) ajuda a triar segons la qualitat i varietat dels documents.

Demana al model una llista de línies i, per a cada camp crític, el text que ha llegit i la pàgina. Si el model té dubtes, ha de poder deixar un camp buit. Les comprovacions posteriors han de poder funcionar amb regles explícites:

- El número d'albarà i el proveïdor han d'estar identificats.
- Una quantitat ha de poder-se interpretar en el format esperat. Conserva el text original quan hi hagi comes o punts ambigus.
- La referència del proveïdor només es vincula a una referència interna amb una correspondència aprovada.
- Els signes negatius, les devolucions i les unitats noves es deriven a revisió.
- Una línia sense evidència llegible queda pendent encara que el model indiqui que n'està segur.

El perfil d'IA generativa del NIST ofereix un marc voluntari per planificar l'avaluació i documentar errors. Per a aquest pilot, la prova més útil és comparar les línies amb el document i registrar les discrepàncies per camp. [Referència: NIST AI 600-1](https://www.nist.gov/publications/artificial-intelligence-risk-management-framework-generative-artificial-intelligence).

## Evita duplicats abans d'escriure a Excel

Si el mateix arxiu entra dues vegades, el registre d'entrada pot recuperar el processament anterior. A més, contrasta el proveïdor i el número d'albarà normalitzat conservant l'original. Si coincideixen però el contingut és diferent, deriva el cas a revisió. Pot ser una nova còpia, una rectificació o una numeració reutilitzada.

Utilitza un identificador intern estable per a l'albarà i una clau estable per a cada línia aprovada. L'exportació ha de poder repetir-se sense afegir files. Per a un pilot senzill, genera el llibre sencer a partir del registre aprovat i substitueix la versió anterior només quan el fitxer nou estigui complet. Si el llibre conté anotacions manuals, conserva-les en un fitxer diferent durant el pilot.

## Quan té sentit ampliar el pilot

- [ ] Inclou documents de diversos proveïdors, fotos, PDF i albarans amb més d'una pàgina.
- [ ] Guarda el valor original, l'evidència i la correcció dels camps crítics.
- [ ] Prova un arxiu repetit, una còpia amb un nom diferent i una exportació interrompuda.
- [ ] Compta les línies perdudes o sobrants, les errades d'unitat i les correccions de quantitat.
- [ ] Mesura el temps total amb revisió i reprocessaments i compara'l amb la transcripció manual.
- [ ] Assigna una persona responsable dels pendents i un criteri d'aturada si s'exporta una quantitat incorrecta.

La [matriu de revisió humana](/blog/matriu-revisio-humana-automatitzacions-ia-bloquejar-revisar-mostrejar/) ajuda a decidir quins controls conservar quan ampliïs el pilot. Si acumules albarans en formats diferents, el primer pas pot ser definir què ha d'extreure el model, qui valida les excepcions i com ha de quedar el llibre. [Automatització documental amb IA de VBG Labs](/serveis/automatitzacio-documental-ia/).
