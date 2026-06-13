# Meccaniche di Gioco e Flussi Operativi

Questa sezione descrive le specifiche funzionali del sistema, illustrando le regole che governano il comportamento dell'entità giocabile, l'interazione con gli oggetti e i flussi logici che determinano lo svolgimento della sessione.

---

## Ciclo di Vita del Profilo Utente

Il ciclo operativo dell'applicazione si articola in tre fasi principali: inizializzazione del contesto, persistenza e terminazione.

### Inizializzazione
All’avvio il sistema verifica la presenza di un salvataggio. Se non esiste, viene creato un nuovo personaggio tramite una procedura guidata in cui il giocatore sceglie nome e classe.

Le classi disponibili definiscono uno stile di gioco diverso:

- Guerriero: alto HP e difesa, attacco bilanciato
- Arciere: statistiche equilibrate, buona versatilità
- Mago: alto attacco ma bassa difesa e HP

Se la creazione viene annullata o i dati non sono validi, viene assegnato un personaggio base (“UNICAM HERO”) per garantire il funzionamento del gioco.

---

## Modulo Inventario e Gestione dell'Equipaggiamento

Gli oggetti si dividono in due categorie principali:
- Equipaggiabili (armi e armature)
- Consumabili (pozioni)

Le armi e armature possono essere equipaggiate negli slot dedicati. Se lo slot è occupato, il sistema gestisce automaticamente la sostituzione.

Quando un oggetto viene equipaggiato, i relativi bonus (ATK/DEF) vengono applicati immediatamente al personaggio.

Le pozioni invece non vengono equipaggiate: sono utilizzabili solo durante il combattimento e hanno effetti temporanei, come il recupero HP.

Il sistema permette anche la rimozione dell’equipaggiamento sia direttamente dall’inventario sia tramite una selezione degli slot occupati.

---

## Sistema delle Abilità (Skill Management)

Le abilità rappresentano le tecniche speciali del personaggio e sono divise tra:
- abilità offensive
- abilità di cura

Il giocatore possiede tutte le abilità sbloccate, ma solo alcune possono essere inserite nel loadout attivo, cioè la selezione utilizzabile in combattimento.

Se il giocatore prova a superare il numero massimo di abilità equipaggiabili o a inserire duplicati, l’azione viene bloccata.

Le abilità scalano con il livello del personaggio e migliorano i loro effetti nel tempo.

### Tipologie e Progressione
Le abilità scalano i propri effetti in base al livello attuale memorizzato nel profilo del giocatore e si dividono in:
* **Abilità Offensive (AttackSkill):** Calcolano l'output di danno applicando i modificatori del livello dell'abilità alle statistiche di attacco base dell'eroe.
* **Abilità di Ripristino (HealSkill):** Calcolano il valore di rigenerazione della salute integrando i parametri di efficacia della cura memorizzati nel file di configurazione con il livello corrente del modificatore.