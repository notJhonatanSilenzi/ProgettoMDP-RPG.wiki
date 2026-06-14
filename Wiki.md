# **Progetto MDP-RPG Wiki**

## **Section 1 - Overview**

### Small description
This is an application for a Role Play Game (RPG) and it was developed for a university project at UNICAM - Università degli Studi di Camerino - Informatica (Information Technology). It's a very simple RPG with a small world game based in levels, and it allows to access different areas of the game from a hub menu. It was very fun to develop, hope you enjoy!

### Goal of the player
There's a certain number of levels in the game. The player must complete all the levels in order to complete the game. Through the game, the enemies will get stronger and they can be more than one in each level. By completing each level, the player will receive some prizes and collect money from each enemy that gets defeated. There are more functionalities in the game, to help the player to complete the game.

### Technologies used
- Java 25
- Gradle
- Kotlin
- Git and GitHub for versioning control
- IntelliJ IDEA for developing
- JavaFX for the UI (through CSS)
- ObjectInputStream and ObjectOutputStream for Java Objects Serialization
- SQLite database
- Hibernate ORM
- JPA (Jakarta Persistence Annotations)

## ** Section 2 - Architecture**
- UI with JavaFX and CSS, from which the user can play the game
- Controllers, called by the UI
- Services, called by the controllers and that access to the repositories
- Repositories, accessed by the services
- Domain, which contains all the base logic and gets called by the services
- Java Objects Serialization files, to persist game sessions and loaded by the services through the domain

## ** Section 3 - Domain functionalities**

### Collectibles
- Consumables (like potions) for single consume
- Equipments (like weapons) for multiple consume
- Item stacks, in order to stack items together. Equipments aren't stackable
- Different types of potions allow to a variety of effects to apply to the player or to an enemy

### Item management and Wallet
- Inventory, to manage collects and drops of item stack
- Wallet for a small economy system for the game
- Equipment management, in order to maintain a selected equipment as current weapon for the player's character

### Characters
- Playable characters with sheets, inventory, wallet and various info like name and archetype
- Enemies with only sheets, a not exchangable equipment and other info. The type of enemy determines its strength
- Different archetypes that can alterate stats

### Combat system
- It's based on fights, in which a player fights with one or more enemies. The combat system is based on turns
- The player can consume potions, attack enemies or change the equipped weapon. The first and second actions consume a turn, the last one doesn't consume a turn
- Enemies can only attack the player
- The actions alterate the stats, contained in the sheets
- The sheet contains the following stats: health points, attack points, defense points and an evade chance
- You can't exit a fight during it, you can only get out by winning or losing the fight

### Archetypes
- Warriors, with high hp and defense, and low attack. Can't evade
- Berserkers, with medium hp, high attack, low defense and a good evade chance
- Clerics, with balanced stats and small chance of evade
- Sorcerers, with high attack and evade chance, and low hp and defense

### Gameplay
- Different levels must be completed by winning fights. The player can receive prizes by winning fights, and money from defeating enemies
- The adventure mode is based on a different collection of levels. The last one requires to defeat a boss
- The market mode reserves a part of gameplay where the player can buy items from the emporium, or sell its own items (Players can't remain with no weapons!)
- The Java Object Serialization is used to save and load the last saved game state, in order to complete the game even in multiple game sessions
- The world game allows to navigate through all these gameplay functionalities

## **Section 4 - AI instruments**
In order to developing this project, i used the following AI instruments.

### GitHub Copilot
- Inline code suggestions
- Auto completion of the code, in case of suggestions which agreed with my design choices and project solution

### ChatGPT
- Correction of errors. The goal was to receive help in detecting the code lines where bugs were generating and for console debugging
- Confronting multiple solutions to implement functionalities. Confronting multiple design choices helped me to figure out the simplest and most adequate choice for my project
- Receiving code examples of design choices, for example with all the objects and libraries of JavaFX in the UI

## **Section 5 - Design Choices**

### MVC archtecture
- The project follows a model-view-controller pattern in order to separate the domain, the UI and the controllers
- The domain contains all the business logic
- The UI defines all the views and scenes for the user experience
- The Controllers contain the calls to the domain, through the service

### Services and repositories
- The services encapsulate the use cases, accessing to repositories if necessary
- The repositories divide the services from the SQLite database, where data are persisted

### Design patterns
- An adapted version of the Builder pattern is used to build complex objects, like the player's character, and contains methods to build required objects like the inventory and the wallet
- A GameSession class is used as a global entry point in order to access the current world game and the current fight, and it's separated from the UI, through the controllers
- Other classes guarantee resusable UI components (such as the inventory UI components and the UI combat sheets) for multiple views

### Interface-based developing
- The project is developed with the goal of referencing to interfaces, in order to guarantee the possibility to possibly extend this project in the future, if possible
- The interfaces contain all the info to develop other classes with similar behaviour

## **Section 6 - Known limitations**
- There is a fixed number of levels, and levels can't be created and added through external configuration files
- The RPG only supports a single-player experience
- The combat is exclusively turn-based
- The enemy AI is very simple and only supports attacking the player
- This RPG is only runnable on desktop devices, and is not supported for mobile devices
- The Market inventory is always the same, it doesn't change dinamically through the game
- The game is very small by number of levels, archetypes and calculate damage system
- Save files generated by object serialization may not be compatible with future versions of the application