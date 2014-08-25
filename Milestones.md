### Prototype Alpha
Level:

Entities:
* Player Character (Gunman)
    * Controls:
        * Left click to select
        * Right click on ground to move
        * Press Rotation key and click to set facing direction
            * When key is pressed, a directional overlay pops up around character showing directions to face
    * Stats:
        * Lifepoints
        * Velocity
        * Rotational Velocity
        * Attack damage
        * Attack range
        * Attack speed
* Basic Zombie
    * Behavior:
        * Spawns at random points outside of enclosure
        * Random patrols until aggros
            * Upon aggro will chase player or search for a way inside
        * When loses LOS of aggro target, will pursue to last known position and patrol around for X seconds before returning to an unaggro'ed patrol stage at the new location
    * Stats
        * Hitpoints
        * Velocity
        * Rotation Velocity
        * Attack damage
        * Attack range
        * Attack speed
        * Aggro range
        * Aggro fallout range

Assets needed:
* Sprites:
    * Human
        * Idling (6 directions)
        * Walking (6 directions)
        * Attacking (6 directions) - Shooting gun
        * Death (6 directions) - dying animation
        * Dead (6 direction)
    * Zombie
        * Idling (6 directions)
        * Walking (6 directions)
        * Attacking (6 directions) - Biting
        * Death (6 directions) - dying animation
        * Dead (6 direction)
* Images:
    * Gun projectile
    * Enclosure wall
    * Hexagonal tiles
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
