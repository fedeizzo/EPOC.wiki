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