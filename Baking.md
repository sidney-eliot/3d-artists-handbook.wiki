## What Bit depth
If the texture is only for one object or a texture atlas does not influence which bit depth to choose. Generally 8bit is often not enough 16bit is the sweat spot but sometimes 32bit is desired. For non game stuff use 32 bit and for games 16 or 8, note that they get exponentially bigger.

Maximum amount of unique values per channel:

1bit integer: 2 Values                      
8bit Integer: 256 Values x1
16bit Integer/Float: 65,536 Values x250
32bit Integer/Float: 4,294,967,295 Values x15000000

So 16 bit is 250 times bigger than 8 bit and 32bit is 15 million times bigger than 16 bit
## 

## What extension to use


## Links
https://marmoset.co/posts/toolbag-baking-tutorial/

## Sort in

Image is made of floats or bytes, floats doesnt round up or down and is thus more acurate and better for normal maps


The trick to getting clean edges is as follows
So lets say we have a cube as our low poly object and another cube with sculpted detail at the edges of the cube as our high poly mesh. First mark every hard edge as a seam and unwrap. Make sure to increase the padding in the unwrap settings to something like 0.01. The bake the normal map in the software of your choice (if you have the money don't harm you mental psyche and use a proper program for baking like marmoset or substance). Now for the most important thing make sure the normal map is set to Non-Color. It will look terrible at the edges if this is forgotten.

Some extra things that could fix baking problems
Have a material on the high poly object. Make sure the cage object circumferences every part of the high poly object. Make sure that all normals are pointing in the correct direction. Make sure the shading is correct in blender before baking. Shading can be corrected with Normals > Average > Face Area, Normals > Merge and so on (Alt+N).

Some baking info
For baking one needs a detailed object(the high poly object) an optimized version of that(the low poly object) as well as a cage that is made out of the low poly object and scaled up to circumferences the high poly object. When baking in blender the high poly object needs a default material however when using marmoset for example the material can be ignored. The low poly version needs to be UV unwraped but the high poly object doesn't need to be UV unwraped. No matter high extreme the detail, everything can be baked, the question is does it make sense. Baking is essential in the games industry.