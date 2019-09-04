Orbs have the potential to be safe to click or to be bombs and end the game when clicked.

<h1>Spawning</h1>
<h2>Defining spawn area</h2>
The **Gameplay Scripts** component has a component **Gameplay_Logic** where one can modify the **Play Area**. The _x_ and _z_ values define the width of the spawn area and will be centered on (0, 0, 0). The _y_ value determines what _y_ value the orbs will spawn at. All orbs currently spawn at the same height.
<h2>Instantiating orbs</h2>
The **spawnOrbs()** function in **Gameplay_Logic** is in charge of spawning orbs and setting orbs to bombs. First, coordinates will be generated that are within the defined **Play Area**. There will then be a check to see if the coordinates will cause the orb to overlap with an already existing one. **Gameplay_Logic**'s **Padding Between Orbs** value can also be modified to add more distance between spawned orbs. If the proposed coordinates do not overlap with any existing orbs, a new orb will be created at those coordinates. 
Each time **spawnOrbs()** fails to generate coordinates that do not overlap, a counter is incremented. If **spawnOrbs()** is unable to generate acceptable coordinates ten times (in the total generation, the counter does not reset at each new orb), orb generation will hit an exception in code and no orbs will be marked as bombs.
<h2>Marking orbs as bombs</h2>
If all orbs were able to be spawned, **spawnOrbs()** will reach a loop. All orbs able to be marked as bombs will be in an List. An orb from the List will be randomly chosen and will be marked as a bomb, then removed from the List. This process will repeat until either the defined amount of bombs have been marked or if there are no orbs left to mark as bombs. It is currently possible to create a game where all orbs are marked as bombs.

<h1>In-Game</h1>
<h2>Selecting an orb</h2>
A player can select an orb by centering the camera's view on the orb and being less then a defined **Reach Dist**ance away from the orb. The orb's color will then change to yellow to indicate it is selected. If the orb's status as safe/bomb has already been revealed, the orb cannot be selected and thus will not change color.
<h2>Activating an orb</h2>
If selected, the player can then click on the orb to reveal its status as safe/bomb. If safe, the orb will turn green. If a bomb, the orb will turn red.