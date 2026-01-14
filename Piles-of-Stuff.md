# Overview
Piles of stuff is meant to facilitate logistics in the Primitive stage of the game. Essentially, you put a bunch of items (of the same type) in an designated Pile area, which expands automatically.

The early game doesn't really have belts or inserters. Though it will have chests, those are for things with hands like Players and Inserters. To fill the storage role, then, there are Piles, and withdrawing from those piles is done with the help of a Scooper -- a bunch of buckets on a belt that automatically scoops up items and places them on the ground in front of itself, another main trope of the Primitive Phase.

The Pile must be homogenous, and it cannot be just any item. Not all items can be put in a Pile; generally, only raw Resources and Intermediates, not finished products. Any invalid item that tries to insert into a Pile is dropped on the side of the Pile.

# Design Questions
- How should piles expand?
  a Always be a square or Rectangle, and when it's capacity is reached, expand predictably (south/west first, north/east second)
  b Just expand a one-tile tendril out in some direction, favoring becoming a square but ultimately being able to sneak around all over the place chaotically?
- What should prevent expansion beyond placed entities? Items on ground? Biters/Players?
- How should the number of slots grow? I presume 'pyramid voxel' rules, but it could be something simpler.