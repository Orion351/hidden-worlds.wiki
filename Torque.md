# Overview
Torque is (under the hood: a fluid) that's made and consumed by dedicated entities.

# Gameplay
Torque should encourage a different design paradigm from the typical Factorio experience.

There are three main types of entities:
- Torque sources are specific entities like Water Wheels or Windmills
- Torque 'pipes' (assemblers with fixed recipes under the hood) are Axles, and have deliberately placed connection points for exchanging Torque.
- Torque consumers 'burn' it as a fuel.

Other systems scaffold these design paradigms. (will be outlined soon)

# Stages
- In the early game, Torque is produced/consumed by wood/stone/rope "primitive" machines.
- Later game, huge amounts of Torque are used

# Under the Hood
Entities that echange Torque have Fluid Boxes that limit connecting to non-torque entities. Because Torque is a fluid, it could otherwise end up in inappropriate places, like Fluid Trains (I don't care if someone cheats in a fluid pipe that does this).