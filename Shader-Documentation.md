## Shader Docs

### SSTU/Masked
This shader is intended to support user-controlled coloring of parts.  It uses specially authored diffuse and specular textures that function as grayscale detail masks in user-controlled areas, and as standard diff/spec textures in non-user controlled areas.  The _MaskTex determines which portions of the texture can be adjusted by the user, with each RGB channel from the _MaskTex denoting a specific 'recoloring channel'; for example if the 'R' channel in the _MaskTex = 1, then all color input for that fragment will come from _UserColor1.
#### Texture Slots
* **_MainTex** - RGB - Diffuse Detail Mask
  * RGB = Base of 128,128,128 with MINOR highlights and shadows added to it
* **_MaskTex** - RGB - Mask texture
  * RGB = R = user color1, G = user color2, B = user color3; only one channel should be active at any one time
* **_SpecMap** - RGB - Specular Reflection Color
  * RGB = Base of 128,128,128 with MINOR highlights and shadows added to it
* **_BumpMap** - NRM - Normal Map
* **_AoMap** - RGB - Grayscale AO map, reads actual color from R channel

#### Properties (float/color)
* **_MaskColor1** - User specified color that will be used for areas masked by the R channel in _MaskTex
* **_MaskColor2** - User specified color that will be used for areas masked by the G channel in _MaskTex
* **_MaskColor3** - User specified color that will be used for areas masked by the B channel in _MaskTex
* **_Shininess** - Specular adjustment
* **_Opacity** - Used in stock part-highlighting and stock thermal emissive (do not adjust manually) -- adjusts the opacity of both the main mesh and emissive highlighting
* **_RimFalloff** - Used in stock part-highlighting and stock thermal emissive (do not adjust manually)
* **_RimColor** - Used in stock part-highlighting and stock thermal emissive (do not adjust manually)
* **_TemperatureColor** - Used in stock part-highlighting and stock thermal emissive (do not adjust manually)
* **_BurnColor** - Used in stock part-highlighting and stock thermal emissive (do not adjust manually)

----

### SSTU/SolarShader
#### Texture Slots
#### Properties (float/color)

----

### SSTU/PBR/Masked
This shader is intended to support user-controlled coloring of parts.  It uses specially authored diffuse and specular textures that function as grayscale detail masks in user-controlled areas, and as standard diff/spec textures in non-user controlled areas.  The _MaskTex determines which portions of the texture can be adjusted by the user, with each RGB channel from the _MaskTex denoting a specific 'recoloring channel'; for example if the 'R' channel in the _MaskTex = 1, then all color input for that fragment will come from _UserColor1.
#### Texture Slots
* **_MainTex** - RGB - Diffuse Detail Mask
  * RGB = Base of 128,128,128 with MINOR highlights and shadows added to it
* **_MaskTex** - RGB - Mask texture
  * RGB = R = user color1, G = user color2, B = user color3; only one channel should be active at any one time
* **_SpecMap** - RGBA - Specular Metallic Map
  * RGB = Grayscale, Specular detail - Base of 128,128,128 with MINOR highlights and shadows added to it
  * A = Grayscale, Metallic detail - Base of 128,128,128 with MINOR highlights and shadows added to it
* **_BumpMap** - NRM - Normal Map
* **_AoMap** - RGB - Grayscale AO map, reads actual color from R channel

#### Properties (float/color)
* **_MaskColor1** - User specified color that will be used for areas masked by the R channel in _MaskTex
* **_MaskColor2** - User specified color that will be used for areas masked by the G channel in _MaskTex
* **_MaskColor3** - User specified color that will be used for areas masked by the B channel in _MaskTex
* **_MetalColor** - User specified metallic values for the R,G,B masks (_MetalColor R = metal value for areas masked by R in _MaskTex)
* **_Shininess** - Specular adjustment
* **_Opacity** - Used in stock part-highlighting and stock thermal emissive (do not adjust manually) -- adjusts the opacity of both the main mesh and emissive highlighting
* **_RimFalloff** - Used in stock part-highlighting and stock thermal emissive (do not adjust manually)
* **_RimColor** - Used in stock part-highlighting and stock thermal emissive (do not adjust manually)
* **_TemperatureColor** - Used in stock part-highlighting and stock thermal emissive (do not adjust manually)
* **_BurnColor** - Used in stock part-highlighting and stock thermal emissive (do not adjust manually)

----

### SSTU/PBR/Metallic
#### Texture Slots
* **_MainTex** - RGB - Diffuse/Albedo/Base color texture
  * RGB = 
* **_MetallicGlossMap** - RGBA - Metallic Gloss Map
  * RGB = Grayscale Metallic mask.  Reads from the R channel
  * A = Grayscale smoothness/gloss map.
* **_BumpMap** - NRM - Normal Map
* **_AoMap** - RGB - Grayscale AO map, reads actual color from R channel
* **_Emissive** - RGB - Emission Color

#### Properties (float/color)
* **_Color** - Tint applied to the color sampled from _MainTex texture
* **_EmissiveColor** - Tint applied to the color sampled from _Emissive texture
* **_Opacity** - Used in stock part-highlighting and stock thermal emissive (do not adjust manually) -- adjusts the opacity of both the main mesh and emissive highlighting
* **_RimFalloff** - Used in stock part-highlighting and stock thermal emissive (do not adjust manually)
* **_RimColor** - Used in stock part-highlighting and stock thermal emissive (do not adjust manually)
* **_TemperatureColor** - Used in stock part-highlighting and stock thermal emissive (do not adjust manually)
* **_BurnColor** - Used in stock part-highlighting and stock thermal emissive (do not adjust manually)

----

### SSTU/PBR/StockDiffuseBumped
#### Texture Slots
#### Properties (float/color)