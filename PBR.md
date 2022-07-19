## ℹ️ This page will be migrated into the glossary page

# The theory of physically-based rendering and shading

## Links
- [Adobe PBR Guide Part1](https://substance3d.adobe.com/tutorials/courses/the-pbr-guide-part-1)
- [Adobe PBR Guide Part2](https://substance3d.adobe.com/tutorials/courses/the-pbr-guide-part-2)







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