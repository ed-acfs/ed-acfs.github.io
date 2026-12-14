---
layout: page
title: Law & Disorder
description: Law & Disorder è l'aggiornamento gratuito di Elite Dangerous uscito il 9 dicembre 2026 che riscrive crimine e punizione, con Unconfirmed Bounty, Crime Tier, pirateria, contrabbando e sistemi criminali.
image: /images/social/acfs-social-1200x630.png
permalink: /law-and-disorder/
last_modified_at: 2026-12-14
---
## ELITE DANGEROUS: LAW & DISORDER

**Law & Disorder** è un aggiornamento **gratuito** di Elite Dangerous (versione 4.5.0.0), uscito il **9 dicembre 2026**. Riscrive da zero il sistema di **crimine e punizione**: le autorità non sanno più tutto, un reato va visto e confermato prima di finire sulla fedina, e pirateria e contrabbando diventano carriere praticabili.

Frontier lo aveva presentato nei Dev Log di settembre e ottobre 2026 con lo slogan *"Outlaws wanted. Justice optional."* Insieme all'aggiornamento è arrivata una nuova nave pensata per chi vive ai margini della legge, la **Faulcon DeLacy Copperhead**.

## Unconfirmed Bounty: il crimine va scoperto

<span class="image fit"><img src="/images/posts/law-and-disorder/criminal-status.jpg" alt="Il cockpit in Elite Dangerous Law & Disorder con l'avviso Unconfirmed Bounty Cleared dopo la fuga dalla scena del reato"></span>

Fino a Law & Disorder ogni reato veniva registrato all'istante, come se una polizia onnisciente osservasse tutto. Ora un reato genera prima una **Unconfirmed Bounty (UCB)**, una taglia non confermata:

- la UCB fa partire una chiamata di soccorso che richiama la sicurezza del sistema; l'entità della risposta dipende dal Crime Tier del comandante e dalla sua nave, la rapidità dal livello di sicurezza del sistema;
- chi ha una UCB può essere attaccato legalmente dalle altre navi presenti, senza bisogno di scansionarlo prima;
- la UCB diventa una taglia vera solo quando una nave delle autorità scansiona il comandante; i reati contro la polizia e quelli commessi dentro la No Fire Zone di una stazione sono confermati subito;
- se il comandante lascia la scena senza essere scansionato, **le UCB vengono cancellate**;
- se la nave viene distrutta, le UCB si confermano in automatico e vengono pagate a chi l'ha abbattuta.

A piedi, nelle settlement, la logica di Odyssey resta quasi invariata: conta essere visti. Un'uccisione senza testimoni non genera UCB, un furto osservato sì. La maggior parte degli oggetti generici rubati non viene più segnalata a una scansione successiva, mentre quelli chiaramente legati alla settlement (power regulator, download di dati illegali, Process Sample) sì.

## I Crime Tier

Lo stato criminale ora si misura in **sei livelli**, tenuti separati per ogni Fazione, per ogni Potere e per la Pilots' Federation:

| Tier | Livello | Cosa succede alla scansione |
|---|---|---|
| 0 | Pulito | Nessuna conseguenza |
| 1 | Multe | Le autorità chiedono di pagare la multa, anche sul posto |
| 2 | Basso | Bisogna pagare subito taglie e multe; chi temporeggia o fugge commette un reato in più e si arriva allo scontro |
| 3 | Medio | Resa e prigione, oppure attacco delle autorità |
| 4 | Alto | Combattimento immediato |
| 5 | Estremo | Combattimento immediato e chiamata di rinforzi consistenti |

Le multe non si trasformano più in taglie col passare del tempo: chi resta lontano dal gioco per qualche mese non ritrova una situazione peggiorata. Sono le multe che si accumulano a far salire di Tier.

Anche le infrazioni accidentali sono state ammorbidite. Chi indugia troppo sul pad viene accompagnato fuori dal pilota automatico della stazione invece di essere distrutto; estrarre le armi o sparare a vuoto nella No Fire Zone porta prima a un avvertimento, poi a multe. Fuoco amico e piccole collisioni sono stati ribilanciati.

## Pulire la fedina: addio Interstellar Factors

Gli **Interstellar Factors sono stati rimossi**. Ora il modo di pagare dipende dal Tier:

