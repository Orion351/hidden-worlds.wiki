# Overview
Space Ships are the most adept transports in Space. 

They can only be manufactured at a Space Station, though some parts may be manufactured and shipped from elsewhere.

They excell at fast transit between locations, having (by far) the highest top speed of any Space Farer and being the most fuel efficient. They can also be equipped with Habitable Cabins, and can dock at Space Stations with Flexidocks or Docking Platforms, or Platforms with Flexidocks.

However, they can only support specific crafting machines, and the only manufacturing processes available are all related to the immediate function of the ship. There are also restrictions on size and weight.

# Gameplay
Space Ships have several systems that must be up and running in order to be successful.
### Navigation Array
This is a network of Telescopes connected to a Navigation Processor.

- System Telescope: At least one is needed for basic Navigation in a System. It makes Current System Navigation Data.
- Deep Space Telescope: At least one is needed to use Gates that leave the System. It makes Current Galaxy Navigation Data.
- Short-Range Telescope: Each increases the chances of finding suitable Asteroids in Asteroid Fields, Debris in Debris Fields, etc. It makes Current Short-Range Navigation Data.
- Navigation Processor: Consumes Current Navigation Data of all types, and makes analogous Flightplans -- Current System Flightplan, Current Galaxy Flightplan, Current Short-Range Flightplan.

There are several implementations that occur to me:
1) Data are spoilable 'item' entites that must be produced / processed into Flightpaths before they spoil to travel; Flightpaths are spoilable items that, if the last one spoils, prevents the thrusters from activating (it doesn't turn them off, and they can still change speed), removes Navigation Control, and prevents updating to new destinations.
2) Data and Flightplans use the Circuit Network, and we govern, somehow, what can connect to what.

### Sweep Array
This is a combination of several entities designed to protect the Ship from Space Dust Particulates that can, if struck at high speed, damage or destory the Ship. 
- Sweeper: Bank of weak, precise, and ultra-rapid-fire lasers that can obliterate swarms of Particulates. These are too weak to defeat regular asteroids.
- Scanner: A bright, directional light designed to highlight and target Particulates.

### Thrusters:
These behave as normal, but require some sort of "Can Fly" signal in some way from the other systems. Further, they must be symmetrically placed.

### Life Support:
This works with the Habitable Areas system. It is comprised of several things: An Air Scrubber, Air Comrpessor, and Atmosphere Vents, along with supporting items.
- Air Scrubber: Placed entity with one fluid in and one fluid out. Can only connect to Atmopshere Vents. Has a few recipes:
  - Scrub Air: Takes Spent Air and Scrub Filters and produces Breathable Air and the Scrub Filter (99% of the time).
- Air Compressor: Placed entity with one fluid in and one fluid out. Can only connect to Atmopshere Vents. Has a few recipes:
   - Decompress Spent / Breathable Air: Empties Compressed Spent / Breathable Air and produces Spent / Breathable Air and an Empty Air Canister.
   - Compress Spent / Breathable Air: Fills a Compressed Spent / Breathable Air from Spent / Breathable Air and a Empty Air Canister.
- Atmosphere Vent: Pipes to move pressurized atmophere gasses in Space.
- Wall vent: Styled artistically as a wall, it's a valve Pipe that traps Air in itself to be consumed by the Air System.
- Air Canisters: Barrels, basically. Empty Air Canister, Compressed Spent / Breathable Air Canisters
- Fluids: Breathable Air, Spent Air.
- Scrub Filter: A consumable item that is used in filtering air. It's consumed by not being returned after soem filtering processes.

For a room to be Habitable, it needs to be Airtight (sealed with doors, floors, walls and vents) and (by script) filled with Breathable Air. As the room is occupied by players, Breathable Air is converted into Spent Air. Once some percent of Spent Air is present, the room is no longer Habitable. Players in Space Suits will consume their Suit's air; players without will begin Suffocating, taking damage.

### Door Control:
Doors can be set to various states:
- Click to Open
- Signal to Open
- Proximity to Open (normal)

They have a GUI to facilitate this.

### Power Generator:
Something on the Space Ship needs to produce power. Solar Panels can technically work, but will provide no energy far from a Star. Come up with something for this.

### Docking:
Generally, Docking is done via the Space Platform or Space Station. There may be reason to have some 'line these entities up' rules, but ... not quite sure.

### Cargo Storage:
Special chests -- Item Couches -- must be used if the Ship accelerates to Near Light speed, due to acceleration. They are 2x2 entities and they are smaller than a Steel Chest. But, there is no real limit to how many can be packed onto a Ship.

### Personel Transport:
Special chambers -- Accelration Couches -- must be used by Personel if the Ship gets to Near Light speed, due to accleration. Failure to do so results in death. Once the Ship is at speed, Personel can move around -- but they must return to the Couch if they are to survive deceleration.

### Cargo Exchanging:
Flexiports may be placed on a Space Ship to connect to the Flexidock of a Station or Platform to which it has docked.

### Large Object Hauling:
Ships can have a Docking Area surrounded by Docking Pylons. This cannot be in a Habitable Area. It also must be centered on the Ship, and has some size restrictions.

### Space Flattener:
Only one can be placed on the Ship, and it must be centered. It permits travel to areas that require Space Flatteners but do not yet have a Network.

### Magnetic Loopers:
Must be placed in Pairs to work. They require a large amount of power. They permit travel to areas with Solar-level magnetic fields.

### Defenses:
Nothing to note yet. At some point, there will be enemies to fight in space, and these will facilitate this.

### Space Roboports:
Construction (not logistic) Bots and Combat Bots can be used in Space with Space Roboports. Space bots and terrestrial (normal) bots cannot be used in the other's domain. During Near-Light de/acceleration, all bots ground themselves temporarily.




