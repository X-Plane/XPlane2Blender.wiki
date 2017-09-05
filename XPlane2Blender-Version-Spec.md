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
- A string of BUILD_TYPES (see table below)
- In source code, build_type is set in xplane_config. When making a build, ``bl_info["warning"]`` will display what build type if not rc

Type|Description
|---|---|
"alpha" | For alpha cycle
"beta" | For beta cycle
"rc" | Stands for "release candidate", used for when we count a version of the software as a full public release
"" | Legacy build numbers that do not use this information
"dev" | Unstable development build

Another indicator of how safe it is to use this version on production planes, rc and (some) legacy build numbers being really the only safe versions to use. Anything else gets an entry in ``bl_info["warning"]`` and in the UI.

Legacy build refers to anything less than 3.4.0-beta.5.

### Build Type Version
Defined in ``xplane_helpers``, XPlane2BlenderVersion.build_type_number
- An int representing which iteration in the development cycle of the chosen build type
- In source code, it is given a value in ``xplane_config.py``
- Always increments "alpha", "beta", and "rc"'s build type version always increment with every new release and is >= 1. "" and "dev" always have a build type of number of 0.

### Data Model Version
Defined in ``xplane_config``, as CURRENT_DATA_MODEL_NUMBER
- An int representing which version of the data model XPlane2Blender is at
- Must be incremented with every change of xplane_constants, xplane_props, or xplane_updater. Always > 1, except for legacy builds.
- When merging, always take the greater of the CURRENT_DATA_MODEL_NUMBER

### Build Number
Defined in ``xplane_helpers``, XPlane2BlenderVersion.__build_number
- A string representing if there is a build number or not. If there is a build number, it represents the YYYYMMDDHHMMSS from the unix epoch in UTC time zone when the build was created.
- If there is no build number, .__build_number development copy of XPlane2Blender copy without a build number (a development build) will get "NONE"