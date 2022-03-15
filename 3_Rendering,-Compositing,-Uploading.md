# Rendering
## Where to render
- Blender
- Marmoset Toolbag
- Fusion
- Arnold
- Nuke

## Limitations
|-|Art Station User|Art Station Pro User|Sketchfab User|Youtube
|:-:|:-:|:-:|:-:|:-:
|Max size (mb)|10mb|||-
|Min res (px)|400x400|400x400||1x1
|Max res (px)|10000x10000|10000x10000||4000x4000(?)
|Max clip res (px)|2k|4k|-|-
|Max clip length (min)|1min|1min|-|-
|Max MarmosetViewer size (mb)|15|50||-
|Embeding YT link|yes|yes||-

## Resolutions
### Common Display types (16:9)
- 1920 x 1080 (2k/Full HD)
- 2560 x 1440 (QHD/WQHD)
- 3840 x 2160 (4k/Ultra HD)
- 7680 x 4320 (8k/Ultra HD)
- 15360 x 8640 (16k)

Try to not above 3840 × 2160 res for final art pieces, for showcases higher is fine.

### Triple image
Split render into 3 separate images to see more detail without having to zoom, and bypass file size/res limits.

- 5760 x 3240 (1920 x 1080 * 3)
- 7680 x 4320 (2560 x 1440 * 3)
- 5400 X 9600 (1800 x 3200 *3)
- 11520 x 6480 (3840 x 2160 * 3)

## Rendering in Blender
### Camera manager addon
https://blenderartists.org/t/render-button-camera-manager-for-blender-2-81-update-07-01-2020-v0-3-7/1159414

### Rendering all cameras with one click
- Make camera active camera (Ctrl + 0)
- Place marker at desired frame in timeline (M)
- Bind active camera to marker (Ctrl + B)
- Repeat for all cameras on following frames

### Blender Turntable Animation
||24fps|30fps|60fps
|:-:|:-:|:-:|:-:
|**4sec**|96f  |120f |240f
|**5sec**|120f |150f |300f
|**6sec**|144f |180f |360f
|**7sec**|168f |210f |420f
|**8sec**|192f |240f |480f

- Keyframe Interpolation Mode > Linear
- Start at frame 1 (???)

### Wireframe rendering
Best with marmoset viewer.
- mark edges as freestyle edges


### Eevee Render settings
####
- Background Transparency on
- Bloom off (only turn it off  right before rendering)

#### Color Management
|Setting|Value
|:-:|:-:
|Display Device|SRGB
|View Transform|Filmic (more realistic/ greater color range)
|Exposure|0
|Gamma|1
|Sequencer|sRGB/Linear

### Passes
|Passes|Use|Explanation
|:-:|:-:|:-:
|Combined|yes|All render passes
|Z/Depth|yes|Great for atmospherics/ volumetrics and object blending. Mist pass is the same as z/depth pass just that the z/depth pass is not configureable while the mist pass is. Mist pass depth adjustments in world panel, set start to 0m and depth to farthest point in scene. Also z/depth pass isn not anti aliased
|Mist|yes|" "
|Normal|no|
|Diffuse/Specular|yes/no|
|Volume Light||
|Transmittance|-|Only needed when using volumetrics
|Scatter|-|Only needed when using volumetrics
|Emission|yes|Makes adding post bloom very easy and acurate
|Environment|no|Very similar to alpha pass
|Shadow|yes|Making shadows softer, essential when blending many renders
|Ambient Occlusion|yes|Add depth to image
|Bloom|no|Good for underwater scenes
|Cryptomatte|no|

### Rendering output
|Setting|Value
|:-:|:-:
|Output path|Keep empty
|File Format|OpenEXR Multilayer
|Color|RGBA
|Color Depth|Float (Full)
|Codec|PIZ/ZIP(lossless) or DWAA (lossy), DWAA is one of the smallest image formats and looks almost identical to the lossless exr codecs


### Rendering (Bloom in compositing software)


### Rendering (Bloom in blender)

This is a viable way but I don't use it anymore and use the one above instead. This way adds the bloom in blender instead doing it in the compositing software.

<details>
<summary>Bloom in Blender</summary>



Take into consideration that working with EXR files especialy Multilayer EXR is very advanced (at the benefit of more artistic control) and should only be used if one is a bit more experienced.

- Toggle background transparency under Render>Film>Transparent
- Set render output as Open EXR with RGBA, Float (full), PIZ/ZIP/DWAA
- In the compositor output 2 exrs, one with the image with back background and one with transparency, like in this image (renders 2 exr files)
<details>
<summary>Node Setup</summary>
<img src="https://i.imgur.com/ru3WTmy.png" width="800">
</details>

- Pull the color exr into PS with default [EXR IO](https://www.exr-io.com/) settings and split alpha on
- Delete the A layer
- Then Pull in the alpha exr into PS with default [EXR IO](https://www.exr-io.com/) settings and split alpha off
- Now bring both together
- The color exr has to have Linear Dodge(Add) blendeing mode and has to be above the alpha exr
- Finaly Put a exposure adjustment layer at the top and make Gamma Correction 0.51, because this is a 32bit image photoshop will not be smart enough to make things look correctly so this layer allways has to be at the top

Extra Info: 
- Converting the image mode to 16bit will remove all exr features so while working it should stay at 32bit
- I've noticed that bloom can be more dominant than it was in the render

</details>



# Compositing
## Where to composite
- Photoshop
- Clip Studio Paint
- Blender

## Where to composite animations
- DaVinci Resolve (The fastest)
- Premiere
- Filmora


Photoshop is by far the best, however one needs the [EXR IO](https://www.exr-io.com/) pluggin when one want's to work with .exr images

## Adjustment layers

# Final export
- Make sure image is a JPG
- Make sure video is a 
- Wipe metadata
- Use export instead of save as
- Export as sRGB not as Embeded Color Profile



# Example of great model showcases
- https://www.artstation.com/artwork/31kvv
- https://www.artstation.com/artwork/B1PLOz
