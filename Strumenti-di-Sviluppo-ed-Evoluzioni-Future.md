# Strumenti di Sviluppo ed Evoluzioni Future

Il progetto è stato sviluppato utilizzando strumenti standard di sviluppo software e una struttura progettata per garantire modularità, manutenzione ed estendibilità.

## Strumenti di sviluppo

Durante lo sviluppo sono stati utilizzati i seguenti strumenti:

- Git / GitHub per il controllo versione e la gestione delle modifiche
- Gradle per l’automazione del build system e la gestione delle dipendenze
- JavaFX per la realizzazione dell’interfaccia grafica
- Scene Builder per la progettazione delle interfacce FXML
- IDE (IntelliJ IDEA o equivalente) per sviluppo, debugging e refactoring

Questi strumenti hanno permesso una gestione ordinata del progetto e un ciclo di sviluppo più efficiente.

## Automazione e struttura del progetto

Gradle è stato utilizzato per automatizzare compilazione, esecuzione e gestione delle librerie.

La struttura del progetto è basata su una separazione in moduli (model, controller, manager, loader), che facilita lo sviluppo incrementale e la manutenzione.

## Evoluzioni future del progetto

L’architettura è stata progettata per supportare estensioni senza modifiche invasive alla logica esistente. Le possibili evoluzioni includono:

- introduzione di un sistema Pet, con entità che supportano il giocatore in combattimento
- sistema di Achievement, collegato a ricompense e bonus passivi tramite modificatori
- ampliamento del sistema di Modificatori, con nuove tipologie oltre ATK e DEF
- implementazione di un negozio per skill, dove il giocatore può acquistare e sbloccare abilità tramite valuta di gioco
- introduzione di una bacheca missioni, con obiettivi dinamici (es. eliminare specifici nemici e ottenere loot dedicato)
- espansione dei contenuti tramite nuovi item, skill e nemici gestiti via file di configurazione

## Evoluzione del sistema di persistenza

Un possibile miglioramento strutturale riguarda la gestione dei dati:

- attualmente il sistema utilizza file JSON per la persistenza
- in una versione futura è prevista la migrazione verso un database relazionale (es. MySQL o SQLite)

Questa evoluzione permetterebbe:

- maggiore scalabilità nella gestione dei dati
- query più efficienti e strutturate
- migliore gestione di missioni, inventario e progressione del giocatore
- separazione più robusta tra logica applicativa e persistenza

## Considerazioni finali

La struttura attuale del progetto è stata progettata per essere estendibile e modulare, consentendo l’introduzione di nuovi sistemi di gioco e una possibile evoluzione verso un’architettura basata su database senza modifiche invasive al core logico.