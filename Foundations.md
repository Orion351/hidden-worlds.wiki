# Overview
Note: The "Foundation" item from Space Age will be removed, though something equivalent will fill that role.

Foundations are a special type of Flooring that influence structures built atop them in the following ways:
- Allows placement of specific machines (often used for Planet Design Challenges; uses Foundation Properties)
- Forms a specific type of room ([Cleanroom](https://github.com/Orion351/hidden-worlds/wiki/Cleanrooms), [Spaceship Section](https://github.com/Orion351/hidden-worlds/wiki/Habitable-Area-(Space)), etc.)
- Forms a specific type of area ([Earthquake](https://github.com/Orion351/hidden-worlds/wiki/Earthquakes)-Proof Island, "bonus" area, Negate Surface Restrictions, etc.)
- Build on normally unbuildable terrain (Water, Oil Ocean, etc., like vanila Foundations)

A type of Flooring is considered a Foundation when it can be used for any purpose above.

Many of these interactions are governed by scripts, using the Area Effect library, which still needs to do some existing.

## Foundation Properties
All Foundations have a specific combination of Properties.

Property List: **Basic** | **Earthquake Resistant** | **Heavy Load Bearing** | **Water Resistant** | **Corrosion Resistant** | **Blast Resistant**

The Basic property is not ubiquitous. Not all have the Basic property; e.g. Cleanroom Floor has the property (wait for it) Cleanroom-Floor, but it doesn't have the Basic property.

For Placement, Bonus Activation, and other effects, there may be property matching requirements. That is, the Properties of the Foundation must satisfy the Property Requirements of the machine for things to work.

## Foundation Roles
### Machine Placement
Most general crafting machines do not require Foundations to be placed. Those that do can only be placed on Foundations that satisfy all of their Property Placement Requirements.

### Rooms
One of the design pressures of Hidden Worlds is to create specialized Rooms. Rooms have specific Flooring, Walls, and Gates -- and often have specialized support structures like pipes, heat pipes, crafting machines, or entities with custom GUIs. These facilitate enacting the 'rules' of the Room -- area limitations, power needs, etc.
- Cleanroom
- Spaceship Section

### Foundation Areas
Another design pressure of Hidden Worlds is to create specialized patches called Foundation Areas. They are composed of a specific type of Foundation.

Often, Foundation Areas have size restrictions. That is, the Foundation 'patch' must be greater/less than some minimum/maximum area/dimension. If a Foundation Bonus is involved, these restrictions manifest as some sort of gradual diminishing of benefit until it reaches zero.

They provide the following functions:
- **Foundation Bonus**: Confers some module-style bonus (though I'd love to do more) to the machines built on it. There may be Foundation Property matching requirements.
- **Environmental Interaction**: Many Planetary Challenges are executed via scripting, and will interact with Foundation Areas in certain ways. For example, Earthquakes will not damage buildings on Earthquake-Proof Foundations.
- **Surface Property Negation**: Some Surface Properties will make it impossible to place down certain entities or to set certain craftin recipes. In specific cases, some Foundation Areas can negate these restrictions (this will take a lot of work, often including duplication, under the hood).

Most general crafting machines don't benefit from Foundation Area bonuses. Those that do have Property Requirements, and when they're met by the Foundation, some sort of Bonus is conferred. The Bonuses are, generally, module-type buffs (though I'd love to do more)

### Build on normally unbuildable terrain
Exactly what it says on the tin.

# Laying Foundation
Most Foundation is put down / picked up like any other tile. However, some must be Poured. See Pouring Flooring.