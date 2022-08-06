To spawn a monster every time, perfectly, I need to store all its various identifying data. This essentially means that every time you put them away, the actor is just destroyed, and then created again when you resummon them.

# Struct Data
* Personality: 32 bit random integer used to define a bunch of other parts of the monster
* NickName: Text name of the monster (default is species name)
* [Combat Stats](https://github.com/JamesAgerton/Ranger/wiki/Combat#combat_base): Stats used in combat
* [Stats](https://github.com/JamesAgerton/Ranger/wiki/Monster-Stats): The monster's current stats, used to determine things like max hp
* Individual Values: Used for stat generation, randomly determined
* Trained Values: Similar to IVs, added on top of IVs
* Trust: Represents bond to trainer
* Level/Exp
* Ability: Enum value, gives certain extra abilities
* Individual Values: Used for stat generation, randomly determined
* Trained Values: Similar to IVs, added on top of IVs
* Gender: Enum
* Height: Normal distribution randomly determined based on species average
* Weight: Normal distribution randomly determined based on species average
* Nature: Enum
* Species Index: What line in the species datatable to pull species info from
* Trust: Represents bond to trainer