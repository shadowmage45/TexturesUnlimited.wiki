# Shader Documentation

## Shader Summary
The shaders included in TexturesUnlimited are:
* TU/Metallic - PBR - Metallic Workflow
* TU/Specular - PBR - Specular Workflow
* TU/Legacy - BlinnPhong - Colored Specular
* TU/Transparent/Metallic - transparent version of above - depth test on, z-write off, standard blending (additive?)
* TU/Transparent/Specular - transparent version of above - depth test on, z-write off, standard blending (additive?)
* TU/Transparent/Legacy - transparent version of above - depth test on, z-write off, standard blending (additive?)

----

## Shader Details

All of the TU/ shader share a common set of functionality; their only differences are in the workflow/lighting model used, as described above.  Documentation on the workflows may be found in the links below.  Some of the texture slot names may differ, but the main inputs and workflow are the same as the Unity Standard shader variants.  The exception to this would be the advanced features such as recoloring and subsurface scattering, which will be detailed below.

**Metallic** -   
**Specular** -  
**Legacy** - 


### Texture Inputs
#### _MainTex - RGB - Optional RGBA
Albedo/Diffuse texture.  This describes the main color of the object.  Alpha channel may contain transparency or smoothness data.  
#### _MetallicGlossMap - RA - Optional R
In Metallic workflow this texture input contains the metallic mask in the [R]ed channel.  Smoothness should be in the [A]lpha channel.  Unused in Specular and Legacy workflow.
#### _SpecGlossMap - RGBA - Optional RGB
In Specular and Legacy workflow this texture input contains the specular color in the RGB channels.  Smoothness should be in the [A]lpha channel.  Unused in Metallic workflow.
#### _BumpMap - RGB(png) / RGBA(dds)
Standard normal map texture.  Always enabled; can be left empty/unused if needed.
#### _Emission - RGB
Controls material emission amounts, to make a material seem to emit light.  Used mostly for cabin-window-lighting effects.  Always enabled; may be left empty/unused if needed.
#### _AOMap - G
Ambient occlusion texture.  Sample is taken from the [G]reen channel in the texture, so in the metallic workflow this texture data may optionally be packed into the MetallicGlossMap.  Always enabled; may be left empty/unused if needed.
#### _Thickness - RGB
Colored thickness map used by subsurface scattering effects.  Only enabled when subsurface scattering is enabled.
#### _MaskTex - RGBA
The mask texture is the main input component of the recoloring system; it determines what parts of the model are assigned to each of the three recoloring selections (main, second, detail).  Alpha channel may contain luminance normalization data for use in the recoloring system.  Details on its setup and use can be found in the section on recoloring below.  Only enabled when recoloring is enabled.
#### _MetalGlossNormMask -RA / _SpecGlossNormMask - RGBA
Used by the recoloring system to normalize metal/smooth or spec/smooth source textures for use in the recoloring system.  Details on their setup and use can be found in the section on recoloring below.  Only enabled when recoloring normalization is enabled.
#### _MetalGlossInputMask -RA / _SpecGlossInputMask - RGBA
Used by the recoloring system to remove user control and recoloring input of metallic/specular/smoothness (independently of each other).  Details on their setup and use can be found in the section on recoloring below.  Only enabled when recoloring input masking is enabled.

