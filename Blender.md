# Increase Performance
- Turn off statistics (surprisingly grants big boost)
- When possible apply modifier
- When sculpting use multires modifier
- Disable objects from viewport (display symbol)
- Don't overdue it with subD levels and rather increase render subD levels

# Clean up interface
- Window>Toggle Windowed Fullscreen
- Ctrl + Space
- N
- T
- Viewport Gizmos>Navigate
- Viewport Overlays > Text Info
- Right click on header to disable parts at the top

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



If one plans on baking the textures in other software which one should, then **STAY AWAY FROM BLENDER SHADER NODES**. Because except for if one want's to bake inside blender there is currently no way of exporting blenders shader nodes to proper baking software.

# Principled nodes(Standalone)
### Principled BSDF
<details>
<summary>Expand</summary>

This node is also know as a x and uses the metallic workflow. By combining other nodes this node can be almost totally recreated.
- Base Color -> Color
- Subsurface -> Subsurface scattering
- Metallic -> Metalness
- Specular -> How much refelction is possible
- Specular Tint ->
- Roughness -> Increrase/decrease sharpness of light refelction
- Anisotropic -> Amount of anisotropy for specular reflection. Higher values give elongated highlights along the tangent direction (Cycles only)
- Anisotropic Rotation -> Rotates the direction of anisotropy (Cycles only)
- Sheen -> For cloth like materials near edges
- Clearcoat -> Adds glossy specular layer ontop of everything (used for car/ boat paint)
- IOR - > Index of refraction for transmission
- Transmission -> turn material in glass like object
- Emission/ Emission Strength -> The color and strength of the emitted light (bloom needs to be enabled for this to work properly)
- Alpha -> Transparency/Opacity/Alpha (not translucency)
- Normal -> 
- Clearcoat Normal -> Controls the normals of the Clearcoat layer
- Tangent -> Controls the tangent for the Anisotropic layer
![image](https://user-images.githubusercontent.com/85735034/127783221-c8f4deda-9cb5-4e93-86fd-b0e5f0d02ce1.png)

</details>

### Principled Glossy
Used for metals, mirrors and plastic

### Principled Diffuse

### Principled Hair BSDF
- Allways use for hair

### Emission
- Used for lights and emissive objects

### Principled Specular
- Uses the old specular workflow

### Principled Volume
- Used for smoke


# Color Correction
### Bright/ Contrast

### Hue Saturation Value

### RGB Curves
- Color rorrect R/G/B channels

### Color Ramp

# Channel Converter
### Seperate RGB/ Combine RGB
- Allows one to remove a color channel or manipulate a single color channel

### Seperate HSV/ Combine HSV

### Seperate XYZ/ Combine XYZ

# Math
### Clamp
- Set minimum and maximum values
- Used for when exaple the darks are to dark, one can clamp the lowest dark value

### Math
- Used for conversion of values

# Other interesting nodes

### Noise Maps
### Texture Maps
### Fresnel

# Materials
### Glass
<details>
<summary>Glass</summary>

### Glass (Eevee)
- Render settings: Screen Space Reflection, Refraction and Half Res Trace
- Material settings: Alpha Hashed for both modes, Screen Space Refraction, Refraction Depth and Backface Culling off.

## Glass (Cycles)

</details>