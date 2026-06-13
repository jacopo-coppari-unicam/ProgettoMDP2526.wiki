# Sviluppo del Layout e Interfaccia Grafica

L’interfaccia grafica del progetto è realizzata in JavaFX tramite file FXML, con una separazione tra layout, logica di controllo e gestione dello stato dell’applicazione.

## Struttura dell’interfaccia

La UI è suddivisa in più viste FXML, ciascuna dedicata a una specifica area funzionale:

- status del personaggio
- gestione inventario
- gestione abilità
- combattimento
- sistema di salvataggio

Ogni vista è associata a un controller dedicato, responsabile della gestione delle interazioni dell’utente.

## Mappatura dei nodi FXML

I nodi definiti nei file FXML vengono collegati ai rispettivi controller tramite annotazioni @FXML.

Questo consente di:

- accedere direttamente ai componenti grafici (bottoni, liste, aree di testo)
- aggiornare dinamicamente l’interfaccia in base allo stato del modello
- separare chiaramente layout e logica applicativa

## Finestre di dialogo modali

L’interazione con l’utente avviene anche tramite finestre modali JavaFX, utilizzate per operazioni che richiedono una scelta esplicita.

Le principali tipologie utilizzate sono:

- dialoghi di scelta (ChoiceDialog) per selezione di nemici, classi o azioni
- finestre di conferma (Alert) per operazioni critiche come uscita o salvataggio
- input testuali (TextInputDialog) per la creazione del personaggio

Le finestre modali garantiscono un flusso controllato dell’interazione, bloccando temporaneamente l’interfaccia fino a una risposta dell’utente.

## Sistema di aggiornamento reattivo

L’interfaccia viene aggiornata in modo reattivo in base alle modifiche del modello dati.

Il flusso principale prevede:

- modifica dello stato del modello (Player, Inventory, ecc.)
- aggiornamento tramite manager o controller centrale
- refresh delle view interessate

Il MainDashboardController agisce come punto di coordinamento per sincronizzare le varie sezioni dell’interfaccia.

## Considerazioni architetturali

Questa struttura consente:

- separazione tra layout grafico e logica di gioco
- aggiornamenti coerenti dell’interfaccia
- riduzione della duplicazione del codice nei controller
- maggiore chiarezza nella gestione delle interazioni utente