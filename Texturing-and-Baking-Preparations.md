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