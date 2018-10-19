# SubSurface Scattering
Subsurface scattering is the effect of simulation light transmission through (semi)transluscent materials (not fully opaque, not transparent).  A full explanation of this effect can be found:  https://en.wikipedia.org/wiki/Subsurface_scattering

As implemented by TexturesUnlimited, this effect allows for objects to only partially occlude light sources that are behind them from the perspective of the viewer, resulting in the appearance of an object being at least partially transluscent.  Normally this effect would be used on objects made of wax, jade, flesh, or frosted glass.  In TU and KSP this effect is mostly used to simulate semi-transparency of thin-film solar panels.

The implementation used by TexturesUnlimited is a 'fast approximation' of SubSurface Scattering -- notably it does not take into account the full light travel path, and relies simply on a depth/thickness texture for geometry-specific attenuation and transmission values.

The source reference for the implementation used by Textures Unlimited may be found at the following: https://colinbarrebrisebois.com/2011/03/07/gdc-2011-approximating-translucency-for-a-fast-cheap-and-convincing-subsurface-scattering-look/   with additional input and modifications from the implementation from:  https://www.alanzucconi.com/2017/08/30/fast-subsurface-scattering-1/

## Shader/Material Inputs
### _Thickness - RGB Texture
This texture determines the light transmission amounts at the point of exit.  White = full transmission, black = no transmission.  Inbetween values of gray simulate partial transmission.  Colored values can be used to simulate light tinting as it passes through the object.
### _SubSurfAmbient - Float
This determines the ambient light factor that will be input into the equations regardless of any actual 'Light' objects in the scene.
### _SubSurfScale - Float
Multiplier/scale factor applied to the subsurface output.
### _SubSurfPower - Float
Exponential/non-linear growth factor applied to the subsurface output.
### _SubSurfDistortion - Float
Higher distortion levels 'pull' the emitted light towards the surface normal (which may be towards or away from the viewer).
### _SubSurfAttenuation - Float
Determines how 'thick' the object is; used as a base multiplier to the input thickness texture.  Higher values simulate a thicker object, and more light loss.

## Configuration Examples

## Texture Examples