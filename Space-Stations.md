# Overview
Space Stations are one of the primary areas of production in space. They act as hubs for Planets, Space Platforms, and Space Ships. There are several types, outlined below.

Each Space Location can only have one Space Station.

# Space Station Properties
There are several properties that determine how Space Stations work. Some are inherent to their structure, like Gravity. Others are ones that the player controls, like the Orbital Distance and Oribital Speed. The last kind are derived values that come from all of the above.

Each CB will have characteristics that interact with orbiting entities. For example, only Stars and some Solar Remnants have Solar Thermals, whereas Planets, Moons, and Black Holes do not. See [Orbital Mechanics](https://github.com/Orion351/hidden-worlds/wiki/Orbital-Mechanics).

## Structural
### Inherent Gravity
For ~~design~~ gameplay simplicity, there are two categories of Inherent Gravity: Zero-G and Centrifugal Gravity.

## Player Controlled
### Orbital Distance
When a Station is orbiting a CB, it has an Orbital Distance, which is the distance from the surface to the Station. This will influence the Orbital Period and the intensity of Gravity Well, Magnetic Field and Solar Thermals (when applicable) that interacts with the Station; the lower, the more intense the effects.

### Orbital Speed
This is how quickly the Station is moving around the orbit of the CB. It influences the rate at which Asteroids spawn.

## Derived
### Orbital Period
This is how long it takes for the Station to revolve once around the CB, and is influenced by the Orbital Distance and Orbit Speed.

# Design Questions
- How should Thermal Channels operate? My instinct is to have two processes, a challenging early-game process, and an easier late-game process.