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

# Blender Color Space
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