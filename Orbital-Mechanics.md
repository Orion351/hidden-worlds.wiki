# Overview
When Space Farers (Stations, Ships, and Platforms, etc.) are at a Space Location (SL) with a Celestial Body (CB) with a Gravity Well, they must enter its Orbit.

# Orbit Properties
The player can control the Orbital Distance and Orbital Speed of Stations in orbit of a CB, which influence interactions with the CB's properties.

Ships and Platforms do not use this mechanic directly. They are assumed to be 'at safe orbital distance' unless traveling to a Space Station, where they follow the rules of the station.

### Orbital Distance (player controlled)
Stations orbiting a CB have an Orbital Distance, which is the distance from the surface to the Station. This will influence the Orbital Period and the intensity of Gravity Well, Magnetic Field and Solar Thermals (when applicable) that interacts with the Station; the lower, the more intense the effects.

### Orbital Speed (player controlled)
This is how quickly the Station is moving around the orbit of the CB. It influences the rate at which Asteroids spawn.

### Orbital Period (derived)
This is how long it takes for the Station to revolve once around the CB, and is influenced by the Orbital Distance and Orbit Speed.

# Celestial Body Properties
### Magnetic Field
All Solar CBs -- Stars and all Solar Remnants -- have a destructively powerful Magnetic Field that influences everything at that Location. These require Magnetic Loopers to address.

### Gravity Well
All CBs larger than Moons have a Gravity Well -- the driving force behind Gate technology -- but only ones larger than small Stars or small Solar Remnants need addressing with Space Flatteners and Space Flattener Networks.

### Solar Thermals
All Stars and non-Black Hole Solar Remnants generate titanic amounts of heat. Stations can be set in a safe orbit such that they are not affected by the constant Solar Thermals. However, Solar Thermal energy represents a tremendous source of energy that, to harvest, involves sinking a Station into lower orbits. To survive and harvest this energy in Low Orbit, Surfaces need Thermal Channels.

This mechanic interacts directly with the Orbital Distance and Orbital Speed properties of a Station.

# Celestial Body Interactions
### Magnetic Loopers
Magnetic Loopers serve to protect a Space Farer from the destructive Magnetic Fields of CBs. Mangetic Loopers are large entities that are placed on surfaces, and they require Power to operate.

**Ambient Damage**: When a Space Farer is at a CB with a destructive Magnetic Field, it will attempt to rip the Farer apart (using Fulgora's lightning system in an unending storm). Magnetic Loopers protect a circular area around them. There must be an even number of Mangetic Loopers, or [something bad happens]. Unprotected areas are vulnerable to being obliterated, potentially destroying the Farer entirely.

**Starquakes**: All non-Black Hole Solar Remnants can undergo Starquakes; Neutron Star Starquakes are the most violent. These cause a sudden, unpredictable surge in the Magnetic Field. 

Each Magnetic Looper contributes to an overall Magnetic Resistance score for the Surface. If the Magnetic Resistance score is insufficient to counteract the surge, then the Magnetic Loopers begin taking damage, which can destroy them and cause a cascade failure.

### Space Flatteners
Space Flatteners serve to protect a Space Farer from the distortions of bent space around heavy CBs. Stars and Solar Remnants all require Space Flatteners for orbiting Farers to survive locally.

Space Flatteners can be placed on a Surface directly (one per surface), or sent to the CB to form a Network (one per CB). 

Space Flatteners require a large amount of Power to operate.

**Network**:
Networks serve to protect a Space Farers. The heavier the CB, the more Space Flatteners required to form a Network. 

To build one, you must send Space Flatteners via Space Ship or Platform (hauled using the Large Object Logistics) to the CB and release them; once enough have been brought to form a Network, a Space Station can be constructed there.

**Space Ships and Platforms**
If there is no Network, Ships and Platforms must have a Space Flattener built into the Surface itself to visit the CB or its Station; otherwise, they do not need one. Generally, hauling Space Flatteners to form a network at a CB must be done by a Ship or Platform with a Space Flattener built in.

If a Space Platform or Space Ship arrives at such a locatoin without a complete Space Flattener Network, and it does not have a Space Flattener built in, it cannot approach the CB.

**Space Stations**
Space Stations can't be built at CBs that require a Network before the Network is built. Once completed, construction of the Station can proceed as normal.

### Thermal Channels
When a Station is low enough in orbit around a hot CB, it begins absorbing Thermal energy. This means that all entities on its surface will begin growing warm. This progresses in stages: 
- Tolerable (entity is warm but no gameplay effects)
- Overheating (slowing more as temp rises)
- Stalled (does not function at all)
- Melting (starts to take damage, continues until destroyed)

A Thermal Channel is an entity that will absorb and transfer heat from nearby entities on the Surface to itself, and from itself to some sort of sink. To do this, the station must be supplied with cold, large asteroids from elsewhere in the system that, once they heat and melt, are fired either into the CB's gravity well (cheap), or towards a target at another Space Location (takes a lot of power, has a long flight time, but can be used either as a weapon or a heat source if 'caught' by a Space Station).

**Solar Flares**: Around Stars (not Solar Remnants), Solar Flares can happen randomly, and these will influence a random collection of orbiting Space Farers regardless of Orbital Distance. Thus, it's wise to have adequate Thermal Channels to combat these random events.

# Design Questions
- Is it possible to change 'gravity_pull' for a CB such that it increases the efficiency of ships flying to/from the CB as a Space Flattener Network grows? If so, there can be two thresholds to meet when building a Network: Minimal Network (just enough to protect a Space Platform and enable Space Farers to travel to/from the CB), and Complete Network (Minimizes the Gravity Pull for ships leaving the station).
- If there are an odd number of Magnetic Loopers, what happens? Does one fail? Do all fail? Is the Farer just temporarily vulnerable to Starquakes? This is an interesting design constraint, but it needs to be balanced.
- Should there be a structural kind of Thermal Channel that does not require a stream of cold Asteroids -- like a thermal 'space elevator' or something? Should there be a way to loop Asteroids back down once they cool in a perpetual cycle? What happens if you "Gate" a Hot Asteroid Projectile?
- How should Thermal Channels on mobile Space Farers work?