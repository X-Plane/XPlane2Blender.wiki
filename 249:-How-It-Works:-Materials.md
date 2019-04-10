The material model from 2.49 is very different from 2.7x's file.

# Relevant Files
- XPlaneExport8_util.py
    - line 182, definition of DEFMAT
    - line 349-408, class definition of Prim (the heart of the obj exporter)
    - line 574-618, OBJexport8.__init__'s definitions of a bunch of class attributes and state variables
    - line 1642-1984, XPlaneExport8_util.updateAttr - the thing that actually writes ATTRs

- XPlaneMat2Tex.py
- XPlanePanelRegions.py
- XPlaneUtils.py

