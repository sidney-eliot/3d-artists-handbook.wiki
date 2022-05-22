# Mesh

- Try to strategically use subD modifiers, they will allot of the times be the cause for badly baked edges
- Try keep the silhouette of the high and low mesh as close to each other as possible

# Normals
Normals or shading is very important and can dramatically alter the bake. Bad normals will result in a multitude of issues, some of them being grid patterns, black spots, bad angles of baked detail. 

### All things that will manipulate normals
- Shading
- Baking cage (fix by exporting a custom cage to the baker or modifying the cage in the baker)
- Normal direction (fix by flipping normals Alt + N)
- Skews (realtime editing of normals)

### -> Shading

How the shading is done on the high does not matter as long as the shading looks good. In most cases shade smooth/ no shading is desired however manually manipulating the normals can give better results

#### Hardsurface:

After UV unwrapping, select the seams and mark them as sharp edges. This works for almost all seams however there will be some seams where one should remove the sharp edges again, on flat surfaces for example. Then turn on auto smooth and. Problems can often be fixed by setting smooth angle to 100°.

#### Organic:


# UV Unwrapping
Only the low objects need to be UV unwrapped. 

More in [UV](https://github.com/Epicrex/3DArtistsHandbook/wiki/UV-Unwrapping) page


# Cage
The cage helps for raycasting to know from where to cast the rays and when to kill the ray. The cage should extend far enough to cover the highest points of the high poly mesh. The cage is almost always a bigger/ solidified version of the low and should never be done by hand if the baker doesn't generate a cage for you then that baker is not a good baker. Making cages is not hard but when working with many objects it's a complete waste of time. Marmoset and Substance generate cages, bakers like blender and maya currently do not. 

Sometimes however with more complex objects one has to import a custom made cage.


## Naming Conventions
Not case sensitive. And needs to end with ```..._low``` or can also be ```..._low_...``` (Marmoset).
- bake_low
- bake_high
- bake_high_01
- bake_high_02


## Export options


## Extra
- The high object needs a blank material, however bakers like marmoset will do this for you






## Color ID mapping
This is a convenience step which saves time in the long run.
### Method 1
Assign different materials to parts of the topology, color can be blank for all. Then import into baker/ texturing software, make sure to also export materials. For this method the Object ID map is the correct map in marmoset.

### Method 2
Select faces in edit mode, then switch to vertex paint mode and toggle mask selected faces. Then press Shift + K to fill with selected color. To keep colors consistent, add them to the vertex color palette.



## Naming
Objects that should share the same texture map need to have the same name (So the number of different names will be the amount of texture maps). Adding no number is fine if there is only one low and high.

```
Gun_high_01 (1/01/001 all works as long as it is consistent)
Gun_high_02
```
```
Gun_low_01
Gun_low_02
```
## Exporting
- Export all high objects with the same name together and do the same for the low
- The export format should be .obj or .fbx however only .fbx supports vertex colors
- Only the UVs, Normals and Vertex Colors/Material Color (for Color ID) are needed
- The export name is not important but should make sense, I suggest name_high
### Export types

|Features|FBX|OBJ|gITF|Alembic
|:-:|:-:|:-:|:-:|:-:
|Normals|yes|yes|yes|yes
|UVs|yes|yes|yes|yes
|Triangulate at export|yes|yes|
|Size|#2||#1(Up to 5 times smaller
|Export time|
|Import time|
|Color|yes|yes|yes
|Material(limited)|yes|yes|yes
|Texture||||
|||
|Animation information|yes|no|yes|yes
|Kinematics|
|Keyframes|
|Skinning|
|||
|Bones|yes|
|Lighting|yes
|Camera|yes|no|yes
|Scene hierarchies|yes|no|yes
|Open to use|no|yes
|Web browser compatibility|bad||very good

https://arsenal.cgtrader.com/blog/guide-to-3d-file-formats
http://liu.diva-portal.org/smash/get/diva2:462098/FULLTEXT01.pdf