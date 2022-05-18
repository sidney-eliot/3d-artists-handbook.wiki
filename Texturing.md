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
|Normals|yes|yes||
|UVs|yes|yes|
|Triangulate at export|yes|yes|
|Size|#2||#1(Up to 5 times smaller
|Export/
|Import time|
|Color|yes|yes|yes
|Material(limited)|yes|yes|yes
|Texture||||
|||
|Animation information|yes|no|yes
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

## Importing to Substance Painter
Start by creating a new file.
  - Document resolution defines the default texture resolution an can be changed at any time
  - Normal map type mostly should be OpenGL but full list is [here](https://www.marcelvanduijn.com/tutorials/programs-normal-map-opengl-or-directx/). 

      (**Support for Both**: Blender, Substance, IClone | **OpenGL**: Maya, Marmoset, Unity, ZBrush | **DirectX**: Unreal
  - If the maps where baked in another software they can be selected here or added later
  - If one uses UDIMs the setting must be toggled here

## Quick Bake maps
After importing the model into substance the maps need to be baked so we work with them. Make sure before baking the mesh maps change the Color ID map to Vertex Colors or Material Color. Bake at the resolution the highest/ all other texture maps should be.

## Texturing

## Export textures

## Marmoset
Import low and high into marmoset and give the high all texture maps