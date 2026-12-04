---
title: "Checklist per encarregar una automatització amb IA abans de demanar pressupost"
description: "Què ha de definir una pime per comparar propostes d'automatització amb IA: procés, dades, permisos, proves, costos i manteniment."
slug: "checklist-encarregar-automatitzacio-ia-pressupost"
lang: "ca"
translationGroup: "ai-automation-buying-checklist-before-quote"
category: "Checklist d'automatització amb IA"
date: 2026-12-04
relatedSlugs: ["fitxa-proces-una-pagina-abans-automatitzar", "ia-o-regles-matriu-decidir-automatitzacio", "calculadora-cost-automatitzacio-ia-cas", "checklist-proves-assistent-ia-abans-produccio"]
---

Abans de demanar pressupost per a una automatització amb IA, una pime hauria de poder explicar quin resultat espera, quines dades entren, quines decisions pot proposar la IA i quines accions continuen necessitant una persona. No cal triar el model ni dissenyar l'arquitectura. Sí que cal definir el problema, les excepcions, els permisos, les proves i la manera de mesurar el cost. Aquesta checklist et permet preparar un encàrrec comparable i detectar propostes massa vagues.

## Per què un bon pressupost comença abans de parlar de models

“Volem posar IA al procés comercial” no permet calcular l'abast. Pot significar resumir consultes, qualificar oportunitats, buscar informació interna, redactar correus o actualitzar una eina. Cada opció utilitza dades, permisos i controls diferents.

