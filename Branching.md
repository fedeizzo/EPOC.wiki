### Branching
La nomenclatura dei branch è fondamentale per mantenere ordine durante lo sviluppo. Abbiamo optato per la seguente gerarchia:
* il branch `master` corrisponde al canonico branch _production_;
* il branch `staging` corrisponde al canonico branch _develop_;

Durante lo sviluppo del progetto abbiamo lavorato su vari branch derivati da staging, in particolare:
* branch `api`, per la stesura della documentazione dell'api;
* branch `feature-user`, che racchiude lo sviluppo delle varie user stories relative alle gestione degli utenti;
* branch `feature-recipe`, che racchiude i servizi di ricerca e visualizzazione delle ricette;
* branch `feature-plan`, che racchiude il processo di creazione e visualizzazione dei piani alimentari;
* vari branch `fix-*`, per risolvere bug introdotti (nota: non abbiamo creato dei branch nel caso il problema fosse stato risolvibile solo con un commit di piccole dimensioni).

Principalmente abbiamo utilizzato il branch `staging` come singolo punto di incontro per i test di integrazione prima di passare il tutto al branch di production. In aggiunta, nessun commit è stato direttamente eseguito sul branch `master`: l'unica possibilità di modificare il branch di production è attraverso dei merge.

<p align="center">
  <img width="750" src="https://i.imgur.com/8lb85IR.png">
</p>