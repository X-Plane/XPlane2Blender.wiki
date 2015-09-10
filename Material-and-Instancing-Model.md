# Material Model

Most X-Plane properties that should be adde to Blender materials are already present.  Things that need to be added:
- Draped materials.  This sets up draped geometry, which is sort of like polygon offset but cut to the ground.  Draped materials also can use their own texture and essentially get their own complete material and shader state.  

Note that a number of properties are --not-- available for a draped material: polygon offset, manipulators, panel texture, camera collision, hard surfaces, etc.

- Blend mode in X-Plane 10 has 3 states: blended, alpha tested with a cutoff, and shadow tested (with a cutoff).  This last mode is alpha blended for drawing but alpha tested for shadow production and can be used to get correct shadow behavior with translucent "dirty" windows.

To be deprecated but kept for compatibility:
- Override specularity - I would like to have material properties live in only one place.

Finally, we need a clear mapping between properties supported in Blender and X-Plane:
- Specularity
- Bump height (draped only)
- Textures (albedo, emissive, normal + specular combined map)
- RGB tinting (emissive and diffuse) - ... can we deprecate these?

# Export Context

The export context is also mostly complete already.  To be added:
- Instancing mode.  When checked:
-- Use of non-instance-friendly attributes and animation is an export fail. 
-- All supported attributes use global variant.
- When instancing is not checked, we never use global attributes when ATTR_ variant is possible.
Instancing mode provides one-stop shopping for all instancing features - authors simply have to know whether they intend to use an object more than once.
- Add layer group for both object and draped material.  Layer group consists of a group name and an offset.
- Add LOD max distance for draped layer.

To deprecate:
- Deprecate specific setup of global specularity and blending - these should be set by using instancing mode.

Auto-detect of textures from common material: the export context should be able to use the materials the user used - it is an export failure to try to export if too many textures are used.

