# ABOUT ZBRUSH
## General things to be aware of
- The workflow between ZBrush and Blender is [here](https://github.com/Epicrex/3DArtistsHandbook/wiki/ZBrush-To-Blender-Workflow)
- It is good to stay on the left side (right side from the characters perspective). Reason: Mirror and Weld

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


# ⚠ Sort In
- configs vs ui
- Press Tool>Deformation>Unify. This cannot be undone.
Or press the S.Pivot button the right shelf. This will center the model’s rotation, symmetry, etc. based on the visible polygons. Press C.Pivot later to return to how the model was originally.