- **Tier 1 e 2**: si paga all'**Administrative Contact** di una qualsiasi stazione o Fleet Carrier, senza dover tornare nel territorio della Fazione offesa;
- **Tier 3**: ci si consegna alle autorità, in volo o all'Administrative Contact, e si finisce in prigione;
- **Tier 4 e 5**: serve un **Record Cleaner**, un contatto della malavita che cancella i dati illegalmente e a pagamento. Si trova solo in alcuni sistemi criminali con sicurezza -2 o -3.

Pagando un Tier alto si pagano anche tutti quelli inferiori. La mappa galattica ha nuovi filtri per trovare sistemi criminali, Criminal Market e Record Cleaner, e un livello che mostra dove si è ricercati; il pannello prima del salto indica lo stato di ricercato nel sistema di arrivo.

## Prigione e Notoriety delle navi

Chi si arrende finisce subito su una **nave prigione**: non paga il rebuy e ritrova lì la nave che stava usando, ma esce solo dopo aver saldato il proprio debito con la giustizia. Chi viene distrutto dalle autorità o da un cacciatore di taglie finisce anche lui in prigione, e paga sia il rebuy sia il debito. La tassa per recuperare la nave sequestrata non esiste più.

La vecchia Notoriety a tempo è sparita. Ora la **Notoriety appartiene alla nave**: ogni reato confermato la aumenta, in proporzione al valore della taglia. Una nave nota attira più scansioni, ma rende anche la pirateria più efficace; una nave pulita fa da copertura. La Notoriety si azzera da un Record Cleaner, oppure cala col tempo se lo squadrone ha attivo il perk **Crime Decay** (vedi [Vanguards](/vanguards/)). Non esistono più moduli "hot": navi e moduli si possono vendere e trasferire.

<span class="image fit"><img src="/images/Elite-Division-png.png" alt=""></span>

## Scansioni e cacce alle taglie

Il **Kill Warrant Scanner è stato rimosso** e rimborsato in crediti (in quelli della Squadron Bank, se la nave si trovava lì). Al suo posto:

- ogni nave rileva passivamente quelle vicine: nome, ID, Fazione, Potere, UCB e Notoriety;
- la scansione mirata rivela nome del pilota e stato legale, e se il pilota è un criminale l'informazione viene condivisa con le navi vicine;
- la taglia mostrata è il totale di tutte le taglie del pilota, UCB comprese, e alla distruzione si incassano tutti i bounty voucher, anche senza scansione.

Le taglie si riscuotono a **qualsiasi Administrative Contact**, anche se la Fazione che le ha emesse non è presente nel sistema, e non c'è più un bonus per consegnarle nel sistema d'origine.

## Pilots' Federation Bounty: il PvP

I reati commessi contro altri comandanti sono gestiti dalla **Pilots' Federation** con una taglia separata, la **Pilots' Federation Bounty (PFB)**, che non ha bisogno di conferma. Per un omicidio la PFB è molto più alta di una taglia normale e cresce con la differenza di grado di combattimento e di potenza delle navi: attaccare un comandante alle prime armi costa caro. Chi accumula PFB rischia l'intervento della **Pilots' Federation Advanced Tactical Response (ATR)**; le vecchie ATR delle autorità si chiamano ora **Omnipol**.

La PFB non scatta se la vittima ha disattivato *Report Crimes Against Me*, in un sistema disabitato, o tra comandanti di Poteri diversi in un sistema controllato da uno dei due: in quel caso vale come guerra di Powerplay.

## Pirateria e contrabbando

Con il nuovo **Demand Cargo**, dal pannello dei contatti si può chiedere a una nave NPC un carico di valore basso, medio o alto. La nave valuta la minaccia, la Notoriety del pirata e il suo **onore** (sale se si prende il carico senza sparare, scende se si attacca lo stesso) e decide se cedere, combattere o fuggire. Con una manifest scan fatta prima, il bottino è migliore. Hatchbreaker limpet e danni alla stiva restano validi.

Il contrabbando ha un ciclo completo: le merci illegali si comprano nei **Criminal Market** e si rivendono ai **Black Market** dello spazio legale. Le merci rubate si vendono ai Black Market oppure apertamente nei mercati dei sistemi criminali. Più alta è la sicurezza del sistema, più è facile essere scoperti.

Per smuggler e pirati sono arrivati nuovi moduli:

- **Scanner Scrambler** (utility): allunga i tempi delle scansioni passive e del manifest;
- **FSD Destabiliser Mine Launcher** (hardpoint piccolo, medio o grande): una mina che crea un mass lock nell'area;
- **Manifest Scan Neutraliser** (utility, solo Copperhead): la stiva appare vuota a chi la scansiona;
- **Emissions Sink Stabiliser** (interno opzionale, solo Copperhead): in silent running gli scudi restano attivi.

