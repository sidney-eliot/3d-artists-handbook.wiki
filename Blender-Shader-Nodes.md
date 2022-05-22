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