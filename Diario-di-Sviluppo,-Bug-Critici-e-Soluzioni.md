# Diario di Sviluppo, Bug Critici e Soluzioni

Questa sezione raccoglie le principali problematiche tecniche emerse durante lo sviluppo del software, con relative cause e soluzioni adottate per garantire la stabilità del sistema.

## Gestione dei path e caricamento risorse JSON
Contesto e problema

Durante lo sviluppo del sistema di persistenza e dei loader (item, skill, nemici, player), si sono verificati problemi nel caricamento dei file JSON (items.json, skills.json) in base all’ambiente di esecuzione (IDE vs esecuzione da JAR). In alcuni casi venivano generati errori di tipo NoSuchFileException o i file non venivano trovati.

### Soluzione

Il problema era legato alla gestione dei percorsi file.

È stata introdotta una strategia di risoluzione dei path a più livelli:

- ricerca nel filesystem del progetto (ambiente di sviluppo)
- fallback sulla directory di esecuzione
- utilizzo del ClassLoader per le risorse interne

Questo ha permesso di rendere il caricamento dei dati indipendente dall’ambiente di esecuzione.

## Bug nella rimozione dell’equipaggiamento (Unequip)
Contesto e problema

Nell’inventario, la rimozione di oggetti equipaggiati non era sempre coerente. In particolare, se non veniva selezionato correttamente l’oggetto nella lista, il sistema non riusciva ad associare lo slot corretto del personaggio.

### Soluzione

La logica è stata separata in due casi:

se l’oggetto selezionato è Equipable, lo slot viene ricavato direttamente dall’oggetto
se non c’è una selezione valida, il sistema mostra un dialog con gli slot occupati e permette la scelta manuale

Questo ha reso il processo più robusto e meno dipendente dalla UI.

## Desincronizzazione tra modello e interfaccia
Contesto e problema

In alcune situazioni (equipaggiamento, uso oggetti, caricamento salvataggi) le modifiche al modello non venivano immediatamente riflesse nella UI.

### Soluzione

È stato introdotto un punto di sincronizzazione centralizzato nel MainDashboardController.

Dopo ogni modifica significativa del modello viene eseguito un refresh globale delle view tramite:

aggiornamento delle liste osservate
richiamo del metodo di refresh su tutti i controller

Questo ha eliminato le inconsistenze tra stato interno e interfaccia grafica.

## Considerazioni finali

Le problematiche affrontate hanno portato a una maggiore separazione delle responsabilità e a una gestione più stabile dello stato del sistema, migliorando la coerenza tra logica di gioco e interfaccia utente.