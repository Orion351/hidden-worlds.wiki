# Overview
Note: The "Foundation" item from Space Age will be removed, though something equivalent will fill that role.

Foundations are a special type of Flooring that influence structures built atop them in the following ways:
- Allows placement of specific machines (often used for Planet Design Challenges; uses Foundation Properties)
- Grants a bonus to specific machines (often used for Design Opportunities)
- Forms a specific type of room (Cleanroom, Spaceship Section, etc.)
- Forms a specific type of area (Earthquake-Proof Island, tc.) 
- Negate Surface Restrictions
- Build on Water, Oil Ocean, etc. (like vanila Foundations)

A type of Flooring is considered a Foundation when it can be used for any purpose above.

Many of these interactions are governed by scripts, using the Area Effect library, which still needs to do some existing.

## Foundation Properties
**Properties**
All Foundations have a specific combination of Properties.

Property List: **Basic** | **Earthquake Resistant** | **Heavy Load Bearing** | **Water Resistant** | **Corrosion Resistant** | **Blast Resistant**

The Basic property is not ubiquitous. Not all have the Basic property; e.g. Cleanroom Floor has the property (wait for it) Cleanroom-Floor, but it doesn't have the Basic property.

## Foundation Roles
### **Machine Placement**
Most general crafting machines do not require Foundations to be placed. Those that do can only be placed on Foundations that satisfy all of their Property Placement Requirements. 

### **Machine Bonus**
Most general crafting machines don't benefit from Foundation Bonuses. Those that do have Property Bonus Requirements, and when they're met by the Foundation, some sort of Bonus is conferred. The Bonuses are, generally, module-type buffs (though I'd love to do more)

Often, there are size restrictions imposed by Foundation Bonuses. That is, the Foundation 'patch' must be greater/less than some minimum/maximum area/dimension. These restrictions usually manifest as some sort of gradual diminishing of benefit until it reaches zero.

### **Rooms**
One of the design pressures of Hidden Worlds is to create specialized Rooms. Rooms have specific Flooring, Walls, and Gates -- and often have specialized support structures like pipes, heat pipes, crafting machines, or entities with custom GUIs. These facilitate enacting the 'rules' of the Room -- area limitations, power needs, etc.
- Cleanroom
- Spaceship Section