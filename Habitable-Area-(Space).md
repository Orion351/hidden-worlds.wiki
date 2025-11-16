# Overview
In Space, Habitable Areas allow Players to move around freely, without depleting the reserves of their Space Suits, and further allows them to be recharged.

They require several elements to function: Air and Airtight Sealing.

# Airtight Seal
- Floor: Spaceship Flooring / Armored Spaceship Flooring. Canonically, these also include the ceiling, though there's no real way to render that? See Design Questions below.
- Walls: Spaceship Wall / Armored Spaceship Wall.
- Door: Space Bulkhead. Airtight when closed.

This will use the Area Effects library to function.

# Air System
The Air System is goverened by script. When an Area has an Airtight Seal, then it begins to be tracked by the Air System.

Each tile of space can have X units of Air. Until filled, it contains Vaccuum. In order for it to be filled, a Wall Vent needs to have Breathable Air in it; this Air is removed from its fluid box by the script, and the room is considered to have a consumate amount of Breathable Air in it. Likewise, a second Wall Vent is to be used for removing Spent Air for processing elsewhere on the Ship.

# Vaccuuming 




# Design Questions
- Since we're planning on making 'tall trees' that will obfuscate large swaths of the screen, and thus a button to turn their visibilty on/off, should we also do this for the ceilings of Airtight Sealed rooms?