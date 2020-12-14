# Sprint 2 retrospective

## Analisi retrospettiva sull’organizzazione dello sprint 2

Si è concluso oggi il secondo sprint ed in questo documento raccogliamo le annotazioni retrospettive sull’uso della metodologia Scrum, elencando aspetti positivi e negativi per creare una critica costruttiva.

Innanzitutto un fattore che dobbiamo evidenziare è il fatto che, avendo più esperienza del primo sprint, siamo riusciti a gestire gli Scrum meeting (ogni due giorni circa) con molta più efficienza rispetto al primo sprint: mentre nel primo sprint alcuni meeting si sono dilungati anche un’ora, nel secondo non hanno mai superato la mezz’ora.

Abbiamo quindi avuto di nuovo occasione di osservare quanto sia utile avere un contatto ed una comunicazione costante con i propri collaboratori per non perdere mai il filo di quello che si sta creando e per affrontare più in fretta problematiche che in gruppo sono state risolte molto prima di quanto sarebbero state risolte lavorando in solitario.

Un fattore che il gruppo in generale ha apprezzato molto in questo sprint, che nel primo non era risultato così evidente, è che il feedback continuo dei componenti del gruppo sulle parti di codice sviluppato ci ha aiutato molto a migliorare il prodotto, particolarmente nella parte di sviluppo grafico.

Un’altro aspetto da segnalare nello sviluppo di questo sprint è il fatto che siamo riusciti ad ottenere una stima molto più accurata del carico di lavoro necessario per il completamento dei task e delle user stories, il che è risultato poi in una stima della velocity più accurata.

<p align="center">
  <img width="750" src="https://i.imgur.com/Bu5Id05.png">
</p>

In seguito ad una revisione delle regole CRUD abbiamo deciso di effettuare un refactoring dei metodi HTTP degli endpoint. Cercando di capire come poterli correggere in maniera tale che rispettassero le convenzioni dettate da CRUD. Nonostante ciò, non molti metodi sono stati cambiati; questo è principalmente dovuto al limite secondo il quale, con l’utilizzo di PUT e DELETE, si sia vincolati alla decisione lato client dell’URI che rappresenterà la risorsa finale. Ci siamo quindi trovati a preferire degli URI “user friendly” semplici da leggere (mantenendo l’uso della POST) piuttosto che complicarli per poter utilizzare PUT e/o DELETE.

Durante la revisione dell’API abbiamo deciso di assegnare il metodo DELETE ad alcuni endpoint nonostante questo non fosse completamente aderente alla filosofia REST.
Stando alle specifiche, infatti, una DELETE dovrebbe andare a rimuovere una risorsa presente all’URI indicato nella richiesta, cosa non applicabile ai nostri endpoint preference/positive, preference/negative e /favorites.
Le alternative che abbiamo considerato per questi sono state
una DELETE con body, che va a cancellare una risorsa disponibile su un altro URI
una POST che a livello pratico andava ad eliminare la risorsa
Tra le due abbiamo preferito mantenere la prima per rendere il sistema meno complicato da gestire e per evitare di introdurre del codice che avrebbe portato ridondanza.

Dopo aver concluso la prima iterazione abbiamo richiesto un parere riguardo il lavoro svolto a persone esterne al team, cercando di avere un feedback il quanto più simile possibile a quello che avremmo ottenuto da degli ipotetici stakeholders, secondo la filosofia del design thinking. Questa manovra si è rivelata molto utile per ottenere dei consigli sulla grafica e sull’usabilità del prodotto, che sono sicuramente migliorate rispetto al primo sprint.

Avendo ricevuto numerosi feedback in questo senso abbiamo deciso di creare dei task dedicati completamente al refactoring grafico delle vecchie pagine ed abbiamo optato per l’adozione del framework grafico Bootstrap (Bootstrap 5) per mettere il nostro prodotto a livello con lo standard odierno.