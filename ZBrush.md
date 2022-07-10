# ABOUT ZBRUSH
## General things to be aware of 
- Stay on the Left side (right side from the characters perspective). Reason: Mirror and weld
- It is impossible to have n-gons in ZBrush. ZBrush only works with tris and quads, so when exporting to ZBrush make sure the model has no n-gons (ZBrush can also fix mesh at import).

## Units/ Size
ZBrush works with a generic/their own unit system which is called units. It is important that the entire model is always around the size of 2 units cubed (XYZ size). This is important for tools brushes and DynaMesh to work properly. So no matter what one sculpts, it should always be around that unit size. To get the desired size for exporting instead of changing the unit size, one should change the export scale. (The unify button will try to set the objects units as close as possible to 2 units cubed(XYZ)).

### How to find out units?
To find out the unit size of the model one can either look in the Size tab (Tool>Geometry>Size) or use the legacy transform tool. Note that changing the export scale will affect the units displayed with the legacy transform tool. So to see the actual ZBrush units look in the size tab and to see at what size it exports as use the legacy transform tool.

### World center
ZBrush has a world center and a floor center. The world center is at XYZ cords 0 0 0 and can not move. The floor center however repositions itself to always be under the lowest subtool of the tool and can thus only ever move on the Y axis

- Mirror will always look at the world origin

To disable the dynamic floor and make the floor always be at world center, set the floor elevation from -1 to 0 (Draw>Elv)(1 will make floor dynamically snap above highest point of all subtools).

When floor is not dynamic use the macro 'Set To Ground' to set subtool on ground with. Because ZBrush currently however has no good way of placing the entire tool on the ground, one should use dynamic floor and be aware that Y mirror will not work correctly.


### Export Scale/ Offset
(x 100 in blender ???)
A multiplier for the export scale and a distance offset
- Export scale of 0 is a unset value and acts the same as export scale of 1
- Export scale/ offsets is individual for every tool
- 2 units with export scale at 0 or 1 will import into blender as 2m
- 2 units with export scale at 3 will import into blender as 6m
- Y Offset of 1 will place the characters feet perfectly on the world origin and -1 will make the head be under the world origin (this is not influenced by the export scale or object unit amount)
- Always make sure X and Z offset is 0

Let's say we import an object into ZBrush that is 1.8m high. ZBrush will make it's units as close to 2 as possible so one can nicely work with it, the important thing however is that it will change the export scale for that object to for this example 0.8. It will also properly adjust the offset values.

If the model starts in ZBrush then the export scale needs to be at that that multiplier that the model size is correct. For example if a character has a size of 2 units in ZBrush and we want the character as 1.7m in blender, then because the unit to meter conversion is 1 to 1 we need to set the export scale from 1 to 0.85. To get the value one can either change the value and check with the transform tool or use 1.7 / 2 = 0.85. (At export ZBrush then does: 2 * 0.85 = 1.7)

## Exporting/ Importing
Obj has less options at export, FBX however can chose to export polygroups, only selected and more. Also, importing OBJ's will merge all objects into one subTool, fbx imports every object as a separate subTool.

- Origin does not matter when exporting to ZBrush, the relation from the object volume to the world origin is what matters

### GOB/GOZ

GOB uses the ZBrush export scale
1. Starting point in ZBrush: 
     - Entire tool around 2 units cubed
     - Export scale at 1 and offset at 0 (currently GOB does not use offset)

2. Starting point in Blender (GoB addon settings):
     - Change `Scale` to Manual and the `Scale Factor` to the number that makes the model be the correct size

           Example: 2 units in ZBrush need a Scale Factor of 1.175 to be 1.7m in blender

     -  Choose the correct import things, for Polygroups only use `Polygroups to Face Map`
     - Disable merge vericies and delete non manifold faces

3. Send model to blender

## Saving/ Backups/ ZPR vs ZTL

<details>
<summary>Strategy</summary>

