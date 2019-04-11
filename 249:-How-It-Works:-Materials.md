The material model from 2.49 is very different from 2.7x's file.

# Relevant Files
- XPlaneExport.py
    - line 269-475, definition of getTextures and checkdup
- XPlaneExport8_util.py
    - line 182, definition of DEFMAT
    - line 349-408, class definition of Prim (the heart of the obj exporter)
    - line 574-618, OBJexport8.__init__'s definitions of a bunch of class attributes and state variables
    - line 1190-1501, sortMesh (collection of data)
        - line 1223-1248, finding material props
        - lines 1262, 1276, important looking lines
        - line 1293-1348, finding face props
        - line 1391-1514, more of the same as 1293-1348?
    - line 1642-1984, XPlaneExport8_util.updateAttr - the thing that actually writes ATTRs
- XPlaneMat2Tex.py, only a helper script. Doesn't help much, except with intentions?
- XPlanePanelRegions.py, dialog box to interact with PanelRegionHandler in XPlaneUtils.py
- XPlaneUtils.py
    - line 718, def tex_exists (but we might not need this)