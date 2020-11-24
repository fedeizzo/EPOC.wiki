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

TODO: add apiary link

TODO: add sprint backlog link

TODO: add test link

### Archittettura
Abbiamo deciso di strutturare il progetto utilizzando diverse tecnologie. Una componente fondamentale è sicuramente il framework [FoalTS](https://foalts.gitbook.io/docs/), attraverso cui siamo stati in grado di definire una gerarchia ben delineata all'interno del nostro progetto.
Dal punto di vista dell'organizzazione delle directory abbiamo sancito una netta separazione tra il modello dell'oggetto da rappresentare, il servizio che interagisce con il modello ed infine controller per fornire le API tramite protocollo HTTP. Per maggiori informazioni rimandiamo alla [pagina wiki](https://github.com/fedeizzo/EPOC/wiki/Architettura) apposita.

### Branching
La nomenclatura dei branch è fondamentale per mantenere ordine durante lo sviluppo. Abbiamo optato per la seguente gerarchia:
* il branch `master` è il production;
* il branch `staging` è il develop;

Durante lo sviluppo del progetto abbiamo lavorato su vari branch derivati da staging, in particolare:
* branch `api`, per la stesura della documentazione dell'api;
* branch `feature-user`, che racchiude lo sviluppo delle varie user stories relative alle gestione degli utenti;
* branch `feature-recipe`, che racchiude il processo di creazione e visualizzazione dei pi;
* branch `feature-plan`, che racchiude il processo di creazione e visualizzazione dei piani alimentari;
* vari branch `fix-*`, per risolvere bug introdotti (nota: non abbiamo creato dei branch nel caso il problema fosse stato risolvibile solo con un commit di piccole dimensioni).

Principalmente abbiamo utilizzato il branch `staging` come singolo punto di incontro per i test di integrazione prima di passare il tutto al branch di production. In aggiunta, nessun commit è stato direttamente eseguito sul branch `master`: l'unica possibilità di modificare il branch di production è attraverso dei merge.

<p align="center">
  <img width="750" src="https://i.imgur.com/Piwgs0o.png">
</p>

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