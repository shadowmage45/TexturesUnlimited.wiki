# Recoloring
Textures Unlimited features a shader based 'recoloring' system that can allow for run-time user controlled color changing of textures used for parts.  This functions similar to armor-dying systems from MMOs, or vehicle painting setups from racing games.

The system has a few main parts that drive its functions:
* Mask Texture specifying areas that can be recolored by user, and which recoloring channel affects it
* User Specified Color and material Parameters (RGB, Metal, Smoothness)
* Normalization Texture
* Meta/Gloss/Smoothness control mask

## _MaskTex - RGBA Mask Texture
* Portions in the mask that are [R]ed will be controlled by the Main recoloring controls
* Portions in the mask that are [G]reen will be controlled by the Secondary recoloring controls
* Portions in the mask that are [B]lue will be controlled by the Detail recoloring controls
* Portions in the mask that are BLACK will use the values from the default textures (diff/metal/spec) for those pixels.
* [A]lpha channel should contain Luminance Normalization data if normalization is desired (Optional).