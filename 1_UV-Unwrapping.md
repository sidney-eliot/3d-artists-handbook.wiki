# Info
UV Unwrapping is best in blender, by far. When UV unwrapping always use UV checker maps to better see distortion. Make sure that every part of he model that shares the same atlas texture map has the same UV checker map size.

# Placing seams

# UV Unwrapping addon
## UV Pack Master 
### General
- Enable Heuristic for better pack results
- Click validate UVs to find UV errors

### Stack same meshes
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

## UV Squares
Straightens out quad UV strips at the cost of small distortion.
Allows one to fit UVs more tightly together and makes UV unwraps look better. It's often also needed for specific textures(patterns) that should appear correctly on the object.