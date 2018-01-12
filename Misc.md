Base Color Mask Generation:

Inputs:
* Original Diffuse Texture
* List of input colors -- 'base' color, with a min and max color to specify the range that should be mapped to the 'base' color.

Outputs:
* Base Color Map created from diffuse + config values - for use in the base-color recoloring system.
* Detail Mask - grayscale texture created from the baseColor and original textures, for use in existing SSTU recoloring system.

----
As for thresholds you can also use the term cut-off. The idea being that if you set an origin mask color, you want to be able to specify where the ratios and mins, and maxes are at that should be recolored. For example, if you set the origin color at 127,127,127 and selected color at 255,0,0; then a pixel with color 126,126,126 would result at 254,0,0; but you would likely not want a pixel at 255,255,255 to end up as 255,128,128.

In reality there are two thresholds: one for ratio variance and another for intensity variance. Ratio variance would allow you to specify that the R, G, and B values do not vary too great from the origin mask color ratio. For example, 255,0,0 shows the ratio of 1:0 for R:G and R:B, but a pixel at 255,1,4 should still be considered for recolor, so you would need a ratio threshold to determine how far away such variance is allowed to still be recolored.

Consider having a color wheel of primary, secondary, and tertiary colors. How far and in what directions would the values be allowed to change to still be considered one color and not another. Such as how far away from red can you be before you reach orange.

Red = 255,0,0 | R:G=1:0, R:B=1:0
Orange = 255,128,0 | R:G=1:.5, R:B=1:0

Regardless of the intensity (such as 64,0,0 or 64,32,0) the ratio remains the same to display that color.

 

The intensity threshold comes into play when considering that black, gray, and white are different colors even though their ratios are identical.

You could hard-code the thresholds to simply match the color wheel if you wished, but since it has to do the math anyway, having them as a variable wouldn't change anything and would allow for personal values, for example if someone wanted all of red stuff to be recolored, even if it was actually orange. This makes sense mostly for overlapping like the current recolor that is fixed at 255R for Color1, 255G for Color2, and 255B for Color3.

You could consider the current tinting mode of the recolor shader as being hardcoded with Color1 at Red, Color2 at Green, Color3 at Blue and having 100% intensity threshold and 100% ratio threshold.

----
