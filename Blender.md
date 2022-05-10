# Performance
- Turn off statistics (surprisingly grants big boost)
- When possible apply modifier
- When sculpting use multires modifier
- Disable objects from viewport (display symbol)
- Don't overdue it with subD levels and rather increase render subD levels

# Blender Texture Map Node Setup
Mostly you will want flat materials (textures that don't manipulate the mesh), however sometimes one wants the textures to manipulate the mesh. The following 3 textures node setups are in blender.

### Flat Material
<img src="https://i.imgur.com/WYEEBeo.png" height="600">

### Geometry displacement material
```
Base Color map -> Principled BSDF
Metallic map -> “
Roughness map -> “
Normal map -> “
Subdivide mesh
Add displace modifier (select the height map and change strength)
```
Extra Cycles setting: Materials Properties>Settings>Displacement


### Geometry displacement material with a height map
```
Base Color map -> Principled BSDF
Metallic map -> “
Roughness map -> “
Normal map -> “
Height map -> Displacement node -> Material Output 
Subdivide mesh
```
Extra Cycles setting: Materials Properties>Settings>Displacement

# Blender Color Spacees
```
sRGB:
```
```
Raw:
```
```
Non-Color:
- Used for images that don't actually contain color data
```
```
Linear ACES:
```
```
Linear:
- Used for EXR images
- Best for rendering and compositing
- Corresponds more closely to nature
- Do not directly correspond to human perception/ display devices
```
```
Filmic Log
```

---

# Problem Fixes
### Mirror not mirroring
- Make sure origin is set correctly
- Try changing clipping and merge mirror setting
- Apply transforms

### Zooming in issue
- Switch to Orthographic View
- Use View Frame Selected

### Bevel behaving strangely
- Apply Scale
- Face isn't a quad
- Face normal rotation is wrong
- Turn of cavity in viewport shading options

### Array not working with empty as reference
- Apply Location
- To perform a circle rotation array both the object and empty need to share the same origin

### Bad shading
- Shade smooth
- Turn on auto smooth/ change degree amount (Object Data Properties: Normals>Auto Smooth)
- Average face Area (Alt + N)
- Make sure normals are facing the correct direction
- Use weighted normal modifier
- Use data transfer modifier
- Use Hard Ops Sharpen

### Curve Problems
In Viewport Overlays set Handles to all and turn on Normals