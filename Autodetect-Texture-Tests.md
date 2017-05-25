# Autodetect specification
0. The auto-detection is able to successfully find textures in the Blender material data and copy those paths correctly. Textures should always get mapped when possible, a texture that could not be auto detected should have None as its value coming out of the auto detecting method.

1. Auto-detect textures is ON, the textures in the materials do match, and the export succeeds with the right textures in the fixture. (This is the "working auto-detect" case.)

2. Auto-detect textures is ON, the textures in the materials do NOT match each other, and export FAILS due to validation failing (mismatched albedo texture). (This is the "failing auto-detect case", here the test case needs to confirm that we got a validation ERROR.)

3. Auto-detect textures is OFF, the textures in the materials do NOT match each other OR what's in the maually-typed-in slot in the layer. The first export needs to succeed and the fixture for the OBJ needs to match the manually typed in textures, NOT the blender materials. (This is the "working auto-detect off" case).

4. Auto-detect textures is OFF, the textures in the materials do NOT match each other OR what's in the maually-typed-in slot in the layer. Also something ELSE is mismatched in the materials. Export fails. The test case has to confirm that verification FAILED. (This is the "failing auto-detect off" case and is needed to prove that we didn't pass test case 2 by killing ALL validation.) You can produce this 4th error case by setting the layers export mode to "instanced" and using different specular levels on the two cubes.

## autodetect_textures_1
Tests
0. Successfully discovers (color, night, normal) for TEXTURE, TEXTURE_LIT, and TEXTURE_NORMAL, respectively
1. Autodetect is ON, textures in materials of Cube and Cube.001 do match. Export succeeds with the correct textures.