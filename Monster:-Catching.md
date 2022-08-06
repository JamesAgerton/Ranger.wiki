**Lasso**s are required to catch Terraformics. I'm not sure how I want to handle catching yet, I think I'd like it to be more interesting than just random, but I'll list a few options here.

## Random
This method is typical of other monster catcher games that use turn-based combat. This usually relies on the Species Catch Rate ( $\displaystyle S_{CR}$ ) the capture device type ( $L$ ) the monster's status condition ( $Status$ ) and the monster's health ( $\displaystyle HP_{Max}$ , $\displaystyle HP_{Current}$ ). In pokemon, status bonuses are 2 for SLEEP and FREEZE, 1.5 for PARALYZE, POISON, or BURN, and 1 otherwise.

$$ a = \frac{(3 * HP_{Max} - 2 * HP_{Current}) * S_{CR} * L}{3 * HP_{Max}} * Status $$

$$b = \frac{1048560}{\sqrt{ \sqrt{ \frac{16711680}{a} } } }$$

Four checks are performed during capture (per pokemon). The monster is captured if all four are successful. To perform a check, a random number between 0 and 65535 is generated and compared to b. If the number is GREATER THAN or EQUAL TO b, the check "Fails".

$$P(Capture) = (\frac{b}{65535})^{4}$$

$$P(Capture) = \frac{a}{255}$$
