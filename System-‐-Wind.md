# Overview
Wind disrupts the surface across which it blows in several ways:
- Items on belts or on the ground can be blown around.
- (Potentially) Items in inserter hands, in assemblers, or in chests can be Swept (blown away).
- Power Poles can be knocked down
- Bots can be knocked out of the air
- Sand tiles under Gusts will Sweep Sand into the air

Notes:
- Wind blows in one direction ONLY for the whole surface of the planet, picked randomly at surface generation

# Mitigation
Some entities (generally, wind-shelters) create 'safe zones', meaning that Wind cannot affect them.

# Implementation
Wind happens as follows:
- Periodically (using Fulgora's Lightning system), Windstorms will occur. This causes Gusts to spawn.
- Gusts are styled as Whirlwinds, spawn at 'lightning strikes,' and roam in one direction. 
  - Need to bake a set of Gust paths into tables. Each path element in the table is a thruple: ticks at this position, x-offset, y-offset.
  - Need an animation for the whirlwind spinning
  - Need an animation for the whirlwind dissipating
- Any item in a certain radius from a Gust's center will be Swept (implementation temporarily moved to a temp inventory, a RenderObject mimic is thrown up in a parabolic path, and the item is 'dropped' wherever it lands -- where it may be Swept again).
  - Items on Belts, Underground Belts and Splitters are all Sweepable
  - Need to bake a set of Sweep paths into tables. Each path element in the table is a float value representing scale (quadratic). The x, y, and rotation values are randomly determined when Swept, which evolve linearly.
- Power Poles can be damaged by Gusts. Need to make a 'wind damage' type
- Bots that get hit by a Gust immediately turn into Item-On-Ground along with their cargo

We need a Wind system managing system that can:
- Has an inventory that recieves Swept items
- Has a table that holds all of the RenderObjects to mimic swept items
- Can evovle the Mimic's render properties
- Can 'drop' the item where it lands
- Can spawn Gusts
- Can dissipate Gusts
- Can drop Bots and their cargo on the ground
- Can interact with power poles
- Can interact with Special Entities like Wind Turbines, Sand tiles, and other entities that need to listen for Gusting events (?)