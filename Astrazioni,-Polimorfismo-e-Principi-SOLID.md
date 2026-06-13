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

## Sistema dei modificatori (Modifier System)

Un elemento centrale dell’estendibilità del sistema è il sistema di modificatori, utilizzato per alterare dinamicamente le statistiche del personaggio.

I modificatori sono rappresentati da una struttura polimorfica:

- AtkModifier → incrementa il valore di attacco
- DefModifier → incrementa il valore di difesa

Le armi e le armature contengono liste di modificatori che vengono applicati in fase di equipaggiamento.

Questo approccio permette di:

- evitare logiche hardcoded sugli item
- combinare effetti diversi in modo modulare
- estendere facilmente il sistema (es. future aggiunte come SpeedModifier o CritModifier)

## Principi SOLID applicati

Nel progetto sono stati applicati implicitamente diversi principi SOLID:

- S (Single Responsibility): ogni classe ha un ruolo ben definito (es. Loader, Manager, Controller)
- O (Open/Closed): nuovi item, skill o modificatori possono essere aggiunti senza modificare la logica esistente
- L (Liskov Substitution): le sottoclassi di Item e Modifier sono intercambiabili con le loro superclassi
- D (Dependency Inversion): i controller dipendono da manager e astrazioni, non da implementazioni concrete
## Benefici architetturali

L’uso combinato di astrazione e polimorfismo ha permesso di ottenere:

- codice più modulare e riutilizzabile
- facilità di espansione del sistema di gioco
- separazione chiara tra logica e dati
- riduzione della complessità nei controller e nei manager