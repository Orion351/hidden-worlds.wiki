# Overview
Space Stations are one of the primary areas of production in space. They act as hubs for Planets, Space Platforms, and Space Ships. There are several types, outlined below.

Each Space Location can only have one Space Station.

# Space Station Properties
## Inherent Gravity
For ~~design~~ gameplay simplicity, there are two categories of Inherent Gravity: Zero-G and Centrifugal Gravity.

## Orbital Distance
When a Station is orbiting a CB, it has an Orbital Distance, which is the distance from the surface to the Station. This will influence the Orbital Period and the intensity of Gravity Well, Magnetic Field and Solar Thermals (when applicable) that interacts with the Station; the lower, the more intense the effects.

## Orbital Period
This is how long it takes for the Station to revolve once around the CB, and is influenced by the Orbital Distance and Orbit Speed.

## Orbital Speed
This is how quickly the Station is moving around the orbit of the CB. It influences the rate at which Asteroids spawn.

## Magnetic Field
Some Celestial Bodies (CBs) have a destructively powerful Magnetic Field that applies to anything at that Space Location. Without Magnetic Loopers, any Stations, Platforms or Ships there will be damaged, ripping chunks from unprotected areas and potentially destroying the whole Surface.

Mangetic Loopers are large entities that are placed on surfaces, and they have a circular area around them that they protect. There must be an even number of Mangetic Loopers, or the whole network fails.

Each Magnetic Looper contributes to an overall Magnetic Resistance score for the Surface. 

All non-Black Hole Solar Remnants can undergo Starquakes; Neutron Star Starquakes are the most violent. These cause a sudden, unpredictable surge in the Magnetic Field. If the Magnetic Resistance score is insufficient to counteract the surge, then the Magnetic Loopers begin taking damage, which can destroy them and cause a cascade failure.

Magnetic Loopers require Power to operate.

## Gravity Well
All CBs constitute a Gravity Well. Black Holes, large Stars and large Solar Remnants all require Space Flatteners in order to survive. In order to build in orbit of one of these, some number (grows with the size of the CB) of Space Flatteners must be put in orbit around the CB to create a Space Flattener Network, and all local Surfaces must have exactly one Space Flattener.

If a Space Platform or Space Ship arrives at such a locatoin without a complete Space Flattener Network, it will be in danger of being destroyed. It has (percent Network complete * one orbital period) to escape the CB; if it does not, it's instantly destroyed. If it shows up without its own Space Flattener, it's also instantly destroyed, even if there is a complete network (this accounts for the travel time to/from the local Intrasolar Gate).

Moons, Planets, small Stars and small Solar Remnants are light enough to not require a Space Flattener Network.

Space Flatteners require Power to operate.

## Solar Thermals
All Stars and non-Black Hole Solar Remnants generate titanic amounts of heat. Stations can be set in a safe orbit such that they are not affected by the constant Solar Thermals. However, Solar Thermal energy represents a tremendous source of energy that, to harvest, involves sinking a Station into lower orbits. To survive and harvest this energy in Low Orbit, Surfaces need Thermal Channels.

A Thermal Channel is an entity that will absorb and transfer heat from the CB AND the entities on the surface to itself, and from itself to some sort of sink. To do this, the station must be supplied with cold, large asteroids from elsewhere in the system that, once they heat and melt, are fired either into the CB's gravity well (cheap), or towards a target at another Space Location (takes a lot of power, has a long flight time, but can be used either as a weapon or a heat source if 'caught' by a Space Station). Without this, the entities on the Station will themselves melt and be destroyed.

Around Stars (not Solar Remnants), Solar Flares can happen randomly, and these will influence all Stations in orbit regardless of Orbital Distance. Thus, it's wise to have adequate Thermal Channels to combat these random events.

# Design Questions
- How should Thermal Channels operate? My instinct is to have two processes, a challenging early-game process, and an easier late-game process.
