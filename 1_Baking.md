In depth: [Choosing image page](Choosing-the-correct-image-format)

Best way to bake normals for every situation

Use 32bit Open EXR if the software doesn't support that use PSD or 32 bit PNG make sure the image is made of floats and not bytes in blender this is visible behind the channels. Also always go for 32 bit even if you don't want the final normal map to be 32 bit.

If 32 bit channels is the desired depth than you are done if not open it in PS or CSP and change mode from 32bits to desired bit depth make sure to switch the method to Exposure and Gamma. This downresing will result in terrible dithering, which can be easily be removed. PS: Use the color bucket with the color R:128 G:128 B:255, a tolerance of 10, Anti-alias off and contiguous off. Then color fill the flat space which is blue.


## Links
https://marmoset.co/posts/toolbag-baking-tutorial/

## Sort this in


The trick to getting clean edges is as follows
So lets say we have a cube as our low poly object and another cube with sculpted detail at the edges of the cube as our high poly mesh. First mark every hard edge as a seam and unwrap. Make sure to increase the padding in the unwrap settings to something like 0.01. The bake the normal map in the software of your choice (if you have the money don't harm you mental psyche and use a proper program for baking like marmoset or substance). Now for the most important thing make sure the normal map is set to Non-Color. It will look terrible at the edges if this is forgotten.

Some extra things that could fix baking problems
Have a material on the high poly object. Make sure the cage object circumferences every part of the high poly object. Make sure that all normals are pointing in the correct direction. Make sure the shading is correct in blender before baking. Shading can be corrected with Normals > Average > Face Area, Normals > Merge and so on (Alt+N).

Some baking info
For baking one needs a detailed object(the high poly object) an optimized version of that(the low poly object) as well as a cage that is made out of the low poly object and scaled up to circumferences the high poly object. When baking in blender the high poly object needs a default material however when using marmoset for example the material can be ignored. The low poly version needs to be UV unwraped but the high poly object doesn't need to be UV unwraped. No matter high extreme the detail, everything can be baked, the question is does it make sense. Baking is essential in the games industry.


- bake_low
- bake_high
- bake_high_01
- bake_high_02

  - Roughness goes in gloss slot and invert (toolbag)
