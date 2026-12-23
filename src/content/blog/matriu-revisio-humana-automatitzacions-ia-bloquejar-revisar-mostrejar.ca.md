---
title: "Matriu de revisió humana per a automatitzacions amb IA: bloquejar, revisar o mostrejar"
description: "Eina pràctica per decidir quines sortides d'una automatització amb IA necessiten aprovació, revisió per excepció, mostreig o execució automàtica."
slug: "matriu-revisio-humana-automatitzacions-ia-bloquejar-revisar-mostrejar"
lang: "ca"
translationGroup: "ai-automation-human-review-matrix"
category: "Eina d'automatització amb IA"
date: 2026-12-18
relatedSlugs: ["matriu-permisos-agents-ia-llegir-proposar-executar", "mesurar-automatitzacio-ia-metriques-qualitat-cost", "checklist-proves-assistent-ia-abans-produccio", "automatitzar-actes-reunions-ia-transcripcio-tasques-revisables", "agent-gemini-google-workspace-business-pimes-revisar-activar"]
---

La revisió humana d'una automatització amb IA no ha de ser “tot o res”. Assigna cada sortida o acció a un de quatre modes: **bloqueig amb aprovació obligatòria**, **revisió només quan hi ha una excepció**, **mostreig periòdic** o **execució automàtica**. La decisió depèn de l'impacte d'un error, la reversibilitat, l'evidència disponible i la capacitat de detectar problemes. Aquesta matriu ajuda una pime a decidir-ho per cas, amb un responsable i un criteri d'aturada.

## Per què revisar-ho tot també és un mal disseny

Posar una persona davant de cada sortida sembla prudent, però pot crear una cua, revisions mecàniques i una confiança excessiva en el sistema. Si la persona només prem “aprovar” sense veure la font ni entendre el risc, el control és aparent. A l'altre extrem, automatitzar tot el flux perquè la mitjana d'encerts és alta pot convertir un error poc freqüent en una acció externa difícil de reparar.

