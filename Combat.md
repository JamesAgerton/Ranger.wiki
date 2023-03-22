# Concept
Combat will be a turn based tactical, with the camera moving to a higher position to view the battlefield (would it be interesting to command from YOUR position? Probably not). where you command yourself and your partner monster(s) against opponents (like D:OS2).

There will be two types of battles, each operating on slightly different rules. During a Ranger Duel, things operate much like a battle in Pokemon games/cartoons with the trainer on the sideline commanding their partner within an arena. But during a Wild Battle, the player is in danger of being attacked (either because wild monsters don't give a darn about rules, or the opponent trainer doesn't give a darn either).The reason i want the player to be on the field (as opposed to during a duel) is to add wild monster attacks on the player during fights (it also might be funny to get in a fist fight during a battle with a rogue Ranger (jesus what about sucker punches? Could someone stop you from commanding your partner?)).

When combat begins, all entities in the area will operate on the turn order. I can define the area of the battlefield as an average position between all the characters in the turn order (and those who go too far from that initial center, leave combat and return to real time control. This will mean unpossessing the player pawn and setting it to follow commands through the turn order. This might need to be more complex for duels, or duels can be provided with a defined arena (so the Rangers can be moved to the sidelines) and Wild Battles are more dynamic (and therefore open to really shit positioning). Maybe the state of combat simply persists until all your characters are far enough away from all enemies.

Turn order will be defined with the speed stat, potentially (de)buffed by other factors (persistent (de)buffs, terrain?). Player character should do command animations during partner monster turns. Also, to prevent battle from accidentally going on forever, with other enemies just wandering in constantly, maybe just anything that isn't immediately in the combat should be disabled/run away.

I'd like to add a dodging/parry mechanic to combat similar to the parry system from Paper Mario TTYD. The Pokemon anime shows characters commanding their Partners to dodge out of the way of an attack (to various levels of effect) and it's also common in fan made content - excluding fan made games. I think it would add an additional way to interact during combat and offer an interesting resource to spend during battle. I think each dodge would either use a resource that recharges over time during combat or directly uses Action Points from the previous/next turn both to highten its value and prevent spamming (especially during pvp). If it's more like a move you can only use once or twice, then using it strategically becomes highly important.

# Combat Component
To control combat behaviour, I'll create a component that will manage behaviours during turn-based combat. A base component (Combat_Base) will be on ranger characters, allowing them to pick a spot in the turn order and move during combat, and take other basic actions during combat. A child component (Combat_Monster or something) will have all the advanced features that monsters can use, specifically abilities and the other extra stats that monsters have. By making one a child of the other, I can do a quick check on each actor to see if it has the base component and capture both the base component and its children.

## Combat_Base
* Speed - stat for determining turn order
* HP - All combatants have health


# Combat Manager
I'll create a single class/component to handle managing combat. This should be created and allocated when an encounter starts and deleted when combat is over. Victory and Defeat phases will be transitioned to when all enemies are dead or all players are dead, respectively.

First the manager populates the Party and Enemy arrays, and then adds each character to the turn order using the speed stat to order them. (in the case that speed matches, the lighter weight goes first: in the case that speed and weight match, the ally goes before the enemy) Then we can set the TickTarget to the first character in the CombatantOrder array.

Next, every frame the tick target does several actions:
* Phase switch-case
  * Decision Phase: ask character to make a decision
    * If the character has the stamina to perform an action, it can choose that action
    * If a decision is made, move to the action phase
    * If a decision can't be made (no more stamina) then move to the next character in the turn order
  * Action Phase: Perform the selected action
    * Once the action is complete, go back to decision phase
  * Victory/Defeat: Return true when combat is finished
* Check for defeat: If all players are dead, switch to the defeat phase
* Check for victory: If all enemies are dead, switch to the victory phase
* Return false by default, indicating combat is still in progress



## Combat Manager Data
* CombatantOrder - Array of characters in the fight
* Player Party - Array of characters controlled by the player
* Enemy Party - Array of characters controlled by the enemy ai
* CombatPhase - Enum defining the state of the combat (Decision, Action, Victory, Defeat)
* TickTarget - A pointer to which combatant in the CombatantOrder array is currently doing their turn

## Cooperative Battle
If any player initiates battle with an enemy party (wild monsters, npcs), then if another player is close enough they can join in the battle to assist you.

## Duel
If a player initiates battle with another player.