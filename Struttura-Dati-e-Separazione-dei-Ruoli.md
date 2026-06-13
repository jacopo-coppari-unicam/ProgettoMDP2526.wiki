# Struttura Dati e Separazione dei Ruoli

Il progetto adotta una separazione netta tra i dati di gioco, la logica applicativa e il caricamento delle configurazioni, al fine di mantenere il sistema modulare e facilmente estendibile.

## Struttura dei dati (Model)

Le entità principali del gioco rappresentano lo stato del mondo e del giocatore:

- Player: contiene progressione, statistiche, inventario e abilità
- Enemy / Boss: definiscono i nemici con statistiche e ricompense
- Item: rappresenta oggetti generici del gioco
- Weapon / Armor / Potion: specializzazioni degli oggetti
- Skill: abilità utilizzabili dal giocatore

Questi elementi costituiscono il modello dati centrale e non contengono logica UI.

## Manager (logica di gioco)

La logica operativa è delegata a classi di servizio dedicate, che gestiscono le regole del gioco:

- BattleManager: gestisce il sistema di combattimento a turni
- InventoryManager: gestisce equipaggiamento e utilizzo oggetti
- EnemyManager: fornisce accesso e selezione dei nemici
- SaveManager: gestisce salvataggio e caricamento del player

Questi componenti operano sul modello e incapsulano le regole di gioco, evitando che i controller contengano logica complessa.

## Loader (configurazione e dati statici)

I dati statici del gioco vengono caricati tramite loader dedicati che leggono file JSON:

- ItemLoader: carica oggetti del gioco
- SkillLoader: carica abilità disponibili
- EnemyLoader: carica nemici standard
- BossLoader: carica boss e relative caratteristiche

Questo approccio permette di separare i dati di configurazione dalla logica, rendendo il gioco facilmente modificabile senza interventi sul codice.

## Separazione delle responsabilità

L’architettura segue un principio di separazione dei ruoli:

- i Model rappresentano i dati
- i Manager gestiscono le regole e la logica
- i Loader gestiscono l’inizializzazione dei dati
- i Controller coordinano la comunicazione tra UI e logica