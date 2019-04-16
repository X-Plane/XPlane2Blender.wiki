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

# Textures

## Getting TEXTURE with 2.49 workflow:

1. Make your Mesh
2. Make your UV unwrap
3. Do your made artistry, save a .png, .dds. (.bmp is only used in X-Plane 7)
4. Assign this texture to your mesh's UV

Although you can have multiple UVs per object (Mesh > Data > UV Texture > Click New), only the active will be used.
Some artists use this as part of a texture baking flow.

#### To Make Another UV:
- Make a mesh
- Unwrap it anyway you're going to
- Go into the UV/Image Editor, assign an image from disk
- You can make another by going to Buttons > Data > Editing (aka Data in 2.7x) > Mesh > UV Texture (But again, we only ever use the active one)

The exporter finds this texture on disk, but can also look for `_LIT` and `_NML` files (hard-coded case sensitive names, looked up with os.path.exists)
If encountered it turns on normal and lit stuff.

For instance, this set: {tex.png, tex_LIT.png, tex_NML.png}

## Getting TEXTURE_DRAPED with 2.49
1. Do the regular steps 1-4
2. Give the object a game property (any type, any value) call "ATTR_draped"
3. Select your draped face and change the texture to your draped texture (no name requirements)
4. Go to Buttons > Data > Editing and ensure "Tex" and "Tiles" are checked.
5. There is no `_LIT` texture lookup because draped texture can't be `_LIT`


```
XPlaneExport.py
def getTexture(...):
...
    if objType == "Mesh":
        mesh=object.getData(mesh=True)
        if isLight(...)
            # Custom light stuff
            ....
        elif mesh.faceUV: # Blender 2.49 api, a bool. "The mesh contains UV-mapped textured faces."
            #print '%s (%d)' % (object.getName(), len(mesh.faces))
            for face in mesh.faces:
                has_draped = (face.mode&Mesh.FaceModes.TILES) and has_prop(object,'ATTR_draped')
                
                if (face.mode&Mesh.FaceModes.TEX) and face.image and has_draped == want_draped:
                    # Draped stuff
                    ...
                else:
                    #face.image.filename is the file from the UV/Image editor's editor
                    #thisdir is the dir of the blend file
                    #texture by this point is None
                    #texlist = []
                    texture=checkdup(face.image.filename, thisdir, texture, texlist, multierr, object)
                    texlist at this point will have multiple textures and we do..... nothing with it!
                    
                
```

### Face Buttons we care about
## Materials
Materials are far less used in 2.49. They are only used (per object or, gulp, per face) for specific buttons and setting the Specularity slider. A material's texture is ignored (unlike 2.7x)


A list of buttons that concern us:

2.49 Location | 2.49 API Name            | 2.7x Location | Blender 2.7x API Name
--------------|--------------------------|---------------|-----------------------
Texture Face  | Mesh.FaceModes.DYNAMIC | Game Engine Material | .
Texture Face  | Mesh.FaceModes.INVISIBLE |Game Engine Material | .
Texture Face  | Mesh.FaceModes.LIGHT| Game Engine Material | .
Texture Face  | Mesh.FaceModes.SHADOW| Game Engine Material | .
Texture Face  | Mesh.FaceModes.TEX| Game Engine Material | .
Texture Face  | Mesh.FaceModes.TILES | Game Engine Material | .
Texture Face  | Mesh.FaceModes.TWOSIDE| Game Engine Material | .

*Texture Face = Select Mesh > Edit Mode > Select Face > Editing (aka Data) > Texture Face
# 2.7x conversion plan
Then in 2.7x we'll

- Take each object, and separate the odd faces out in terms of non-uniform buttons, into as few Meshes as possible
- For each mesh, make sure the material has the relevant buttons copied over to the new properties
- That the texture assigned to the face's UV, and put it in the Material's Texture Slot.

Also, if they have a _LIT and _NML texture on disk where it is supposed to be, make texture slots for those too

