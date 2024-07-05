**Week of May 27 through June 2, 2024**

**Issues:** Concerned if all characters can have at least one of their skills implemented. May need help with the Skills Implementation Pt 2 task (the task does not need Pt 1 to be done).

**Activity Report**

_Skills - Skills Implementation Pt 2_

40 Minutes

In partyStats.gd, I created a dictionary called `sp_cost` to create key value pairs where the key is the name of the skill and the value is how much SP it costs to use that skill. I also created a method called `turn_character_sp()` so that party members' list indices can be evaluated to their respective SP variables.

In battleObject.gd, I stored a reference to the partyStats.gd `turn_character_sp()` method in a variable called `character_sp`. Then, for the if statements that process a skill being used, I subtract the reference to the character's SP attribute by how much SP should be deducted by accessing the `sp_cost` dictionary and finding the value associated with the skill used.

I then created SP bar scripts for Lorane, Raflahn, and Younn. Specifically, in their `ready()` functions, the bar's max value is set to the respective character's current SP and in the `process(delta)` function, the script looks out for a signal called `update_sp`.

I created a signal in signals.gd called `update_sp` with optional parameter `character_sp`. In battleObject.gd, when a skill is issued the signal `update_sp` is sent with argument `character_sp` passed. Then, when the SP bar scripts connect with this signal, the function `change_value()` runs with parameter `character_sp`. In this function, if the `current_turn` is the character's respective index, then the SP bar's `value` attribute updates to the value of `character_sp`.

Files touched:

* partyStats.gd
* signals.gd
* battleObject.gd
* ancel_sp.gd
* lorane_sp.gd
* raflahn_sp.gd
* younn_sp.gd

May 29, 2024 @9:14AM Moved to In Progress

_Turn-Based Combat (Large) - Character Turn Indication (Medium) - In Progress_

80 minutes

Swarm: Helped Aidan finish this task.

Fixed the positioning and sizing of the "indicator" sprite.

I attempted to make references to each character's indicator sprite by way of child indexxing. However, for some unknown reason, doing so returned "null". After a long search to determine why the script thinks that the node I want to reference is "null" (the remote view of the scene tree said that these nodes are not null), I thought of a different approach. Instead, I made the assignments in a for loop, which is discussed later in this report.

Initiated four variables at the top of battleParty.gd, which are `ancel_indicator`, `lorane_indicator`, `raflahn_indicator`, and `younn_indicator`. Then, in `ready()` under the for loop, I assigned each indicator variable with each character's corresponding "indicator" sprite.

In `process(delta)`, the signal `nextTurn` connects and runs the function `change_indicator`. In this function, the incrementation of `current_turn` is processed by changing the turn indicator to appear for the next character and disable the visibility of the previous character's indicator.

Files touched:

* battleParty.gd
* battleParty.tscn

May 28, 2024 @8:19PM Moved to For Review

_Skills - Skills Implementation Pt 1 - To do_

180 minutes

Created a script called skill_1.gd that is attached to the skill_1 button in the command_menu.tscn. I made the "skills" button's signal additionally connect to the skill_1.gd script.

Under the function `on_skills_pressed()`, skill_1.gd evaluates a series of if statements to determine whether its text should display Ancel's, Lorane's, Raflahn's, or Younn's first skill. This is based on the global variable `current_turn`.

Added a line in battleObject.gd under `on_selection_pressed()` that increases the `current_turn` by 1 if `current_turn` is not greater or equal to 4. Consequently, I removed the lines in command_menu.gd that increments and decrements `current_turn` since this was bad design, leading to bugs.

I created a signal using the Godot signal UI that emits when the skill_1 button is pressed and connects to skills_window.gd. This created a function `on_skill_1_pressed()` automatically. In this function, I emit the `input_command` signal with two arguments, which are skill_1.gd's current contents of the `text` variable and the `current_turn`. I also emitted the `selectionState` signal and turned the visibility of the command menu off.

In battleObject.gd, under `on_selection_pressed()`, I added an if statement in the section that processes input commands that evaluates the input of the "Hard Slash" skill. I used the same enemy HP deduction line that I made for the "Attack" command except I made the last part of the expression ("randi_range") choose between two greater values than "Attack".

In command_menu.gd, I removed lines of code under the `skills_pressed` and `items_pressed` functions where the `$command_ui` visibility is set to `false`. Then, I modified the `next_turn()` function. Specifically, I created a for loop that iterates over all nodes in the command_menu scene and sets these nodes' visibility to `false`. Then, after the await timer finishes, the command_menu scene's visibility is set back to `true` and then only sets `$command_ui`'s visibility to `true`.

In battle_instance.gd, I added a function called `magic_attack()`. In this function, the base magic damage is 5. Then, I wrote if branches that determine which character's `[CHARACTER].magic` stat to draw from. Then, I added the corresponding character's magic stat with the base magic damage and assigned this sum to `inflict_damage`.

In slime.gd, under the `init()` function, I added an extra statistic called "weaknesses" and assigned the `weaknesses` variable with a list that contains two string elements. Specifically, the two elements were "Fire" and "Blizzard". I also increased the slime's HP attribute to a higher value so that taking advantage of weaknesses does not immediately kill a slime. Thus, I also updated the values of the hp1 progress var, specifcally its "Max Value" and "Value" to correspond with the slime's HP.

_Simplifying parts of script_

In battleObject.gd, I initialized a new variable directly under `on_selection_pressed()`, called `enemy` which references the assigned script of the enemy. Consequently, I changed the references to the enemy script attributes from `get_child(0).[ATTRIBUTE]` to `enemy.[ATTRIBUTE]`. Furthermore, I noticed that the calculations for deducting `enemy.HP` were extremely long. I also noticed that the first two parts of the equation were the same depending on whether the calculation is for a physical or magic attack. Therefore, I stored these calculations in variables called `physical_calculation` and `magic_calculation` and consequently, made the calculation for `enemy.HP -= [EQUATION]` shorter.

Under `on_selection_pressed()`, I wrote an if branch that evaluates the "Thunder" skill being used. If "Thunder" is in the enemy's `weaknesses` list, then a higher damage calculation results. If "Thunder" is not one of the enemy's weaknesses, then a weaker damage calculation results.

In partyStats.gd, I added two variables called `physical_attacks` and `magic_attacks` that store lists of all the physical and magical attacks in the game respectively. This is to make the `on_selection_pressed()` function shorter and less redundant.

For all magic attacks under `on_selection_pressed()`, they are evaluated under one if statement (at least for Thunder, Fire, and Blizzard). If the `command_given` is one of the enemy's weaknesses, then a greater calculation occurs. Otherwise, if the magic attack is not one of the enemy's weaknesses, a base calculation occurs for enemy HP deduction.

Created a script called skill_2.gd that makes the "skill_2" button's `text` attribute display a text label of the corresponding character's second skill. This function runs when a signal from the "skills" button is received. Then, I created a signal emitted from the "skill_2" button that connects to skills_window.gd. Upon connection of this signal, the function `on_skill_2_pressed()` runs where the `selectionState` and `input_command` signals emit.

Created a script called skill_3.gd that makes the "skill_3" button's `text` attribute display a text label of the corresponding character's third skill. This function runs when a signal from the "skills" button is received. Then, I created a signal emitted from the "skill_3" button that connects to skills_window.gd. Upon connection of this signal, the function `on_skill_3_pressed()` runs where the `selectionState` and `input_command` signals emit.

I updated the fonts of the text under the "sp_cost" Sprite2D to the updated font we're using and made the font size 80.

Files touched:

