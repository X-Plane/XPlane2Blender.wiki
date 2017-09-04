#XPlane2Blender Version Spec

In short: ``major.minor.revision-(alpha|beta|rc)(# > 0)+data_model_number.YYYYMMDDHHMMSS
## Components

### Blender Version
Defined in ``__init__.py``, ``bl_info["version"]``
- A tuple of ints: (major,minor,revision)
- Example: (3,3,13), or (3,4,0)
- Information also in ``XPlane2BlenderVersion.xplane2blender_version`` (3.20.0 changed to 3.2.0)

Used to tell Blender the version of the addon, communicate to users the major differences in versions of the program.

Major - Only increments with major versions of Blender or the program itself
Minor - Only increments with when introducing large backwards compatibility issues
Revision - Smaller features and bug fixes

### Build Type
Defined in ``xplane_helpers.py``, XPlane2BlenderVersion.build_type
- A string of BUILD_TYPES: (alpha,beta,rc)
- In source code, build_type is set in xplane_config. When making a build, bl_info["warning"] will display what build type if not rc

alpha - For alpha cycle
beta - For beta cycle
rc - Stands for "release candidate", used for when we count a version of the software as a full public release
"" - Legacy build numbers that do not use this information
dev - Unstable development build

### Build Type Version
Defined in ``xplane_helpers``, XPlane2BlenderVersion.build_type_number

### Data Model Number
Increments every change of xplane_updater, xplane_props, or xplane_constants

### Build Number
YYYYMMDDHHMMSS