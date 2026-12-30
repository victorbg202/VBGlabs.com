---
title: "Com mesurar una automatització amb IA: 8 mètriques de qualitat, cost i control"
description: "Guia pràctica per saber si una automatització amb IA funciona: qualitat, errors crítics, abstenció, revisió humana, evidència, temps, cost i fiabilitat."
slug: "mesurar-automatitzacio-ia-metriques-qualitat-cost"
lang: "ca"
translationGroup: "measure-ai-automation-quality-cost-metrics"
category: "Guia pràctica d'IA"
date: 2026-12-07
relatedSlugs: ["claude-respostes-reprenibles-automatitzacions-ia", "checklist-proves-assistent-ia-abans-produccio", "calculadora-cost-automatitzacio-ia-cas", "checklist-encarregar-automatitzacio-ia-pressupost", "ia-o-regles-matriu-decidir-automatitzacio", "matriu-revisio-humana-automatitzacions-ia-bloquejar-revisar-mostrejar"]
---

Una automatització amb IA funciona quan produeix un resultat útil, amb un nivell d'error assumible, dins del temps i el cost previstos i amb les excepcions sota control. No n'hi ha prou que el model respongui bé en una demostració. Cal mesurar el procés complet: des de l'entrada fins a l'acció validada. Aquestes vuit mètriques permeten comparar el pilot amb la feina actual i decidir si convé ampliar-lo, corregir-lo o aturar-lo.

## Comença pel resultat, no per la precisió del model

“El model encerta un 92%” diu molt poc si no sabem què s'ha avaluat. Potser resumeix bé, però omet una condició important; potser extreu correctament nou camps i falla just l'import; o potser genera un bon esborrany que després necessita quinze minuts de revisió.

