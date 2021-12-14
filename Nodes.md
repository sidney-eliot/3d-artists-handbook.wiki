# Standalone nodes
### Principled BSDF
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

### Principled Glossy
Used for metals, mirrors and plastic

### Principled Diffuse



### Principled Hair BSDF
- Allways use for hair

### Emission
- Used for lights and emissive objects

### Principled Specular
- Uses the old specular workflow



# Other nodes
### Mix Shader
- Takes to shaders and decides which is used more or less
- Works with black and white data for example Fresnel node

### Fresnel

### Principled Volume
- Used for smoke

### Subsurface Scattering
- Used for skin, wacs, marble, milk

### Gradient Texture

### Image Texture
- Used to project a video or image to a surface

### Noise Texture

### Bright/ Contrast

### Hue Saturation Value

### Invert

### RGB Curves
- Color rorrect R/G/B channels

### Mapping
- Change Location/Rotation/Scale of Texture on model

## Converter Nodes

### Clamp
- Set minimum and maximum values
- Used for when exaple the darks are to dark, one can clamp the lowest dark value

### Color Ramp
-

### Seperate RGB/ Combine RGB
- Allows one to remove a color channel or manipulate a single color channel

### Seperate HSV/ Combine HSV

### Math
- Used for conversion of values