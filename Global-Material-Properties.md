This table contains all global properties that refer to materials.
Global properties are onyl found in the header of an OBJ file.

| Name | Arguments | Description |
|------|-----------|-------------|
| TEXTURE | tex_file_name | texture to be used with this object |
| TEXTURE_LIT | tex_file_name | lighting overlay |
| TEXTURE_NORMAL | tex_file_name | specular + normal map |
| GLOBAL_no_blend | ratio |ratio is the alpha cutoff ratio, from 0.0 to 1.0. **Use instead of `ATTR_no_blend` if value is same for entire object.** |
| GLOBAL_shadow_blend | ratio | default state of the object to shadow blending |
| GLOBAL_specular | ratio | default specular level of the object to ratio, from 0 to 1. **Use instead of `ATTR_shiny_rat`.** |
| GLOBAL_tint | albeto_tint emissive_tint | variance in brightness for instanced objects. The ratios are from 0.0 (no darkening, the default) to 1.0 |
| GLOGAL_no_shadow | | marks an object as being entirely excluded from shadowing |
| GLOBAL_cockpit_lit | | changes `ATTR_cockpit` to use 3-d lighting, and it changes `ATTR_cockpit_region` to allow translucency |
| 