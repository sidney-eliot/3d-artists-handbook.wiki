# The theory of physically-based rendering and shading

## Light Ray
- In air light rays travel as straight lines

- A light ray that hits a surface is called the `incident ray` and the light that bounces of a surface is called the `reflected ray`

- When the light ray hits an `opaque surface` the `reflected angle` is the `same` as the `incidence angle`

- When a light ray hits opaque surface one of two events occur:
1. Incident light ray hit surface and `bounces off` in the same angle `(reflected light)`
2. The light ray `passes through` the surface in a straight line `(refracted light)`

- Absorption of the light ray doesn’t occur on the material surface

### Examples
```
Objects that reflect light: Polished metal, glass, water

Objects that refracture light: Lenses, prism
```
<img src="https://i.imgur.com/TdwyXUn.png" height="400">


## Absorption and Scattering (Transparency and Translucency)

- When traveling in an inhomogeneous medium(air) or translucent material, light can be absorbed or scattered
- Absorption: `Light intensity decreases`, direction of the ray doesn’t change
- Scattering: The ray direction changes randomly, doesn’t change its intensity 
ear is thin -> low absorption = ear catches light
- If there is no scattering and the absorption is low, rays can pass directly through
- The further light travels in such a medium/material, the more it is absorbed and/or scattered. Therefore, object thickness plays a large role in how much the light is absorbed or scattered
- A thickness map is used to define object thickness

### Examples
```
Objects that absorb light:

Objects that scatter light: dirty water

Objects that don’t scatter + absorb: Clear Water
```

<img src="https://i.imgur.com/teScq0C.png" height="250">


## Specular Reflection
- The more planar the surface is the more the incidence angle equals the reflected angle (law of reflection)
- Most surfaces are irregular
- Rougher surfaces have `larger highlights` and are `dimmer` and `less reflective`
- Smoother surfaces are `brighter` and `more reflective`


Examples
```
Smoother Objects: Polished metal, glass, water

Rougher Objects: Concrete, wood, leather
```

<img src="https://i.imgur.com/S3d4KwF.png" height="500">

## Diffuse Reflection
- Diffuse reflection is light that has been refracted
- Light ray hits surface, enters the object, is scattered multiple times and finally is refracted out of the object at the same point it enterd the object
- Most diffuse materials have high absorption so for the light to leave the object it can only travel(scatter) short distances within the object
- Materials with both high scattering and low absorption are called translucent or participating materials
- The outgoing direction of the ray is fairly independent of surface roughness and the incident direction
- Surface irregularities are referred to as roughness, smoothness, glossiness or 
micro-surface

Examples for diffuse objects
```
Objects with high scattering and high absorption:
Objects with high scattering and low absorption: Smoke, milk, skin, jade, marble, fog
```
<img src="https://i.imgur.com/zJ8fMq4.png" height="400">


## PBR metallic workflow
### Base Color Map
```
known as: Color, Base Color, Albedo , Metallic Albedo
contains: sRGB colors
controls: All the base colors
more info: Use multiply and hue/ Saturation value nodes
```
### Metallic Map
```
known as: Metallic, Metal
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
```
### Normal Map
```
known as: Normal
contains: RGB colors
controls: Each color controls the X,Y & Z axis
more info: Doesn’t alter geo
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
known as: AO, Ambient Occlusion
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
# The theory of physically-based rendering and shading

## Light Ray
- In air light rays travel as straight lines

- A light ray that hits a surface is called the `incident ray` and the light that bounces of a surface is called the `reflected ray`

- When the light ray hits an `opaque surface` the `reflected angle` is the `same` as the `incidence angle`

- When a light ray hits opaque surface one of two events occur:
1. Incident light ray hit surface and `bounces off` in the same angle `(reflected light)`
2. The light ray `passes through` the surface in a straight line `(refracted light)`

- Absorption of the light ray doesn’t occur on the material surface

### Examples
```
Objects that reflect light: Polished metal, glass, water

Objects that refracture light: Lenses, prism
```
<img src="https://i.imgur.com/TdwyXUn.png" height="400">


## Absorption and Scattering (Transparency and Translucency)

- When traveling in an inhomogeneous medium(air) or translucent material, light can be absorbed or scattered
- Absorption: `Light intensity decreases`, direction of the ray doesn’t change
- Scattering: The ray direction changes randomly, doesn’t change its intensity 
ear is thin -> low absorption = ear catches light
- If there is no scattering and the absorption is low, rays can pass directly through
- The further light travels in such a medium/material, the more it is absorbed and/or scattered. Therefore, object thickness plays a large role in how much the light is absorbed or scattered
- A thickness map is used to define object thickness

### Examples
```
Objects that absorb light:

Objects that scatter light: dirty water

Objects that don’t scatter + absorb: Clear Water
```

<img src="https://i.imgur.com/teScq0C.png" height="250">


## Specular Reflection
- The more planar the surface is the more the incidence angle equals the reflected angle (law of reflection)
- Most surfaces are irregular
- Rougher surfaces have `larger highlights` and are `dimmer` and `less reflective`
- Smoother surfaces are `brighter` and `more reflective`


Examples
```
Smoother Objects: Polished metal, glass, water

Rougher Objects: Concrete, wood, leather
```

<img src="https://i.imgur.com/S3d4KwF.png" height="500">

## Diffuse Reflection
- Diffuse reflection is light that has been refracted
- Light ray hits surface, enters the object, is scattered multiple times and finally is refracted out of the object at the same point it enterd the object
- Most diffuse materials have high absorption so for the light to leave the object it can only travel(scatter) short distances within the object
- Materials with both high scattering and low absorption are called translucent or participating materials
- The outgoing direction of the ray is fairly independent of surface roughness and the incident direction
- Surface irregularities are referred to as roughness, smoothness, glossiness or 
micro-surface

Examples for diffuse objects
```
Objects with high scattering and high absorption:
Objects with high scattering and low absorption: Smoke, milk, skin, jade, marble, fog
```
<img src="https://i.imgur.com/zJ8fMq4.png" height="400">


## PBR metallic workflow
### Base Color Map
```
known as: Color, Base Color, Albedo , Metallic Albedo
contains: sRGB colors
controls: All the base colors
more info: Use multiply and hue/ Saturation value nodes
```
### Metallic Map
```
known as: Metallic, Metal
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
```
### Normal Map
```
known as: Normal
contains: RGB colors
controls: Each color controls the X,Y & Z axis
more info: Doesn’t alter geo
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
known as: AO, Ambient Occlusion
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
<img src="https://i.imgur.com/WYEEBeo.png" height="400">

































