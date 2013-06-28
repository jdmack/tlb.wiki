# Spec / Brainstorming

## Phase 1

### Overview of Features
* Simple Square Room with single attack avenue
* Grid Movement System
* Click to move character commands
* Two Character Actions
* Attack
* Repair
* Attack Avenue has X hitpoints
* Zombie hitting AA does Y damage
* When AA runs out of hitpoints, player loses

### File Formats
File Type - File Format
* Sprite Sheets - PNG with transparency
* Sounds - WAV

### Map setup
* **Zones**, classification of a large area. Consisting of a theme and grouping, each zone will have its own uniquely themed combat location, if player enters combat on any of the sectors inside this zone, they will be put into the same combat local (Example; Mall, Neighborhood, Stadium, Freeway, Shopping center)
* **Sector**, each zone consists of multiple sectors, each sector has its own independent chances of spawning loot when entered or starting combat or any other event created by movement into the area. You move from one sector to another and can only move to an adjacent or connected sector. (Example; Store, House, Field, wing of a mansion)
* **Tile**, unit of measurement of area in a sector. Tiles are uniform in size and shape and give building block estimates of each sector and the logical area that each sector should consist of on the map.

* **Combat zone**, it exists independent of all other areas, its theme and structure will be consistent with the zone that the player triggers the enemy, either by random chance or clearing the area. 

(*=*) Unknown if triggering combat will enable player to loot more once enemy is defeated (if combat is hard enough, they should be rewarded for winning) if they must leave the zone because its too damaged to loot, must leave area or risk facing another horde, leave the Sector, or nothing

## General Notes

* Defend-able positions
    - Top down point of view
    - one to four sides to defend
    - Each combat zone has its own natural defenses, walls, doors and windows will have to be broken by the zombies to allow them inside to do damage to the characters. Thusly, these defenses can be repaired or more can be put into place by characters with the correct set of skills
    - there are static positions to defend, every character having to stand in one of these spots to do certain actions and obtain certain bonuses along with negative effects
           - **positions**; Doorway (closed or open), window, vantage point (high window, ontop a stack of cars), over small impassible wall (car, short wall, overturned bookcase), single barrier (barrel, desk, tombstone)
           - **staging area**, a non combat position that a character can move to to then move into another combat position, or move to to help fight off a zombie in another position
           - **advanced mechanical play positions**: _Backup position_, behind fighting character for defense and more bonuses like faster reload time or structural support. _Mounted gun_, an area specific weapon or bonus weapon to be thrown down. _Melee_, out in the field, uncontrolled and running around.
    - each attack comes from one side of the screen, converging on the defensible position 

* world view: goal is to exit the city limits
    - tile overview lets positions and progress be selected
    - each sector type will have a different chance of loot and enemies, ranging from unique loot locals such as an army depot, hospital or grocery store, and enemy spawns; none, heavy swarms, specials, bandits.
    - each defendible position represented as a tile on a world overview, with stats
    - every sector will have a chance of having loot or enemies or both

* Characters
    - While not having complete control over firing solutions for each character, the player controls and positions the character in one of the defendable walls
    - each character might come with a special skill as well as a special ability
        * special skill would be something passive or activatable, like the ability to repair (or if all            characters repair, repair faster), reload quickly, apply meds
        * special ability would be something much more direct, an activated skill that is directed by the player: sniper shot, grenade throw, backup shotgun blast, placement of wall or barbed wire, beserk
    - Pool
        * The pool of characters that you can pull from depends on who you start out with and who you rescue along the way
        * There is only a certain number of characters you can have in your party at any given time, also there is only a maximum number of people you can deploy to defend your base (my guess here would be a maximum deployed of 6, minimum of 2, party of 12
        * the pool is limited by giving the characters fatigue, meaning you can only play someone so many times before they start to degrade in skill and health

* Classes, each character will potentially have their own class, which will only represent their set of special skills and abilities. (possible classes)
    - Soldier
        * Skill: faster fire rate
        * Ability: Grenade
    - Handyman
        * Skill: repairs quickly
        * Ability: Erect defense
    - Sniper
        * Skill: Increases parties accuracy
        * Ability: Sniper volley (Select 3 targets, instant damage)
    - beserker (Possiblity later addition) works unlike all other classes, can be placed or moved in an area other than inside the building (but inside too) and will engage in hand to hand combat with anything that gets within his attack radius

* Equipment, each class will start off with default equipment, but can be upgraded or swapped around at the world view screen before going into battle. Cooldown items for the player can be collected, such as fences, grenades and other actions not directly tied to individual characters.
    - Character has slots for Head, Body, Main weapon, secondary weapon
    - Armor- Thick clothes, helmets, body armor
    - Main weapons- Automatic rifles, sniper rifles, shotguns, sub machine guns, very large melee
    - secondary weapons- hand guns, melee items
    - Item(s)- explosives, medpacks, one time use things

* Balance and difficulty- Each tile further away from the starting point should have a larger difficulty, forcing the player to improve his gear and party before continuing straight for the outer edges of the city. Rather than having the player power level and collect as much as he wants, there must be a limit or timer set on his progression, too slow to go towards the end game and consequences will happen.
    - For each tile there must also be a range in difficulty. 
        * There should be big risk big reward tiles, where an  already well stocked and healed player can gamble for something good. 
        * Generic tile, where supplies and progress can be made. So the player doesn’t have to risk when they are hurt, but at the same time not give up the search for more supplies
a health or safe tile. Much more rare but something a player can use for a respite, once.
        * Unknown tile, many things could happen, chance of bandits, chance of health, chance of items

## SHIT I JUST CAME UP WITH

Oooh, for the big end battle, we can have the group get to the edge of the city and the largest horde they have yet to see is sitting right outside and they have to buckle in and fight, setting off an siren from a defensible position to attract all the zombies to them so they can have a clear path to get out of the city, cause if they don't, they will be swarmed from all sides in the open fields

what I'm thinking is, with static positions for characters to stand, is there to be stratigic positions
like defending a house, you've got a front door that gives you bonus to melee but nothing else
a window that gives you a slight bonus to shoot because you've got something to rest against, but minus to melee
an upstairs window that gives much higher bonus' to shoot but restricts melee and close range weapons
 can get more 'complicated' in different situations, but staying to those same kinda restrictions and bonus'
like standing ontop of a car in the middle of a freeway, shooting over the hood of a car, standing in the middle of the room with melee weapon to jump in and help another character being attacked

http://www.cplusplus.com/doc/tutorial/