Defineix primer la unitat de treball: una consulta qualificada, una factura preparada per revisar, una resposta basada en documents o una cita proposada. Després fixa què significa que el cas està complet i quins errors el fan inacceptable. La [fitxa de procés d'una pàgina](/blog/fitxa-proces-una-pagina-abans-automatitzar/) ajuda a deixar clars entrada, resultat, responsable i excepcions.

El març de 2026, el NIST va remarcar que les proves prèvies no substitueixen el seguiment en condicions reals: després del desplegament poden aparèixer entrades noves, comportaments no deterministes i conseqüències que no eren visibles al laboratori. Per això recomana [monitorar el sistema desplegat](https://www.nist.gov/publications/challenges-monitoring-deployed-ai-systems-center-ai-standards-and-innovation), no només el model.

## Prepara un conjunt de casos abans de tocar la configuració

Reuneix una mostra representativa de casos reals, anonimitzats quan calgui. Inclou entrades habituals, casos difícils, informació incompleta, formats inesperats i exemples fora d'abast. Reserva una part que no s'utilitzi per ajustar prompts o regles: serà el conjunt de prova.

Cada cas ha de tenir:

- l'entrada original i el resultat esperat;
- els criteris que s'han de complir;
- els errors crítics i els tolerables;
- l'acció correcta quan falti informació;
- el temps i l'esforç humans actuals.

La documentació de Google sobre avaluació d'IA generativa diferencia mètriques deterministes, útils quan existeix una resposta exacta, i rúbriques, adequades per valorar aspectes com la qualitat o el seguiment d'instruccions. També tracta la [fonamentació respecte d'una font](https://docs.cloud.google.com/gemini-enterprise-agent-platform/models/determine-eval) com una mètrica específica. No cal utilitzar aquella plataforma per aplicar el principi: cada criteri ha de tenir una manera observable de passar o fallar.

## Les 8 mètriques que convé seguir

### 1. Percentatge de casos completats correctament

És la mètrica principal: casos que arriben al resultat útil dividits pels casos processats. “Completat” no significa que el model hagi retornat text o JSON. Significa que la sortida compleix els criteris del procés i pot avançar.

Separa el resultat per tipus de cas, canal, idioma, proveïdor o format. Una mitjana global pot ocultar que l'automatització funciona amb formularis web però falla amb correus lliures, o que tracta bé factures digitals però no escanejos.

### 2. Taxa d'errors crítics

No tots els errors tenen el mateix impacte. Una frase poc elegant no equival a enviar un missatge al destinatari incorrecte, inventar una dada contractual o associar un import a un proveïdor equivocat.

Classifica els errors abans de provar:

- **crític:** pot causar una acció incorrecta, exposició de dades o perjudici a una persona;
- **major:** impedeix completar el cas o exigeix refer bona part de la feina;
- **menor:** es corregeix ràpidament sense afectar la decisió.

Mesura cada categoria per separat. Un únic error crític pot justificar mantenir l'aprovació humana encara que la mitjana de qualitat sigui alta.

### 3. Abstenció i derivació correctes

Una bona automatització no ha de resoldre tots els casos. Ha de saber quan no té prou informació, quan el cas queda fora d'abast i qui l'ha de revisar.

Compta quatre resultats: resolt correctament, derivat correctament, resolt quan s'hauria d'haver derivat i derivat sense necessitat. Els dos últims revelen riscos diferents: excés de confiança i excés de prudència. La [checklist de proves d'un assistent d'IA](/blog/checklist-proves-assistent-ia-abans-produccio/) inclou casos per comprovar abstenció, permisos, fonts i recuperació davant de fallades.

### 4. Revisió i correcció humana

Registra quants casos necessiten revisió, quant dura i què es modifica. “Amb humà al circuit” no és una mètrica: cal saber si la persona només confirma una evidència clara o reconstrueix la resposta.

Pots separar:

- aprovació sense canvis;
- correcció menor;
- correcció substancial;
- rebuig o reprocessament.

Si el percentatge d'aprovació puja però el temps de revisió no baixa, potser la interfície mostra poca evidència o obliga a comprovar massa pantalles.

### 5. Evidència i fonamentació

Per a extracció documental o RAG, mesura si cada afirmació o camp important queda vinculat a una font correcta. No valoris només si la resposta “sona bé”. Comprova si cita el document adequat, si el fragment realment sosté la conclusió i si evita respondre quan la font no ho permet.

El [perfil de riscos d'IA generativa del NIST](https://www.nist.gov/publications/artificial-intelligence-risk-management-framework-generative-artificial-intelligence) recomana revisar fonts i citacions tant abans del desplegament com durant el seguiment. Conserva la versió de la font, perquè una base de coneixement també canvia.

### 6. Temps total fins al resultat útil

Mesura des que entra el cas fins que queda preparat, revisat o enviat. Inclou cues, reintents, espera d'integracions i revisió humana. La latència del model és només una part.

Compara la mediana i els casos lents amb la situació anterior. Una automatització que processa en segons però deixa excepcions dos dies en una cua no ha millorat el temps de resposta real.

### 7. Cost per cas útil

Suma consum del model, altres API, infraestructura, llicències, supervisió, correcció i manteniment. Divideix-ho pels casos que acaben amb un resultat vàlid, no per totes les crides realitzades.

Inclou reintents i casos fallits. La [calculadora de cost per cas d'una automatització amb IA](/blog/calculadora-cost-automatitzacio-ia-cas/) permet comparar escenaris de volum baix, esperat i alt. El cost per token és una entrada; el cost per resultat és la decisió de negoci.

### 8. Fiabilitat operativa i canvi

Registra errors de connexió, cues bloquejades, duplicats, límits de consum, temps d'inactivitat i canvis de versió. Separa els errors del model dels errors del flux. Si un proveïdor no respon, el sistema ha de conservar el cas i reprendre'l sense duplicar accions.

Compara periòdicament les mètriques per tipus d'entrada. Una baixada pot venir d'un model nou, un prompt, un canvi a la font documental o una nova manera de treballar dels usuaris. Sense versions i registres, totes aquestes causes semblen “la IA avui va pitjor”.

## Un quadre de comandament petit és suficient

No cal començar amb una plataforma complexa. Per a cada setmana o mes, una taula pot mostrar:

| Indicador | Resultat | Llindar | Tendència | Responsable |
| --- | ---: | ---: | --- | --- |
| Casos completats |  |  |  |  |
| Errors crítics |  |  |  |  |
| Derivacions correctes |  |  |  |  |
| Minuts de revisió |  |  |  |  |
| Casos amb evidència vàlida |  |  |  |  |
| Temps total |  |  |  |  |
| Cost per cas útil |  |  |  |  |
| Errors operatius |  |  |  |  |

Els llindars s'han d'acordar abans del pilot. Evita ajustar-los després per fer que el resultat sembli acceptable. Defineix també qui rep l'alerta, qui pot aturar el flux i quina condició permet ampliar-lo.

## Com decidir si s'amplia, es corregeix o s'atura

Amplia només si el conjunt de prova i els casos reals mantenen els errors crítics dins del límit, la revisió és assumible i el cost per resultat té sentit. Corregeix quan el problema està concentrat en una categoria, una font o una regla. Atura o redissenya quan ningú pot definir el resultat correcte, les excepcions no tenen responsable o l'estalvi depèn d'ignorar el temps de revisió.

No cal convertir cada criteri en una sola puntuació. Un 90% global pot ser excel·lent per preparar esborranys interns i inacceptable per executar accions irreversibles. El risc de l'acció determina el llindar i el nivell d'aprovació.

Si vols convertir un procés concret en un pilot mesurable, la [consultoria d'IA](/consultoria/) de VBG Labs pot definir casos de prova, mètriques, llindars i cost complet. Quan el resultat ja està validat, una [automatització amb IA](/automatitzacions/) pot incorporar registres, revisió humana, alertes i mecanismes de parada des del disseny.

## Referències tècniques

- [NIST: Challenges to the monitoring of deployed AI systems, 6 de març de 2026](https://www.nist.gov/publications/challenges-monitoring-deployed-ai-systems-center-ai-standards-and-innovation).
- [NIST: Artificial Intelligence Risk Management Framework — Generative AI Profile](https://www.nist.gov/publications/artificial-intelligence-risk-management-framework-generative-artificial-intelligence).
- [Google Cloud: Define your evaluation metrics](https://docs.cloud.google.com/gemini-enterprise-agent-platform/models/determine-eval).

