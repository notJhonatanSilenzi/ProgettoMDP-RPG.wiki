# **ProgettoMDP-RPG Wiki**

## ** Section 4 - Domain functionalities**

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