- Save as ZTL every once and a while during the day as well as clicking the QuickSave button
- At the end of the day save as ZPR and ZTL
- If during the day ZBrush crashes use auto saves to get back undo history
</details>

<details>
<summary>Comparison</summary>

- ZPR = Entire Project
- ZTL = Selected Tool

|Feature|ZPR|ZTL
|:-:|:-:|:-:
|Tools|All|Selected Only
|File Size|Big|Light weight
|Undo History|✓|
|Project Settings|✓|
|Non-Default Materials|✓|
|Gird Image Reference|✓|
|Keyframes|✓|
|Poly Groups|✓|✓
|Textures, Displacement and Normal Maps|✓|✓
|Poly Paint|✓|✓
|Creasing|✓|✓
|Export Scale/Offset values|✓|✓
</details>


<details>
<summary>Location</summary>

ZPR
```
File > Save As
```

ZTL
```
Tool > Save As
```

</details>

# BRUSHES
### Main Brushes
- Clay Buildup
- Standard 
- Dam Standard

### Surface smothening
- Smooth
- Trim Dynamic
- Hpolish (same as flatten but respects hard edges, alt for different behaviour)
- Flatten 
- Planar

### Special Brushes
- Bevel Arc
- Bevel Flat
- Pinch
- Scribe Chisel


### Great Brush packs
- https://www.artstation.com/marketplace/p/80bz/megapack-550-blender-brushes-stylized-edition-4k-alphas-included

# WORKFLOWS
## Edge Control
There are x ways of creasing in ZBrush. By adding a crease, adding an edge loop and, adding a bevel
### Creasing
- ZModler or creasing menu
### Bevel
- Bevel menu
- Bevel Brushes


## Adding thickness
There are x ways of adding thickness in ZBrush. Per ZModler Qmesh/ Extrude, one can extract a plating with, one can draw plating with, or one can use **ThickSkin** and a big Brush size.


## ZRemeshing


## Clip vs Trim vs Knife vs Slice
### Conclusion
Use `Knife` to remove parts of the mesh. If knife doesn't work use `trim`(Only do straight cuts with trim!(No Alt)). If you want to remove a part of the mesh but want to keep the topology intact use `clip`.

Use `slice` to add in edge cuts.
### Clip
- Smashes the clipped side into the model
- Keeps topology intact
### Trim
- Removes trimmed mesh and closes the hole with the close hole operation
- Creates issues because the close holes operation algorithm is quite simple
### Knife
- Removes knifed mesh and closes holes with it's own algorithm
- A better version of trim
- (Knife currently is not stable so always quick save before using it)
### Slice 
- Creates a clean edge loop through the mesh (and creates a new poly group)


## Reprojecting detail to ZRemesh
1. Apply subD levels to sub tool
2. ZRemesh model
3. Duplicate sub tool
4. Go to the original sub tool (the one with history) and go back before the ZRemesh
5. Hide all other objects except for these 2
6. Then select the ZRemeshed duplicate. Add 1 subD level and click ProjectAll. Repeat this step however often


## Recreate ZBrush subdivisions in Blender
Or use addon
1. AddMultires modifier to low and and subdivision levels to it
2. Add Shrinkwrap to low, select the high and apply it


## Legacy Transpose Tool (Old/Advanced Gizmo)
Click the gizmo button to get the legacy transpose tool
- Click hold to stick to surface
- Outer circles to position transpose
- Inner circles to modify object (shift works)
- Ctrl + Click on white circle, makes view align to line


# EXTRA LITTLE WORKFLOWS
## Sepperating part into 2
- Slice mesh
- DynaMesh: Enable Groups, Blur = 0 
- If results are not as desired first set Dyna to a high value and then go back down
## Repeat bool
- Click sticky button above transpose
- Ctrl + Drag out new bool
- press 1


# ⚠ Sort In
- configs vs ui
- Press Tool>Deformation>Unify. This cannot be undone.
Or press the S.Pivot button the right shelf. This will center the model’s rotation, symmetry, etc. based on the visible polygons. Press C.Pivot later to return to how the model was originally.


