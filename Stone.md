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

Others -- [Foundations](https://github.com/Orion351/hidden-worlds/wiki/Foundations) -- influence machines placed atop in some way.

## Flooring Types
**Pure Stone**
- Raw Stone: Gravel and Cobbled Stone can both be used as 'flooring', conferring no speed benefit but also removing speed penalties for terrain.
- Cut Small Stones: Blocks (from cut Cobbled Stone) and Flagstones confer the smallest speed benefit possible.
- Cut Slabs: Slabs (from cut Flagstones) confer a slightly greater benefit than Flagstones.

**Processed Blocks**
- Cinderblocks, Fired Bricks, Flyash Blocks, etc.: "Cooked" from powdered/soft components. All convey a modest benefit to Flagstones.
- Poured Blocks: Made from pouring concrete. This variant confers no Foundation Properties, but will not return Rubble (or whatever) when picked up.

**Poured Flooring**
This uses the Foundation Pouring system. In short, you place down 'precursor' tiles -- Trench, Rebar Grid, etc. -- and then place some sort of Cement Pourer next to it to fill it gradually. These can have Foundation Properties, but return Rubble (or whatever) when picked up. See [Pouring Flooring](https://github.com/Orion351/hidden-worlds/wiki/Pouring-Flooring). 

# Structural Intermediates
These items may also be used as Flooring, but they are intended to be intermediates to crafting entities. Generally, this involves a shaped stone -- either cut, cooked or poured, in the shape of a Brick, Block or Slab -- that has been combined with some type of fixative like Mortar or Cement, and potentially reinforced with some sort of rebar.

# Processing
## Stone
Stones come in several Types and Shapes.
- Types: Calcite, Granite, Marble, Shale, etc.
- Unrefined Shapes: Large Boulder, Boulder, Flagstone, Cobble, Gravel, Sand, Powder
- Refined Shapes: Large Stone Wheel, Large Slab, Slab, Block

Flagstone, Gravel, Cobble, Large Slab, Slab and Blocks can be used for decorative Flooring.

Cutting Unrefined shapes yields Refined shapes as follows:
Large Boulder -> Large Stone Wheel
Boulder -> Large Slab
Flagstone -> Slab
Cobble -> Block

Crushing something makes it one size smaller, and removes any 'cut'-ness as follows:
Large Boundler or Large Stone Wheel -> Boulder
Boulder or Large Slab -> Flagstone
Flagstone or Slab -> Cobble
Cobble or Block -> Gravel

Stone Milling can only be done to Gravel or smaller as follows:
Gravel -> Sand
Sand -> Powder

Large Stone Wheels are used to craft Stone Millers.