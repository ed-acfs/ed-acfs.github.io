# o7 CMDRs!
L'Alto Comando Flotta Stellare (**ACFS**)  è lo squadrone che riunisce al suo interno giocatori indipendenti sparsi per la galassia; per questa ragione l'ingresso è libero e garantito a tutti. Accogliamo con favore tutti i comandanti che desiderano partecipare al gioco attivamente, aiutandoci ad espandere la nostra minor faction all'interno del mondo di Elite: Dangerous, ma anche i nuovi giocatori.

## Cosa facciamo

Le nostre attività ed interessi sono rivolte a tutte le opportunità che l'universo di **Elite: Dangerous** ha da offrire:
- Mining
- Commercio 
- Bounty hunting 
- Esplorazione
- Xeno ricerca 
- Xeno hunting
  
Inoltre organizziamo piccoli campionati CQC, corse attraverso i canyon e rally con i nostri amati SRV!<br>
Soprattutto cerchiamo di divertirci insieme, condividendo ogni giorno le nostre esperienze e conoscenze. 

## BGS (Background Simulation)

Ci siamo stabiliti nel sistema [**Wong Sher**](https://inara.cz/galaxy-starsystem/12424/), home system della nostra minor faction **Flotta Stellare**.<br>
Avere un posto da chiamare *casa* è per noi essenziale e ci da un grande senso di appartenenza ed aiuta il gruppo.

## Come svolgiamo le attività:

La nostra fazione va continuamente sostenuta svolgendo missioni e attività per essa.
L’unica regola è quella di giocare il più possibile in modalità **“open”**.

## Come usare questo tema

Questo sito è basato su Jekyll. Semplicemente, clona questo repository, spostati all'interno della sua directory ed esegui `bundle install`.

Dopo che tutte le dipendenze saranno state scaricate, esegui `bundle exec jekyll serve`.

Il sito sarà visibile all'indirizzo locale [http://127.0.0.1:4000/][local].

Fly safe, commander!

[zip]: https://github.com/iwiedenm/jekyll-theme-massively-src/archive/master.zip
[local]: http://127.0.0.1:4000/
[jekyll]: https://jekyllrb.com/

## Come usare i tag

In ogni post aggiungere nel front matter del post stesso (presumibilmente scritto in Markdown) il parametro 'tags:' seguito dalle parole chiave (ogni tag deve essere separato da uno spazio; per tag di più parole usare il separatore '-')

*Esempio*:

```
tags: flotta-stellare esplorazione combat
```

## Come generare le pagine 'tag'

Per ogni tag è necessario creare una nuova pagina all'interno della diectory /tag

Il layout dell pagina deve essere simile a questo:

```
---
layout: tagpage
title: "Tag: flotta-stellare"
tag: flotta-stellare
permalink: /search/tag/flotta-stellare/
robots: noindex
---
```

| tagpage  	| è il layout della pagina. Si trova in _layouts  	|
| robots  	| noindex: i motori di ricerca non indicizzeranno la pagina del tag (per ottimizzazione SEO)  	|

## Generazione **automatica** delle pagine tag

Nella root del sito è presente uno script in pyton (tag_generator.py)

Prima di eseguire il commit su Github Pages eseguire lo script col seguente comando:

```
pyton tag_generator.py
```

**Nota bene** Su Mac OSX è necessario aggiornare Python dalla 2.7 alla 3.x<br>
Evocare quindi lo script col comando:

```
pyton3 tag_generator.py
```

## Mappa 3D: dati aggiornati dal server

Dal 23 ottobre 2026 la mappa (`map/`) non aspetta più lo script: all'apertura `map/js/dati-aggiornati.js`
legge i sistemi dal server dello Squadrone (`https://api.flottastellare.it/v1/site`: Spansh ogni ora più
il flusso EDDN, vedi il repo `acfs-server`) e li unisce a `map/json_files/sistemi.json`, che resta la base
per ciò che si scrive a mano (categorie, Capitale, note `infos`, Spedizione Verso il Niente). Per i sistemi
della Flotta prende coordinate, stato Controllato/Non Controllato, Material Trader, Technology Broker e
Record Cleaner; aggiunge i sistemi nuovi e toglie quelli in cui la Flotta non è più presente.

- Se il server non risponde, usa il `bgs.json` dell'ACFS BGS Tool; se manca anche quello, `sistemi.json`
  così com'è. In basso a sinistra la mappa dice da dove vengono i dati e di quando.
- Il server applica la soglia del tool sui Record Cleaner (fino al 9 dicembre 2026, Interstellar
  Factors): quelli di stazioni che Spansh non aggiorna da un anno non compaiono.
- In locale l'API del server accetta solo i nostri domini: per provare con un'API sul proprio PC,
  `/map/?api=http://localhost:8081/v1/site` (vale solo su `localhost`).

## Aggiornare tabella sistemi (e copia di riserva della mappa)

Per tenere sincronizzati con la presenza reale di **Flotta Stellare** sia la tabella sistemi nella
pagina **about/index.md** sia i dati della **mappa 3D** (`map/json_files/sistemi.json`) è disponibile
lo script Python `spansh_sync.py` nella root del repository. In un'unica esecuzione, con un solo
fetch condiviso, legge **prima il server dello Squadrone** (`https://api.flottastellare.it/v1/site`) e,
solo se non risponde, l'API pubblica (non ufficiale) di [Spansh](https://spansh.co.uk/), segnalandolo.
Non serve alcuna API key. Serve per:

**Tabella sistemi (`about/index.md`)**
- aggiungere le righe dei sistemi mancanti (in ordine alfabetico), con Governo, Popolazione, Alleanza e
  Stato già compilati;
- aggiornare Governo, Popolazione, Alleanza e Stato delle righe già presenti quando il dato della fonte è
  cambiato rispetto al file (il BGS si muove: un sistema può passare da Controllato a Non Controllato,
  cambiare governo, ecc.);
- aggiornare in automatico il campo `last_modified_at` nel front matter con la data odierna;
- ricalcolare e aggiornare la frase "Governiamo su **N** abitanti", sommando la popolazione dei soli
  sistemi con Stato "Controllato".

**Mappa 3D (`map/json_files/sistemi.json`)**
- aggiungere i sistemi mancanti, con coordinate reali;
- aggiornare lo stato Controllato/Non Controllato di quelli già presenti;
- assegnare le categorie Material Trader (Raw/Manufactured/Encoded), Technology Broker
  (Human/Guardian) e Record Cleaner disponibili in ciascun sistema, dai servizi delle stazioni
  (dati di Spansh, letti tramite il server);
- lasciare invariati Capitale, sistemi di categorie non gestite dallo script (es. le tappe di
  spedizioni) e le coordinate di sistemi già presenti.

Le righe/sistemi già presenti nei file ma non trovati nella fonte (es. sistemi visitati ma non ancora
presenti nei dump pubblici) vengono lasciati invariati, non cancellati.

> Lo script `edsm_fetcher.py`, basato sull'API di EDSM, è stato sostituito da `spansh_sync.py` perché
> l'API di EDSM risultava non raggiungibile; il file resta nel repository come fallback per quando EDSM
> tornerà disponibile, ma non è più lo script da usare di default.

Eseguire lo script con il launcher di Python:

```
py -3 spansh_sync.py
```

(o, se `python` è già associato alla versione 3, usare `python spansh_sync.py`).
Lo script potrà essere rilanciato tutte le volte che serva: i marcatori `<div class="datatable-begin">`
e `<div class="datatable-end">` nella tabella sistemi vengono mantenuti e viene sempre assicurata una
riga vuota prima e dopo la tabella per evitare che il Markdown si rompa.

## Features

### Auto-Generating Sitemap
The sitemap is auto generated! Just simply change the sitemap variable in front matter of each page. It looks like so...
```
sitemap:
  priority: 0.7
  lastmod: 2017-11-02
  changefreq: weekly
```

## Credits
### Original README from HTML5 UP
```
Massively by HTML5 UP
html5up.net | @ajlkn
Free for personal and commercial use under the CCA 3.0 license (html5up.net/license)


This is Massively, a text-heavy, article-oriented design built around a huge background
image (with a new parallax implementation I'm testing) and scroll effects (powered by
Scrollex). A *slight* departure from all the one-pagers I've been doing lately, but one
that fulfills a few user requests and makes use of some new techniques I've been wanting
to try out. Enjoy it :)

Demo images* courtesy of Unsplash, a radtastic collection of CC0 (public domain) images
you can use for pretty much whatever.

(* = not included)

AJ
aj@lkn.io | @ajlkn


Credits:

	Demo Images:
		Unsplash (unsplash.com)

	Icons:
		Font Awesome (fortawesome.github.com/Font-Awesome)

	Other:
		jQuery (jquery.com)
		Misc. Sass functions (@HugoGiraudel)
		Skel (skel.io)
		Scrollex (github.com/ajlkn/jquery.scrollex)
```
