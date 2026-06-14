# **Progetto MDP-RPG Wiki**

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