El [NIST AI Risk Management Framework](https://www.nist.gov/itl/ai-risk-management-framework) planteja una gestió de riscos adaptada al context. El seu [perfil per a IA generativa](https://www.nist.gov/publications/artificial-intelligence-risk-management-framework-generative-artificial-intelligence) recomana definir els rols de supervisió humana, comparar les sortides amb la tolerància al risc de l'organització i establir seguiment i revisions periòdiques. No prescriu una única proporció de casos revisats: cal dissenyar-la segons l'ús.

## Els quatre modes de revisió

| Mode | Quan encaixa | Control mínim |
| --- | --- | --- |
| **Bloqueig i aprovació** | L'acció té impacte extern, és difícil de desfer o pot afectar drets, diners, dades sensibles o compromisos | La persona veu entrada, fonts, proposta i acció exacta abans d'autoritzar |
| **Revisió per excepció** | Els casos normals tenen regles clares, però alguns arriben incomplets, contradictoris o fora d'abast | Regles deterministes envien l'excepció a una cua amb motiu i responsable |
| **Mostreig** | La sortida és de baix impacte i reversible, però cal detectar degradació o errors sistemàtics | Mostra estratificada, criteris estables, registre de correccions i llindar d'aturada |
| **Execució automàtica** | L'impacte és baix, l'acció es pot desfer i les validacions impedeixen conseqüències no previstes | Límits, registre, alertes, recuperació i mostreig residual |

Automàtic no significa invisible. Un procés pot executar una acció sense aprovació individual i, alhora, conservar evidència, avisar d'anomalies i permetre aturar o desfer el canvi.

## Puntua l'acció, no el model

No decideixis el nivell de revisió amb una etiqueta com “model avançat” ni amb una confiança genèrica. Crea una fila per a cada sortida o acció i valora aquestes set dimensions:

1. **Impacte si és incorrecta.** Pot causar només una correcció interna o pot afectar un client, un pagament, un termini o una decisió?
2. **Reversibilitat.** Es pot desfer de manera completa i ràpida? Queda una comunicació o un efecte que ja no es pot retirar?
3. **Evidència.** La persona pot comprovar la proposta contra un fragment, un document o una dada fiable?
4. **Detecció.** Una regla independent pot identificar camps buits, contradiccions, imports fora de rang o destinataris no autoritzats?
5. **Sensibilitat.** Hi intervenen dades personals, confidencials, contractuals o especialment protegides?
6. **Abast.** L'error afectaria un únic registre o es replicaria en centenars de casos?
7. **Canvi.** Les entrades, les fonts, el model o les regles varien amb freqüència?

La [matriu de permisos per a agents d'IA](/blog/matriu-permisos-agents-ia-llegir-proposar-executar/) respon què pot llegir, proposar o executar el sistema. Aquesta matriu respon **qui ha de mirar cada resultat i quan**. Són controls complementaris.

## Matriu de decisió inicial

Utilitza aquesta taula com a punt de partida, no com una norma automàtica:

| Condició observada | Mode inicial recomanat |
| --- | --- |
| Conseqüència externa, legal, financera o difícil de revertir | Bloqueig i aprovació |
| Falta la font, hi ha contradiccions o no es compleix una regla | Revisió per excepció |
| Sortida interna, reversible i amb historial estable | Mostreig |
| Acció de baix impacte, validada per regles i fàcil de desfer | Execució automàtica amb seguiment |
| Canvi de model, prompt, font o integració | Pujar temporalment el nivell de revisió |
| Error crític o patró nou | Aturar, investigar i tornar a validar |

Una sola condició crítica pot prevaldre sobre la resta. No compensis una acció irreversible amb el fet que el model encerta molts altres camps.

## Exemple: qualificar consultes comercials amb IA

Imaginem una automatització que llegeix una consulta entrant, extreu dades, proposa una prioritat i prepara el següent pas. La revisió no ha de ser igual en tot el flux:

| Sortida o acció | Mode inicial | Motiu |
| --- | --- | --- |
| Detectar idioma i canal | Automàtic amb mostreig | Baix impacte i fàcil de corregir |
| Extreure nom, empresa i necessitat | Mostreig; excepció si falta la font | La dada es pot contrastar amb el missatge original |
| Proposar urgència | Revisió per excepció | Paraules ambigües o dates contradictòries necessiten criteri |
| Crear una etiqueta interna | Automàtic | És reversible i no comunica res al client |
| Redactar una resposta | Mostreig intern; aprovació abans d'enviar | El text pot semblar correcte i incloure un compromís no autoritzat |
| Confirmar preu, termini o acceptació | Bloqueig i aprovació | Genera una expectativa externa i pot tenir impacte comercial |
| Descartar la consulta | Bloqueig al pilot | Un fals negatiu pot perdre una oportunitat sense deixar senyal visible |

És un exemple de disseny, no un resultat de client. Els modes s'han d'ajustar amb casos reals, criteris acordats i proves abans de producció.

## Com dissenyar una revisió per excepció útil

“Baixa confiança” no és una definició suficient. Un percentatge del model pot no estar calibrat per al teu procés. Combina senyals observables:

- falta un camp obligatori o la font no conté el valor;
- dues fonts donen dades incompatibles;
- l'import, la data o el destinatari queden fora dels límits;
- el cas no encaixa en cap categoria admesa;
- el model no retorna el format esperat després d'un reintent;
- apareixen dades sensibles o instruccions que el flux no ha de tractar;
- una validació externa no confirma l'identificador o l'estat.

La cua ha de mostrar el cas, el motiu de derivació, les fonts i l'acció disponible. Si només diu “revisar”, trasllada tota la investigació a la persona.

## Com mostrejar sense enganyar-te

Una mostra purament aleatòria pot ometre els casos rars que més importen. Divideix-la per tipus d'entrada, idioma, canal, proveïdor, rang d'import o qualsevol variable que canviï el risc. Afegeix sempre casos nous, excepcions resoltes i sortides posteriors a un canvi de versió.

Registra aprovacions, correccions menors, correccions substancials, errors crítics i temps de revisió. La guia per [mesurar una automatització amb IA](/blog/mesurar-automatitzacio-ia-metriques-qualitat-cost/) explica com separar qualitat, abstenció, evidència, cost i fiabilitat. El [Playbook de mesura del NIST](https://airc.nist.gov/airmf-resources/playbook/measure/) també proposa documentar el grau de supervisió, les anul·lacions humanes, els errors reportats i les decisions de continuar o aturar.

No hi ha un percentatge universal. Comença de manera conservadora, fixa una mostra mínima per cada grup rellevant i ajusta-la amb evidència. Si disminueixes la revisió, fes-ho un sol nivell cada vegada i conserva el control sobre errors crítics.

## La fitxa que pots omplir avui

Crea una taula amb una fila per sortida o acció i aquests camps:

| Camp | Què has de documentar |
| --- | --- |
| Resultat o acció | Què produeix o executa exactament la IA |
| Dany possible | Què passa si és incorrecte, tardà o incomplet |
| Reversibilitat | Com es desfà i quant de temps hi ha per fer-ho |
| Evidència visible | Quina font pot comprovar la persona |
| Validacions | Quines regles s'executen fora del model |
| Excepcions | Quins senyals deriven el cas |
| Mode de revisió | Bloqueig, excepció, mostreig o automàtic |
| Responsable | Qui revisa, decideix i atura |
| Mesura | Errors, correccions, temps i volum per segment |
| Llindar d'aturada | Quin incident suspèn el flux o augmenta la revisió |

Passa després els casos normals, incomplets, ambigus i adversos de la [checklist de proves d'un assistent d'IA](/blog/checklist-proves-assistent-ia-abans-produccio/). Per a fluxos que converteixen una transcripció en tasques, la guia d'[actes de reunions amb IA](/blog/automatitzar-actes-reunions-ia-transcripcio-tasques-revisables/) mostra per què convé conservar la cita, el responsable i l'aprovació abans d'executar.

## Cinc errors habituals

- **Aprovar lots sencers.** Una capçalera verda no permet entendre què passa a cada cas.
- **Revisar només els casos fàcils.** La mostra ha d'incloure segments rars i canvis recents.
- **Utilitzar només la confiança del model.** Cal contrastar-la amb errors observats i regles externes.
- **Mantenir revisió manual permanent sense aprenentatge.** Les correccions han d'actualitzar proves, instruccions o límits.
- **Reduir controls perquè augmenta el volum.** El volum incrementa l'abast d'un error; no demostra que el risc sigui menor.

La matriu no elimina el criteri humà: el col·loca on pot evitar conseqüències, aprendre dels errors i no convertir-se en un coll d'ampolla. Si vols aplicar-la a un procés concret, la [consultoria d'IA](/consultoria/) de VBG Labs pot ajudar-te a definir riscos, responsables, casos de prova i llindars. Quan el disseny ja està validat, una [automatització amb IA](/automatitzacions/) pot implementar cues d'excepció, evidència visible, registres, mostreig i mecanismes d'aturada.

## Fonts

- [NIST: Artificial Intelligence Risk Management Framework (AI RMF 1.0)](https://www.nist.gov/itl/ai-risk-management-framework)
- [NIST: Artificial Intelligence Risk Management Framework — Generative AI Profile](https://www.nist.gov/publications/artificial-intelligence-risk-management-framework-generative-artificial-intelligence)
- [NIST AI RMF Playbook: Measure](https://airc.nist.gov/airmf-resources/playbook/measure/)