### Parameter Inputs
#### _Color - RGB - Optional RGBA
Multiplier to the texture sampled color value for diffuse/albedo coloring.  Alpha channel serves as a multiplier to texture sampled alpha value for transparency.
#### _Metal - Float - Metallic Workflow Only
Multiplier to the texture based metallic value.  If no texture is provided, this is the main metallic value control.
#### _SpecularColor - RGB - Specular/Legacy Workflow Only
Multiplier to the texture based specular color.  If no texture is provided, this is the main specular color control.
#### _Smoothness - Float
Multiplier to the texture based smoothness.  If no texture is provided, this is the main smoothness control.
#### _EmissiveColor - RGBA
Multiplier to the input emission texture.  Self-multiplies by the alpha channel;  output = RGB * A.
#### _Opacity - Float
Manual opacity control used by KSP for part highlighting functions - do not manually adjust.  Use _Color alpha channel for user specified opacity.
#### _RimFalloff
Used by KSP for part highlighting functions.
#### _RimColor
Used by KSP for part highlighting functions.
#### _TemperatureColor
Used by KSP for temperature/heat based glow effects.
#### _BurnColor
Used by KSP for ??
#### _SubSurfAmbient
Subsurface scattering ambient light factor.
#### _SubSurfScale
Subsurface scattering effect multiplier.
#### _SubSurfPower
Subsurface scattering exponential/non-linear growth factor.
#### _SubSurfDistort
Subsurface scattering surface-normal distortion contribution factor.
#### _SubSurfAtten
Subsurface scattering thickness-texture driven light attenuation factor.
#### _MaskColor1 - RGBA
* RGB = Diffuse/Albedo for Channel 1 (Main)
* A = Smoothness for Channel 1 (Main)
#### _MaskColor2 - RGBA
* RGB = Diffuse/Albedo for Channel 2 (Second)
* A = Smoothness for Channel 2 (Second)
#### _MaskColor3 - RGBA
* RGB = Diffuse/Albedo for Channel 3 (Detail)
* A = Smoothness for Channel 3 (Detail)
#### _MaskMetallic - RGB
* R = Metal value for Channel 1 (Main)
* G = Metal value for Channel 2 (Second)
* B = Metal value for Channel 3 (Detail)
#### _Channel1Norm - RGB
* R = Diffuse Normalization - For Channel 1 (Main)
* G = Metal/Spec Normalization - For Channel 1 (Main)
* B = Smoothness Normalization - For Channel 1 (Main)
#### _Channel2Norm - RGB
* R = Diffuse Normalization - For Channel 2 (Second)
* G = Metal/Spec Normalization - For Channel 2 (Second)
* B = Smoothness Normalization - For Channel 2 (Second)
#### _Channel3Norm - RGB
* R = Diffuse Normalization - For Channel 3 (Detail)
* G = Metal/Spec Normalization - For Channel 3 (Detail)
* B = Smoothness Normalization - For Channel 3 (Detail)

### Keyword activated features
#### TU_SUBSURF_OFF (default) / TU_SUBSURF
#### TU_RECOLORING_OFF (default) / TU_RECOLORING_STANDARD
#### TU_STD_SPEC (default) / TU_STOCK_SPEC
Controls if smoothness data is sampled from spec/metal alpha channel (TU_STD_SPEC), or from diffuse alpha channel (TU_STOCK_SPEC).
#### TU_RECOLOR_NORM_OFF (default) / TU_RECOLOR_NORM / TU_RECOLOR_INPUT / TU_RECOLOR_NORM_INPUT
----
## Subsurface Scattering
----
## Recoloring

* Portions in the mask that are [R]ed will be controlled by the Main recoloring controls
* Portions in the mask that are [G]reen will be controlled by the Secondary recoloring controls
* Portions in the mask that are [B]lue will be controlled by the Detail recoloring controls

----
# Legacy Shader Documentation
The following legacy shaders are included with TU for backwards compatibility with existing mods and texture sets.
* SSTU/PBR/Metallic - U5 Standard Metallic analogue
* SSTU/PBR/StockMetallicBumped - Metallic shader that uses diffuse-A channel for gloss/smoothness
* SSTU/PBR/MetallicTransparent - U5 Standard Metallic shader w/transparency support
* SSTU/Masked - Legacy 'Recoloring' shader
* SSTU/PBR/Masked - PBR 'Recoloring' shader
* SSTU/PBR/MaskedTransparent - PBR 'Recoloring' shader w/transparency support
* SSTU/SolarShader - Legacy back-lit 'Solar Panel' shader
* SSTU/PBR/Solar - PBR back-lit 'Solar Panel' shader

