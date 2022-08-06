* ID# | int | Species number in the encyclopedia
* Model | ??? | The model/animations/material this species uses
* Base Stats | float(s) | Used during calculations used to determine a specific monster's stats
* Type(s) | Enum(s) | Index of Type, must have at least 1
* Ability(s) | Enum(s) | Index of possible Abilities an individual can possess, which corresponds to a certain passive effect on stats. Effects behavior of the individual. Each entry is less likely than the next.
* Gender Distribution | Enum | Determines the chances of the gender of the monster when it's generated.
* Learnable Moves | List | List of all moves the species can learn by leveling up
* Trainable Moves | List | List of all moves that can be taught, not included in the Learnable Moves.
* Evolved From | int | ID# of whatever species evolves into this one. Can be None (-1).
* Evolves To | ??? | ID# of whatever species it evolves into, and the conditions required to do so. Can be none.
* Catch Rate | ??? | A stat effecting how difficult it is to catch this monster
* Growth Type | ??? | A stat describing how much experience is required to level up, probably a curve.
* Base EXP Yield | ??? | Value used when calculating the reward EXP when the species is defeated in battle.