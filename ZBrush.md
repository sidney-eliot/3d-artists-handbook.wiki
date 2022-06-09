## ZRemeshing

## Reprojecting detail to ZRemesh
1. Apply subD levels to sub tool
2. ZRemesh model
3. Duplicate sub tool
4. Go to the original sub tool (the one with history) and go back before the ZRemesh
5. Hide all other objects except for these 2
6. Then select the ZRemeshed duplicate. Add 1 subD level and click ProjectAll. Repeat this step however often

## Recreate ZBrush subdivisions in Blender
1. AddMultires modifier to low and and subdivision levels to it
2. Add Shrinkwrap to low, select the high and apply it

# Sort In
- try to never save the file but always save the tool
- configs vs ui
- Zbrush only understands tris and quads
- Press Tool>Deformation>Unify. This cannot be undone.
Or press the S.Pivot button the right shelf. This will center the model’s rotation, symmetry, etc. based on the visible polygons. Press C.Pivot later to return to how the model was originally.