### SSTU/PBR/Metallic
Unity 5 Standard Metallic Shader analogue, with a subset of supported features.  All main texture inputs exist and are used equivalently to U5S.  The only adjustable 'property' is the main Color property.  Full documentation of texture use can be found:  https://docs.unity3d.com/Manual/shader-StandardShader.html
#### Texture Slots
* **_MainTex** - RGB - Diffuse/Albedo/Base color texture
  * RGB = Diffuse/Albedo/Base color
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

### SSTU/PBR/MetallicTransparent
Unity 5 Standard Metallic Shader analogue, with a subset of supported features.  All main texture inputs exist and are used equivalently to U5S.  The only adjustable 'property' is the main Color property.  Full documentation of texture use can be found:  https://docs.unity3d.com/Manual/shader-StandardShader.html
This shader variant includes transparency support, with the main source of transparency data being the alpha channel of the diffuse shader.
#### Texture Slots
* **_MainTex** - RGB - Diffuse/Albedo/Base color texture
  * RGB = Diffuse/Albedo/Base color
  * A = Transparency value.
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

### SSTU/PBR/StockMetallicBumped
Unity 5 Standard Metallic Shader analogue, with a subset of supported features.  Intended to allow for easier use of existing stock Diff(RGB)Spec(A) textures.  Reads the gloss/smoothness value from the existing diffuse texture alpha channel.  Full documentation of texture use can be found:  https://docs.unity3d.com/Manual/shader-StandardShader.html

#### Texture Slots
* **_MainTex** - RGB - Diffuse/Albedo/Base color texture
  * RGB = Diffuse/Albedo/Base color
  * A = Grayscale smoothness/gloss map.
* **_MetallicGlossMap** - RGB - Metallic Map
  * RGB = Grayscale Metallic mask.  Reads from the R channel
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
#### Keywords
* ALBEDOALPHA_INVERT - disabled by default.  When enabled, it inverts the value taken from the albedo alpha channel before using it as a smoothness value.

----

### SSTU/PBR/Solar
This shader is intended to produce back-lit visuals for solar panels -- simulating a not-quite-opaque solar panel by allowing light to bleed through when the light-source is behind the viewed object.  Includes properties to adjust the amount of light, and how much it is distorted and/or attenuated as it travels through the object.
#### Texture Slots
* **_MainTex** - RGB - Diffuse/Albedo/Base color texture
  * RGB = Diffuse/Albedo/Base color
* **_Thickness** - RGB - Subsurface glow amount and color
* **_MetallicGlossMap** - RGBA - Metallic Gloss Map
  * RGB = Grayscale Metallic mask.  Reads from the R channel
  * A = Grayscale smoothness/gloss map.
* **_BumpMap** - NRM - Normal Map
* **_AoMap** - RGB - Grayscale AO map, reads actual color from R channel
* **_Emissive** - RGB - Emission Color
#### Properties (float/color)
_Color("Color", Color) = (1,1,1,1)
_SubSurfAmbient("SubSurf Ambient", Range(0, 1)) = 0
_SubSurfScale("SubSurf Scale", Range(0, 10)) = 1
_SubSurfPower("SubSurf Falloff Power", Range(0, 10)) = 1
_SubSurfDistort("SubSurf Distortion", Range(0, 1)) = 0
_SubSurfAtten("SubSurf Attenuation", Range(0, 1)) = 1
_EmissiveColor("EmissionColor", Color) = (0,0,0)
_Opacity("Emission Opacity", Range(0,1) ) = 1
_RimFalloff("_RimFalloff", Range(0.01,5) ) = 0.1
_RimColor("_RimColor", Color) = (0,0,0,0)
_TemperatureColor("_TemperatureColor", Color) = (0,0,0,0)
_BurnColor ("Burn Color", Color) = (1,1,1,1)

----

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

### SSTU/PBR/Masked
PBR version of the SSTU/Masked shader.  Includes additional shader property for the user to input metallic values for the masked portions of a texture.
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