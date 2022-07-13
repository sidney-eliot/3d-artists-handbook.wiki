# ABOUT ZBRUSH
## Importing Brushes

Brushes that load in at startup, only put brushes in here you use allot
.\Zbrush\ZStartup\BrushPresets

Brushes that are in the brush lightbox tab
.\Zbrush\ZBrushes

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


