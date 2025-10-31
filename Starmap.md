# Overview
The Starmap is our in-game system to navigate all Space Locations in the Galaxy.

There are different scales, and the map behaves slightly differently at each scale. Generally, there are Features (clickable things that zoom down to the next level) and Subfeatures (visibly associated with a Feature, but not clickable). Lists here are not exhaustive.

Subfeatures can be 'highlighted' (up to a practical maximum) so that they show up in the view above.

## Galactic View
**Features**: Star systems, Rogue Planets, Stars, Stellar Remnants, Nebulae, Asteroid Clusters, Deep Space Stations, Galactic Core
**Subfeatures**: Major Planets

## System View
### Locations with a Gravitational Center (star, black hole, etc.)
**Features**: Star / Remnant, Orbiting Planets, Asteroid Belts, Ort Cloud, Deep Solar Stations
**Subfeatures**: Major Moons, Major Space Stations

### Locations without a Gravitational Center (nebula, asteroid cluster, etc.)
**Features**: Any Space Locations of note -- pocket of high-density harvestable gas or asteroids, etc.
**Subfeatures**: Major Space Stations orbiting planets

## Planet View
**Features**: Moons, Space Stations orbiting the Planet, Terrestrial Map
**Subfeatures**: Major Space Stations orbiting Moons

## Moon View
**Features**: Space Stations orbiting the Moon, Terrestrial Map

## Terrestrial Map
**Features**: Terrestrial Surfaces, Space Stations orbiting the Planet

# Design Considerations
- Should the Planet View and Terrestrial Map be combined? It would save clicking, but could pose UI layout issues.
- How should logistical connections be shown (Space Platform path / movement, etc.), if at all?

