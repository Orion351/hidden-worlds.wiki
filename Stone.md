# Overview
Stone serves several roles: (By)product of mining and ore refinement, materials for Flooring (in particular, Foundations) and Structural Intermediates, source of glass, decorative materials, and as a reagent for chemical processes.

# Mining and/or Ore Refinement Byproduct
Minerals and Stones are distinct in Hidden Worlds, despite the words normally being somewhat interchangable in geology. In gamplay terms, a Mineral is the primary product of Mining a Patch, and will be processed into usable materials like Ores, Stones, and in some cases, chemical substances. Stones are one of the things that can be gotten from these processes. Further, when certian types of patches are mined, it will yield Stone directly.

Generally, mining and processing products must be sorted. The preference here is to use this mechanic as a vehicle to add complexity where appropriate, not slow down the whole experience.

The Stone made from this will always have a decorative use ([Walls and Floors](https://github.com/Orion351/hidden-worlds/wiki/Walls-and-Floors-(Decorative)), etc.) and a process to Void it in some way.

As often as possible, a Stone should have at least one use in production, like glass, concrete, or chemical reagents. If this is the case, there should be a way to obtain the stone in which it is a primary product, not a byproduct.

There can be a minimal amount of Stone types that have no production use; these are intended to add byproduct complexity, and must be used sparingly.

# Flooring and Foundation
Hidden Worlds adds several types of Flooring. Some benefit to the Engineer in some way:
- Movement Speed / lack of terrain movement penalty
- Crafting Unlock or Bonus (used for progression)

[Foundations](https://github.com/Orion351/hidden-worlds/wiki/Foundations) -- Flooring with Flooring Properties -- influence machines placed atop in some way.

## Flooring Types
### Pure Stone
- **Raw Stone**: Sand, Gravel and Cobbled Stone can be used, conferring no speed benefit but also removing speed penalties for terrain.
- **Basic Stone**: Blocks (from cut Cobbled Stone) and Flagstones confer the smallest speed benefit possible.
- **Good Stone**: Slabs and Large Slabs confer a slightly greater benefit than Flagstones.

### Processed Blocks
- **Cinderblocks, Fired Bricks, Flyash Blocks, etc.**: "Cooked" from powdered/soft components. All convey the same benefit as Good Stone. They may have Foundation Proeprties.
- **Poured Blocks**: Made from pouring concrete. This doesn't have all the Foundation Properties of their poured counterparts, but will not return Rubble (or whatever) when picked up. Conveys the same benefit as Good Stone.

### Poured Flooring
This uses the [Pouring Flooring](https://github.com/Orion351/hidden-worlds/wiki/Pouring-Flooring) system. In short, you place down 'precursor' tiles -- Trench, Rebar Grid, etc. -- and then place/supply a Concrete Mixer next to it to fill it gradually. Poured Foundation can have Foundation Properties that the Block versions above lack, but return Rubble (or whatever) when picked up.

# Structural Intermediates
These items may also be used as Flooring, but they are intended to be intermediates to crafting entities. Generally, this involves a shaped stone -- either cut, cooked or poured, in the shape of a Brick, Block or Slab -- that has been combined with some type of fixative like Mortar or Cement, and potentially reinforced with some sort of rebar.

## Structural Properties
These are distinct from Foundation Properties, and are meant to satisfy the needs of entity recipes. These behave analogously to Metal Properties.

List of properties will come soon.

# Processing
## Stone
Stones come in several Types and Shapes.
- **Types**: Calcite, Granite, Marble, Shale, Feldspar, Quartzite, Dolomite, Limestone, Basalt, Gneiss, Gabbro, Onyx, Obsidian, Pumice, Peridotite, Sovite, Chalk, Chert, Flint, Jaspar
- **Unrefined Shapes**: Large Boulder, Boulder, Flagstone, Cobble, Gravel, Sand, Powder
- **Refined Shapes**: Large Stone Wheel, Large Slab, Slab, Block

Flagstone, Gravel, Cobble, Large Slab, Slab and Blocks can be used for decorative Flooring.

### Cutting Stone
Cutting Unrefined shapes yields Refined shapes as follows:
- Large Boulder -> Large Stone Wheel
- Boulder -> Large Slab
- Flagstone -> Slab
- Cobble -> Block

### Crushing Stone
Crushing something makes it one size smaller, and removes any 'cut'-ness as follows:
- Large Boundler or Large Stone Wheel -> Boulder
- Boulder or Large Slab -> Flagstone
- Flagstone or Slab -> Cobble
- Cobble or Block -> Gravel

### Stone Milling
Stone Milling can only be done to Gravel or smaller as follows:
- Gravel -> Sand
- Sand -> Powder

Large Stone Wheels are used to craft Stone Millers.

There's no way to 'build back up' -- as in, you can't make Sand into Gravel or whatever.

## Cooked Bricks and Blocks
Mix the ingredients to form a precursor intermediate (Firebrick Clay Lump, Flyash Powder, etc.), and shove in some sort of Furnace to cook into a Brick or Block.

Thematically and in gameplay terms, Bricks and Blocks are equivalent, and the two terms are used only due to linguistic norms.

These typically are made for Structural Properties.

## Cement
Cement is the glue that binds bricks and blocks. There are several recipes for Cements with different Structural Properties.

## Concrete
Concrete is a combination of Aggregate, Binder and Water. There are several recipes for Concretes with different Structural Properties. Concrete can be made into blocks and placed or poured directly; the later conveys potentially more Foundation Properties.

Conceptually, Aggregate are bigger-than-sand stones that are locked in place by the Binder. When the water evaporates from the Binder, the Concrete hardens.