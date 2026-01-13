# Overview
The Area of Effect library is meant to facilitate designing logistical interactions that depend on spatial relations between entities. Since most of these effects hinge on Area-type spatial relations, the name of the library is Area of Effects.

The aim is to give Designers the ability to quickly and performantly query the entities of a surface to see if certain conditions have been met, and return tables that do or don't meet said critera, properties of the area, etc. What happens with those tables and entities are beyond the scope of this library.

Some of these will be obviated by endpoints in the API; in those cases, we should offer a wrapper, and let the Designer choose what to use.

The ethos here is to break up, as often as we can, the various elements of processing and let the Designer link them together. However, in some common-use cases, it may make sense to offer a streamlined optimization alternative. For example, if a Designer wants to get all entities on a patch of concrete, they'd first have to get_contiguous_floor_tiles on the region, and then iterate over them to complie a list of the entities. We should offer them a streamlined variant.

# Concepts
Many of the function can be told what data to return in the form of a table with properties. Set to true the properties you want to ask for and the function will return it.

**Blob**: A region of contiguous entities from a whitelist. There are two kinds of continuity: direct (4-way) and diagonal (8-way), governed by a flag.
**Border**: The tiles bordering a Blob.
**Geometry**: The geometric stats of the region, in table form. bounding_box_x, bounding_box_y, raw_area (the exact area the tiles occupy)
**Topology**: The topology of the region. This only applies when checking if a Border captures a Blob properly.
**Blob Limits**: Checking the span of a Blob is a potentially open-ended process. 

# Endpoints
The four functions -- find_tiles(), find_tiles_filtered(), find_entities(), and find_entities_filtered() -- need to have variants designed to deal with blobs and borders, and need to be able to return queries regarding Geometry.

# Design Questions
- Some metrics will be dependent on Storage data. Not sure how to integrate this in a way that isn't restrictive. My guess is that we'll need some sort of structure or format for modders to shape their data to when using these functions, but let's wait for needs to dictate these details.



# Design Questions
