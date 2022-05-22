# Prep

## Mesh

- Try to strategically use subD modifiers, they will allot of the times be the cause for badly baked edges
- Try keep the silhouette of the how and high mesh as close to each other as possible

## Normals
Normals or shading is very important and can dramatically alter the bake. Bad normals will result in a multitude of issues, some of them being grid patterns, black spots, bad angles of baked detail. Marmoset automatically creates skews by looking at the face normals of the low poly mesh and the cage normals. However one can also manually edit the skews with a paint mask. 

How the shading was done on the high does not matter as long as the shading looks good. However for the low there are some important things to follow. This depends on if the model is hard surface or organic. If the model is hard surface then after UV unwrapping, select the seams and mark them as sharp edges this works for almost all seam however the will be some seams where one should remove the sharp edges again, on flat surfaces for example. Then turn on auto smooth and. Problems can often be fixed by setting smooth angle to 100°.

So there are three ways to manipulate normals for the bake. 


### Export the model with good normals: 
- Make sure normals are pointing in the correct direction by checking and flipping normals. (Display face orientation, normals menu Al + N)
- In most cases shade smooth/ no shading is desired however manually manipulating the normals can give better results but is more advanced (one can display face normal directions)


### Cage:
Looks at the cage


### Skews:
Skews is a Marmoset only feature that allow for the normals to be edited realtime and immeditaly shows the rebaked result. This however does not replace the initial correction of normals.

Skews can be toggled in the low menu and can be edited there as well. Editing the skew will make it red and make the normal point in a 90° angle form the face. The skew should (if at all) be painted at spots where screws, rivets and other detail is baked.


## UV Unwrapping
Only the low objects need to be UV unwrapped. 

More in [UV](https://github.com/Epicrex/3DArtistsHandbook/wiki/UV-Unwrapping) page


## Cage
The cage helps for raycasting to know from where to cast the rays and when to kill the ray. The cage should extend far enough to cover the highest points of the high poly mesh. The cage is almost always a bigger/ solidified version of the low and should never be done by hand if the baker doesn't generate a cage for you then that baker is not a good baker. Making cages is not hard but when working with many objects it's a complete waste of time. Marmoset and Substance generate cages, bakers like blender and maya currently do not.


## Naming Conventions
Not case sensitive. And needs to end with ```..._low``` or can also be ```..._low_...``` (Marmoset).
- bake_low
- bake_high
- bake_high_01
- bake_high_02


## Export options


## Extra
- The high object needs a blank material, however bakers like marmoset will do this for you


# Marmoset specific
[Official Marmoset baking guide](https://marmoset.co/posts/toolbag-baking-tutorial/)
### Texture setup
This is not needed for normal map baking
- Gloss is roughness inverted, so check invert beside gloss or switch gloss to roughness
- 32bit .exr need linear color space

## Bake passes
### Baking passes
- Normals
- Ambient Occlusion
- Curvature
- Position
- Material ID (optional)
- UV Island (optional)

### Other passes
These passes are only needed if one wants to texture in marmoset or is working with a textured high that should be baked down to a low
- Albedo
- Albedo(Metal), metalness is wrong
- Roughness or Gloss?
- Bloom
- Alpha Mask
- Wireframe


## Bake Settings
Use low settings for testing
- Turn on Multilayer PSD when using PSD's
- Bit depth: 32
- Samples:64
- Dither: Off (turn on for low bit depths)
- Ray count: 512
- Floor Occlusion: 1
- Ignore groups: ?
- Two sided: Off
- Padding:
- Padding Size:
- Soften:


## Bake Groups


## Things to be aware of
- Sometimes when rebaking or auto importing the modified mesh the wrong normal map will be displayed. Re toggle preview and when that doesn't help delete the preview material
- Only use smoothed cage (default cage)
- Use Mikk/ xNormal as the tangent space (default tangent space)
- Triangulate the mesh, every software triangulates differently so Triangulating in the modeling software instead of auto triangulation in marmoset will avoid issues (If you are using Maya, you may want to lock the mesh normals first, as the mesh normals change upon triangulation). However this comes with the con of not being able to do nice wireframe showcase renders (Triangulate high).
- When one wants to use 8bit one should turn Dither on which removes banding by adding noise. For 16 bit Dither should not be on and to get 32 bit one needs to use PSD as file extension
- If marmoset is hard lagging it most likely is because quick bake is on
- If the origin is not at the center of the object the skews will be way to long (only affects interface)
- Marmoset bakes on the right side per default. So one either has to work on the right side (which is good habit) or have everything mirrored

# Sort in
In depth: [Choosing image page](Choosing-the-correct-image-format)

Best way to bake normals for every situation

Use 32bit Open EXR if the software doesn't support that use PSD or 32 bit PNG make sure the image is made of floats and not bytes in blender this is visible behind the channels. Also always go for 32 bit even if you don't want the final normal map to be 32 bit.

If 32 bit channels is the desired depth than you are done if not open it in PS or CSP and change mode from 32bits to desired bit depth make sure to switch the method to Exposure and Gamma. This downresing will result in terrible dithering, which can be easily be removed. PS: Use the color bucket with the color R:128 G:128 B:255, a tolerance of 10, Anti-alias off and contiguous off. Then color fill the flat space which is blue.


## Links
https://marmoset.co/posts/toolbag-baking-tutorial/

## Sort this in

- Now for the most important thing make sure the normal map is set to Non-Color. It will look terrible at the edges if this is forgotten.

- No matter high extreme the detail, everything can be baked, the question is does it make sense. Baking is essential in the games industry.

- Bad baked corners can be a result of to low res
- Usage of SubD
- use hidden meshes
---
- also cover atlases




https://marmoset.co/posts/toolbag-baking-tutorial/
