# Overview
NPCs is a system that enables creators to put NPCs in their modpack. The aspiration includes giving the NPCs the ability to:
- Have normal player stats
- Walk around in an environment
- Inhabit an Entity -- building or vehicle
- Have branching dialogue with the player
- Remember world / history states (blackboard pattern)
- Have an inventory and exchange items
- Have crafting categories
- Be potentially inhabitable by the player
- Be given simple commands: Go to place / entity, patrol place, stay at place, do crafting task, attack stuff
- Dovetail in with any Survival mod aspects, like food / water / sleep.

# Stats
An NPC has basic player stats:
Health / Regen formula
Crafting speed
etc.

### Working Stats
NPCs have two special stats: Focus and Stamina. They both regenerate over time. Each Task they do -- moving, combat, production, etc. -- depletes some amount of Focus and Stamina. When they don't have enough to complete a task, they will Wait for a time before continuing.

They also have Food and Sleep bars. They will not stop working when they are depleted, and they will not die of starvation or sleep deprivation. But their Focus and Stamina will regenerate very slowly, and cap at fractions of their full, normal value. Being Fed and Rested will eliminate both caps. Better Food will offer a Stamina Total bonus and confer faster regen. Better Quarters will offer a Focus Total bonus and convey faster regen.

### Preferences
Each NPC has Food and Quarter preferences. 

Each Food has a Food Category, like Vegetable, Meat, etc. They also have Food Bonuses.

Let's make a minigame where you can decorate the quarters of NPCs because WHAT IS HAPPENING TO THIS MOD

### Food

# Behaviors
### Movement
The Player can make various location collections to give orders to NPCs.
**Destination**: Position on a Surface
**Target**: An Entity (Buildings, Vehicles, Players, other NPCs). Can be Stationary or Mobile.
**Path**: A directed chain of node Destinations, which can be Cyclic or Acyclic
**Roam Area**: A collection of potentially non-contiguous rectangles / circles for an NPC to Roam.

NPCs can be commanded to:
- Move: Go to a Destination, Stationary Target, or Roam Area. Will auto-create a Path to get there, if needed.
- Follow: Follow a mobile Target at a certain Distance, which can be 0.
- Stay: Be at a specific Destination and don't move.
- Roam: Move to random, self-determined Destinations in a Roam Area. If non-contiguous, the NPC will Path between patches. Loitering value tells NPC how long to wait before heading to a new Destination.
- Patrol: Move along a directed Path continuously. Acyclic paths will ping-pong. Has a Loitering value. If set to Roam Along Path, specify a Distance to limit how far the NPC can be from Path Nodes.

The interface for this should be quick and seamless. If you want an NPC to do something:
1) Move to within interaction range of the NPC and click on them.
2) Click on the "Move" Dialogue option.
3) Set up destinations in a sensible way. Save/Load from Presets at this stage.
4) Click Go!

### Talk
For Dialogue, NPCs can have Conversations. This accesses the Game, World, Surface, and their own Blackboards. Items can be exchanged, dialogue can branch, and virtually anything can happen.

### Combat
NPCs can be told to attack enemies or defend friendlies. They can be equipped with weapons and ammo. They can be told to resupply from specific Entities.

### Automation
NPCs can be told to craft items, place / tear down entities, move items, mine / harvest resources, or do other useful logistical tasks. They are limited only by their Focus and Stamina, which regenerate over time. Food and Rest helps with this.

more to come
- Unlock Recipes / Technologies
- Access the Game Blackboard
