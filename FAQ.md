## In my X-Plane layer I've pointed to the right texture, but the exported object contains a wrong texture path like "/././././...texture.png".

Be sure to uncheck "Relative" when choosing the texture file. XPlane2Blender is currently only capable to resolve **absolute** file paths.

## I have a mesh that is transparent (glass). To correctly display it, it must be drawn at last. That means it needs to be written last in the OBJ file.

You can override the _weight_ of each object, material or bone. The _heavier_ it is, the farer to the end of the OBJ-file it drops. Glass objects however should be within theire own OBJ-file and marked as "glass" in Plane-Maker.

## How do I add cockpit regions?

Simply said, don't do that. It is deprecated.