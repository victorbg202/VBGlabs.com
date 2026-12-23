---
title: "L'agent Gemini arriba a Google Workspace Business: què ha de revisar una pime abans d'activar-lo"
description: "Google incorpora l'agent Gemini als plans Workspace Business. Guia pràctica per revisar permisos, dades, accions, costos i supervisió abans d'activar-lo."
slug: "agent-gemini-google-workspace-business-pimes-revisar-activar"
lang: "ca"
translationGroup: "gemini-agent-google-workspace-business-small-business"
category: "Actualitat d'IA aplicada"
date: 2026-12-23
relatedSlugs: ["matriu-permisos-agents-ia-llegir-proposar-executar", "matriu-revisio-humana-automatitzacions-ia-bloquejar-revisar-mostrejar", "checklist-proves-assistent-ia-abans-produccio", "preparar-base-coneixement-assistent-ia-documents-metadades-versions"]
---

Google ha començat a incloure **Gemini for business**, el seu assistent i agent d'IA per a treball de diversos passos, als plans elegibles de Google Workspace Business. Per a una pime, la novetat no és només tenir un xat dins de les eines habituals: en les edicions amb més funcions, el mateix agent pot utilitzar context de Gmail, Drive i altres aplicacions, emprar connectors aprovats i executar tasques programades.

Això fa que l'activació no s'hagi de tractar com la d'un corrector de text. Abans d'obrir-lo a tota l'organització, convé decidir quines dades pot consultar, quines accions pot preparar o executar, qui aprova les excepcions i com s'aturarà una tasca programada que no es comporti com s'esperava.

## Què ha anunciat Google i quan arribarà

Segons l'[anunci oficial de Google Workspace del 16 de desembre de 2026](https://workspaceupdates.googleblog.com/2026/12/bringing-gemini-agent-and-new-admin-controls-to-Google-Workspace-Business-plans.html), el desplegament és gradual:

- per als comptes nous de Business Starter, Standard i Plus va començar l'11 de desembre i s'ampliarà durant el gener de 2027;
- per als clients existents elegibles va començar el 16 de desembre mitjançant una activació única de l'administrador, també amb desplegament fins al gener de 2027;
- els comptes nous directes poden rebre el servei activat per defecte quan arribi al domini; en comptes existents, es manté desactivat fins que un superadministrador l'accepta.

Que l'opció encara no aparegui al panell no implica necessàriament un error: el domini pot no haver entrat al desplegament o no ser elegible. Google indica que l'administrador ho pot comprovar a **IA i agents > Configuració > Gemini for business**.

## Starter no és el mateix que Standard o Plus

