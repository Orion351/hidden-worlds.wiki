# Overview
The Earthquake system primarily refers to the simulation aspect -- analyzing terrain/entities and evolving in real time the results of that analysis -- e.g., a crack begins and then spreads. A planet-specific, in-game outcome manifests downstream in code -- spawning rocks, destroying entities, etc.

The Fulgoran lightning system will be used. Each 'night', Quakes will spawn (replacing the lightning entirely) at an Epicenter (an x, y location). Each Quake will spawn a number of Fissures (invisible) that will wander away from the Epicenter according to a baked, tabled noise function. All non-earthquake-resistant placed entities it touches will be destroyed on contact. Earthquake resistant tiles will redirect the fissure along its border, where it will spawn gatherable resources. There are some open questions regarding other ways to overcome earthquakes and gather resources; see below.

# Analysis

# Users
[Dalcharra]

# Ideas and Open Questions
- Resistance
  - Earthquake-resistant entities that can be placed anywhere
  - Categories of resistance -- 1) Does it stop or redirect the fissure? 2) Does it influence resource spawning positively or negatively?
- Gathering
  - 'Seams' (walls?) that, if a Fissure touches it, will draw it along its length and make it spawn more resources
  - 'Sinkhole' (entity) that, if a fissure touches it, will spawn a large amount of resources in a single spot that can be withdrawn gradually, and stop the fissure
- Overflow
  - How can the player void excess of the resource?



