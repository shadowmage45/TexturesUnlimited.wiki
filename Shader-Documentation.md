## Shader Docs

### SSTU/Masked
This shader is intended to support user-controlled coloring of parts.  It uses specially authored diffuse and specular textures that function as grayscale detail masks in user-controlled areas, and as standard diff/spec textures in non-user controlled areas.  The _MaskTex determines which portions of the texture can be adjusted by the user, with each RGB channel from the _MaskTex denoting a specific 'recoloring channel'; for example if the 'R' channel in the _MaskTex = 1, then all color input for that fragment will come from _UserColor1.
#### Texture Slots
* _MainTex - Diffuse Detail Mask
  * RGB = Base of 128,128,128 with MINOR highlights and shadows added to it
* _MaskTex - RGB Mask texture
  * RGB = R = user color1, G = user color2, B = user color3; only one channel should be active at any one time
* _SpecMap - RGB Specular Reflection Color
  * RGB = Base of 128,128,128 with MINOR highlights and shadows added to it
* _BumpMap - Normal Map
* _AoMap - Grayscale AO map, reads actual color from R channel
#### Properties (float/color)
* _UserColor1
* _UserColor2
* _UserColor3
* _Shininess

### SSTU/SolarShader
#### Texture Slots
#### Properties (float/color)

### SSTU/PBR/Metallic
#### Texture Slots
#### Properties (float/color)

### SSTU/PBR/StockDiffuseBumped
#### Texture Slots
#### Properties (float/color)