La [documentació de Gemini for business](https://knowledge.workspace.google.com/admin/generative-ai/gemini-for-business/about-gemini-for-business?hl=en) inclou les tres edicions Business elegibles, sense una llicència separada per usuari. Però l'abast i els límits no són iguals.

Business Starter incorpora Gemini for business al web i al mòbil, i conserva el panell lateral existent a Gmail. Business Standard i Plus afegeixen límits integrats més alts i l'agent compartit en aplicacions compatibles com Gmail, Docs, Drive, Calendar, missatges directes de Chat i Workspace Studio. Google també assenyala que els límits per usuari es comparteixen entre l'agent i les funcions d'IA de Workspace.

Per tant, abans de dissenyar un flux cal comprovar l'edició real, la disponibilitat al domini i el límit de cada funció. No planifiquis una automatització a partir d'una demostració feta amb un pla diferent.

## Què canvia quan un assistent pot actuar

Google descriu usos com convertir fils de Gmail i fitxers de Drive en informes, fer recerca, crear habilitats reutilitzables i completar treball de diversos passos. En Standard i Plus, l'agent pot mantenir context entre aplicacions, utilitzar connectors que l'administrador hagi aprovat i executar tasques programades.

La pregunta útil no és “què pot fer Gemini?”, sinó “quina autonomia necessita cada tasca?”. Separa almenys quatre nivells:

1. **Llegir:** cercar correus, documents o cites del calendari.
2. **Redactar:** preparar un resum, una resposta o una proposta sense enviar-la.
3. **Modificar:** reorganitzar fitxers o actualitzar informació interna.
4. **Actuar:** enviar missatges, crear reunions o executar una tasca programada.

La [matriu de permisos per a agents d'IA](/blog/matriu-permisos-agents-ia-llegir-proposar-executar/) ajuda a definir-ho acció per acció. Un usuari pot tenir permís per enviar correus, però això no significa que l'agent hagi de poder fer-ho sense aprovació.

## Privacitat empresarial, però amb condicions que cal llegir

Google afirma que el contingut de Workspace no és revisat per persones ni utilitzat per entrenar els seus models generatius sense permís. També indica que l'agent només pot accedir a dades de Workspace que l'usuari ja pot consultar.

Aquestes proteccions no corregeixen permisos massa amplis. Si una carpeta és visible per a més persones de les necessàries, l'agent hereta aquest problema. Abans del pilot, revisa grups, carpetes compartides, bústies delegades i connectors.

També hi ha diferències de governança. La [documentació de la consola d'administració de Gemini](https://knowledge.workspace.google.com/admin/generative-ai/gemini-for-business/about-the-gemini-admin-console) explica que el pla d'equip inclòs és un servei addicional i que, en el llançament, Google Vault no cobreix els xats ni les dades de l'agent, l'autosupressió personalitzada no està disponible i l'exportació d'administrador no inclou aquest servei. Els xats es conserven fins que l'usuari els elimina. Per a una empresa amb requisits de retenció, investigacions internes o sortida d'empleats, no és un detall menor.

## Checklist abans d'activar-lo

### 1. Confirma el pla i els termes

Documenta quina edició té cada grup, quines funcions han arribat al domini i quins termes acceptarà el superadministrador. No pressuposis que totes les funcions de Workspace amb Gemini i Gemini for business tenen el mateix règim.

### 2. Comença amb un grup pilot

Activa'l per unitat organitzativa o grup, si el panell ho permet, en lloc d'obrir-lo a tota l'empresa el primer dia. Tria persones que puguin descriure el procés i detectar una resposta o acció incorrecta.

### 3. Revisa dades i connectors

Anota quines fonts necessita cada cas i exclou carpetes personals, dades especialment sensibles i connectors que no siguin imprescindibles. Si l'agent ha de consultar documents interns, prepara abans una base amb responsables, versions i permisos; aquesta [guia per preparar una base de coneixement](/blog/preparar-base-coneixement-assistent-ia-documents-metadades-versions/) explica el procés.

### 4. Classifica cada acció

Per a cada tasca, registra entrada, sortida, sistema afectat i reversibilitat. Mantén l'agent en mode de proposta quan una errada pugui afectar clients, diners, compromisos o dades. La [matriu de revisió humana](/blog/matriu-revisio-humana-automatitzacions-ia-bloquejar-revisar-mostrejar/) permet decidir què s'ha de bloquejar, revisar per excepció, mostrejar o automatitzar.

### 5. Controla tasques programades

Cada tasca recurrent ha de tenir propietari, freqüència, límit, registre i mecanisme d'aturada. Revisa què passa si l'usuari canvia de rol, perd accés o abandona l'empresa.

### 6. Separa límits inclosos i despesa addicional

Google indica que els crèdits de pagament per ús i els models de tercers estan desactivats per defecte i requereixen activació explícita. Si s'habiliten, defineix qui pot fer-ho, un pressupost mensual i una alerta. La consola ofereix un saldo compartit i no límits de despesa individuals, segons la [guia oficial de límits i pagament per ús](https://knowledge.workspace.google.com/admin/generative-ai/gemini-for-business/about-the-gemini-admin-console?hl=en).

### 7. Prova abans de confiar

Construeix casos normals, ambiguïtats, permisos insuficients, instruccions malicioses en documents, dades obsoletes i errors de connector. Verifica tant el resultat com l'acció executada. La [checklist de proves d'un assistent d'IA](/blog/checklist-proves-assistent-ia-abans-produccio/) ofereix una base per documentar-los.

## Un pilot útil: resumir i proposar, no executar

Un primer pilot raonable podria convertir un conjunt limitat de correus i documents autoritzats en un resum setmanal i propostes de seguiment. L'agent llegeix, cita l'origen i prepara esborranys; una persona comprova el context i decideix què s'envia o es programa.

Mesura quants resums necessiten correcció, quantes fonts no s'han trobat, quines accions s'han rebutjat i quant temps de revisió queda. Només després d'una mostra suficient té sentit ampliar l'autonomia. És un exemple de disseny, no un resultat de client.

L'arribada de Gemini for business redueix la barrera per provar agents dins de les eines que moltes pimes ja utilitzen. No redueix la responsabilitat de definir permisos, retenció, supervisió i costos. Si vols convertir una funció nova en un pilot controlat, la [consultoria d'IA](/consultoria/) de VBG Labs pot delimitar el cas, els riscos i les proves. Si el procés ja està validat, podem dissenyar una [automatització amb IA](/automatitzacions/) amb aprovacions, registres i criteris d'aturada.

## Fonts

- [Google Workspace Updates: Bringing the Gemini agent and new admin controls to Google Workspace Business plans, 16 de desembre de 2026](https://workspaceupdates.googleblog.com/2026/12/bringing-gemini-agent-and-new-admin-controls-to-Google-Workspace-Business-plans.html)
- [Google Workspace Help: About Gemini for business](https://knowledge.workspace.google.com/admin/generative-ai/gemini-for-business/about-gemini-for-business?hl=en)
- [Google Workspace Help: About the Gemini Admin console](https://knowledge.workspace.google.com/admin/generative-ai/gemini-for-business/about-the-gemini-admin-console?hl=en)
- [Google Workspace Help: Google Workspace with Gemini FAQ for Business](https://knowledge.workspace.google.com/admin/generative-ai/workspace-with-gemini/gemini-for-google-workspace-faq-business)