* skill_1.gd
* command_menu.tscn
* battleObject.gd
* command_menu.gd
* skills_window.gd
* slime.gd
* battle_instance.gd
* partyStats.gd
* skill_2.gd
* skill\_[3.g](http://3.gd)d

May 28, 2024 @3:04PM Moved to For Review

Signatures: Dewei Su, Aidan Winters, Aaron Ndow

---

**Week of May 20 through May 26, 2024**

**Issues:** There are no issues to report.

**Activity Report**

_Skills - Skills and Functions - To do_

15 minutes

Wrote a list of skills for Ancel, Lorane, Raflahn, and Younn. Each skill has a description for what purpose it serves in battle and describes how much SP will be consumed in order to use that skill.

May 24, 2024 @4:08PM Moved to For Review

_Turn-Based Combat - Play Defeat (Medium) - For Review_

2 minutes

Ran the game using Godot. I collided with the slime to initiate battle. To simulate the end of a turn, I repeatedly pressed the "End Turn" button until the slimes reached the players. When the slimes reached the players, I saw a box displaying "Defeat" at the top and all party members disappeared from the battle instance. Whether intentional or not, nothing happens after the players disappear and "Defeat" displays. However, the task does meet all acceptance criteria assuming that "the game will end" means that battle no longer continues after defeat.

May 24, 2024 @3:30PM Moved to Done with comments for Dewei

_Dungeon Mechanics (Large) - Enemy Disappears when Defeated (Small) - To do_

80 Minutes

Added a `_ready()` function in enemy.gd so that a signal can connect and remove the enemy from the dungeon scene. Then, I added a `mob_collided` variable in playerLocData.gd that initializes as `null`. The purpose of this variable is to store which enemy the player collided with in the tile map.

Created a `mob_defeated` signal in signals.gd that has a parameter called `mob_node`. This parameter is necessary so that the signal that connects to enemy.gd deletes the right enemy in the tile map scene.

In enemy.gd, in the if branch that checks if the player collided with the enemy under the `on_collision_body_entered()` function, I added a line that stores the name of the enemy the player collided with in playerLocData.gd's `mob_collided` variable. I renamed the "enemy" node in DungeonRoom.tscn to "enemy1" so that the "enemy1" node's reference can stay consistent even after reloading the scene.

Files touched:

* enemy.gd
* signals.gd
* playerLocData.gd
* DungeonRoom.tscn

May 24, 2024 @3:13PM Moved to For Review

_Dungeon Mechanics (Large) - Player Position Saves (Small) - In Progress_

120 minutes

Created a script called playerLocData.gd in the "globals" folder. The purpose of this script is to store map information such as what was the scene the player started with before entering the battle scene and what position the player was at before initiating the battle scene. I made this script an autoloaded script with the lowest priority for loading.

In player.gd, I added lines of code to the function `player_movement(delta)`. In the function's if branches that cause the player object to move around the map, the "current_scene" variable from the playerLocData.gd gets updated with the current scene the player is in at the moment. The "position" variable also gets updated with the player's current position. While the variable assignment is redundant in that it is copied and pasted multiple times throughout player.gd, it puts less strain on the system by limiting the amount of executions of the assignment (as opposed to putting the assignment in `physics_process(delta)`, which is called every frame).

In player.gd, I added a `ready()` function. In this function, if the PlayerLocData.position variable was updated and therefore is not `null`, then the player's position, when being spawned in a new scene, will initiate at that position.

In battle_script.gd, in the `process(delta)` function under the if branch that confirms the player has achieved victory, I added another await timer for 5 seconds and after 5 seconds have passed, the next line of code that executes is what will spawn the player back into the original scene they were in before initiating battle.

Files touched:

* playerLocData.gd
* player.gd
* battle_script.gd

May 22, 2024 @ 11:13AM Moved to For Review

Signatures: Dewei Su, Aidan Winters, Aaron Ndow

---

**Week of May 13 through May 19, 2024**

**Issues:** There are no issues to report.

**Activity Report**

_Dungeon Mechanics (Large) - Player Position Saves (Small) - To do_

May 19, 2024 @7:36PM Moved to In Progress

_Dungeon Graphics - Dungeon Layout - For Review_

2 minutes

I opened the Godot editor and found three scenes of dungeons in the "Dungeons" folder. I inspected each scene individually and was visually impressed by the design and detail of each dungeon room. Therefore, all acceptance criteria passed.

May 19, 2024 @7:30PM Moved to Done

_Create Main Menu_ _- For Review_

3 minutes

Opened the Godot debugger to test. Pressed the "Play" button and I was brought to the game's first tile map, which signifies the start of the game. The "Credits" button works, but I was not taken anywhere since the "Credits" have not yet been made. Pressing "Quit" quit the game. Altogether, each button in the Menu scene brought me to where I should be taken.

May 19, 2024 @7:24PM Moved to Done

_Turn-Based Combat - Enemies Attacking - For Review_

1 minute

Combat direction changed after the completion of this task. This task is not needed anymore, so the issue was closed.

May 19, 2024 @ 7:21PM Moved to Closed Issues

_Turn-Based Combat - Player Victory (Small) - To do_

140 minutes

In battle_script.gd, I made a variable called `cur_num_enemies`, in `_process(delta)`, that stores how many enemies there currently are in the battle scene. The assignment is VERY STRICT in that the enemy scene **MUST** be at the fifth indexed child node (or the sixth node) in the "Group 1" scene tree.

At the top of battle_script.gd, I initialized a variable called `victory`, which is initially assigned `null`. Then, in `process(delta)`, I added an if statement that checks if `cur_num_enemies` is less than or equal to 0. If so, then the `battle_state` will be assigned the boolean `false` and `victory` will be assigned `true`.

In `process(delta)`, I added another if statement that checks if the `battle_state` is `false` or not. If it is `false`, then it checks if `victory` is `true` or `false`. If the player achieved victory, then the command_menu scene is hidden.

I created a new scene called "battle_log.tscn", which is the display at the top of the battle scene that will display text that indicates what action a party member did, or if the player lost the battle or achieved victory. The Sprite2D "window" node's width and height was set to 200x15. I added a label, called battle_log_text, whose horizontal alignment is centered and inherits the PixelifySans-Medium.ttf font.

In signals.gd, I initialized a new signal called `change_batlog`, which will be used by various scripts to send a signal to node `battle_log_text`'s script (battle_log_text.gd) that changes the text of the text displayed. In battle_log_text.gd, I added a `process(delta)` function that connects with the `change_batlog` signal upon emission. I then added a function called `change_text(new_text)` that runs when the `change_batlog` signal connects. `change_text()` has a parameter called `new_text`, which is the text to be displayed for the battle log. When this function runs, the battle_log visibility is set to `true` and the `self.text` variable is assigned with `str(new_text)`.

In `change_text`, I added a line of an await timer code that halts the code execution after the line `self.text = str(new_text)` for 2 seconds. Then, once two seconds have passed, the line `get_parent().visible = false` executes, which turns the visibility of the battle_log scene `false`. I also edited the timer in command_menu.gd in the `next_turn` function by increasing the await timer from 1.5 seconds to 2 seconds.

The battle_log.tscn was appended (added after last indexed node) to the "Group 1" scene tree.

In battle_script.gd in `process(delta)` function under `if victory == true`, I added a line that emits the `change_batlog` signal with the argument `"Victory!"`. Then, in battle_log_text.gd, in the `change_text` function, I added an if statement that checks if `new_text` is not equal to the strings "Victory!" or "Defeat". If not, then the await timer executes and turns the visibility of the battle_log scene off. This is so that when a player achieves victory or is defeated, the message does not disappear until the scene is exited.

I discovered bug in which when the player achieves victory, the battle_log scene's visibility does not toggle on. I learned that the battle_log does not distinguish player victory because the await timer in battle_log_text.gd makes the visibility of the scene `false` after 2 seconds. So, by the time the game processes that the player achieved victory and emits the signal to indicate victory, the battle_log_text.gd await timer makes battle_log's visibility `false` again. Therefore, in `command_menu.gd` where I wrote code that recognizes the player achieved victory, I added an await timer that starts at 2.2 seconds BEFORE `signals.change_batlog.emit("Victory!")` runs so that the signal emits AFTER battle_log_text.gd's `get_parent().visible = false` executes. After `signals.change_batlog.emit("Victory!")` executes, I assigned `victory` with `null` so that the if branch that runs `signals.change_batlog.emit("Victory!")` doesn't infinitely evaluate to `true`.

Files touched:

* signals.gd
* battle_script.gd
* battle_log.tscn
* battle_log_text.gd
* command_menu.gd

May 19, 2024 @ 7:17PM Moved to For Review

Signatures: Aidan Winters, Aaron Ndow, Dewei Su

---

**Week of May 6 through May 12, 2024**

**Issues:** No issues to report.

**Activity Report**

_Party Statistics - Create and Update Status Bars for Enemies - For Review_

5 minutes

Ran group1.tscn with the Godot debugger to run the battle scene. Health bars for the slimes are separate scenes from the battle scenes. Health bars' green color decrease when an attack is landed on an enemy. Finally, when a health bar depletes to zero (no green visible), the slime does. This shows that the health bars are synchronized with the slime's HP variable and thus this task passes all acceptance criteria.

May 8, 2024 @10:42AM Moved to Done

Signatures: Dewei Su, Aidan Winters, Aaron Ndow

---

**Week of April 29 through May 5, 2024**

**Issues:** Storage of commands occur in battleObject.gd INTENDED FOR THE ENEMY and this is due to signals. So, please be mindful of signals for commands intended FOR PARTY MEMBERS because the `input_command` signal WILL connect to battleObject.gd. This is okay if it does, just ensure that it does not cause a command intended for a party member to execute on the enemy instead.

**Activity Report**

_Turn-Based Combat - Issuing Commands (Medium) - In Progress_

240 minutes

I renamed the `attackCommand` signal to `input_command` because this signal will be now used for all types of command inputs. This signal has a parameter associated with it, called "command" in which when the signal is emitted, it must be emitted (however, Godot lets it run without an argument being passed) with a argument attached with it. `input_command` connects to battleObject.gd and passes the "command" argument to the function the signal connects to, which is `store_command(command, turn)`. Therefore, all command storage should occur in battleObject.gd **FOR COMMANDS INTENDED FOR THE ENEMY**.

The `input_command` signal also has the parameter "current_turn" so that the `current_turn` variable from command_menu.gd can transfer over to battleObject.gd so that the script can access the correct stats from a specific party member. When the `store_command` function runs, it will take in the `current_turn` argument (which is an integer) and interpret it through if statements and assign the `current_turn` variable with the character's name.

Added "issuer" argument for the `attack_enemy` method in battle_instance.gd. The attack_enemy method will calculate how much damage the party member will inflict and the method returns this value. Then, in battleObject.gd, the return value from `attack_enemy` is subtracted from the slime's current HP. This is done by getting the Slime.gd script (by writing `get_child(0).HP` and subtracting the HP by the `inflicted_damage` value returned from `attack_enemy`. Furthermore, I removed the slime's battle stats from battleObject.gd in the `_ready` function since it's redundant in that these stats are already initialized in Slime.gd.

In battleObject.gd, I removed the `current_turn` variable because I learned that signals can carry arguments and have parameters. So, `current_turn` has been moved to command_menu.gd. For each button pressed function in command_menu.gd, the function that handles these inputs will increase the `current_turn` by 1. In the function `_unhandled_input(event)`, I added to the if branches the line `character_turn -= 1` to account for the player cancelling the command they intended to input (this can only be done if the player did not select the enemy yet). This is so that every time the character pressed backspace and inputs a new command, the `character_turn` doesn't increment again.

In command_menu.gd, I added a function `decrement_turn()` because if the player decides to choose a different command when they inputted the attack command, the backspace key can only be handled from a different script so decrementing the turn needs to be handled using signals. Thus, in signals.gd, I made a signal called `decrease_turn`.

In battleObject.gd in the section where I initialize variables, I instantiated an instance of battle_instance.gd so that I can use the script's `attack_enemy(issuer)` method so that characters can attack.

In attackStats.gd, I removed the class "Attacks" and kept the line of code that defines the script as `class_name attackStats` for simplicity since `class_name attackStats` already defines the name of the class. partyStats.gd was also modified in which I removed the class properties of it and made the script a singleton. Each variable statistic for each party member, I appended a prefix with the character's name. For example, `maxHP` was renamed to `ancel_max_hp`.

Made `current_turn` a global variable from the battle_instance.gd script. Thus, I removed the `next()` function since the `current_turn` variable will be updated in command_menu.gd for all scripts. In enemiesFloor1Group1.gd, I edited the "ui_accept" if statement and only allowed `selectionState` to be assigned `false` and the `button`'s visibility to hide.

In battleObject.gd in `func _on_selection_pressed()`, added an if statement that checks if `current_turn` is greater than or equal to 4. This is so that the program does not try to draw stats from a character index that is 4 or greater than 4 because such a character index does not exist. Then, in the assignment that subtracts enemy health by damage taken, I factored in slime's `physical_defense` to reduce the amount of damage that can be inflicted to the slime.

Files touched:

* command_menu.gd
* signals.gd
* battleObject.gd
* battle_instance.gd
* attackStats.gd
* enemiesFloor1Group1.gd

May 5, 2024 @ 9:15PM Moved to For Review

Signatures: Aaron Ndow, Dewei Su, Aidan Winters

---

**Week of April 22 through April 28, 2024**

**Issues:** There are no issues to report.

**Activity Report:**

_Turn-Based Combat - Issuing Commands (Medium) - In Progress_

300 minutes

Removed the lines of code in battle_script.gd in the "select" function that contained anything related to a variable called "count". This variable is now replaced with a variable called character_turn. Created a class called "Commands" in battleParty.gd. This allows commands to be given to specific party members. Specifically, the method "store_command" does this. This method also stores which enemy/party member the player would like to execute the command onto. I also made a method called "execute" with the parameter of a party member's name. This method will allow for commands to execute given the command a character was assigned in the instance.

In attackStats.gd, I gave a parameter to the "strength()" method in the "Attacks" class. Modified the "strength" method further by adding if/elif branches so that the method can return the sum of a certain equation based on the argument (character index) given to the parameter.

The "execute" method, based on character index passed, recognizes the command "attack". Based on the character index passed, a variable called "inflict_damage" is made to store how much damage the character will inflict with their "attack" command. Then, the method accesses which enemy the character targeted for their attack and references its HP. Then, I wrote a line that subtracted the current enemy's HP by the variable "inflicted_damage".

I made a script in globals called "battle_instance.gd". This script instantiates the Commands class and makes this instantiation global for all scripts since many scripts need to access the same instantiation of this class. Then, in enemiesFloor1Group1.gd, I added another elif branch to the process(delta) function to handle the input of the enter key when the player is in the selection state. When "Enter" is selected (Note: Added custom input event in project settings since Godot doesn't have preset 'Enter' key for confirm), the global variable "selected_enemy" is assigned with the index number of the enemy that the player selected. Furthermore, when "Enter" is pressed, the signal "nextTurn" is emitted so that the next character can issue a command. This signal connects to battle_script.gd in the process(delta) function. Once receiving the connection, the function "next" runs.

I added a "command_menu_ready" signal in Signals.gd. This signal will emit when the command_menu scene loads (emits in \_ready function).

The "next" function increases the variable "character_turn" integer value by 1.

Commented out code related to the "selection" button in battleObject.gd as it was causing issues with enemiesFloor1Group1.gd. This required commenting out the "\_on_selection_pressed()" function in Slime.gd as well. Then, in command_menu.gd, I added a line of code in "\_on_attack_pressed()" that causes the command menu to disappear so that the button focus does not linger on the "Attack" button when the player is selecting an enemy to attack.

Moved the "\_on_selection_pressed()" function to battleObject.gd. @onready variables "hurt" and "damaged" were also moved to battleObject.gd to accommodate damage animations.

Moved the "Commands" class to battle_instance.gd. Removed the "store_command" method and instead simply initialized all variables outside of a function. Then, changed the "execute()" function to "attack_enemy()" to make this method only work for the "Attack" command. Thus, i created an instance of the Commands class in command_menu.gd and battleObject.gd.

For the "on_selection_pressed" function in battleObject.gd, I made an if statement for if the command_given attribute is "attack". If so, then the script will call the "attack_enemy()" method with parameter "self", which references battleObject.gd script. I added a "character_turn" integer variable to record whose current turn it is so that the correct character stats can be drawn upon for command execution.

Files touched:

* battle_script.gd
* battleParty.gd
* attackStats.gd
* battle_instance.gd
* enemiesFloor1Group1.gd
* battleObject.gd
* slime.gd
* command_menu.gd

Signatures: Dewei Su, Aaron Ndow, Aidan Winters

---

**Week of April 15 through April 21, 2024**

**Issues:** There are no issues to report

**Activity Report:**

_Equipment (Large) - Equipment Stats 1 (Medium) - For Review_

5 minutes

Reviewed Head___Body_Equipment_Descriptions.pdf and read the names and descriptions that Aidan made for the equipment for the game. Based on the descriptions given for each equipment, the equipment continuously augments in power when found later in the game. Furthermore, the descriptions show that each equipment is unique in that some elicits unique abilities like decreasing accuracy of physical attacks targeted at the wearer.

April 19, 2024 @4:13PM Moved to Done

_Turn-Based Combat - Enemies Attacking (Medium) - For Review_

1 minute

Ran group1.tscn. The enemy does not attack at any point in the battle. Therefore, all other acceptance criteria for this task failed.

April 19, 2024 @4:04PM Moved to To do

_Party Statistics - Updating Status for Party and Enemies (Medium) - For review_

1 minute

Moved this task back to "To do" because program written for this task is not compatible with group1.tscn. Therefore, acceptance criteria could not be tested.

Files touched:

* group1.tscn

April 19, 2024 @3:53PM Moved to To Do

_Turn-Based Combat - Debug Slime Battle - To do_

180 minutes

Moved all code that was originally in focus.gd to attach to the node "cursor". Deleted everything unrelated to cursor functioning in this script. Then transferred all code relating to slime attack animation to a new script called battleObject.gd and attached it to the "slimeBattle" node. A bug was discovered in which a function from outside of a scene can only be accessed by an outside script if the script that contains the function is attached to whatever is the node that is the parent of all nodes for the scene. Thus, I moved everything from focus.gd into battleObject.gd.

Went into battleParty.tscn and added each CharacterBody2D of each party member into a group called "battle_party". Then, in battleObject.gd, an @onready variable declaration of a variable called "players" was made and its assignee was the instantiation of each CharacterBody2D node from "battle_party". This was done to allow for Dewei's slime attack animation code to be able to run when referencing a party member for the slime to attack.

Added comments in focus.gd clarifying what some lines of code do.

In Slime.gd, moved the if branch that checks if the slime has health at or less than 0. These lines were moved into the "\_process(delta)" function. I also commented out in the "\_process(delta)" function the code that Dewei wrote to get the slime to move when it attacks because the code caused group1.tscn to crash.

In the battleObject.gd, I modified the function "unfocus()". Specifically, I added an if statement to check if the button attached to the slimeBattle.tscn still exists. If it does still exist, then the line "button.hide()" runs to hide the button. However, if the button does not exist, then "button.hide()" does not run so that group1.tscn does not crash due when a slime leaves the scene and "button.hide()" is interpreted as "null.hide()".

Filed touched:

* focus.gd
* Slime.gd
* battleObject.gd
* battleParty.tscn

April 19, 2024 @ 3:39PM Moved to For Review

Signatures: Aidan Winters, Dewei Su, Aaron Ndow

**Week of April 8 through April 14, 2024**

**Issues:** There are no issues to report.

**Activity Report:**

_Turn-Based Combat - Damaged Indicator - For Review_

3 minutes

Opened BattleScene.tscn and issued the "Attack" command to inflict damage upon the slime. The slime displayed the "hurt" animation when hit. When the slime is not getting hurt, the slime is in the "idle" animation.

Files opened:

* BattleScene.tscn

April 10, 2024 @ 11:21AM Moved to Done

_Turn-Based Combat - Issuing Commands (Medium) - To do_

10 minutes

I added a count variable to battle_script.gd to count how many times the player issues a command. This is to prevent the player from issuing more than four (the number of party members) commands. Thus, when the player issues a command four times, the command menu disappears and thus doesn't allow the player to execute anymore commands.

April 10, 2024 @ 11:00AM Moved to In Progress

_Turn-Based Combat - Variable Node Names (Small) - To do_

110 minutes

I researched how to reference a node that a script is attached to in Godot and reference its children as well. I did this to contribute toward the effort to make our scripts more universal when using. In the focus.gd script, I made variables that reference the node the script is attached to as well as its children at specific indices. The purpose for this was to get the "idle" animation for different enemy sprites to play.

Files touched:

* focus.gd

April 10, 2024 @ 11:09AM Moved to For Review

Signatures: Aidan Winters, Dewei Su

**Week of April 1 through April 7, 2024**

**Issues:** There are no issues to report.

**Activity Report:**

_Turn-Based Combat - Issuing Commands (Medium) - To do_

Moved to in progress.

April 6, 2024 @ 4:52PM Moved to In Progress

_Party Statistics - Storing Stat Data (Medium) - In Progress_

70 minutes

I researched how to make and use classes in Godot 4.

Within the "globals" folder, I created a script called partyStats.gd. This script contains the outer class "Party Stats" and inner classes that represents each party member (Ancel, Lorane, Raflahn, and Younn). In each inner class, stat values were initialized. The maximum values for HP and SP were also made distinct from the current HP and SP values. In the case that the game needs a status check on what the party members' stat values are, I wrote methods that return the value of a particular stat.

I also wrote methods that process the events of taking damage, healing, using skill points, and restoring skill points. Each of these methods take in two parameters.

Finally, at the end of each inner class, I wrote methods to handle upgrading particular stats in the case of levelling up. Each of these methods require two arguments.

In battleScene.tscn, I added a script to the "Player" sprite. I have also renamed this sprite to "ancel" for consistency. The script added to "ancel" is called ancelBattle.gd, which loads the PartyStats class and imports the stat values associated with Ancel into the battle. Variable assignment for stats occurs in the \_process(delta) function, so stats for Ancel currently can be updated continuously when need be throughout the battle.

Files touched:

* globals/partyStats.gd
* gitGodot1/ancelBattle.gd

April 5, 2024 @ 3:31 PM Moved to For Review

_Party Statistics - Storing Stat Data (Medium) - To do_

Moved to In Progress.

April 5, 2024 @ 12:05AM Moved to In Progress

_Turn-Based Combat - Party Member In-Battle Stats UI - For Review_

3 minutes

Opened BattleScene.tscn using the Godot Engine debugger to run the battle scene. I saw that there were party member HP bars for each character and a SP bar for each character. The name for the "Slime" enemy appears underneath the sprite for the slime.

All UI elements listed above appeared as soon as the scene initiated. There are no issues to report.

April 4, 2024 @ 11:53PM Moved to Done

_Turn-Based Combat - Damage to Enemies from Attack - In progress_

90 minutes

In the command_menu.gd script, in the on_attack_pressed() function, I made a signal called SelectionState to emit. Specifically, this signal is emitted when the player presses the attack button. This signal then connects to the process(delta) function in battle_script.gd. The connection is located in the \_process(delta) function so that the engine can constantly check for whether the signal has been emitted or not. The connection then prompts the select() function to execute, which allows the player to select which enemy they'd like to execute their attack on. The select() function toggles on the visibility of the selection button attached to the enemy.

When the selection button is pressed, the \__on__selection_pressed() function in Slime.gd executes. In the function, I wrote lines that randomly chose an integer between 2 and 10 and multiplied it by 5 to derive the amount of damage inflicted on the slime. Furthermore, in the process(delta) function of Slime.gd, I made the function consistently check whether the slime's HP is less than or equal to 0. If so, the slime exits the scene by way of the queue_free() function.

Files touched:

* battle_script.gd
* command_menu.gd
* signals.gd
* Slime.gd

April 4, 2024 @ 10:07PM Moved to for Review

Signatures: Dewei Su, Aaron Ndow, Aidan Winters

---

**March 4-March 10, 2024**

**Issues:** There are no issues to report.

**Activity Report:**

N/A

Signatures: Dewei Su, Aaron Ndow, Aidan Winters

---

**February 26-March 3, 2024**

**Issues:** There are no issues to report.

**Activity Report:**

_Turn-Based Combat - Create Test Battle Scene - For review_

1 minute

Opened the battleScene.tscn and opened the debugger to run the scene. As before when the task was moved back to To do, the scene is perfect. Furthermore, the product fulfills all acceptance criteria as I saw that the viewport for the battle scene is properly scaled with the characters and the enemies. The characters and enemies are not hard to see nor are huge compared to the scene.

Files touched:

* battleScene.tscn

March 1, 2024 @ 12:23PM Moved to Done

_Turn-Based Combat - Damage to Enemies from Attack - To do_

Task moved to In Progress.

March 1, 2024 @ 12:14PM Moved to In Progress

_Command Menu - Integrating Command Menu - To do_

80 minutes

I researched how to make signals emit and connect to nodes outside of a scene. I found that in order to do this, signals must be emitted and connected manually by programming rather than using the Godot UI to connect signals to another node.

I made a signals.gd script that contains the signals needed to have the command_menu.tscn nodes to emit to nodes in the battleScene.tscn. This signal is emitted when the "Attack" button is pressed. This signal is located in the "on_attack_pressed" function in command_menu.gd. The signal then connects to battle_script.gd and triggers the function "select()". This function gets the selection button for the enemies to become visible and then grabs the focus of the cursor to one of the enemy selection buttons. When the selection button is pressed, a signal is emitted to slime.gd. The selection button disappears and inflicts a random amount of damage (randint \* strength) to the enemy. Enough presses of attack will eventually kill the enemy and get the slime out of the scene by way of the queue_free() function.

Within the on_selection_pressed() function, which is located in slime.gd, another signal is emitted (called "nextTurn") and connects to command_menu.tscn, specifically in the process(delta) function. The signal then triggers the next_turn() function to execute, which makes the command_menu UI disappear for 1.5 seconds and then reappear for the next turn. Finally, the focus of the cursor is focused onto the "Attack" button of the command menu.

Files touched:

* command_menu.tscn
* battleScene.tscn
* Slime.gd
* command_menu.gd
* battle_script.gd

March 1, 2024 @ 12:13 PM Moved to For Review

70 minutes

_Command Queue - Cancel and Confirm - To do_

In command_queue.gd, in the "process(delta)" function, I wrote four lines of code in which the game checks whether the text labels are not empty strings. If the text labels for first_chosen, etc. are not empty labels, then the "Execute" button will display. Otherwise, the game ensures that the visibility for the button is false if the labels do not contain empty strings. I then researched on the GodotDocs how to receive a keyboard type as input and only receive this input once and found built-in types that allow for a keyboard pressed to be taken as only one input. These types were implemented into a function called "\_unhandled_input(event)". Then, within this function, the game checks several features if the backspace key is pressed. The function checks from the fourth_chosen, third_chosen, second_chosen, and first_chosen (IN THIS ORDER) and if the program comes across ONE label that is not an empty string, then it will make all button displays for that label appear again as well as empty the string inside the label. For example, hitting backspace when third_chosen and first_chosen labels are occupied will delete the text in third_chosen and make all buttons under third_chosen visible again.

Files touched:

* command_queue.gd

February 28, 2024 @ 11:02AM - Moved To For Review

Signatures: Dewei Su, Aaron Ndow, Aidan Winters

---

**February 19-February 25, 2024**

**Issues:** There are no issues to report.

**Activity Report:**

_Command Queue - Button Displays_ - _To do_

100 minutes

I wrote the scripts for what happens when each button is pressed. Furthermore, I added an additional label in the menu display that shows the player which character they chose to execute their command first, second third, or fourth. In the first_chosen.gd, second_chosen.gd, third_chosen.gd, and fourth_chosen.gd scripts, they receive a signal from certain button presses. When certain buttons are pressed, other buttons will disappear from the menu. For example, if Ancel was chosen to execute his command second in the queue order, then the other "Ancel" buttons will disappear so that the player cannot select "Ancel" to execute a command more than once. The buttons also update the text variable that is associated with the first_chosen, second_chosen, third_chosen, and fourth_chosen labels with who the player has chosen to go first, second, third, or fourth.

Files touched:

* command_queue.tscn
* first_chosen.gd
* second_chosen.gd
* third_chosen.gd
* fourth_chosen.gd

February 25, 2024 @ 647PM Moved to For Review

_Command Queue - Display and Usability - To do_

50 minutes

I set up the node layout of the buttons and label displays of the command queue menu. Each button displays each of the four party members four times so that the user can select which party member executes their command first, second, third, and fourth. I wrote a script for each button that returns which party members the player selects to go first, second, third, and fourth.

Files touched:

* command_queue.tscn
* window.png

February 25, 2024 @ 6:30PM Moved to For Review

_Turn-Based Combat - Enemies Collision & Detection - For review_

8 minutes

Ran the tile_map_REMOTE_435.tscn and got close to the enemy object. The enemy did follow the player. However, the detection scope to have the enemy follow the player is extremely small in which the enemy does not follow the player until the player is extremely close to the enemy. Due to this, the enemy following the player results in an immediate collision. Furthermore, the player is not able to walk through the enemy and upon collision, the scene transitions to the battle scene. Despite some flaws with the collision and detection scripts, this task passed all acceptance criteria.

Files touched:

* tile_map_REMOTE_435.tscn

February 23, 2024 @ 12:41PM Moved to Done with some notes for Dewei

_Turn-Based Combat - Transition to battle scene - For review_

5 minutes

Ran tile_map_REMOTE_435.tscn and had the player object collide with the enemy object. Upon collision, the game immediately transitioned into the battle scene. Thus, the task passed the test.

Files touched:

* tile_map_REMOTE_435.tscn
* BattleScene.tscn

February 23, 2024 @ 12:15PM Moved to Done

_Turn-Based Combat - Create test battle scene - For review_

5 minutes

Tested tile_map.tscn through the Godot Editor. I examined the battle scene tile map and saw that the map was complete without any loading or visual errors. Thus, the first acceptance criteria passed. Then, I copied and pasted the enemies and player sprites into the tilemap to test if the tile map is properly scaled with the sprites. This test yielded a failed result in which they were not scaled properly. Thus, the second acceptance criteria failed.

Files touched:

* BattleScene.tscn
* enemy.tscn
* Player.tscn

February 19, 2024 @ 8:30PM Moved to To Do with a note for Aaron

Signatures: Aidan Winters, Aaron Ndow, Dewei Su

---

**February 12-February 18, 2024**

**Issues:** There are no issues to report.

**Activity Report:**

Storyline - Screenplay Pt 1 - To do

80 minutes

Wrote the screenplay for what will be covered in 70% of the game's story/screenplay. Specifically, what I wrote up to is the party's journey to the capital of Zilsagard (Chenaultia) and to when they arrive at the lab where Younn will find his sister.

Files edited:

* Google doc "CI102 Game Story"

February 16, 2024 @ 7:25PM Moved to For Review

Signatures: Aaron Ndow, Dewei Su, Aidan Winters

---

February 5-February 11, 2024

**Issues:** When cycling through the "skills" menu, the cursor can cycle back to the main command menu buttons. How can I make the cursor stay within the skills menu when it is active?

**Activity Report:**

Storyline - Condense outline - To do

40 minutes

I reviewed the lore information and outline I had previously written prior to the beginning of the project. Due to the magnitude of the lore and outline I had originally planned to implement in a video game, I chose what parts of the lore and story I wanted to include into the game since the project has an extremely short development time. This involved me needing to determine what parts of the lore/outline tells the story I want to tell and what parts can have more of an emotional impact on the player.

Moved to For Review

Turn-Based Combat - Command Menu UI - To do

140 minutes

I researched a variety of YouTube tutorial videos to learn how to set up a menu system that can access a different menu with different contents. Finding the right videos to watch took a lot of time since there was no video that exactly matched the vision for the command menu vision for the project. The task product currently consists of three different control nodes: command_menu, skills, and items.

The command_menu node contains the main command menu display as well as the scripts and buttons needed for the command menu display. The attack button currently does nothing, but sets the baseline for the how many hit points a character can inflict on an enemy by incorporating character strength stats and a random integer function. This script is contained in the attack.gd script. The command_menu node has a MarginContainer so as to be able to move all command_menu contents together rather than individually. The Vbox container contains the "Attack", "Skills" and "Items" buttons in a top-down format.

When the "Skills" button is pressed, a new menu is displayed and appears on top of the main command menu UI. There currently exists two buttons for two skills. They are labeled "Fire" and "Blizzard" but the scripts attached to the labels of these buttons are able to accommodate different player skills. However, with the current set-up, skills given to characters must have a fixed variable assignment such as skill_1 or skill_2. This fixed variable assignment also gives each skill a fixed place in the "Skills" menu.

The menu for "items" has not been completed yet but it will have the same scripting and format as the "Skills" menu.

Moved to for Review

Signatures: Dewei Su, Aaron Ndow, Aidan Winters

---

January 29-February 4, 2024

**Issues:** There are no issues to report.

**Activity Report:**

Godot Tutorial – Watch and Follow Pt 1 – To do\
70 minutes\
I downloaded Godot and followed along the video to set the project settings to the settings prescribed for the tutorial. I made a 2D scene that included two buttons: a play button and a quit button. Then, I made another 2D scene that contained label text "World". With respect to the buttons, I made a script that changed the scene from the title screen to the "World" scene for the "Play" button and a script to terminate the game for the "Quit" button. I then made a "Player" object. As per the tutorial, I downloaded open source files for the sprites to be used in the tutorial. I used the "Player" sprite from the open source and animated with respect to the "Player" object. Collision boxes were also made. Then, I made collision boxes in the "World" scene for the player object to move on. Finally, I scripted the movement and physics for movement with respect to the "Player" object.\
Moved to for Review

Signatures; Dewei Su, Aaron Ndow, Aidan WintersWeek of May 27 through June 2, 2024Issues: Concerned if all characters can have at least one of their skills implemented. May need help with the Skills Implementation Pt 2 task (the task does not need Pt 1 to be done).Activity ReportSkills - Skills Implementation Pt 240 MinutesIn partyStats.gd, I created a dictionary called sp_cost to create key value pairs where the key is the name of the skill and the value is how much SP it costs to use that skill. I also created a method called turn_character_sp() so that party members' list indices can be evaluated to their respective SP variables.In battleObject.gd, I stored a reference to the partyStats.gd turn_character_sp() method in a variable called character_sp. Then, for the if statements that process a skill being used, I subtract the reference to the character's SP attribute by how much SP should be deducted by accessing the sp_cost dictionary and finding the value associated with the skill used.I then created SP bar scripts for Lorane, Raflahn, and Younn. Specifically, in their ready() functions, the bar's max value is set to the respective character's current SP and in the process(delta) function, the script looks out for a signal called update_sp.I created a signal in signals.gd called update_sp with optional parameter character_sp. In battleObject.gd, when a skill is issued the signal update_sp is sent with argument character_sp passed. Then, when the SP bar scripts connect with this signal, the function change_value() runs with parameter character_sp. In this function, if the current_turn is the character's respective index, then the SP bar's value attribute updates to the value of character_sp.Files touched:partyStats.gdsignals.gdbattleObject.gdancel_sp.gdlorane_sp.gdraflahn_sp.gdyounn_sp.gdMay 29, 2024 @9:14AM Moved to In ProgressTurn-Based Combat (Large) - Character Turn Indication (Medium) - In Progress80 minutesSwarm: Helped Aidan finish this task.Fixed the positioning and sizing of the "indicator" sprite.I attempted to make references to each character's indicator sprite by way of child indexxing. However, for some unknown reason, doing so returned "null". After a long search to determine why the script thinks that the node I want to reference is "null" (the remote view of the scene tree said that these nodes are not null), I thought of a different approach. Instead, I made the assignments in a for loop, which is discussed later in this report.Initiated four variables at the top of battleParty.gd, which are ancel_indicator, lorane_indicator, raflahn_indicator, and younn_indicator. Then, in ready() under the for loop, I assigned each indicator variable with each character's corresponding "indicator" sprite.In process(delta), the signal nextTurn connects and runs the function change_indicator. In this function, the incrementation of current_turn is processed by changing the turn indicator to appear for the next character and disable the visibility of the previous character's indicator.Files touched:battleParty.gdbattleParty.tscnMay 28, 2024 @8:19PM Moved to For ReviewSkills - Skills Implementation Pt 1 - To do180 minutesCreated a script called skill_1.gd that is attached to the skill_1 button in the command_menu.tscn. I made the "skills" button's signal additionally connect to the skill_1.gd script.Under the function on_skills_pressed(), skill_1.gd evaluates a series of if statements to determine whether its text should display Ancel's, Lorane's, Raflahn's, or Younn's first skill. This is based on the global variable current_turn.Added a line in battleObject.gd under on_selection_pressed() that increases the current_turn by 1 if current_turn is not greater or equal to 4. Consequently, I removed the lines in command_menu.gd that increments and decrements current_turn since this was bad design, leading to bugs.I created a signal using the Godot signal UI that emits when the skill_1 button is pressed and connects to skills_window.gd. This created a function on_skill_1_pressed() automatically. In this function, I emit the input_command signal with two arguments, which are skill_1.gd's current contents of the text variable and the current_turn. I also emitted the selectionState signal and turned the visibility of the command menu off.In battleObject.gd, under on_selection_pressed(), I added an if statement in the section that processes input commands that evaluates the input of the "Hard Slash" skill. I used the same enemy HP deduction line that I made for the "Attack" command except I made the last part of the expression ("randi_range") choose between two greater values than "Attack".In command_menu.gd, I removed lines of code under the skills_pressed and items_pressed functions where the $command_ui visibility is set to false. Then, I modified the next_turn() function. Specifically, I created a for loop that iterates over all nodes in the command_menu scene and sets these nodes' visibility to false. Then, after the await timer finishes, the command_menu scene's visibility is set back to true and then only sets $command_ui's visibility to true.In battle_instance.gd, I added a function called magic_attack(). In this function, the base magic damage is 5. Then, I wrote if branches that determine which character's [CHARACTER].magic stat to draw from. Then, I added the corresponding character's magic stat with the base magic damage and assigned this sum to inflict_damage.In slime.gd, under the init() function, I added an extra statistic called "weaknesses" and assigned the weaknesses variable with a list that contains two string elements. Specifically, the two elements were "Fire" and "Blizzard". I also increased the slime's HP attribute to a higher value so that taking advantage of weaknesses does not immediately kill a slime. Thus, I also updated the values of the hp1 progress var, specifcally its "Max Value" and "Value" to correspond with the slime's HP.Simplifying parts of scriptIn battleObject.gd, I initialized a new variable directly under on_selection_pressed(), called enemy which references the assigned script of the enemy. Consequently, I changed the references to the enemy script attributes from get_child(0).[ATTRIBUTE] to enemy.[ATTRIBUTE]. Furthermore, I noticed that the calculations for deducting enemy.HP were extremely long. I also noticed that the first two parts of the equation were the same depending on whether the calculation is for a physical or magic attack. Therefore, I stored these calculations in variables called physical_calculation and magic_calculation and consequently, made the calculation for enemy.HP -= [EQUATION] shorter.Under on_selection_pressed(), I wrote an if branch that evaluates the "Thunder" skill being used. If "Thunder" is in the enemy's weaknesses list, then a higher damage calculation results. If "Thunder" is not one of the enemy's weaknesses, then a weaker damage calculation results.In partyStats.gd, I added two variables called physical_attacks and magic_attacks that store lists of all the physical and magical attacks in the game respectively. This is to make the on_selection_pressed() function shorter and less redundant.For all magic attacks under on_selection_pressed(), they are evaluated under one if statement (at least for Thunder, Fire, and Blizzard). If the command_given is one of the enemy's weaknesses, then a greater calculation occurs. Otherwise, if the magic attack is not one of the enemy's weaknesses, a base calculation occurs for enemy HP deduction.Created a script called skill_2.gd that makes the "skill_2" button's text attribute display a text label of the corresponding character's second skill. This function runs when a signal from the "skills" button is received. Then, I created a signal emitted from the "skill_2" button that connects to skills_window.gd. Upon connection of this signal, the function on_skill_2_pressed() runs where the selectionState and input_command signals emit.Created a script called skill_3.gd that makes the "skill_3" button's text attribute display a text label of the corresponding character's third skill. This function runs when a signal from the "skills" button is received. Then, I created a signal emitted from the "skill_3" button that connects to skills_window.gd. Upon connection of this signal, the function on_skill_3_pressed() runs where the selectionState and input_command signals emit.I updated the fonts of the text under the "sp_cost" Sprite2D to the updated font we're using and made the font size 80.Files touched:skill_1.gdcommand_menu.tscnbattleObject.gdcommand_menu.gdskills_window.gdslime.gdbattle_instance.gdpartyStats.gdskill_2.gdskill_[3.g](http://3.gd/)dMay 28, 2024 @3:04PM Moved to For ReviewSignatures: Dewei Su, Aidan Winters, Aaron NdowWeek of May 20 through May 26, 2024Issues: There are no issues to report.Activity ReportSkills - Skills and Functions - To do15 minutesWrote a list of skills for Ancel, Lorane, Raflahn, and Younn. Each skill has a description for what purpose it serves in battle and describes how much SP will be consumed in order to use that skill.May 24, 2024 @4:08PM Moved to For ReviewTurn-Based Combat - Play Defeat (Medium) - For Review2 minutesRan the game using Godot. I collided with the slime to initiate battle. To simulate the end of a turn, I repeatedly pressed the "End Turn" button until the slimes reached the players. When the slimes reached the players, I saw a box displaying "Defeat" at the top and all party members disappeared from the battle instance. Whether intentional or not, nothing happens after the players disappear and "Defeat" displays. However, the task does meet all acceptance criteria assuming that "the game will end" means that battle no longer continues after defeat.May 24, 2024 @3:30PM Moved to Done with comments for DeweiDungeon Mechanics (Large) - Enemy Disappears when Defeated (Small) - To do80 MinutesAdded a _ready() function in enemy.gd so that a signal can connect and remove the enemy from the dungeon scene. Then, I added a mob_collided variable in playerLocData.gd that initializes as null. The purpose of this variable is to store which enemy the player collided with in the tile map.Created a mob_defeated signal in signals.gd that has a parameter called mob_node. This parameter is necessary so that the signal that connects to enemy.gd deletes the right enemy in the tile map scene.In enemy.gd, in the if branch that checks if the player collided with the enemy under the on_collision_body_entered() function, I added a line that stores the name of the enemy the player collided with in playerLocData.gd's mob_collided variable. I renamed the "enemy" node in DungeonRoom.tscn to "enemy1" so that the "enemy1" node's reference can stay consistent even after reloading the scene.Files touched:enemy.gdsignals.gdplayerLocData.gdDungeonRoom.tscnMay 24, 2024 @3:13PM Moved to For ReviewDungeon Mechanics (Large) - Player Position Saves (Small) - In Progress120 minutesCreated a script called playerLocData.gd in the "globals" folder. The purpose of this script is to store map information such as what was the scene the player started with before entering the battle scene and what position the player was at before initiating the battle scene. I made this script an autoloaded script with the lowest priority for loading.In player.gd, I added lines of code to the function player_movement(delta). In the function's if branches that cause the player object to move around the map, the "current_scene" variable from the playerLocData.gd gets updated with the current scene the player is in at the moment. The "position" variable also gets updated with the player's current position. While the variable assignment is redundant in that it is copied and pasted multiple times throughout player.gd, it puts less strain on the system by limiting the amount of executions of the assignment (as opposed to putting the assignment in physics_process(delta), which is called every frame).In player.gd, I added a ready() function. In this function, if the PlayerLocData.position variable was updated and therefore is not null, then the player's position, when being spawned in a new scene, will initiate at that position.In battle_script.gd, in the process(delta) function under the if branch that confirms the player has achieved victory, I added another await timer for 5 seconds and after 5 seconds have passed, the next line of code that executes is what will spawn the player back into the original scene they were in before initiating battle.Files touched:playerLocData.gdplayer.gdbattle_script.gdMay 22, 2024 @ 11:13AM Moved to For ReviewSignatures: Dewei Su, Aidan Winters, Aaron NdowWeek of May 13 through May 19, 2024Issues: There are no issues to report.Activity ReportDungeon Mechanics (Large) - Player Position Saves (Small) - To doMay 19, 2024 @7:36PM Moved to In ProgressDungeon Graphics - Dungeon Layout - For Review2 minutesI opened the Godot editor and found three scenes of dungeons in the "Dungeons" folder. I inspected each scene individually and was visually impressed by the design and detail of each dungeon room. Therefore, all acceptance criteria passed.May 19, 2024 @7:30PM Moved to DoneCreate Main Menu - For Review3 minutesOpened the Godot debugger to test. Pressed the "Play" button and I was brought to the game's first tile map, which signifies the start of the game. The "Credits" button works, but I was not taken anywhere since the "Credits" have not yet been made. Pressing "Quit" quit the game. Altogether, each button in the Menu scene brought me to where I should be taken.May 19, 2024 @7:24PM Moved to DoneTurn-Based Combat - Enemies Attacking - For Review1 minuteCombat direction changed after the completion of this task. This task is not needed anymore, so the issue was closed.May 19, 2024 @ 7:21PM Moved to Closed IssuesTurn-Based Combat - Player Victory (Small) - To do140 minutesIn battle_script.gd, I made a variable called cur_num_enemies, in _process(delta), that stores how many enemies there currently are in the battle scene. The assignment is VERY STRICT in that the enemy scene MUST be at the fifth indexed child node (or the sixth node) in the "Group 1" scene tree.At the top of battle_script.gd, I initialized a variable called victory, which is initially assigned null. Then, in process(delta), I added an if statement that checks if cur_num_enemies is less than or equal to 0. If so, then the battle_state will be assigned the boolean false and victory will be assigned true.In process(delta), I added another if statement that checks if the battle_state is false or not. If it is false, then it checks if victory is true or false. If the player achieved victory, then the command_menu scene is hidden.I created a new scene called "battle_log.tscn", which is the display at the top of the battle scene that will display text that indicates what action a party member did, or if the player lost the battle or achieved victory. The Sprite2D "window" node's width and height was set to 200x15. I added a label, called battle_log_text, whose horizontal alignment is centered and inherits the PixelifySans-Medium.ttf font.In signals.gd, I initialized a new signal called change_batlog, which will be used by various scripts to send a signal to node battle_log_text's script (battle_log_text.gd) that changes the text of the text displayed. In battle_log_text.gd, I added a process(delta) function that connects with the change_batlog signal upon emission. I then added a function called change_text(new_text) that runs when the change_batlog signal connects. change_text() has a parameter called new_text, which is the text to be displayed for the battle log. When this function runs, the battle_log visibility is set to true and the self.text variable is assigned with str(new_text).In change_text, I added a line of an await timer code that halts the code execution after the line self.text = str(new_text) for 2 seconds. Then, once two seconds have passed, the line get_parent().visible = false executes, which turns the visibility of the battle_log scene false. I also edited the timer in command_menu.gd in the next_turn function by increasing the await timer from 1.5 seconds to 2 seconds.The battle_log.tscn was appended (added after last indexed node) to the "Group 1" scene tree.In battle_script.gd in process(delta) function under if victory == true, I added a line that emits the change_batlog signal with the argument "Victory!". Then, in battle_log_text.gd, in the change_text function, I added an if statement that checks if new_text is not equal to the strings "Victory!" or "Defeat". If not, then the await timer executes and turns the visibility of the battle_log scene off. This is so that when a player achieves victory or is defeated, the message does not disappear until the scene is exited.I discovered bug in which when the player achieves victory, the battle_log scene's visibility does not toggle on. I learned that the battle_log does not distinguish player victory because the await timer in battle_log_text.gd makes the visibility of the scene false after 2 seconds. So, by the time the game processes that the player achieved victory and emits the signal to indicate victory, the battle_log_text.gd await timer makes battle_log's visibility false again. Therefore, in command_menu.gd where I wrote code that recognizes the player achieved victory, I added an await timer that starts at 2.2 seconds BEFORE signals.change_batlog.emit("Victory!") runs so that the signal emits AFTER battle_log_text.gd's get_parent().visible = false executes. After signals.change_batlog.emit("Victory!") executes, I assigned victory with null so that the if branch that runs signals.change_batlog.emit("Victory!") doesn't infinitely evaluate to true.Files touched:signals.gdbattle_script.gdbattle_log.tscnbattle_log_text.gdcommand_menu.gdMay 19, 2024 @ 7:17PM Moved to For ReviewSignatures: Aidan Winters, Aaron Ndow, Dewei SuWeek of May 6 through May 12, 2024Issues: No issues to report.Activity ReportParty Statistics - Create and Update Status Bars for Enemies - For Review5 minutesRan group1.tscn with the Godot debugger to run the battle scene. Health bars for the slimes are separate scenes from the battle scenes. Health bars' green color decrease when an attack is landed on an enemy. Finally, when a health bar depletes to zero (no green visible), the slime does. This shows that the health bars are synchronized with the slime's HP variable and thus this task passes all acceptance criteria.May 8, 2024 @10:42AM Moved to DoneSignatures: Dewei Su, Aidan Winters, Aaron NdowWeek of April 29 through May 5, 2024Issues: Storage of commands occur in battleObject.gd INTENDED FOR THE ENEMY and this is due to signals. So, please be mindful of signals for commands intended FOR PARTY MEMBERS because the input_command signal WILL connect to battleObject.gd. This is okay if it does, just ensure that it does not cause a command intended for a party member to execute on the enemy instead.Activity ReportTurn-Based Combat - Issuing Commands (Medium) - In Progress240 minutesI renamed the attackCommand signal to input_command because this signal will be now used for all types of command inputs. This signal has a parameter associated with it, called "command" in which when the signal is emitted, it must be emitted (however, Godot lets it run without an argument being passed) with a argument attached with it. input_command connects to battleObject.gd and passes the "command" argument to the function the signal connects to, which is store_command(command, turn). Therefore, all command storage should occur in battleObject.gd FOR COMMANDS INTENDED FOR THE ENEMY.The input_command signal also has the parameter "current_turn" so that the current_turn variable from command_menu.gd can transfer over to battleObject.gd so that the script can access the correct stats from a specific party member. When the store_command function runs, it will take in the current_turn argument (which is an integer) and interpret it through if statements and assign the current_turn variable with the character's name.Added "issuer" argument for the attack_enemy method in battle_instance.gd. The attack_enemy method will calculate how much damage the party member will inflict and the method returns this value. Then, in battleObject.gd, the return value from attack_enemy is subtracted from the slime's current HP. This is done by getting the Slime.gd script (by writing get_child(0).HP and subtracting the HP by the inflicted_damage value returned from attack_enemy. Furthermore, I removed the slime's battle stats from battleObject.gd in the _ready function since it's redundant in that these stats are already initialized in Slime.gd.In battleObject.gd, I removed the current_turn variable because I learned that signals can carry arguments and have parameters. So, current_turn has been moved to command_menu.gd. For each button pressed function in command_menu.gd, the function that handles these inputs will increase the current_turn by 1. In the function _unhandled_input(event), I added to the if branches the line character_turn -= 1 to account for the player cancelling the command they intended to input (this can only be done if the player did not select the enemy yet). This is so that every time the character pressed backspace and inputs a new command, the character_turn doesn't increment again.In command_menu.gd, I added a function decrement_turn() because if the player decides to choose a different command when they inputted the attack command, the backspace key can only be handled from a different script so decrementing the turn needs to be handled using signals. Thus, in signals.gd, I made a signal called decrease_turn.In battleObject.gd in the section where I initialize variables, I instantiated an instance of battle_instance.gd so that I can use the script's attack_enemy(issuer) method so that characters can attack.In attackStats.gd, I removed the class "Attacks" and kept the line of code that defines the script as class_name attackStats for simplicity since class_name attackStats already defines the name of the class. partyStats.gd was also modified in which I removed the class properties of it and made the script a singleton. Each variable statistic for each party member, I appended a prefix with the character's name. For example, maxHP was renamed to ancel_max_hp.Made current_turn a global variable from the battle_instance.gd script. Thus, I removed the next() function since the current_turn variable will be updated in command_menu.gd for all scripts. In enemiesFloor1Group1.gd, I edited the "ui_accept" if statement and only allowed selectionState to be assigned false and the button's visibility to hide.In battleObject.gd in func _on_selection_pressed(), added an if statement that checks if current_turn is greater than or equal to 4. This is so that the program does not try to draw stats from a character index that is 4 or greater than 4 because such a character index does not exist. Then, in the assignment that subtracts enemy health by damage taken, I factored in slime's physical_defense to reduce the amount of damage that can be inflicted to the slime.Files touched:command_menu.gdsignals.gdbattleObject.gdbattle_instance.gdattackStats.gdenemiesFloor1Group1.gdMay 5, 2024 @ 9:15PM Moved to For ReviewSignatures: Aaron Ndow, Dewei Su, Aidan WintersWeek of April 22 through April 28, 2024Issues: There are no issues to report.Activity Report:Turn-Based Combat - Issuing Commands (Medium) - In Progress300 minutesRemoved the lines of code in battle_script.gd in the "select" function that contained anything related to a variable called "count". This variable is now replaced with a variable called character_turn. Created a class called "Commands" in battleParty.gd. This allows commands to be given to specific party members. Specifically, the method "store_command" does this. This method also stores which enemy/party member the player would like to execute the command onto. I also made a method called "execute" with the parameter of a party member's name. This method will allow for commands to execute given the command a character was assigned in the instance.In attackStats.gd, I gave a parameter to the "strength()" method in the "Attacks" class. Modified the "strength" method further by adding if/elif branches so that the method can return the sum of a certain equation based on the argument (character index) given to the parameter.The "execute" method, based on character index passed, recognizes the command "attack". Based on the character index passed, a variable called "inflict_damage" is made to store how much damage the character will inflict with their "attack" command. Then, the method accesses which enemy the character targeted for their attack and references its HP. Then, I wrote a line that subtracted the current enemy's HP by the variable "inflicted_damage".I made a script in globals called "battle_instance.gd". This script instantiates the Commands class and makes this instantiation global for all scripts since many scripts need to access the same instantiation of this class. Then, in enemiesFloor1Group1.gd, I added another elif branch to the process(delta) function to handle the input of the enter key when the player is in the selection state. When "Enter" is selected (Note: Added custom input event in project settings since Godot doesn't have preset 'Enter' key for confirm), the global variable "selected_enemy" is assigned with the index number of the enemy that the player selected. Furthermore, when "Enter" is pressed, the signal "nextTurn" is emitted so that the next character can issue a command. This signal connects to battle_script.gd in the process(delta) function. Once receiving the connection, the function "next" runs.I added a "command_menu_ready" signal in Signals.gd. This signal will emit when the command_menu scene loads (emits in _ready function).The "next" function increases the variable "character_turn" integer value by 1.Commented out code related to the "selection" button in battleObject.gd as it was causing issues with enemiesFloor1Group1.gd. This required commenting out the "_on_selection_pressed()" function in Slime.gd as well. Then, in command_menu.gd, I added a line of code in "_on_attack_pressed()" that causes the command menu to disappear so that the button focus does not linger on the "Attack" button when the player is selecting an enemy to attack.Moved the "_on_selection_pressed()" function to battleObject.gd. @onready variables "hurt" and "damaged" were also moved to battleObject.gd to accommodate damage animations.Moved the "Commands" class to battle_instance.gd. Removed the "store_command" method and instead simply initialized all variables outside of a function. Then, changed the "execute()" function to "attack_enemy()" to make this method only work for the "Attack" command. Thus, i created an instance of the Commands class in command_menu.gd and battleObject.gd.For the "on_selection_pressed" function in battleObject.gd, I made an if statement for if the command_given attribute is "attack". If so, then the script will call the "attack_enemy()" method with parameter "self", which references battleObject.gd script. I added a "character_turn" integer variable to record whose current turn it is so that the correct character stats can be drawn upon for command execution.Files touched:battle_script.gdbattleParty.gdattackStats.gdbattle_instance.gdenemiesFloor1Group1.gdbattleObject.gdslime.gdcommand_menu.gdSignatures: Dewei Su, Aaron Ndow, Aidan WintersWeek of April 15 through April 21, 2024Issues: There are no issues to reportActivity Report:Equipment (Large) - Equipment Stats 1 (Medium) - For Review5 minutesReviewed Head___Body_Equipment_Descriptions.pdf and read the names and descriptions that Aidan made for the equipment for the game. Based on the descriptions given for each equipment, the equipment continuously augments in power when found later in the game. Furthermore, the descriptions show that each equipment is unique in that some elicits unique abilities like decreasing accuracy of physical attacks targeted at the wearer.April 19, 2024 @4:13PM Moved to DoneTurn-Based Combat - Enemies Attacking (Medium) - For Review1 minuteRan group1.tscn. The enemy does not attack at any point in the battle. Therefore, all other acceptance criteria for this task failed.April 19, 2024 @4:04PM Moved to To doParty Statistics - Updating Status for Party and Enemies (Medium) - For review1 minuteMoved this task back to "To do" because program written for this task is not compatible with group1.tscn. Therefore, acceptance criteria could not be tested.Files touched:group1.tscnApril 19, 2024 @3:53PM Moved to To DoTurn-Based Combat - Debug Slime Battle - To do180 minutesMoved all code that was originally in focus.gd to attach to the node "cursor". Deleted everything unrelated to cursor functioning in this script. Then transferred all code relating to slime attack animation to a new script called battleObject.gd and attached it to the "slimeBattle" node. A bug was discovered in which a function from outside of a scene can only be accessed by an outside script if the script that contains the function is attached to whatever is the node that is the parent of all nodes for the scene. Thus, I moved everything from focus.gd into battleObject.gd.Went into battleParty.tscn and added each CharacterBody2D of each party member into a group called "battle_party". Then, in battleObject.gd, an @onready variable declaration of a variable called "players" was made and its assignee was the instantiation of each CharacterBody2D node from "battle_party". This was done to allow for Dewei's slime attack animation code to be able to run when referencing a party member for the slime to attack.Added comments in focus.gd clarifying what some lines of code do.In Slime.gd, moved the if branch that checks if the slime has health at or less than 0. These lines were moved into the "_process(delta)" function. I also commented out in the "_process(delta)" function the code that Dewei wrote to get the slime to move when it attacks because the code caused group1.tscn to crash.In the battleObject.gd, I modified the function "unfocus()". Specifically, I added an if statement to check if the button attached to the slimeBattle.tscn still exists. If it does still exist, then the line "button.hide()" runs to hide the button. However, if the button does not exist, then "button.hide()" does not run so that group1.tscn does not crash due when a slime leaves the scene and "button.hide()" is interpreted as "null.hide()".Filed touched:focus.gdSlime.gdbattleObject.gdbattleParty.tscnApril 19, 2024 @ 3:39PM Moved to For ReviewSignatures: Aidan Winters, Dewei Su, Aaron NdowWeek of April 8 through April 14, 2024Issues: There are no issues to report.Activity Report:Turn-Based Combat - Damaged Indicator - For Review3 minutesOpened BattleScene.tscn and issued the "Attack" command to inflict damage upon the slime. The slime displayed the "hurt" animation when hit. When the slime is not getting hurt, the slime is in the "idle" animation.Files opened:BattleScene.tscnApril 10, 2024 @ 11:21AM Moved to DoneTurn-Based Combat - Issuing Commands (Medium) - To do10 minutesI added a count variable to battle_script.gd to count how many times the player issues a command. This is to prevent the player from issuing more than four (the number of party members) commands. Thus, when the player issues a command four times, the command menu disappears and thus doesn't allow the player to execute anymore commands.April 10, 2024 @ 11:00AM Moved to In ProgressTurn-Based Combat - Variable Node Names (Small) - To do110 minutesI researched how to reference a node that a script is attached to in Godot and reference its children as well. I did this to contribute toward the effort to make our scripts more universal when using. In the focus.gd script, I made variables that reference the node the script is attached to as well as its children at specific indices. The purpose for this was to get the "idle" animation for different enemy sprites to play.Files touched:focus.gdApril 10, 2024 @ 11:09AM Moved to For ReviewSignatures: Aidan Winters, Dewei SuWeek of April 1 through April 7, 2024Issues: There are no issues to report.Activity Report:Turn-Based Combat - Issuing Commands (Medium) - To doMoved to in progress.April 6, 2024 @ 4:52PM Moved to In ProgressParty Statistics - Storing Stat Data (Medium) - In Progress70 minutesI researched how to make and use classes in Godot 4.Within the "globals" folder, I created a script called partyStats.gd. This script contains the outer class "Party Stats" and inner classes that represents each party member (Ancel, Lorane, Raflahn, and Younn). In each inner class, stat values were initialized. The maximum values for HP and SP were also made distinct from the current HP and SP values. In the case that the game needs a status check on what the party members' stat values are, I wrote methods that return the value of a particular stat.I also wrote methods that process the events of taking damage, healing, using skill points, and restoring skill points. Each of these methods take in two parameters.Finally, at the end of each inner class, I wrote methods to handle upgrading particular stats in the case of levelling up. Each of these methods require two arguments.In battleScene.tscn, I added a script to the "Player" sprite. I have also renamed this sprite to "ancel" for consistency. The script added to "ancel" is called ancelBattle.gd, which loads the PartyStats class and imports the stat values associated with Ancel into the battle. Variable assignment for stats occurs in the _process(delta) function, so stats for Ancel currently can be updated continuously when need be throughout the battle.Files touched:globals/partyStats.gdgitGodot1/ancelBattle.gdApril 5, 2024 @ 3:31 PM Moved to For ReviewParty Statistics - Storing Stat Data (Medium) - To doMoved to In Progress.April 5, 2024 @ 12:05AM Moved to In ProgressTurn-Based Combat - Party Member In-Battle Stats UI - For Review3 minutesOpened BattleScene.tscn using the Godot Engine debugger to run the battle scene. I saw that there were party member HP bars for each character and a SP bar for each character. The name for the "Slime" enemy appears underneath the sprite for the slime.All UI elements listed above appeared as soon as the scene initiated. There are no issues to report.April 4, 2024 @ 11:53PM Moved to DoneTurn-Based Combat - Damage to Enemies from Attack - In progress90 minutesIn the command_menu.gd script, in the on_attack_pressed() function, I made a signal called SelectionState to emit. Specifically, this signal is emitted when the player presses the attack button. This signal then connects to the process(delta) function in battle_script.gd. The connection is located in the _process(delta) function so that the engine can constantly check for whether the signal has been emitted or not. The connection then prompts the select() function to execute, which allows the player to select which enemy they'd like to execute their attack on. The select() function toggles on the visibility of the selection button attached to the enemy.When the selection button is pressed, the __on__selection_pressed() function in Slime.gd executes. In the function, I wrote lines that randomly chose an integer between 2 and 10 and multiplied it by 5 to derive the amount of damage inflicted on the slime. Furthermore, in the process(delta) function of Slime.gd, I made the function consistently check whether the slime's HP is less than or equal to 0. If so, the slime exits the scene by way of the queue_free() function.Files touched:battle_script.gdcommand_menu.gdsignals.gdSlime.gdApril 4, 2024 @ 10:07PM Moved to for ReviewSignatures: Dewei Su, Aaron Ndow, Aidan WintersMarch 4-March 10, 2024Issues: There are no issues to report.Activity Report:N/ASignatures: Dewei Su, Aaron Ndow, Aidan WintersFebruary 26-March 3, 2024Issues: There are no issues to report.Activity Report:Turn-Based Combat - Create Test Battle Scene - For review1 minuteOpened the battleScene.tscn and opened the debugger to run the scene. As before when the task was moved back to To do, the scene is perfect. Furthermore, the product fulfills all acceptance criteria as I saw that the viewport for the battle scene is properly scaled with the characters and the enemies. The characters and enemies are not hard to see nor are huge compared to the scene.Files touched:battleScene.tscnMarch 1, 2024 @ 12:23PM Moved to DoneTurn-Based Combat - Damage to Enemies from Attack - To doTask moved to In Progress.March 1, 2024 @ 12:14PM Moved to In ProgressCommand Menu - Integrating Command Menu - To do80 minutesI researched how to make signals emit and connect to nodes outside of a scene. I found that in order to do this, signals must be emitted and connected manually by programming rather than using the Godot UI to connect signals to another node.I made a signals.gd script that contains the signals needed to have the command_menu.tscn nodes to emit to nodes in the battleScene.tscn. This signal is emitted when the "Attack" button is pressed. This signal is located in the "on_attack_pressed" function in command_menu.gd. The signal then connects to battle_script.gd and triggers the function "select()". This function gets the selection button for the enemies to become visible and then grabs the focus of the cursor to one of the enemy selection buttons. When the selection button is pressed, a signal is emitted to slime.gd. The selection button disappears and inflicts a random amount of damage (randint * strength) to the enemy. Enough presses of attack will eventually kill the enemy and get the slime out of the scene by way of the queue_free() function.Within the on_selection_pressed() function, which is located in slime.gd, another signal is emitted (called "nextTurn") and connects to command_menu.tscn, specifically in the process(delta) function. The signal then triggers the next_turn() function to execute, which makes the command_menu UI disappear for 1.5 seconds and then reappear for the next turn. Finally, the focus of the cursor is focused onto the "Attack" button of the command menu.Files touched:command_menu.tscnbattleScene.tscnSlime.gdcommand_menu.gdbattle_script.gdMarch 1, 2024 @ 12:13 PM Moved to For Review70 minutesCommand Queue - Cancel and Confirm - To doIn command_queue.gd, in the "process(delta)" function, I wrote four lines of code in which the game checks whether the text labels are not empty strings. If the text labels for first_chosen, etc. are not empty labels, then the "Execute" button will display. Otherwise, the game ensures that the visibility for the button is false if the labels do not contain empty strings. I then researched on the GodotDocs how to receive a keyboard type as input and only receive this input once and found built-in types that allow for a keyboard pressed to be taken as only one input. These types were implemented into a function called "_unhandled_input(event)". Then, within this function, the game checks several features if the backspace key is pressed. The function checks from the fourth_chosen, third_chosen, second_chosen, and first_chosen (IN THIS ORDER) and if the program comes across ONE label that is not an empty string, then it will make all button displays for that label appear again as well as empty the string inside the label. For example, hitting backspace when third_chosen and first_chosen labels are occupied will delete the text in third_chosen and make all buttons under third_chosen visible again.Files touched:command_queue.gdFebruary 28, 2024 @ 11:02AM - Moved To For ReviewSignatures: Dewei Su, Aaron Ndow, Aidan WintersFebruary 19-February 25, 2024Issues: There are no issues to report.Activity Report:Command Queue - Button Displays - To do100 minutesI wrote the scripts for what happens when each button is pressed. Furthermore, I added an additional label in the menu display that shows the player which character they chose to execute their command first, second third, or fourth. In the first_chosen.gd, second_chosen.gd, third_chosen.gd, and fourth_chosen.gd scripts, they receive a signal from certain button presses. When certain buttons are pressed, other buttons will disappear from the menu. For example, if Ancel was chosen to execute his command second in the queue order, then the other "Ancel" buttons will disappear so that the player cannot select "Ancel" to execute a command more than once. The buttons also update the text variable that is associated with the first_chosen, second_chosen, third_chosen, and fourth_chosen labels with who the player has chosen to go first, second, third, or fourth.Files touched:command_queue.tscnfirst_chosen.gdsecond_chosen.gdthird_chosen.gdfourth_chosen.gdFebruary 25, 2024 @ 647PM Moved to For ReviewCommand Queue - Display and Usability - To do50 minutesI set up the node layout of the buttons and label displays of the command queue menu. Each button displays each of the four party members four times so that the user can select which party member executes their command first, second, third, and fourth. I wrote a script for each button that returns which party members the player selects to go first, second, third, and fourth.Files touched:command_queue.tscnwindow.pngFebruary 25, 2024 @ 6:30PM Moved to For ReviewTurn-Based Combat - Enemies Collision & Detection - For review8 minutesRan the tile_map_REMOTE_435.tscn and got close to the enemy object. The enemy did follow the player. However, the detection scope to have the enemy follow the player is extremely small in which the enemy does not follow the player until the player is extremely close to the enemy. Due to this, the enemy following the player results in an immediate collision. Furthermore, the player is not able to walk through the enemy and upon collision, the scene transitions to the battle scene. Despite some flaws with the collision and detection scripts, this task passed all acceptance criteria.Files touched:tile_map_REMOTE_435.tscnFebruary 23, 2024 @ 12:41PM Moved to Done with some notes for DeweiTurn-Based Combat - Transition to battle scene - For review5 minutesRan tile_map_REMOTE_435.tscn and had the player object collide with the enemy object. Upon collision, the game immediately transitioned into the battle scene. Thus, the task passed the test.Files touched:tile_map_REMOTE_435.tscnBattleScene.tscnFebruary 23, 2024 @ 12:15PM Moved to DoneTurn-Based Combat - Create test battle scene - For review5 minutesTested tile_map.tscn through the Godot Editor. I examined the battle scene tile map and saw that the map was complete without any loading or visual errors. Thus, the first acceptance criteria passed. Then, I copied and pasted the enemies and player sprites into the tilemap to test if the tile map is properly scaled with the sprites. This test yielded a failed result in which they were not scaled properly. Thus, the second acceptance criteria failed.Files touched:BattleScene.tscnenemy.tscnPlayer.tscnFebruary 19, 2024 @ 8:30PM Moved to To Do with a note for AaronSignatures: Aidan Winters, Aaron Ndow, Dewei SuFebruary 12-February 18, 2024Issues: There are no issues to report.Activity Report:Storyline - Screenplay Pt 1 - To do80 minutesWrote the screenplay for what will be covered in 70% of the game's story/screenplay. Specifically, what I wrote up to is the party's journey to the capital of Zilsagard (Chenaultia) and to when they arrive at the lab where Younn will find his sister.Files edited:Google doc "CI102 Game Story"February 16, 2024 @ 7:25PM Moved to For ReviewSignatures: Aaron Ndow, Dewei Su, Aidan WintersFebruary 5-February 11, 2024Issues: When cycling through the "skills" menu, the cursor can cycle back to the main command menu buttons. How can I make the cursor stay within the skills menu when it is active?Activity Report:Storyline - Condense outline - To do40 minutesI reviewed the lore information and outline I had previously written prior to the beginning of the project. Due to the magnitude of the lore and outline I had originally planned to implement in a video game, I chose what parts of the lore and story I wanted to include into the game since the project has an extremely short development time. This involved me needing to determine what parts of the lore/outline tells the story I want to tell and what parts can have more of an emotional impact on the player.Moved to For ReviewTurn-Based Combat - Command Menu UI - To do140 minutesI researched a variety of YouTube tutorial videos to learn how to set up a menu system that can access a different menu with different contents. Finding the right videos to watch took a lot of time since there was no video that exactly matched the vision for the command menu vision for the project. The task product currently consists of three different control nodes: command_menu, skills, and items.The command_menu node contains the main command menu display as well as the scripts and buttons needed for the command menu display. The attack button currently does nothing, but sets the baseline for the how many hit points a character can inflict on an enemy by incorporating character strength stats and a random integer function. This script is contained in the attack.gd script. The command_menu node has a MarginContainer so as to be able to move all command_menu contents together rather than individually. The Vbox container contains the "Attack", "Skills" and "Items" buttons in a top-down format.When the "Skills" button is pressed, a new menu is displayed and appears on top of the main command menu UI. There currently exists two buttons for two skills. They are labeled "Fire" and "Blizzard" but the scripts attached to the labels of these buttons are able to accommodate different player skills. However, with the current set-up, skills given to characters must have a fixed variable assignment such as skill_1 or skill_2. This fixed variable assignment also gives each skill a fixed place in the "Skills" menu.The menu for "items" has not been completed yet but it will have the same scripting and format as the "Skills" menu.Moved to for ReviewSignatures: Dewei Su, Aaron Ndow, Aidan WintersJanuary 29-February 4, 2024Issues: There are no issues to report.Activity Report:Godot Tutorial – Watch and Follow Pt 1 – To do70 minutesI downloaded Godot and followed along the video to set the project settings to the settings prescribed for the tutorial. I made a 2D scene that included two buttons: a play button and a quit button. Then, I made another 2D scene that contained label text "World". With respect to the buttons, I made a script that changed the scene from the title screen to the "World" scene for the "Play" button and a script to terminate the game for the "Quit" button. I then made a "Player" object. As per the tutorial, I downloaded open source files for the sprites to be used in the tutorial. I used the "Player" sprite from the open source and animated with respect to the "Player" object. Collision boxes were also made. Then, I made collision boxes in the "World" scene for the player object to move on. Finally, I scripted the movement and physics for movement with respect to the "Player" object.Moved to for ReviewSignatures; Dewei Su, Aaron Ndow, Aidan Winters