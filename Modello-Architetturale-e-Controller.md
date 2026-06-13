# Modello Architetturale e Controller

Il progetto segue un’architettura ispirata al pattern MVC (Model–View–Controller), con una separazione tra logica di dominio, interfaccia grafica e gestione dei flussi applicativi.

## Struttura generale
Il sistema è organizzato in tre livelli principali:

- Model: contiene le entità di gioco (Player, Enemy, Item, Skill, Stats) e la logica dei dati
- View: realizzata in JavaFX tramite file FXML, gestisce l’interfaccia utente
- Controller: coordina l’interazione tra UI e logica di gioco

A supporto del modello sono presenti componenti di servizio come manager e loader, che si occupano della gestione dei dati e delle regole applicative.

## Controller principali

L’applicazione utilizza un controller centrale (MainDashboardController) che funge da punto di coordinamento tra le varie sezioni del gioco.

Da questo controller dipendono diversi sotto-controller specializzati:

- StatusController: gestione informazioni del personaggio
- CharacterController: visualizzazione e statistiche del player
- InventoryController: gestione inventario ed equipaggiamento
- SkillController: gestione abilità e loadout
- CombatController: logica e interfaccia del combattimento
- SaveSystemController: gestione salvataggi e caricamenti

Questa struttura permette di mantenere ogni componente separato e focalizzato su una singola responsabilità.

## Manager e logica di gioco

La logica applicativa non è contenuta nei controller, ma viene delegata a classi dedicate:

- InventoryManager: gestione equipaggiamento e oggetti
- EnemyManager: gestione nemici e boss
- BattleManager: gestione turni di combattimento
- SaveManager: serializzazione e deserializzazione del player
- ItemLoader / SkillLoader / EnemyLoader: caricamento dati da file JSON

Questo approccio evita che i controller contengano logica complessa, migliorando manutenibilità e leggibilità.

## Flusso dei dati

Il flusso principale del sistema è il seguente:

- Il controller riceve input dalla UI (FXML)
- Delegazione della logica ai manager
- Aggiornamento del modello (Player, Inventory, ecc.)
- Refresh delle view tramite il MainDashboardController

Questo garantisce una separazione chiara tra input utente, logica di gioco e rappresentazione grafica.


# Struttura dei Package
```bash +---java
¦   +---it
¦       +---unicam
¦           +---cs
¦               +---mpgc
¦                   +---rpg125571
¦                       ¦   App.java
¦                       ¦   
¦                       +---logic
¦                       ¦   ¦   InventoryManager.java
¦                       ¦   ¦   LootChance.java
¦                       ¦   ¦   SaveManager.java
¦                       ¦   ¦   
¦                       ¦   +---battle
¦                       ¦           BattleManager.java
¦                       ¦           EnemyManager.java
¦                       ¦           
¦                       +---model
¦                       ¦   +---character
¦                       ¦   ¦       Damageable.java
¦                       ¦   ¦       Enemy.java
¦                       ¦   ¦       GameCharacter.java
¦                       ¦   ¦       Inventory.java
¦                       ¦   ¦       Player.java
¦                       ¦   ¦       Stats.java
¦                       ¦   ¦       
¦                       ¦   +---enums
¦                       ¦   ¦       BattleState.java
¦                       ¦   ¦       Element.java
¦                       ¦   ¦       EnemyType.java
¦                       ¦   ¦       EquipmentSlot.java
¦                       ¦   ¦       ItemType.java
¦                       ¦   ¦       
¦                       ¦   +---item
¦                       ¦   ¦   ¦   AbstractItem.java
¦                       ¦   ¦   ¦   Consumable.java
¦                       ¦   ¦   ¦   Equipable.java
¦                       ¦   ¦   ¦   Equipment.java
¦                       ¦   ¦   ¦   Item.java
¦                       ¦   ¦   ¦   
¦                       ¦   ¦   +---itemtype
¦                       ¦   ¦           Armor.java
¦                       ¦   ¦           Material.java
¦                       ¦   ¦           Potion.java
¦                       ¦   ¦           Weapon.java
¦                       ¦   ¦           
¦                       ¦   +---modifier
¦                       ¦   ¦       AtkModifier.java
¦                       ¦   ¦       DefModifier.java
¦                       ¦   ¦       MaxHpModifier.java
¦                       ¦   ¦       Modifier.java
¦                       ¦   ¦       ModifierSource.java
¦                       ¦   ¦       ModifierSystem.java
¦                       ¦   ¦       TemporaryModifier.java
¦                       ¦   ¦       
¦                       ¦   +---skill
¦                       ¦           AbstractSkill.java
¦                       ¦           AttackSkill.java
¦                       ¦           DamageSkill.java
¦                       ¦           HealingSkill.java
¦                       ¦           HealSkill.java
¦                       ¦           PlayerSkill.java
¦                       ¦           Skill.java
¦                       ¦           SkillLoadout.java
¦                       ¦           
¦                       +---storage
¦                       ¦       BossLoader.java
¦                       ¦       EnemyLoader.java
¦                       ¦       ItemLoader.java
¦                       ¦       PlayerDeserializer.java
¦                       ¦       PlayerSerializer.java
¦                       ¦       SkillLoader.java
¦                       ¦       
¦                       +---view
¦                               CharacterController.java
¦                               CombatController.java
¦                               InventoryController.java
¦                               MainDashboardController.java
¦                               SaveSystemController.java
¦                               SkillController.java
¦                               StatusController.java
¦                               
+---resources
    ¦   boss.json
    ¦   character_view.fxml
    ¦   combat_view.fxml
    ¦   enemies.json
    ¦   inventory_view.fxml
    ¦   items.json
    ¦   main_view.fxml
    ¦   savesystem_view.fxml
    ¦   skills.json
    ¦   skill_view.fxml
    ¦   status_view.fxml
    ¦   
    +---resources
            player_save.json
```