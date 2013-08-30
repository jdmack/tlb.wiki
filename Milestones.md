### Dev-Version 1.0
Map:
* Hex grid tiles lining up with coordinates
* Basic four wall enclosure with collisions

Entities:
* Generic human 
    * Behavior:
        * Left click to select
        * Right click on ground to move
        * Right click on zombie to attack
        * When idle, attack zombies within range/LOS
    * Stats:
        * Hitpoints
        * Damage
        * Velocity
        * Rotational Velocity
        * Acceleration
        * Attack range
        * Vision range
        * Attack speed
        * Attack accuracy
* Basic Zombie
    * Behavior:
        * Spawns at random points outside of enclosure
        * Random patrols until aggros
            * Upon aggro will chase player or search for a way inside
        * When loses LOS of aggro target, will pursue to last known position and patrol around for X seconds before returning to an unaggro'ed patrol stage at the new location
    * Stats
        * Hitpoints
        * Damage
        * Velocity
        * Rotation Velocity
        * Acceleration
        * Attack range
        * Aggro range
        * Attack speed
        * Attack accuracy

Assets needed:
* Sprites:
    * Human
    * Zombie
    * Need following for 6 directions (aligned to hex grids)
        * Walking
        * Attacking
        * Reaction to damage
* Images:
    * Gun projectile
    * Enclosure wall
    * Floor tile
    * Transparent hex grid to tile and overlay on level floor
* Sounds:
    * Human
        * Footsteps
        * Attack sound
        * Damaged sound
        * Death sound
    * Zombie
        * Patroling sound
        * Aggro sound
        * Attack sound
        * Damage sound
        * Death sound
* UI Layout/Overlay

Coding Features:
* Collision detection
* Pathfinding
* Human AI
* Zombie AI
* Movement along hex grids
* Sprite rendering system
* Level loading