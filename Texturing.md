

## Importing to Substance Painter
Start by creating a new file.
  - Document resolution defines the default texture resolution an can be changed at any time
  - Normal map type mostly should be OpenGL but full list is [here](https://www.marcelvanduijn.com/tutorials/programs-normal-map-opengl-or-directx/). 

      (**Support for Both**: Blender, Substance, IClone | **OpenGL**: Maya, Marmoset, Unity, ZBrush | **DirectX**: Unreal
  - If the maps where baked in another software they can be selected here or added later
  - If one uses UDIMs the setting must be toggled here

## Quick Bake maps
After importing the model into substance the maps need to be baked so materials can use them. In the baking menu make sure to change the Color ID map to Vertex Colors or Material Color. Also disable all maps that have already been baked in marmoset.

## Texturing