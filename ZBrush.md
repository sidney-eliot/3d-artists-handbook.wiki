# Configure UI
1. Enable `Configure UI` and do changes
2. Then store the UI for yourself somewhere
3. Finally click `Store Config` so Zbrush starts with that UI
4. There are situations where ZBrush does not start with your UI, in that case click `Load UI`

The process is the same for Hotkeys and Color Themes.


# General Things To Be Aware Of
- The workflow between ZBrush and Blender is [here](https://github.com/Epicrex/3DArtistsHandbook/wiki/ZBrush-To-Blender-Workflow)
- It is good to stay on the left side of the model(right side from the characters perspective). Reason: Mirror and Weld

# Importing Brushes

Brushes that load at startup. Only put brushes in here you use allot.
```
.\Zbrush\ZStartup\BrushPresets
```
Brushes that are in the lightbox brush tab
```
.\Zbrush\ZBrushes
```
# Importing Alphas


# Saving/ Backups/ ZPR vs ZTL

<details>
<summary>Strategy</summary>

- Save as ZTL every once and a while during the day as well as clicking the QuickSave button before doing risky actions
- At the end of the day save as ZPR and ZTL
- If during the day ZBrush crashes use auto saves to get back undo history
</details>

<details>
<summary>ZPR vs ZTL</summary>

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

Svae ZPR
```
File > Save As
```

Save ZTL
```
Tool > Save As
```
You can also increase the AutoSave Time
```
Preference > ???
```
Auto saves are saved at
```
???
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



