# Strategia di Espansione e Configurazione 

Il progetto è progettato in ottica estendibile, basandosi su file di configurazione JSON che permettono l’aggiunta di nuovi contenuti senza modifiche alla logica principale del codice.

## Principio di estendibilità

I contenuti principali del gioco (item, skill, nemici e boss) vengono caricati da file esterni. Questo approccio consente di espandere e bilanciare il gioco agendo direttamente sui dati, mantenendo invariata la struttura del codice.

## Inserimento di nuovi elementi

L’estensione del gioco segue una struttura data-driven:

- nuovi item vengono aggiunti nel file degli oggetti
- nuove skill vengono definite nel file delle abilità
- nuovi nemici e boss vengono configurati nei rispettivi file JSON

Ogni elemento è identificato da un ID univoco e da attributi coerenti con il modello dati, così da essere automaticamente gestito dai loader.

## Estensioni future del sistema

L’architettura è stata progettata per supportare facilmente ulteriori sistemi senza modifiche invasive al codice esistente. In particolare:

- Pet System: introduzione di compagni che supportano il giocatore in combattimento, con statistiche e comportamenti propri
- Achievement System: sistema di obiettivi sbloccabili durante il gioco
- Sistema di modificatori avanzati: collegamento tra achievement, pet e bonus passivi tramite ulteriori Modifier, in continuità con quelli già esistenti (AtkModifier, DefModifier)

Queste estensioni seguono lo stesso principio architetturale basato su astrazione e polimorfismo, integrandosi con il sistema esistente senza alterarne la logica principale.

## Coerenza con il sistema di caricamento

I loader (ItemLoader, SkillLoader, EnemyLoader, BossLoader) trasformano i dati JSON in oggetti del dominio, mantenendo separata la logica di gioco dalla configurazione.

Questo consente:

- indipendenza tra codice e contenuti
- aggiornamenti senza ricompilazione
- gestione centralizzata dei dati

## Vantaggi della strategia

Questo approccio permette:

- forte scalabilità del sistema
- facile introduzione di nuovi contenuti
- separazione netta tra logica e dati
- possibilità di evoluzione del gioco in sistemi più complessi (pet, achievement, bonus passivi)