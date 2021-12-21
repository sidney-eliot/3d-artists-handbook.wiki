# Workflow Summary
- Sculpt body and head without any details as 2 separate Objects
- Retopologize body and head as one piece
- Use multires on base mesh and add details
- Bake add skin texture paint and other things that are on the bare body
- Bake a texture out of the multires and textures
- Make cloths, hair, eyes, jaw
- Rigging
---
# Hair
## Particle System Hair
(Default Hair Particle System)

- Add part of head to vertex group
- Subdivide particle close to scalp with root select and +
- Change Number, Length and Segments
- Turn on B-spline
- In particle edit mode increase path size 
- While combing change distance and preserve root distance
(Distance: The distance to keep from the Emitter)

Children:
-Change Clump and roughness

## Hair Cards

## Stylized Hair
---
# Skin
## With Nodes
- Set Principled BSDF Sub Surface Scatter mode to Random Walk
- For Eevee turn on Subsurface refraction in the material settings

### Node Skin Method 1
1. Add Subsurface Scattering with noise
    <details>
    <summary>Nodes</summary>

    <img src="https://i.imgur.com/MCz7Yg6.png">
    </details>
2. Add base color texture
    <details>
    <summary>Nodes</summary>

    <img src="https://i.imgur.com/xHPRf4i.png">
    </details>
3. Add bump based off of base color
    <details>
    <summary>Nodes</summary>

    <img src="https://i.imgur.com/qdMmztX.png">
    </details>

4. Add roughness based off of base color
    <details>
    <summary>Nodes</summary>

    <img src="https://i.imgur.com/lYOiAm7.png">
    </details>

https://www.youtube.com/watch?v=tiuNm7ZD9qw&list=PLveghVPT3X7Yh8DqV-OySOLxzwQC_fQAu
### Node Skin Method 2
1. Create a vertex color and in vertex paint mode under Paint select Dirty Vertex Colors. Change the Blur iterations to something between 3 and 5.
    <details>
    <summary>Nodes</summary>

    <img src="https://i.imgur.com/G23Q9AQ.png">
    </details>

## Sculpted Skin