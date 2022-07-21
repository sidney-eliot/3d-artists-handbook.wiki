# Table Of Content
- [General Things To Be Aware Of](#General-Things-To-Be-Aware-Of)
- [Configuring UI](#Configuring-UI)
- [Importing Brushes](#Importing-Brushes)
- [Saving/ Backups/ ZPR vs ZTL](#Saving-Backups-ZPR-vs-ZTL)
- [ZModeler](#ZModeler)
- [Using My Interface](#Using-My-Interface)

# General Things To Be Aware Of
- The workflow between ZBrush and Blender is [here](ZBrush-To-Blender-Workflow)
- It is good to stay on the left side of the model(right side from the characters perspective). Reason: Mirror and Weld

# Configuring UI
1. Enable `Configure UI` and do changes
2. Then store the UI for yourself somewhere
3. Finally click `Store Config` so Zbrush starts with that UI
4. There are situations where ZBrush does not start with your UI, in that case click `Load UI`

The process is the same for Hotkeys and Color Themes.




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

If you don't care about history only use ZTL and auto saves.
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





# ZModeler
## General
- Hover over vertex, edge or face and click space to select which action they should do
- Alt hold to paint poly group white, whiteout letting go click alt again to cycle through poly groups

## Vertex options

## Edge options
### Bevel
- Hold on edge to bevel
- Click on another edge to repeat last bevel amount
###Insert(Loop Cut)
- Alt to dissolve edge

## Face options
### Q Mesh (Smart Extrude)
- Pull on face to extrude
- Push in face to delete block
- Hold Shift to dissolve closet edge loop
- Hold Alt to duplicate and separate faces
- While extruding click alt to cycle through poly groups
- Extrude does smart merges, smart merge chamfer step amount can be adjusted
## Inset
- One can chose to inset entire poly group
- Clicking on other face gives them the last inset amount
- Ctrl and shift for more

## Bridge


# Using My Interface
My configs are [here](https://github.com/Epicrex/3DArtistsHandbook/tree/main/ZBrush%20Configs), you only need the interface file.

For the interface, if the size of the display you use for ZBrush is 1920 x 1080, you are good to go. If not, then you will need to adjust the document size, so you don't have massive gray borders around the 3D viewport ([video about that here](https://www.youtube.com/watch?v=04wFtkdict0)).

The main thing about this interface is that I made a custom menu with every tool in it that is often used sorted into groups. The menu is at the top and called "MyInterface", I recommend giving it some hotkey you will never press and then in the driver settings for your tablet, mapping that hotkey to the back button of your stylus.