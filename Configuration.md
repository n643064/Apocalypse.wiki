The mod can be configured using Cloth Config's generated config screen or by manually editing the config file located at "config/apocalypse.json", below is a list of configuration options.

***
### Horde Options
* `enabled` - Enables the horde spawner
* `cooldownMin` - Minimal amount of seconds between hordes
* `cooldownMax` - Maximal amount of seconds between hordes
* `distanceMin` - Minimal distance between the player and the horde spawn location
* `distanceMax` - Maximal distance between the player and the horde spawn location
* `ZombieAmountMin` - Minimal amount of zombies that can spawn
* `ZombieAmountMax` - Maximal amount of zombies that can spawn
* `PersistentZombies` - Make spawned zombies persistent
### Zombie Options
* `attackSpeed` - Zombie movement speed during an attack
* `burnsInDaylight` - Enable zombies burning in daylight
* `avoidSunlight` - Avoid sunlight during pathfinding
* `pathThroughDoors` - Allow pathfinding through doors
* `enablePounce` - Enable pounce attack goal
* `pounceVelocity` - Velocity multiplier for pounce attack
* `pouncePriority` - Priority for the pounce goal*
* `revengeEnabled` - Enable revenge goal
* `groupRevengeEnabled` - Enable revenge as a group**
* `revengePriority` - Revenge goal priority
* `targets` - A list of entities, formatted as CSV lines, containing: the entity's id, priority, visibility check boolean, and navigation check boolean***
* `enableDigging` - Enable zombies breaking blocks
* `dropBrokenBlocks` - Drop blocks broken by zombies
* `blockBreakPriority` - Priority for the block breaking goal
* `instantDoorBreak` - Make zombies break doors, with a hardness value smaller or equal to `instantDoorBreakHardness`, instantly
* `climbEachOther` - Makes zombies climb on top of each other
* `climbingVelocity` - The vertical speed at which zombies can climb
* `instantDoorBreakHardness` - The maximal hardness value a door can have to be instantly breakable
* `diggingProgressTick` - Digging progress per tick****
* `maximumTargetHardness` - The maximum hardness of a block which zombies can start breaking
* `modifyPiglins` - Determines whether Zombified Piglins should be modified and affected by the revenge goal




*\* Goals with **lower** priority values are prioritized (selected more often), the default `pouncePriority` value is 14*  
*\*\* Works like zombie piglin / pigman target selection*  
*\*\*\* For example: `"minecraft:player,2,false,false", "minecraft:iron_golem,3,true,false"` will make the zombies prioritize players and require line of sight to target iron golems*  
*\*\*\*\* The increment amount for block breaking progress. The blocks are broken when progress reaches 2x block hardness*

***
Goal related changes made in-game will only be applied to `ZombieEntity` instances created after the config was changed (newly spawned zombies, zombies loaded from world files etc.), editing the config file manually will require the game to be restarted for them to take effect.
