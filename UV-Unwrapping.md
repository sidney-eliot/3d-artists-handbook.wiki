# General
## Info
UV Unwrapping is best in blender, by far. When UV unwrapping always use UV checker maps to better see distortion. Make sure that every part of he model that shares the same atlas texture map has the same UV checker map size.

## Placing seams

#### Helpful stuff: 
- Seams can be selected in select menu
- Seams can be placed at edges that surpass an angle threshold
- Smart UV unwrap can often do the job for hardsurface objects
- Live UV unwrap is quite helpful

## Paddings/ Margins
Padding is important to avoid bleeding which is visible as seems on the model. Correct padding is also important for getting nice bevels when baking. Padding is between every UV island and margin between all islands and the texture borders. The amount of padding depends on the texture resolution. It also depends on how much downresing will happen. If the highest resolution is 4k and there is a low settings which downreses/mips the texture to let's say 256px, then more padding is needed. How the texture will be viewed is also important, if it's a roof tile on an atlased environment sheet, it's viewed at extremely acute angles and will be mipped/filtered to hell then more padding is generally good.

Recommended paddings/ margins:
(Padding is per island so a 2px padding is a 4px distance between 2 islands)
- 4096px = 32px - 16px
- 2048 = 16 - 8
- 1024 = 8 - 4
- 512 = 4 - 2
- 256 = 2 - 1
- 128 = 1 - 0.5

Baking software often adds a margins of it's own, when one lays out the UV's with a nice margin this extra margin should be disabled.

[Link](http://wiki.polycount.com/wiki/Edge_padding)

## Mirroring UV's
Before UV unwrapping one has 2 choices, applying the mirror and UV unwrapping or UV unwrapping and applying the mirror on export. 

Applying the mirror at export has the advantage that there is twice as much texture space because the UV of left and right is staked on top of each other, thus allowing to use smaller/ less textures or to just have a better resolution. However this has a huge issue, tat at the everything is mirrored from one side to the other. Which can be very visible at the center of the model.

Applying the mirror before avoids this. Example: if one wants some words to be on the back of a jacket the UV's of left and right can not be stacked, so the mirror has to be applied before UV unwrapping.

Best practice is to mix it up, object that connect at the middle and mirror form left to right should not have stacked UV's, however objects that are farther away from the middle can have stacked UV's.

#### Helpful stuff: 
- A good workflow is to apply mirrors for all objects and then to stack UV's with tools that search for same UV's and stack them
- Don't place seams for both sides. Either place them before mirroring or symmetrize topology so both sides have the same seam (Hard ops Alt+ X)

[Link](https://www.youtube.com/watch?v=Rmv1Cxb3kb0)

## Baking specific
- Only the low

# Tools
## UV Pack Master (Blender UV Unwrapping addon)
### General
- Enable Heuristic for better pack results
- Click validate UVs to find UV errors

### Stack similar/same UV islands
- Align Similar
- Lock Overlapping: Exact or Any Part
- Pack

### UV Unwrap onto any texture ratio/ size
- Add Texture and UV unwrap object
- Under Non-Square Packing enable use texture ratio and click adjust islands to texture
- Pack

### Add new islands to a UV already packed
- Under Advanced options enable pack to others
- Select the new UV island
- Pack

### Pack UVs across multiple UDIMs
- Under Packing Box Set packing box to UDIM tile and use the arrows to navigate across tiles
- Select the UVs you want to pack on a UDIM
- Pack

### Padding between UVs
- Select UVs
- Under Pixel Margin set Pixel Margin to 10 and Pixel padding to 1
- Pack

### Define rotation step per island
- Under Rotation Step enable it
- Show rotation to view, G is default and reset will put it back to g
- Select island enter rotation step value and set rotation

## UV Squares (Blender UV Unwrapping addon)
Straightens out quad UV strips at the cost of small distortion.
Allows one to fit UVs more tightly together and makes UV unwraps look better. It's often also needed for specific textures(patterns) that should appear correctly on the object.