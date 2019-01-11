# Relevant Files
## XPlane2Blender 2.49
- XPlaneMultiObj.py
- XPlaneExport8.py
- XPlaneExport8_util.py

## XPlane2Blender 2.78
- xplane_249_converter/__init__.py

# 2.49 Workflow Options

## X-Plane Object Bulk Export (.obj)

The exporter recurses (if an empty starts with 'GRP') down the tree looking for Empty objects that start with 'OBJ', 'VRT', 'END', 'BGN'. These are exported as individual files with the name from the Empty's 'rname' property.

Anything not under one of these special empties is ignored.

Layer 1, 2, and 3 are used for determining what gets put in ATTR_LODs.

## Map to 2.78
This is basically exactly Root Object Mode. We can use the special empties as where to set Root Objects.