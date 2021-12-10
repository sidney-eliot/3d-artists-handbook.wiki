## File Formats
Factors: 
Bit Depth
Compression
Alpha (Straight vs. Premultiplied)
Encoding Performance

```
EXR(OpenEXR):
- No data loss(scene)
- Stores image in linear color space
- Suitable to store renders that can later be composited
```
```
HDR
```
```
PNG
```
```
JPG
```
```
TGA
```

## Color Space
```
sRGB:
```
```
Raw:
```
```
Non-Color:
- Use for images that don't actually contain color data.
```
```
Linear ACES:
```
```
Linear:
- Used for EXR
- Best for rendering and compositing
- Corresponds more closely to nature
- Do not directly correspond to human perception/ display devices
```
```
Filmic Log
```

## Texture maps
These textures are for the PBR metallic workflow. This texture workflow has replaced the outdated specular workflow. The specular workflow should not be used however when using materials one can still come across this outdated workflow so it isn't bad to know how it works, it also is quite easy to convert a specular workflow material to a metallic workflow material.

### Base Color Map
```
known as: Color, Base Color, Albedo, Diffuse , Metallic Albedo
contains: sRGB colors
controls: All the base colors
more info: Use multiply and hue/ Saturation value nodes
```
### Metallic Map
```
known as: Metallic, Metalness, Metal
contains: black(0) to white(255) (gray scale)
controls: Reflectiveness
more info: White is fully metallic and black is not metallic  
```
### Roughness Map
```
known as: Roughness, Glossy(inverted), Smoothness(inverted), Micro Surface  
contains: Black(0) to white(255) (gray scale)
controls:
more info: White is rough and black is shiny
color space: Non-color
```
### Normal Map
```
known as: Normal
contains: Vectors and Offsets
controls: Vectors control the X,Y & Z axis
more info: Fakes geo displacement
```
### Height Map
```
known as: Height, Displacement, Bump
contains: Black(0) to white(255) (gray scale)
controls: High and low points of geometry
more info: Modifies geo, needs high poly geo, often combined with normal map
```
### Ambient Occlusion Map
```
known as: AO, Ambient Occlusion, Occlusion
contains: 
controls: Lighting info
more info: Used in game engines, the AO map can be combined with he albedo map 
```
### OTHER MAPS
### Bump Map
```
contains: Black(0) to white(255) (gray scale)
controls: 
more info: Outdated map, Black is lowest point of geo and white is peak of the geo, doesn’t alter geo, a worse version of normal map(using only gray scale instead of RGB 3d space colors)
```
### Diffuse Map
```
known as: Diffuse, Diffuse Albedo
controls: All base colors and shading
more info: Outdated map, was split into Albedo map and ambient occlusion map
```
### Specular
```
more info: Outdated map, was used with the specular workflow which has been retired by the metallic workflow
```

---

# Texture map node setup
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

---

# The making of texture maps
Res: 512, 1024, 2048, 4096, 8192, 16384

- Painting: Substance Painter, Quixel Mixer, Marmoset Toolbag, 3D Coat, PS/CSP/..., Blender texture painting
- Procedural: Substance Designer, Blender nodes, Material Maker
- Other: Materialize, Marmoset Toolbag

### Making Base Color Map using a photograph
The color map should not contain any shadows or ambient occlusion. Every photograph contains this so the first step is to remove them.

<details>
<summary>Example</summary>

Left Bad | Right Good

<img src="https://i.imgur.com/xuSHJsS.jpg" height="250">
</details>

#### Removal method 1
- Make an inverted Luminance Map of the Image, Desaturate it and invert it.
- Clone the layer and use the “Soft Light” blend mode on that layer.

#### Removal  method 2

### Making Base Color Map
- Chose a resolution (that has a factor of 2: 1, 2, 4,...)
- UV wnwrap the object
