## 1. Automated (regression) tests

- Find out what's the best way in blender to do automated testing
- Programatically and manually create testing environments (blend files)
- Test outputed OBJ-files against fixtures
- Write functional unit tests (only where test driven development is needed)

Related issues: [#120](../issues/120)

Once this is done, we are save to continue on rewrites/refactures.

## 2. Rewrite of animation system

- Determine what kind of transformation is really nessecary and at wich state of the export process to get from Blenders coordinate system to X-Planes
- Move animation export into the XPlane-Objects as proposed here: [[Proposed-redesign-of-animation-export]]    
  Basically create an XPlaneBone which is representing  it's own structure/hierarchy for animations. Creates a XPlaneBone hierarchy during Export. XPlaneBones know which XPlane object they belong to.
- Once the system is rewritten we have to test regression files made with the old version to see if the results are the same or if we need to provide (automatic) upgrade paths

Related issues: [#127](../issues/127), [#126](../issues/126), [#108](../issues/108), [#72](../issues/72), [#69](../issues/69)

## 3. Build 2.49 to 2.70 Migration Script

Prepare 4. by creating a noop Boolean Object-Property which tells if an object is the root of an OBJ-File

(Details to be added)

## 4. Split to OBJ-Files using Object hierarchies

This will support another workflow where one OBJ-File is created for all objects that are parented under a root (Empty) Object.

This workflow is especially interesting for scenery asset development, while the layer workflow fits more to airplane development.

Find a way to support both workflows:

- For the new workflow the XPlane-Layer Object could be attached to the root Objects, instead of the Blender-Layers
- At the beginning of a project one should decide upon the type of workflow to use. This will be stored as a "global" property on the scene.
- This way workflows could be switched on a per-scene basis which could have it's own benefits.
- For the hierarchy workflow support LODs using layers

(Ben to document texture validation and material validation.)

Related issues: none yet

## 5. Optimize OBJ output

- Minimize state changes
- Be intelligent about X-Planes default states and do not write them again
- More user controll about what kind of states will be written (especially for materials and only in a global context)

Related issues: [#125](../issues/125), [#124](../issues/124)

## 6. Add nice to have features

- Copying of X-Plane related object properties from one object to another (especially manipulator properties) [#82](../issues/82)
- Material helpers: add tools/presets to easily create materials that reflect in-game graphics as close as 
possible
- Support array datarefs [#68](../issues/68)
- Tool for combining normal maps with grayscale specmaps [#51](../issues/51)
- ...