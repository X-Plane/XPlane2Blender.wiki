# XPlane2Blender Version Spec

In short:
- Legacy (pre-3.4.0-beta.5):``major.minor.revision``, and possibly having "-beta.#" after it
- Modern:``major.minor.revision-((""|dev).0|(alpha|beta|rc).[0-9])+data_model_number.YYYYMMDDHHMMSS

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
"dev" | Unstable pre-alpha development build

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
- A string representing if there is a build number or not. If there is a build number, it represents the YYYYMMDDHHMMSS from the unix epoch in UTC time zone when the build was created.
- If there is no build number, .__build_number development copy of XPlane2Blender copy without a build number (a development build) will get "NONE"
- Build numbers are created every time the build script is run

## Data Definitions

Keep track of, can tell  have to change between branches and remember to change version
Don't keep track of, can't use information

Component|Data Definition|Git Tracked?|On Merge
|---|---|---|---|
Blender Version|``bl_info["version"]`` in ``__init__.py``|Yes|Take what makes sense
Build Type|``CURRENT_BUILD_TYPE`` in ``xplane_config.py|Build type should be kept from its parent branch during a testing cycle|Take what makes sense
Build Type Version|``CURRENT_BUILD_TYPE_VERSION`` in ``xplane_config.py|Yes, always|Take what makes sense
Data Model Version|``CURRENT_DATA_MODEL_VERSION`` in ``xplane_config.py``|Yes, always|If changing key files, take whichever is higher and increment
Build Number|Either "NONE", as defined in ``XPlane2BlenderVersion``, or hardcoded from build script|Never

For parsing, comparing, and querying information about the XPlane2Blender Version, code should use the **read-only** ``XPlane2BlenderVersion`` class.

It contains a clean, corrected, copy of the versioning data in one place. The current version of the program can be found in ``xplane_config.XPLANE2BLENDER_VER``.

## Human readable formats

The version will be exposed to the user in the following ways
- In the addons menu, when in a non-release candidate build a warning will be displayed using ``bl_info["warning"]``
- In the scene settings, before the XPlaneLayers section or (in root mode) Advanced Settings, with degrees of warning as needed
- In the footer of every OBJ file
- In the file name of build .zips, **with .'s replaced with _'s** and starting with **io_xplane2blender_**.

As per semantic versioning, here is a rough regex (without capturing groups) to capture what our version number

## Binary Data
In .blend files, the current version will be saved in ``bpy.props.scene.xplane.xplane2blender_version`` as a PropertyGroup. In addition, a history of every history will be stored in ``bpy.props.scene.xplane.xplane2blender_version_history`` as a CollectionProperty.

bpy.props.scene['xplane2blender_version'] will be deprecated, it's contents will be copied to the new format and erased to avoid confusion.