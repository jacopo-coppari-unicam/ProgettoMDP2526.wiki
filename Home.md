# Hub di Documentazione Tecnica — ProgettoMDP25-26

Questo portale raccoglie la documentazione ingegneristica e metodologica relativa all'applicazione software d'esame per il corso di Metodologie di Progettazione del Software, sviluppata presso l'Università di Camerino. I contenuti descrivono i criteri di design, l'architettura dei componenti e le scelte implementative adottate.

---

## Specifiche del Sistema e Contesto

L'applicazione si configura come un motore di gioco strategico per simulazioni di combattimento e gestione di risorse a turni. Sviluppato interamente sul paradigma orientato agli oggetti tramite il linguaggio Java, il sistema sfrutta JavaFX per la separazione tra logica di business e presentazione visiva.

Le componenti core includono moduli per il tracciamento dinamico delle statistiche dell'eroe, un sistema di calcolo dei modificatori per armi e armature, e un gestore della persistenza per il salvataggio dello stato di avanzamento in formato JSON tramite algoritmi di risoluzione dei percorsi cross-platform.

### Riferimenti Accademici
* Candidato: Jacopo Coppari
* Istituzione: Università di Camerino (UNICAM)
* Ambito didattico: Metodologie di Progettazione del Software
* Sessione di riferimento: Anno Accademico 2025/2026
* Codice Matricola: 125571

---

## Organizzazione della Documentazione

Le guide e le relazioni tecniche sono strutturate all'interno dei seguenti macro-argomenti:

### 1. Specifica Funzionale e di Gameplay
* [Meccaniche di Gioco e Flussi](https://github.com/jacopo-coppari-unicam/ProgettoMDP2526/wiki/Meccaniche-di-Gioco-e-Flussi-Operativi) – Approfondimento sul ciclo dei turni, sulle regole di interazione con l'inventario e sulla gestione dei consumabili.

### 2. Design dell'Architettura del Software
* [Modello Architetturale e Controller](https://github.com/jacopo-coppari-unicam/ProgettoMDP2526/wiki/Modello-Architetturale-e-Controller) – Analisi del pattern MVC e del coordinamento centralizzato attuato dal MainDashboardController sulle viste collegate.
* [Struttura Dati e Separazione dei Ruoli](https://github.com/jacopo-coppari-unicam/ProgettoMDP2526/wiki/Struttura-Dati-e-Separazione-dei-Ruoli) – Esame delle responsabilità dei sottosistemi (Manager logici e Loader di configurazione).
* [Astrazioni, Polimorfismo e Principi SOLID](https://github.com/jacopo-coppari-unicam/ProgettoMDP2526/wiki/Astrazioni,-Polimorfismo-e-Principi-SOLID) – Relazione tecnica sull'estendibilità del codice tramite interfacce e disaccoppiamento logico.

### 3. Gestione dei Dati e Interfaccia
* [Persistenza e Serializzazione JSON](https://github.com/jacopo-coppari-unicam/ProgettoMDP2526/wiki/Persistenza-e-Serializzazione-JSON) – Studio dei flussi di I/O per il salvataggio dei profili e della gestione flessibile dei path su disco.
* [Sviluppo del Layout e Interfaccia Grafica](https://github.com/jacopo-coppari-unicam/ProgettoMDP2526/wiki/Sviluppo-del-Layout-e-Interfaccia-Grafica) – Mappatura dei nodi FXML, delle finestre di dialogo modali e del sistema di aggiornamento reattivo.

### 4. Ciclo di Vita del Progetto e Metodologie
* [Strategia di Espansione e Configurazione](https://github.com/jacopo-coppari-unicam/ProgettoMDP2526/wiki/Strategia-di-Espansione-e-Configurazione) – Istruzioni per l'inserimento di nuovi elementi di gioco (armi, nemici, skill) agendo esclusivamente sui file esterni.
* [Diario di Sviluppo, Bug e Soluzioni](https://github.com/jacopo-coppari-unicam/ProgettoMDP2526/wiki/Diario-di-Sviluppo,-Bug-Critici-e-Soluzioni) – Registro delle problematiche tecniche affrontate (gestione dell'equipaggiamento, sincronizzazione dei flussi) e relative correzioni.
* [Supporto Tecnologico e Uso dell'AI](https://github.com/jacopo-coppari-unicam/ProgettoMDP2526/wiki/Supporto-Tecnologico-e-Uso-dell%E2%80%99AI) – Documentazione dell'attività di code cleaning, ottimizzazione logica e standardizzazione dei Javadoc tramite intelligenza artificiale.
* [Strumenti di Sviluppo ed Evoluzioni Future](https://github.com/jacopo-coppari-unicam/ProgettoMDP2526/wiki/Strumenti-di-Sviluppo-ed-Evoluzioni-Future) – Elenco degli strumenti software impiegati (controllo versione, automazione) e delle possibili estensioni future del codice.