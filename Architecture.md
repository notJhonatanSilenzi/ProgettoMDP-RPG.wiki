# **Progetto MDP-RPG Wiki**

## ** Section 2 - Architecture**
- UI with JavaFX and CSS, from which the user can play the game
- Controllers, called by the UI
- Services, called by the controllers and that access to the repositories
- Repositories, accessed by the services
- Domain, which contains all the base logic and gets called by the services
- Java Objects Serialization files, to persist game sessions and loaded by the services through the domain