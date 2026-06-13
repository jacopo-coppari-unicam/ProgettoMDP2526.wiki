# Persistenza e Serializzazione JSON

Il progetto utilizza la serializzazione JSON per la gestione della persistenza dei dati del giocatore e delle configurazioni di gioco.

## Struttura della persistenza

I dati vengono suddivisi in due categorie:

- Dati statici di gioco (item, skill, nemici, boss) caricati da file JSON in sola lettura
- Dati dinamici del giocatore (profilo, inventario, progressione) salvati e caricati localmente

Il salvataggio principale riguarda lo stato del Player, che include statistiche, inventario, equipaggiamento e abilità.

## Serializzazione e deserializzazione

Il sistema di persistenza si basa su flussi di input/output che permettono di:

- salvare lo stato corrente del giocatore su file JSON
- ricostruire l’oggetto Player a partire dal file salvato

Questo consente di mantenere la continuità della partita tra diverse sessioni di gioco.

## Gestione dei path

La gestione dei file è stata progettata per distinguere tra:

- risorse interne del progetto (file di configurazione del gioco)
- file esterni di salvataggio generati dall’utente


## Flusso di salvataggio

Il processo di persistenza segue un flusso semplice:

- il SaveManager riceve lo stato del player
- i dati vengono convertiti in formato JSON
- il file viene scritto su disco nel percorso dedicato
- in fase di caricamento, il JSON viene letto e convertito nuovamente in oggetto

## Considerazioni architetturali

Questa separazione tra dati statici e dinamici permette di:

- mantenere il gioco facilmente estendibile
- evitare dipendenze dirette tra logica di gioco e filesystem
- garantire una gestione più sicura e controllata della persistenza