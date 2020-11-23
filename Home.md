# Benvenuti nella wiki di EPOC!

Questa è la repo del corso di Ingegneria del Software 2

## Introduzione
### L'idea

_“Vogliamo sviluppare un servizio online per la gestione dell'alimentazione personale in cui l'utente può ottenere consigli specifici (creati per lui) e cercare ricette con vari filtri di ricerca possibili tra cui prezzo e ingredienti”_

### Il Team

Siamo il gruppo 14
* Federico Izzo, federico.izzo@studenti.unitn.it, GitHub: [fedeizzo](https://github.com/fedeizzo)
* Francesco Bozzo, francesco.bozzo@studenti.unitn.it, GitHub: [FrancescoBozzo](https://github.com/FrancescoBozzo)
* Giacomo Zanolli, giacomo.zanolli@studenti.unitn.it, GitHub: [civts](https://github.com/civts)
* Samuele Conti, samuele.conti@studenti.unitn.it, GitHub: [Samaretas](https://github.com/Samaretas)

### Il Product backlog dell'idea

[Product Backlog](https://docs.google.com/document/d/1TCTpizy6CgND0FD3gkKiI9BpSRM39N_k5fbgZ06OJRE/edit?usp=sharing)

### Heroku
https://epoc-planner.herokuapp.com/

### Apiary
TODO: add link

### Archittettura
Abbiamo deciso di strutturare il progetto tramite diverse tecnologie. Una parte fondamentale è sicuramente il framework [FoalTS](https://foalts.gitbook.io/docs/), infatti, tramite esso, siamo riusciti a fornire al progetto una gerarchia ben definita. Dal punto di vista del sistema delle directory ci troviamo ad avere una netta separazione tra modello dell'oggetto da rappresentare, serivizo che interagisce con il modello ed infine controller per fornire le API tramite protocollo HTTP

### Branching
La nomenclatura dei branch è fondamenale per mantenere ordine durante lo sviluppo. Abbiamo optato per mantenere il production all'interno del branch master. Parallelamente sono stati mantenuti due branch:

* api, per la stesura delle api
* staging, per unire tutti i feature branch (partiti da staging stesso) e avere quindi un singolo punto di incontro per un test di integrazione prima di passare il tutto al branch production

Tutti gli altri branch creati sono stati generati da api o da staging per sviluppare o testare singole funzionalita' relative a specifici task o user stories.

### Definizione di done

## Sprint #1

### Goal
Il principale goal dello sprint 1 era quello di fornire un servizio funzionante con le funzioni core del nostro servizio. Le suddette funzioni riguardavano principalmente la gestione dell'utente e la creazione dei piani da parte di un utente.
La scelta di questo goal è stata dettata dalla voglia di poter fornire fin da subito un prodotto utilizzabile.

### Sprint planning
TODO: link allo spreadsheet

### Commenti scrum meeting
TODO: mettere qualche commento sugli scrum metting (problemi e soluzioni per esempio). mettere burndown chart, mettere link al foglio dei test oppure mettere la tabella qua