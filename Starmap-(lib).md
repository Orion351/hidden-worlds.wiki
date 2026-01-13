# Overview
The Starmap Library is meant to facilitate intersurface interactions, where the links between surfaces take on different contexts. Because the primary use is likely to be linking planets together in space, it's called "Starmap Library." This is being made due to limitations in the Factorio engine's starmap (one surface per planet, one system, overly abstracted relationships between platforms and surfaces).

Abstractly, the Designer is going to create Regions (places where Planets, nebulae, moons, stars, black holes, etc.) and Terrains (surface of a planet with Surfaces to click on). Nothing is required -- if they want to make a mod that is just various surfaces on Nauvis, they can do that; if they wanted to have all planets have a single surface and never use a terrain, they can do that too.

The aspiration is to arm the Designer with data structures that feel like prototypes that they can use to create the regions, locations and surfaces needed for their mod. Since these structures are going through a lot of iteration, I'll be brief in their descriptions.
**Region**: An area that will display a set of Destinations based on their associated Role data.
**Terrain**: Like Regions, but usually with a terrain backdrop to connect maps.
**Role**: The contextualized data needed to render a Destination in a particular Role in a particular Region.
**Destination**: A 'place', like a planet. Since it's possible for a planet to be seen in multiple Regions, a table of Region: Role is needed to render it.

The system should facilitate wiring all of this information up into something presentable to the player, just like the Factorio engine will make Assembling Machines work if you supply a prototype with appropriate data.

# Features
- Transitions can be either simple fading from one view to the next, or smooth zooming motion.
- Regions and Terrains are flexible enough to capture virtually any context with proper assets / setup.

# Stretch Goals
- The only cosmetic relationship right now is 'orbiting.' More may be needed.
- There aren't any 'decorative' animations right now, but if they're useful, they can be added.

# Limitations
- There's a single surface that acts as the Starmap. I *really* do not want to get into having more than one.
- The normal Starmap is basically ignored. I'm not even sure what role it has to play in a mod that uses this library. :/

# Design questions
1) **Should Designers be able to use full 3D to navigate the star systems?**
Right now, the answer is no. This is cumbersome, hard to develop, potentially non-performant, and unnecessary.
2) **Should the map be presented in pseudo-3D or true-3D?**
Not sure. Right now, pseudo-3D (iconic orbiting moons/planets instead of any 'real' distances) is being developed; whether this matures into true 3D (proper scale between planets, lots of zooming around with clicks) will depend on whether it's needed, wanted, or feasible in the context of a working pseudo-3D alternative.
3) **What sorts of logistical tie-ins should be present?**
The aspiration is to have all vanila-SA and Hidden Worlds intersurface logistics represented in some way in the Starmap. They should be visible, though whether they are editable here or if it requires drilling down to the surface itself will depend on complexity and necessity.