# Texture Maps
## Overview
These textures are for the PBR metallic workflow. This texture workflow has replaced the outdated specular workflow. The specular workflow should not be used however when using materials one can still come across this outdated workflow so it isn't bad to know how it works, it also is quite easy to convert a specular workflow material to a metallic workflow material.

### Base Color Map
```
known as: Color, Base Color, Albedo, Diffuse
contains: sRGB colors
controls: All the base colors
more info: Use multiply and hue/ Saturation value nodes
color space: sRGB
```
### Metallic Map
```
known as: Metallic, Metalness, Metal
contains: black(0) to white(255) (gray scale)
controls: Reflectiveness
more info: White is fully metallic and black is not metallic
color space:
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
controls: Controls the Normals X,Y & Z(vector) values per pixel 
more info: Alters the shading and thus can fake detail
color space: Linear, Non-color
```
### Bump Map
```
known as: Height, Displacement, Bump
contains: Black(0) to white(255) (gray scale)
controls: High and low points of geometry(white high, black low)
more info: Has 3 workflows. 1 Bump Normal, 2 Bump Sub D, 3 Bump displacement. 1 Best performance but flat, 2 worse performance alters geo, 3 alters geo looks best but terrible render times. Can be combined with normal map. Only use when making displacement through mixing noise.
https://youtu.be/_dU3DONwSzU
```
### Ambient Occlusion Map
```
known as: AO, Ambient Occlusion, Occlusion
contains: 
controls: Lighting info
more info: Used in game engines, the AO map can be combined with he albedo map 
```
## OTHER MAPS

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
### Opacity
```
known as: Opacity, Alpha, Transparency
controls: Alpha black is transparent and white is opaque or when the texture has alpha then alpha is transparent and no alpha is opaque.
more info:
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

### Making Base Color Map using a photography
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

# Color Space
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