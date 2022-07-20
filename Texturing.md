# Where To Texture
Substance Painter, Quixel Mixer, 3D-Coat and Photoshop are great for texturing. You could even do the first or entire part of texturing in ZBrush. Don't use Blender shaders nodes to texture model if you want texture maps for the model (use it outside of blender). This is because currently there is no way of exporting Blenders shader nodes to a proper baker, and baking in Blender is a nightmare.


# Substance Painter
## Importing
Start by creating a new file.
  - Document resolution defines the default texture resolution an can be changed at any time
  - Normal map type mostly should be OpenGL but full list is 
  - If the maps where baked in another software they can be selected here or added later
  - If one uses UDIMs the setting must be toggled here

## Quick Bake maps
After importing the model into substance the maps need to be baked so materials can use them. In the baking menu make sure to change the Color ID map to Vertex Colors or Material Color. Also disable all maps that have already been baked in marmoset.


## Masking

### Geometry masking
- Click the square box beside a layer to enter geometry mask mode
- One can select by using the viewport or by selecting it in the right sub menu
- Selecting in the viewport is done by clicking LMB or by holding and pulling LMB. This can also be inversed with ctrl. One can also deselect all but the selected by alt clicking in the right sub menu. Other selection options are also located under the three lines at the top of the right sub menu.
- There are different mask types: By Mesh Names, by UV Tiles/ UDIM's
- The number in front of the geometry mask icon indicates the amount of objects that are visible in the mask
- Non destructive, so when one paint on a area and then disables it the painted data is not lost
- To exit, click on the layer
- With the hide/ ignore excluded geometry button in the top bar all other objects will be hidden from viewport and UV space (Alt + h)

### Color Id mask

### Black and white mask


# Layer stack order