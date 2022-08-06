**Lasso**s are required to catch Terraformics. I'm not sure how I want to handle catching yet, I think I'd like it to be more interesting than just random, but I'll list a few options here.

## Random
This method is typical of other monster catcher games that use turn-based combat, and I don't think I'm interested in using it but I'll include it here for reference. This usually relies on the Species Catch Rate ( $\displaystyle S_{CR}$ ) the capture device type ( $L$ ) the monster's status condition ( $Status$ ) and the monster's health ( $\displaystyle HP_{Max}$ , $\displaystyle HP_{Current}$ ). In pokemon, status bonuses are 2 for SLEEP and FREEZE, 1.5 for PARALYZE, POISON, or BURN, and 1 otherwise.

$$ a = \frac{(3 * HP_{Max} - 2 * HP_{Current}) * S_{CR} * L}{3 * HP_{Max}} * Status $$

$$b = \frac{1048560}{\sqrt{ \sqrt{ \frac{16711680}{a} } } }$$

Four checks are performed during capture (per pokemon). The monster is captured if all four are successful. To perform a check, a random number between 0 and 65535 is generated and compared to b. If the number is GREATER THAN or EQUAL TO b, the check "Fails".

$$P(Capture) = (\frac{b}{65535})^{4}$$

$$P(Capture) = \frac{a}{255}$$


## Lasso Minigame
The Lasso Minigame would operate much like the fishing minigame in stardew valley, where you have to manage the pressure on the line to prevent breaking or losing grip on the line. You would essentially press a key or feather the trigger to pull on the lasso and keep pressure up. Your goal would be to keep the pressure in the "sweet spot" which might be effected by the species "catch rate" stat. Because I'm imagining the lassos as something looking like the lasso of truth, maybe it glows brighter in the sweet spot.

### Charging?
I'm considering certain fail conditions resulting in the monster charging at you, requiring a dodge roll. But I'm not sure this fits with the theme or feel I want the game to have, it suddenly requires fast reactions when most of the rest of the game is slower and more about planning/thinking out your actions.