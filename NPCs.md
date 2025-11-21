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

# Behaviors
Destinations are Places on the Surface or Entities (Buildings, Vehicles, Players, other NPCs)

For movement, NPCs can:
- Go to a Destination
- Make a Path of Destinations in various shapes:
   - Get to a place far enough away that a multi-Destination Path is needed
   - Create a patrol

For Dialogue, NPCs can:
- Have Conversations (a single branch of Dialogue)
- Present Dialogue Choices
- Exchange Inventory

more to come
- Unlock Recipes / Technologies
- Access the Game Blackboard
