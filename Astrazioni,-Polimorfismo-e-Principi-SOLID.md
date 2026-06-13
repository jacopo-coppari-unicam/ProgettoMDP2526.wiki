#  Astrazioni, Polimorfismo e Principi SOLID

Il progetto è stato strutturato facendo uso di astrazioni e polimorfismo per garantire un sistema flessibile ed estendibile, riducendo al minimo l’accoppiamento tra le componenti.

## Astrazione e utilizzo delle interfacce

Le principali entità del gioco fanno uso di interfacce e classi astratte per definire comportamenti comuni:

- Item come base per tutti gli oggetti del gioco
- Equipable per oggetti equipaggiabili (armi e armature)
- Consumable per oggetti utilizzabili (pozioni)
- Skill come base per le abilità

Questo permette di trattare oggetti diversi in modo uniforme senza dipendere dalle implementazioni concrete.

## Polimorfismo

Il polimorfismo viene utilizzato per gestire comportamenti differenti in base al tipo reale dell’oggetto.

Esempi principali:

- gestione degli item nell’inventario tramite una lista generica di Item
- applicazione di effetti differenti tra Weapon, Armor e Potion
- gestione delle abilità con effetti offensivi e di cura tramite una struttura comune

Questo consente di estendere il sistema aggiungendo nuove tipologie senza modificare la logica esistente.

## Principi SOLID applicati

Nel progetto sono stati applicati implicitamente diversi principi SOLID:

- S (Single Responsibility): ogni classe ha un ruolo ben definito (es. Loader, Manager, Controller)
- O (Open/Closed): il sistema è aperto all’estensione (nuovi item o skill) senza modificare la logica esistente
- L (Liskov Substitution): le sottoclassi di Item possono essere utilizzate senza alterare il comportamento del sistema
- D (Dependency Inversion): i controller dipendono da astrazioni e manager, non da implementazioni concrete

## Benefici architetturali

L’uso combinato di astrazione e polimorfismo ha permesso di ottenere:

- codice più modulare e riutilizzabile
- riduzione delle dipendenze tra componenti
- facilità nell’aggiunta di nuove funzionalità (nuovi item, skill o nemici)
- maggiore chiarezza nella separazione delle responsabilità