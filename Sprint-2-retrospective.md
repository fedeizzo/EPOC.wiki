# Sprint 2 retrospective

## Analisi retrospettiva sull’organizzazione dello sprint 2

Si è concluso oggi, 15 dicembre 2020, il secondo sprint ed in questo documento raccogliamo le annotazioni retrospettive sull’uso della metodologia Scrum, elencando aspetti positivi e negativi per ricavare una critica costruttiva.

Innanzitutto un fattore che dobbiamo evidenziare è il fatto che, avendo più esperienza del primo sprint, siamo riusciti a gestire gli Scrum meeting (ogni due giorni circa) con molta più efficienza rispetto al primo sprint: mentre nel primo sprint alcuni meeting si sono dilungati anche per un’ora, nel secondo non hanno mai superato la mezz’ora.

Abbiamo quindi avuto nuovamente occasione di osservare quanto sia utile avere un contatto ed una comunicazione costante con i propri collaboratori per non perdere mai il filo di quello su cui si sta lavorando. Ciò ci ha permesso di affrontare prontamente e tempestivamente alcune problematiche in gruppo, che sarebbero state molto più complesse da risolvere in solitario.

Un fattore che il gruppo in generale ha apprezzato molto in questo sprint, che nel primo non era risultato così evidente, è che il feedback continuo dei componenti del gruppo sulle parti di codice sviluppato ci ha aiutato molto a migliorare il prodotto, particolarmente nella parte di sviluppo grafico.

### Carico di lavoro e velocity

Un altro aspetto da segnalare nello sviluppo di questo sprint è il fatto che siamo riusciti ad ottenere una stima molto più accurata del carico di lavoro necessario per il completamento dei task delle user stories.

Nel passaggio dal primo sprint al secondo, abbiamo potuto notare dei miglioramenti in termini di velocity.
Riportiamo ora alcune note sul calcolo della velocity:
* sia per il primo sprint che nel secondo abbiamo previsto di lavorare in media un'ora e mezza al giorno per ciascun componente del gruppo;
* mentre nel primo sprint abbiamo considerato come focus factor 75%, nel secondo ci siamo spinti ad un 80%;
* nel primo sprint non siamo riusciti a completare tutte le user stories che avevamo inserito nello sprint backlog. Questo implica che la velocity effettiva (56 ore) è stata inferiore alla velocity stimata (62 ore);
* nel secondo sprint siamo riusciti a completare tutte le user stories, per un totale di 47.5 ore.

Nel grafico sotto riportato vengono confrontati, per entrambi gli sprint, due valori:
- _expected average velocity_: numero di ore giornaliere medie che come team ci siamo impegnati a dedicare al massimo (ottenuto considerando il focus factor);
- _real average velocity_: numero di ore giornaliere medie che abbiamo effettivamente dedicato.

Una piccola nota: nel primo sprint è possibile notare una grossa divergenza fra expected e real average velocity. Questo dato interessante può essere giustificato col fatto che all'inizio del progetto abbiamo dovuto affrontare una curva di apprendimento non indifferente per poter essere in grado di maneggiare con dimestichezza lo [stack tecnologico](https://github.com/fedeizzo/EPOC/wiki/Stack-tecnologico).

<p align="center">
  <img width="750" src="https://i.imgur.com/jcQVk6Z.png">
</p>

### Rielaborazione endpoint per aderire alle convenzioni CRUD

In seguito ad una revisione delle convenzioni CRUD, abbiamo deciso di effettuare un refactoring dei metodi HTTP degli endpoint, cercando di adattarli il più possibile allo standard. Nonostante ciò, non molti metodi sono stati cambiati; questo è principalmente dovuto al limite secondo il quale, con l’utilizzo di PUT e DELETE, si sia vincolati alla decisione lato client di definire l'URI che rappresenterà la risorsa finale. Ci siamo quindi trovati a preferire degli URI “user friendly” semplici da leggere (mantenendo l’uso della POST) piuttosto che complicarli per poter utilizzare PUT e/o DELETE.

Durante la revisione dell’API abbiamo deciso di assegnare il metodo DELETE ad alcuni endpoint nonostante questo non fosse completamente aderente alla filosofia REST.
Stando alle specifiche, infatti, una DELETE dovrebbe andare a rimuovere una risorsa presente all’URI indicato nella richiesta, cosa non applicabile ai nostri endpoint preference/positive, preference/negative e /favorites.
Le alternative che abbiamo considerato per questi sono state:
* una DELETE con body, che va a cancellare una risorsa disponibile su un altro URI;
* una POST che a livello pratico va ad eliminare la risorsa.

Tra le due abbiamo preferito mantenere la prima per rendere il sistema meno complicato da gestire e per evitare di introdurre del codice che avrebbe portato ridondanza.

### Il feedback degli utenti

Dopo aver concluso la prima iterazione abbiamo richiesto un parere riguardo il lavoro svolto a persone esterne al team, cercando di avere un feedback il quanto più simile possibile a quello che avremmo ottenuto da degli ipotetici stakeholders, secondo la filosofia del design thinking. Questa manovra si è rivelata molto utile per ottenere dei consigli sulla grafica e sull’usabilità del prodotto, che sono sicuramente migliorate rispetto al primo sprint.

Avendo ricevuto numerosi feedback in questo senso abbiamo deciso di creare dei task dedicati completamente al refactoring grafico delle vecchie pagine ed abbiamo optato per l’adozione del framework grafico Bootstrap per mettere il nostro prodotto a livello con lo standard attuale.