## Da Anarchy a Criminal: cosa cambia per il BGS

<span class="image fit"><img src="/images/posts/law-and-disorder/criminal-starport.jpg" alt="Uno starport su un asteroide in un sistema criminale di Elite Dangerous Law & Disorder"></span>

I sistemi abitati con governo **Anarchy** diventano **Criminal**; il nome Anarchy resta solo per i sistemi disabitati, ora detti **Un-Policed**, dove nessuno conferma le taglie. La sicurezza si estende ai valori negativi:

| Sicurezza | Risposta |
|---|---|
| High Security | Risposta rapida con navi pesanti |
| Medium Security | Risposta lenta con navi medie |
| Low Security | Presenza di sicurezza limitata |
| Un-Policed | Nessuna organizzazione, nessuna risposta |
| Low Criminal | Presenza di enforcer limitata |
| Medium Criminal | Risposta lenta degli enforcer con navi medie |
| High Criminal | Risposta rapida degli enforcer con navi pesanti |

Le Fazioni criminali ora funzionano come le altre: emettono multe e taglie e hanno i propri **Enforcer** al posto della polizia. Gli Enforcer possono anche fare pirateria su chi trasporta merci di valore, a meno che non si abbia una buona reputazione con loro. Frontier ha dichiarato di voler risolvere così l'**estinzione delle Fazioni Anarchy** segnalata dalla community.

Per chi fa [BGS](/bgs/) ci sono alcuni cambiamenti da conoscere:

- vendere merci rubate o illegali a un Black Market **toglie sicurezza e influenza** alla Fazione che controlla il mercato se è legale, e **ne aggiunge** se è criminale;
- portare merci comprate in un mercato criminale fino al Black Market di una Fazione legale dà un beneficio economico alla Fazione criminale che le ha vendute;
- consegnando le taglie emesse da una Fazione criminale si può aumentare la sua influenza;
- le Fazioni criminali tornano ad avere i loro stati di sicurezza, bloccati dall'Update 10.

## Crimine e Powerplay

Ogni reato viene registrato contro la Fazione colpita, il Potere che controlla il sistema e il sistema stesso:

- tra comandanti allineati a Poteri diversi, abbattere una nave avversaria non è un reato ma un atto di guerra;
- chi commette un reato contro un Potere è considerato criminale in tutti i sistemi controllati da quel Potere;
- nei sistemi controllati dal proprio Potere, la taglia di una Fazione minore conta solo nel sistema del reato: altrove il Potere la sopprime;
- l'attività Powerplay "commettere crimini" vale solo contro chi vive nel sistema, non contro il Potere presente.

## Faulcon DeLacy Copperhead

Arrivata insieme a Law & Disorder, la **Copperhead** è una nave media di Faulcon DeLacy pensata per smuggler, pirati e fuorilegge, l'unica che può montare il Manifest Scan Neutraliser e l'Emissions Sink Stabiliser. Ha Power Plant, Thrusters e Sensors di classe 6, FSD di classe 5, Power Distributor di classe 7 e dieci interni opzionali, fra cui due di classe 6.

Al lancio si acquista in tre pacchetti in ARX: **Standard** (16.520 ARX), **Stellar** (33.000 ARX) e **Galactic** (60.000 ARX).

<div class="box">
<i class="fa fa-hand-o-right fa-lg" aria-hidden="true" style="color: #f07b05;"></i>&nbsp;<b>Pro Tip:</b>&nbsp;Prima di aprire il fuoco, controllate nel cockpit il vostro Crime Tier verso Fazione, Potere e Pilots' Federation: ora sono tre conti separati. E se una nave ha una UCB, potete attaccarla senza scansionarla.</div>

FONTI: [Elite Dangerous: Law & Disorder - Update Notes 4.5.0.0](https://www.elitedangerous.com/news/updates/4-5-0-0), [Elite Dangerous: October Dev Log 2026](https://www.elitedangerous.com/news/elite-dangerous-october-dev-log-2026-law-disorder), [Law & Disorder Update - Steam](https://store.steampowered.com/news/app/359320/view/676265139769446348), [Law & Disorder: che cosa ci aspetta? - Elite Dangerous Italia](https://www.elitedangerousitalia.it/2026/10/15/law-disorder-che-cosa-ci-aspetta/)
