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

## Combat Screen (UI and interactions)

* **Freeze inventory** Player will not be able to swap inventory or characters as soon as combat is engaged, forcing the prep for entering each Sector a possible prep for entering immediate combat. Characters will most likely be able to hold two items, be it guns, melee, dual wielding guns, or tool.
* **special abilities** each character might have the opportunity to have a special ability to either activate and have a timer for (Such as repairing a wall), or a cool down timer (Head shot sniper skill). Characters must be manually selected and told to execute a special ability with a small UI grid
* **combat locations** there will be combat locations that can be occupied by a single character and each character must be moved to this location and will fulfill that locations default task, most likely shooting at what it can see. (*=*) unknown how to make these locations obvious to their bonuses and subtractions, color coded? stats listed next to each location? this is important because the value of placing people in the right spots for the right reasons should sway how well you perform and be a major component in strategy. While of course still leaving room for customization and a feeling that you choose a strategy for each area, not feel forced into always putting the same characters in the same spots for maximum effectiveness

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

* world view: goal is to exit the city limits before (*=*) something happens...
    - map lets movement be selected
    - each sector type will have a different chance of loot and enemies, ranging from unique loot locals such as an army depot, hospital or grocery store, and enemy spawns; none, heavy swarms, specials, bandits.
    - each defendible position represented as a tile on a world overview, with stats
    - every sector will have a chance of having loot or enemies or both

* Characters
    - While not defaulting to  control over firing solutions for each character, the player controls and positions the character in one of the defensible positions, with an alternate option to have character focus fire on a specific target in its range, else default is closest enemy
    
(UNDER REVIEW) unknown if characters will start off with skills default, or gain them as they level, highly depends on how characters might be gained or subtracted from the group. If there is a high turn over of characters, this lends itself towards default skills, as player can pick and choose what skill sets he wants in his group.


- each character might come with a special skill as well as a special ability
        * special skill would be something passive or activatable, like the ability to repair (or if all            characters repair, repair faster), reload quickly, apply meds
        * special ability would be something much more direct, an activated skill that is directed by the player: sniper shot, grenade throw, backup shotgun blast, placement of wall or barbed wire, beserk
    - Pool
        * The pool of characters that you can pull from depends on who you start out with and who you rescue along the way
        * There is only a certain number of characters you can have in your party at any given time, also there is only a maximum number of people you can deploy to defend your base (my guess here would be a maximum deployed of 6, minimum of 2, party of 12
        (UNDER REVIEW FOR DELETION) fatigue most likely an over complication of game mechanics
_{_
        _* the pool is limited by giving the characters fatigue, meaning you can only play someone so many times before they start to degrade in skill and health_
_}_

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

* Balance and difficulty- Each Sector further away from the starting point should have a larger difficulty, forcing the player to improve his gear and party before continuing straight for the outer edges of the city. Rather than having the player power level and collect as much as he wants, _there must be a limit or timer set on his progression, too slow to go towards the end game and consequences will happen (*=*)_.
    - For each sector there must also be a range in difficulty, maybe even a level range to show what a player should or should not go for. Since the difficulty will be increasing the further the player goes from the start, the difficulty should be increasing at least at a linear rate, thus giving the player an ability to judge if something is difficult or not is useful as the range of difficulty will vary so much. Though... if the intent of the game is to be played over and over, (such as FTL) then it would be best to leave the player guessing and learning which sectors are the more difficult ones, through trial and error and death.
        * There should be big risk big reward sector, where an  already well stocked and healed player can gamble for something good. 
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

Notes 2/27/14

The goal for the feel of the game will be based around stealth, firepower, preparedness and risk taking. Weapons and other improvements should come more randomly from movement and play, not from hitting up the most valuable spots again and again, those spots should show up, but at random and should never make the player feel like they are forced to take the risk to get the high valued pieces.

the beginning, the player should choose one of the unlock-able starting set ups, these being relatively limited but in the beginning they will give different approaches. A single character will be controlled and moved, acting stealth in low level areas (see area's bellow). As they get more than their starting item (club or small knife), generated at random (baseball bat or chain), they will be able to do more than stealth or loot/run. Actually taking on a small horde of zombies.
Theme should show heavily through this, one of scrounging and barely getting by. Along with intro of being one of the left behind, one without extraordinary skill at all. yet.
1v1 with a zombie should be a stalemate. If facing a zombie you will never take damage from one, simply grapple with it and throw it back, being able to do damage to it again. But if you have your back to them or there is more than one, you start taking damage.

Area
each area should be marked by intensity of zombies (40-60 or 10-20) and also what will be likely to appear as loot at that location. The intensity of the area should be listed as a stat and the loot of the area should be a colored outline.
Each time the player enters a new area, they have to get into the main control point and loot the location, they can either do this with stealth, taking out a few zombies very quietly, a hit and run, have a dedicated person rushing to find everything, or by killing all the enemies in the area. Zombie aggro will work by chaining vision and noise (alertness). If a character comes within line of sight of a zombie, the zombie will make a noise and go for the character. If another zombie is within earshot of the first, they will chain. If a critical mass of zombies aggro, or if the chain goes off the edge of the map, the horde event will start and the player has no choice but to kill all the zombies or run. Or keep the zombies off the character looting for limited payout.
(side note, should figure out some kind of currency, bullets, water and food. Something to be used and collected in small amounts for skill upgrades or something)
If the player wants to act stealth in a heavy zombied area, they can send one guy in, or multiple stealth in to cover him. 