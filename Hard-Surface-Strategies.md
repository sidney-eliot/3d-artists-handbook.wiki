# Intro
Here I will cover all possible ways to achieve a specific task, there is no reason to only stick to Blender or ZBrush, thanks to GOB/ GOZ one can send selected parts of the model between them both with one click. 

I will use 🟠 to indicate that is a blender action and ⚪ that is is a ZBrush action. (Who knows maybe I'll also add Maya into here at some point)

# Table Of Content
### Basic Actions
- [Adding Basic Shapes](#Adding-Basic-Shapes)
- [Transformations](#Transformations)

### Specific Actions


# ------ BASIC ACTIONS ------

# Adding Basic Shapes

# Transformations
|Software|Method|Notes
|:-:|:-:|:-:
|🟠|Use G/S/R|The fastest
|⚪|Gizmo
|⚪|Legacy Transpose Tool|Old/Advanced Gizmo

### Legacy Transpose Tool
Click the gizmo button to get the legacy transpose tool 
- Click hold to stick to surface
- Outer circles to position transpose
- Inner circles to modify object (shift works)
- Ctrl + Click on white circle, makes view align to line

# Deformations
|Software|Method|Notes
|:-:|:-:|:-:
|⚪|Legacy Transpose Tool Cog Wheel|Amazing suite of deformations
|🟠|Bend Modifier|


# Remeshing
|Software|Method|Notes
|:-:|:-:|:-:
|⚪|ZRemeshing|The best remesher
|⚪|DynaMesh|Great for early stages of sculpting
|🟠|Remesh|A very rough remesher
|🟠|Decimate Modifier|Reduces mesh density without losing mesh shape
|🟠|Retopology by hand|Best in Blender

# Cutting
|Software|Method|Notes
|:-:|:-:|:-:
|⚪|Clip/Trim/Knife/Slice|Use `Knife` to remove parts of the mesh. If knife doesn't work use `trim`(Only do straight cuts with trim!(No Alt)). If you want to remove a part of the mesh but want to keep the topology intact use `clip`. Use `slice` to add in edge cuts.
|🟠||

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



# Edge Control
Edge control can be achieved through adding crease, edge loops or bevels.

### Beveling
|Software|Method|Notes
|:-:|:-:|:-:
|🟠|Bevel Modifier/ Ctrl+B|Best control of bevel shape and location
|⚪|Bevel Menu|
|⚪|ZModler Edge Bevel|
|⚪|Bevel/Chamfer Brush|Great for quick bevels on models with bad topology
|⚪|Other hard Brushes like H-Polish|Great for organic bevels

### Creasing
Creases can transfer between ZBrush and Blender. Note that creases in Blender can go from 0% to 100% but ZBrush can only have or not have a crease.

|Software|Method|Notes
|:-:|:-:|:-:
|⚪|ZModler Edge Crease|
|⚪|Crease by Polygroups/???|
|⚪🟠|Simple Polyloop/ Chamfer|
|🟠|Selection Tools + Crease|Quite good in blender because it has the best edge selection tools


# Thickness
|Software|Method|Notes
|:-:|:-:|:-:
|⚪🟠|Blender Extrude or ZModler QMesh/ Extrude|
|🟠|Scale Along Normals(Alt+ S)|
|⚪|Thick Skin|Caps the distance a mesh can go out or in, use this with other tools
|⚪|Extract a Plating
|⚪|Draw Plating

# Reprojecting Detail (from high to low)
⚪ >
1. Apply subD levels to sub tool
2. ZRemesh model
3. Duplicate sub tool
4. Go to the original sub tool (the one with history) and go back before the ZRemesh
5. Hide all other objects except for these 2
6. Then select the ZRemeshed duplicate. Add 1 subD level and click ProjectAll. Repeat this step however often


🟠 >


# Recreate Subdivisions Levels
⚪ >

🟠 >

**Recreate ZBrushes subdivisions in Blender**

1. AddMultires modifier to low and and subdivision levels to it
2. Add Shrinkwrap to low, select the high and apply it

Or use addon


# ------ SPECIFIC ACTIONS ------

# Diamond Grid
Used for fishnet stockings, fences and nets.

🟠 >

**Square grid to Diamond grid (quad based)**
- Un-Subdivide and Iterations to 1
- Poke Faces then Tris to Quads
- Armored Vitaly Poke (best result)(Armored scripts addon)


⚪ > 

# Cushion Polster

<details>
<summary>Example</summary>

![1](https://i.imgur.com/OaNwL4M.png)
</details>

🟠 > 

- [Armored Colony's Approach to it](https://youtu.be/HsBvq2j5zt8)
- Or use Cloth Pro addon


# Bevel Transitions
🟠 > 

<details>
<summary>Example</summary>

![grafik](https://user-images.githubusercontent.com/85735034/166425986-543c6630-59be-40b0-84ca-cf521da835e9.png)
![grafik](https://user-images.githubusercontent.com/85735034/166426001-ab74c073-a8f2-4773-b9fa-607250fc8e2e.png)
</details>

# Connecting circle with square or low detail circle
🟠 > 
<details>
<summary>Example</summary>

![grafik](https://user-images.githubusercontent.com/85735034/166427410-f894450b-d03e-417c-83d7-02fe0820e583.png)
</details>

# Rotation Reset Trick
🟠 >

Rotation Reset Trick or "box trick" is a method for removing extra data from a model: unwanted transforms, corrupted internal data, etc.
1. Create a cube
2. Merge object with issues into cube and delete cube mesh