# Product Backlog

**Enter cutscene - Small (Could)**

As an old-fashioned as well as modern RPG gamer, I want to initiate cutscenes by talking to a character/NPC who is part of the cutscene as well as by entering a small zone in an instance so I can get a non-confusing main story progression process.

Acceptance criteria:

* Upon entering a zone, talking to an NPC or touching an NPC (depending on how a specific scene's structure is supposed to look like), cutscene initiates
* Player cannot move their character in the cutscene
* The "confirm" button changes to a button that progresses dialogue

---

**Equipment - Large (Could)**

As a gamer, I want equipment that can give unique advantages that can also bring about disadvantages particular to various boss fights so I can strategize outside of battle.

* Player can use potions and consumables
* Consumable statistics and buffs are different/unique
* Some consumable statistics and buffs are advantageous to specific boss fights

# This Sprint

**Dungeon Graphics - Medium (Should)**

As an RPG gamer, I want to be able to explore a dungeon with adequate visuals and a layout that is intuitive in design.

Acceptance criteria:

* Functional map collision
* Visuals are appropriate for the setting
* Layout is intuitive and has easy to find pathing from entrance to exit

---

**Dungeon Mechanics - Large (Must)**

As a turn-based RPG fan, I want a level or levels that teem with enemies and boss fights so that I can expand my combat capabilities and enjoy exploring dungeons.

Acceptance criteria:

* Character is able to spawn in the dungeon
* Character's position on the map saves when a battle ends
* Enemies are seen moving around the dungeon and will initiate a battle upon collision
* The dungeon ends with a boss fight

---

**Inventory and Stats Menu - Large (Could)**

As an RPG gamer, I want a main menu system that has an accessible organized display of RPG elements such as party members, equipment, items, etc. so I can get an organized system to strategize and extract information.

Acceptance criteria:

* Main menu design is comprehensible and consistent
* Main menu button list accesses different parts of the menu (e.g. pressing the "items" button will display items in the player's inventory)
* Main menu displays important character stats (e.g. magic points
* All outside-of-combat features can be accessed via main menu (e.g. map, settings)

---

**Skills - Medium (Could) - New**

As a person who enjoys strategizing, I want to have special commands that I can utilize that have different functionalities from the "Attack" command so that I can enjoy the thrill of strategy.

Acceptance criteria:

* Each skill is different from one another
* The skills given to each character corresponds to the role that the character plays in combat
* Data storage for party member skills is mutable in that skills can be gained at various points of the game
* Each skill corresponds with a cost to use

---

**Character Design - Large (Should)**

As an RPG gamer, I want character designs that are appropriate to the settings and theme of the story so that I can get a deeper immersion into the setting and theme of the video game.

Acceptance criteria:

* Character designs correlate with the setting and storyline
* Character designs of main characters are unique from all other NPCs
* Character sprite designs are generally consistent in style and size

# Done

**Turn-Based Combat** - **Large (Must)**

As a turn-based RPG fan, I want the order of command execution from both the enemy and the party members to be arbitrary so that combat can be more suspenseful rather than having a repetitive sequence of all party members executing their commands in the same order and then the enemies execute their commands.

Acceptance criteria:

* Command execution from party members and enemies are not fixed
* All party members execute the commands given to them
* Party members are all given commands before executing them
* I can go back to a party member and change the command given to them before command execution begins

---

**Party Statistics - Small (Must) - New**

As an RPG gamer, I want the role that party statistics play in combat so that I can understand the strengths and weaknesses of each party member.

Acceptance criteria:

* Party stats such as HP and SP can be seen outside of combat and in combat
  * HP and SP display changes accordingly during combat
* Each party member has the following stats: Health Points, Skill Points, Strength, Defense, and Magic Potency
* Stats affect various aspects of combat, such as higher strength leading to higher damage from a party member

---

**Command Menu -** **Medium (Must)**

As a turn-based RPG fan, I want an organized and comprehensible command menu so that I can get organized lists of commands that I can give a party member.

Acceptance criteria:

* Command menu displays "Attack", "Skills", and "Items"
* "Attack" button prints the amount of damage dealt to the system
* "Skills" opens a list of skill buttons
* "Items" opens a list that contains the items the player has

---

**Command Queue - Medium (Should)**

As a veteran turn-based RPG fan, I want to be able to customize the command execution of party members so that I can get a new and unique experience in the turn-based RPG genre.

Acceptance criteria:

* Command queue menu displays before command menu
* Command queue reappears after execution of enemy and player commands
* Command queue selections reflect the order of command execution during battle

---

**Enemy Movement - Medium (Must)**

As a player, I want enemies to detect my presence while I am on the map so I can have an engaging challenge and interaction throughout the world.

Acceptance criteria:

* Enemies will follow player if close enough
* Players cannot walk through the enemy
* Enemy will inhibit different animations upon detecting player
* Enemies will not continue to follow outside detection range

---

**Storyline** **- Large (Could)**

As a player, I want a storyline that is engaging and spans the entirety of the game so that I can experience something more than just gameplay.

Acceptance criteria:

* Every element of the game correlates to the story
* Game progression is based on the story
* Storyline is suspenseful
* Storyline conveys the theme of human morality