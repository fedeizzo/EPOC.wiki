# Benvenuti nella wiki di EPOC!

Questa è la repository del corso di Ingegneria del Software 2.

## Introduzione
### L'idea

_“Vogliamo sviluppare un servizio online per la gestione dell'alimentazione personale in cui l'utente può ottenere consigli specifici (creati per lui) e cercare ricette con vari filtri di ricerca possibili tra cui prezzo e ingredienti.”_

### Il Team

Siamo il gruppo 14
* Federico Izzo, federico.izzo@studenti.unitn.it, GitHub: [fedeizzo](https://github.com/fedeizzo)
* Francesco Bozzo, francesco.bozzo@studenti.unitn.it, GitHub: [FrancescoBozzo](https://github.com/FrancescoBozzo)
* Giacomo Zanolli, giacomo.zanolli@studenti.unitn.it, GitHub: [civts](https://github.com/civts)
* Samuele Conti, samuele.conti@studenti.unitn.it, GitHub: [Samaretas](https://github.com/Samaretas)

### Link

* [GitHub Repo](https://github.com/fedeizzo/EPOC)
* [Product Backlog](https://docs.google.com/document/d/1TCTpizy6CgND0FD3gkKiI9BpSRM39N_k5fbgZ06OJRE/edit?usp=sharing)
* [Backlog Sprint 1 GitHub Project](https://github.com/fedeizzo/EPOC/projects/1) 
* [Heroku](https://epoc-planner.herokuapp.com/)
* [Sprint Backlog](https://docs.google.com/spreadsheets/d/1HDanROJz9rHi4KQgPz5cx7Uv1BlyVa8SzyS0r-Yq4jg/edit?usp=sharing)

TODO: add apiary link

TODO: add test link

### Archittettura
Abbiamo deciso di strutturare il progetto utilizzando diverse tecnologie. Una componente fondamentale è sicuramente il framework [FoalTS](https://foalts.gitbook.io/docs/), attraverso cui siamo stati in grado di definire una gerarchia ben delineata all'interno del nostro progetto.
Dal punto di vista dell'organizzazione delle directory abbiamo sancito una netta separazione tra il modello dell'oggetto da rappresentare, il servizio che interagisce con il modello ed infine controller per fornire le API tramite protocollo HTTP. Per maggiori informazioni rimandiamo alla [pagina wiki](https://github.com/fedeizzo/EPOC/wiki/Architettura) apposita.

### Branching
[pagina branching](https://github.com/fedeizzo/EPOC/wiki/Branching)

### Definizione di done
* il servizio sviluppato racchiude tutte le funzionalità richieste dalla descrizione del task;
* superamento di tutti gli unit test implementati (sia in locale che su Travis);
* revisione da parte di un altro componente del gruppo;
* superamento con successo degli integration test con le altre componenti del progetto.

### Dev-Ops

TODO

## Sprint #1

### Goal
Il principale goal dello sprint 1 è quello di fornire un servizio funzionante con le funzioni core del nostro servizio. Le suddette funzioni riguardano principalmente la gestione dell'utente e la creazione dei piani da parte di un utente.
La scelta di questo goal è stata dettata dalla voglia di poter fornire fin da subito un prodotto utilizzabile.

### Sprint planning
TODO: link allo spreadsheet

I criteri con cui abbiamo definito le user stories da implementare in questo sprint sono i seguenti:
* importanza definita nel product backlog;
* rilevanza al fine di poter consegnare un prodotto potenzialmente usabile.

### Report Scrum Meeting
Rimandiamo alla [pagina interna](https://github.com/fedeizzo/EPOC/wiki/Report-scrum-meeting) alla wiki dove sono presentati i punti salienti che sono stati discussi in alcuni degli Scrum Meeting; questo elenco serve per dare un’idea schematica di quali problemi abbiamo affrontato.