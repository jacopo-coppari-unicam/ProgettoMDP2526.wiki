# Meccaniche di Gioco e Flussi Operativi

Questa sezione descrive le specifiche funzionali del sistema, illustrando le regole che governano il comportamento dell'entità giocabile, l'interazione con gli oggetti e i flussi logici che determinano lo svolgimento della sessione.

---

## Ciclo di Vita del Profilo Utente

Il ciclo operativo dell'applicazione si articola in tre fasi principali: inizializzazione del contesto, persistenza e terminazione.

### Inizializzazione e Scelta dell'Archetipo
All'avvio, il sistema verifica in modo automatico la presenza di dati pregressi. In assenza di un profilo archiviato, viene avviata una procedura guidata che permette l'assegnazione dell'identità (nome) e la selezione di una classe di partenza. Il sistema mappa questa scelta su matrici di attributi sbilanciate per definire lo stile tattico:

* **Guerriero:** Bilanciamento orientato alla sostenibilità, caratterizzato da un alto quantitativo di punti vita (HP) e una solida difesa base, a scapito di una progressione moderata del danno.
* **Arciere:** Profilo intermedio, incentrato su un valore di attacco standard e coefficienti di protezione moderati.
* **Mago:** Archetipo ad alto impatto offensivo (ATK elevato) strutturato per massimizzare il danno, compensato da una ridotta capacità di assorbimento dei colpi (HP e DEF minimi).

Se la procedura guidata viene interrotta o i dati inseriti risultano non validi, il sistema applica un profilo di ripiego (Fallback Baseline) denominato "UNICAM HERO" con statistiche standardizzate per garantire la stabilità dell'applicazione.

---

## Modulo Inventario e Gestione dell'Equipaggiamento

La gestione delle risorse a disposizione dell'eroe si divide in due categorie concettuali di oggetti: elementi equipaggiabili ed elementi consumabili.

                 [ Item ]
                     |
         +-----------+-----------+
         |                       |
   [ Equipable ]            [ Potion ]
         |
    +----+----+
    |         |
[ Weapon ] [ Armor ]

### Struttura e Interazione delle Dotazioni
Il software permette al giocatore di visualizzare lo stato delle proprie scorte tramite liste interattive. L'interazione con gli oggetti varia in base alla loro natura logica:

1. **Armi e Armature (Equipable):** Quando l'utente attiva un oggetto equipaggiabile dall'interfaccia dell'inventario, il gestore della logica di business (`InventoryManager`) verifica lo slot di destinazione hardware (es. Weapon, Body, Head). Se lo slot è libero, l'oggetto viene rimosso dall'inventario e associato al corpo del personaggio; in caso contrario, viene effettuato lo scambio automatico. L'applicazione applica istantaneamente i modificatori statistici (es. `AtkModifier`, `DefModifier`) alterando i parametri di combattimento.
2. **Rimozione della Dotazione (Unequip):** Il sistema gestisce due flussi di rimozione. Se il giocatore seleziona un oggetto già equipaggiato direttamente dalla lista inventario, questo viene rimosso e i bonus azzerati. Se l'azione viene invocata genericamente, il sistema apre una finestra di dialogo modale che mostra un elenco degli slot attualmente occupati, consentendo una rimozione selettiva.
3. **Consumabili (Potion):** Gli oggetti di tipo pozione non alterano permanentemente la struttura delle statistiche dell'eroe. La loro esecuzione è interdetta durante la fase di esplorazione o navigazione dei menu: un sistema di controllo avverte l'utente che l'uso dei consumabili è limitato esclusivamente alle fasi di scontro attivo.

---

## Sistema delle Abilità (Skill Management)

Il potenziale tattico del personaggio non si limita agli attacchi standard, ma è guidato da un ricettario di tecniche speciali suddivise per categorie di effetto e allineamento elementale.

### Gestione del Loadout
Il giocatore possiede una separazione netta tra la conoscenza teorica delle tecniche e la loro disponibilità pratica sul campo:
* **Inventario delle Abilità (Skill Inventory):** Rappresenta la totalità delle tecniche sbloccate dal personaggio durante il suo percorso.
* **Loadout Attivo (Skill Loadout):** È la barra di selezione rapida che contiene le abilità effettivamente utilizzabili in battaglia. Il sistema impone un vincolo quantitativo rigido sugli slot disponibili. 

L'interfaccia grafica evidenzia lo stato di ogni tecnica tramite indicatori visivi (es. spunte di validazione). Se l'utente tenta di equipaggiare una tecnica superando la capacità massima del loadout o inserendo un duplicato, il sistema intercetta l'azione mostrando un avviso di errore e inibendo la modifica.

### Tipologie e Progressione
Le abilità scalano i propri effetti in base al livello attuale memorizzato nel profilo del giocatore e si dividono in:
* **Abilità Offensive (AttackSkill):** Calcolano l'output di danno applicando i modificatori del livello dell'abilità alle statistiche di attacco base dell'eroe.
* **Abilità di Ripristino (HealSkill):** Calcolano il valore di rigenerazione della salute integrando i parametri di efficacia della cura memorizzati nel file di configurazione con il livello corrente del modificatore.