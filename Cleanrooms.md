# Overview
Cleanrooms are areas where chip manufacturing is possible. They are defined by custom flooring (with an implied ceiling), walls, doors, and air-vents. Within, onl chip-manufacturing related Assemblers may be placed, which cannot be placed anywhere else and are only active when the Air Vents are functional.

# Gameplay Mechanics
## Seal
- Cleanroom-Grade Seal: An Area is considered Sealed when it is surrounded by Cleanroom Walls, Cleanroom Vents, and Cleanroom Doors, and fully floored with Cleanroom Flooring. The Area can be no greater than [some limit], and have no x- or y-dimension bigger than [some other limit].

## Venting
- Vented Air: A fluid that is the two lifebloods of the Venting System.
- Filtered Air: The other fluid that's also the lifeblood of the Venting System.
- Venting System: Consists of Four entities: Vents (pipes; art is 'square profile'), Air Fan (pump; art is stylized as a Big Fan), Cleanroom Air Filter (assembling machine; turns Vented Air into Filtered Air) and Cleanroom Vents (wall/pipe compound entity; looks just like a wall but has a pipe connection on one side).
- Air Fans: Produce Vented Air (recipe that has no ingredients)
- Vents: Pipes that only accept Vented Air and Filtered Air.
- Cleanroom Air Filter: Consumes Vented Air and produces Filtered Air.
- Cleanroom Vents: Consumes Filtered Air (recipe that produces nothing), and has a script interaction with adjacent Cleanroom-Grade Sealed Areas.
- A Sealed area needs Vented to be considered Ready.
- Machines can only Activate in a Ready Cleanroom, and will not work otherwise.
- Venting usually takes [five?] seconds.
- A Cleanroom Door opening will break this Seal, Exposing the area and requiring it to be Vented again. Make "Airlocks."
- Any machines immediately stop if they were operating when Exposed, *destroying* the items that were mid-craft. and will not start again until the room has been Vented again.
- Any Items that are not in Sealed Storage -- to wit, on belts, in any inventory of any entities, on the ground, etc. -- will be replaced (via script) with 'spoilable' versions of themselves. Their Freshness is set semi-randomly.
- When the room is Vented again and returns to Ready, the 'spoiling' items above are replaced with their original, non-spoilable versions.

## Exchanging Items/Fluids
- Underground Pipes can exchange fluids on either side of a Cleanroom Wall as normal.
- Special "Cleanroom Hoods" (specialized underground belts; all normal colors/speeds available, more costly to make, require special research, all are 4-tiles 'short') are needed to exchange items on either side of a Cleanroom Wall. All normal underground belts cannot connect across the barrier. Scripts enforce these rules.
- Inside of a Cleanroom, all normal underground belts can be used.

# Design Questions
- Should the amount of time it takes to Vent a Cleanroom-Grade Sealed Area scale with the size of the Area?
- Should we have Vented Air and Filtered Air, or is this unnecessarily complex both dev- and game-side? We could just get away with Vented Air. But, this could be a cool challenge, and perhaps a paradigm that gets used elsewhere; different planets with different air qualities could require more / less filtering, etc.