Un proveïdor seriós pot ajudar a descobrir el procés, però no hauria d'inventar l'objectiu del negoci. Comença amb la [fitxa de procés d'una pàgina](/blog/fitxa-proces-una-pagina-abans-automatitzar/): entrada, resultat, responsable, passos, excepcions i volum. Amb aquesta base, dues propostes es poden comparar sobre el mateix problema.

## Les 12 preguntes que ha de respondre l'encàrrec

### 1. Quin resultat observable ha de millorar?

Descriu un resultat de negoci, no una capacitat tècnica. Per exemple: “preparar una fitxa revisable per cada consulta rebuda” és més útil que “utilitzar un agent d'IA”. Afegeix una mètrica de partida: temps de primera revisió, percentatge de casos incomplets, correccions o cost per cas acabat.

### 2. Què activa el flux i quan es considera acabat?

Indica el canal d'entrada —correu, formulari, document, trucada o registre— i la sortida exacta. També cal definir què passa amb duplicats, entrades incompletes i errors de connexió. Si ningú sap quan un cas està “acabat”, tampoc es podrà validar l'automatització.

### 3. Quins casos habituals i excepcions existeixen?

Prepara exemples anonimitzats de casos normals, ambigus, incorrectes i fora d'abast. Una demostració amb tres entrades perfectes no representa el treball real. El pressupost ha d'incloure què farà el sistema quan falti informació, hi hagi dues interpretacions possibles o el servei extern no respongui.

### 4. Quina part necessita IA i quina part són regles?

La IA encaixa en tasques d'interpretació: classificar llenguatge variable, resumir, extreure informació o preparar un esborrany. Les regles encaixen en comprovacions exactes: formats, límits, permisos, càlculs i destinacions. La [matriu per decidir entre IA i regles](/blog/ia-o-regles-matriu-decidir-automatitzacio/) ajuda a evitar que un model decideixi allò que el codi pot comprovar.

Demana que la proposta separi aquestes dues capes. Així podràs saber què és probabilístic i què és determinista.

### 5. Quines dades pot utilitzar i quines no?

Fes un inventari mínim: origen, responsable, dades personals o confidencials, temps de conservació i persones que necessiten accés. No adjuntis una base sencera “per si de cas”. Defineix els camps imprescindibles i anonimitza les mostres quan sigui possible.

La guia de l'[AEPD sobre assistents i agents d'IA](https://www.aepd.es/inforgrafias/infografia-asistentes-agentes-ia.pdf) proposa cinc preguntes especialment útils: què pot veure, recordar i fer l'agent, on envia les dades i si afecta terceres persones. Trasllada-les al pressupost i demana respostes concretes.

### 6. Què pot llegir, recordar i fer en nom del negoci?

No agrupis tots els permisos sota “accés a l'ERP” o “accés al correu”. Separa llegir, crear, modificar, enviar i eliminar. Una automatització que prepara un esborrany no necessita necessàriament permís d'enviament; una que consulta disponibilitat no hauria de poder canviar preus.

### 7. Quines accions exigeixen aprovació humana?

Especifica quines sortides són informatives, quines preparen una acció i quines tenen conseqüències externes. Enviar un correu, confirmar una reserva, modificar un import o rebutjar una sol·licitud no tenen el mateix risc.

La primera versió pot treballar en mode proposta: la IA prepara, una persona compara amb l'evidència i aprova. L'aprovació ha de mostrar l'acció, el destinatari i les dades exactes; un botó genèric d'“acceptar” aporta poc control.

### 8. Com mostrarà evidència i com s'abstindrà?

Una resposta plausible no és suficient. Si el sistema extreu un valor, ha de poder mostrar el document, fragment o registre que el sustenta. Si redacta una resposta basada en una base de coneixement, convé conservar la font utilitzada.

Defineix també el comportament quan no hi ha prou informació: deixar el camp buit, demanar una dada o enviar el cas a revisió. El perfil de risc de la IA generativa del [NIST](https://www.nist.gov/publications/artificial-intelligence-risk-management-framework-generative-artificial-intelligence) inclou la confabulació entre els riscos que cal mesurar i gestionar; la seguretat aparent del text no substitueix l'evidència.

### 9. Quins límits, permisos i mecanismes d'aturada tindrà?

Demana credencials separades, permisos mínims, límits de volum i un mètode clar per suspendre el flux. Les entrades externes —correus, documents o webs— s'han de tractar com a dades no fiables.

La guia d'[OWASP sobre injecció de prompts](https://cheatsheetseries.owasp.org/cheatsheets/LLM_Prompt_Injection_Prevention_Cheat_Sheet.html) recomana validar fora del model els arguments de les eines, aplicar el mínim privilegi i exigir aprovació per a accions sensibles. Un filtre de paraules o un segon model no substitueixen aquests controls.

### 10. Amb quines proves s'acceptarà el projecte?

Reserva exemples per avaluar, diferents dels utilitzats per configurar. Inclou idiomes, formats, casos límit, entrades incompletes i fallades d'integració. Defineix per endavant quins errors són tolerables i quins bloquegen el desplegament.

La [checklist de proves d'un assistent d'IA](/blog/checklist-proves-assistent-ia-abans-produccio/) serveix per completar casos de fonts, abstenció, permisos, dades sensibles i recuperació. El lliurament hauria d'incloure els resultats, no només una demostració.

### 11. Quin és el cost complet per cas útil?

Separa implantació, llicències, consum del model, altres API, infraestructura, revisió humana i manteniment. Demana límits i avisos per evitar consums inesperats. Un preu baix per milió de tokens no diu quant costa un expedient que acaba correctament.

Utilitza la [calculadora de cost per cas d'una automatització amb IA](/blog/calculadora-cost-automatitzacio-ia-cas/) amb tres escenaris: volum baix, esperat i alt. Inclou reintents, casos enviats a revisió i temps de correcció.

### 12. Què es lliura i qui manté el sistema?

El pressupost ha d'enumerar integracions, fluxos, configuració, documentació, quadre de mètriques, proves, formació i suport. També ha d'explicar qui controla els comptes, credencials i dades; què passa si canvia un model o una API; i com s'exporta la configuració si acaba la relació.

## Matriu ràpida per comparar propostes

Puntua cada criteri amb **0** si no apareix, **1** si és genèric i **2** si és concret i verificable.

| Criteri | Pregunta de control |
| --- | --- |
| Objectiu | Defineix un resultat i una línia base? |
| Abast | Delimita entrades, sortides i casos exclosos? |
| Dades | Explica origen, ús, retenció i accessos? |
| IA i regles | Separa interpretació i validació exacta? |
| Evidència | Mostra d'on surt cada dada o resposta? |
| Supervisió | Identifica aprovacions i responsable de les excepcions? |
| Permisos | Limita lectura, escriptura, enviament i eliminació? |
| Proves | Inclou un lot representatiu i criteris d'acceptació? |
| Cost | Calcula implantació, consum, revisió i manteniment? |
| Continuïtat | Defineix monitoratge, aturada, exportació i suport? |

Una puntuació alta no escull automàticament el millor proveïdor, però fa visibles els buits. Si una proposta no concreta dades, permisos, proves o cost total, encara no és comparable.

## Plantilla breu per enviar amb la petició de pressupost

Copia aquesta estructura i completa-la amb una sola família de casos:

1. **Procés i problema actual:** què passa avui i qui hi participa.
2. **Resultat esperat:** sortida concreta que ha de quedar preparada.
3. **Volum i canals:** casos per setmana o mes i origen de les entrades.
4. **Exemples:** casos habituals, ambigus, erronis i fora d'abast.
5. **Dades:** fonts permeses, dades sensibles i retenció necessària.
6. **Accions:** què pot proposar, què pot executar i què requereix aprovació.
7. **Integracions:** eines existents i tipus d'accés disponible.
8. **Proves:** mètriques, errors crítics i criteris d'acceptació.
9. **Cost:** escenaris de volum, topalls i components inclosos.
10. **Lliurament:** documentació, formació, monitoratge, suport i sortida.

Aquesta plantilla no substitueix l'anàlisi tècnica, de protecció de dades o jurídica que pugui requerir el cas.

Si vols convertir aquesta checklist en un abast i un pressupost realistes, VBG Labs pot analitzar el procés, separar IA i regles i dissenyar una [automatització amb IA](/automatitzacions/) amb evidència, revisió humana, límits de cost i criteris d'acceptació. El primer pas no és donar més autonomia al model, sinó decidir quin resultat ha d'ajudar a produir i sota quins controls.

## Referències tècniques

- [NIST: AI Risk Management Framework](https://www.nist.gov/itl/ai-risk-management-framework).
- [NIST: Generative AI Profile](https://www.nist.gov/publications/artificial-intelligence-risk-management-framework-generative-artificial-intelligence).
- [AEPD: assistents i agents d'IA — “Que la IA actuï per tu, no sense tu”](https://www.aepd.es/inforgrafias/infografia-asistentes-agentes-ia.pdf).
- [OWASP: LLM Prompt Injection Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/LLM_Prompt_Injection_Prevention_Cheat_Sheet.html).

