# Standard scenery objects.
All objects in this test case sub-section are standard scenery objects, e.g. instancing is not indicated.
## 3 compatible materials

3 Materials are specified:
- Non-draped, tex A, shiny rat 0.5, poly os off
- Non-draped, tex A, shiny rat 1.0, poly os off
- Non-draped, tex A, shiny rat 1.0, poly os on
Expected behavior: project exports, ATTR_shiny_rat and ATTR_poly_os used to change materials on the fly.

## 2 compatible materials + draping
3 Materials are used:
- Non-draped, tex A, shiny 0.5
- Non-draped, tex A, shiny 1.0
- Draped, tex B, shiny 0.7
Expected result: project exports, draped uses different texture than day time, ATTR_shiny_rat used for main section and SPECULAR used for draped.

## 2 incompatible materials

2 Materials are used:
- Non-draped tex A
- Non-draped tex B
Expected result: failure.  Textures A and B are not compatible within the same non-draped texture slot.

## 2 incompatible draped materials

3 materials are used:
 - Non-draped tex A
 - Draped tex A
 - Draped tex B
Expected result: failure.  Textures A and B can't both be used for draping

## 2 incompatible draped attributes

3 materials are used:
- Non-draped tex A, specular 1.0
- Draped tex B, specular 0.5
- Draped tex B, specular 0.7
Expected result: failure.  The draped texture can't have two different specularities.
