# Overview
Wind disrupts the surface across which it blows in several ways
- Items on belts or on the ground can be blown around.
- (Potentially) Items in inserter hands, in assemblers, or in chests can be blown away.
- Power Poles can be knocked down
- Bots can be knocked out of the air and land on the ground

# Mitigation
Some entities (generally, wind-shelters) create 'safe zones', meaning that Wind cannot affect them.

# Implementation
Wind happens as follows:
- Periodically (using Fulgora's Lightning system), storms will occur. This causes Gusts to spawn.
- Gusts are styled as Whirlwinds, spawn at 'lightning strikes,' and roam in one direction.
- Any 'gustable' item that is in a certain radius from a Gust's center will be "blown around." This means that it is temporarily hidden away, a RenderObject mimicing the item is thrown up in a parabolic path, and the item is 'dropped' wherever it lands -- where it may well be gusted again.
  - Items on Belts, Underground Belts and Splitters are all gustable
- Power Poles can be damaged by Gusts. Need to make a 'wind damage' thing.
- Bots that get hit by a Gust turn into Items on the Ground, along with whatever (if anything) they were carrying, and then get blown around.
- (continued in a bit)