# Rendering
## Where to render
- Blender
- Marmoset Toolbag
- Fusion

## Limitations
|-|Art Station User|Art Station Pro User|Sketchfab User|Youtube
|:-:|:-:|:-:|:-:|:-:
|Max size (mb)|10mb|||-
|Min res (px)|400x400|400x400||1x1
|Max res (px)|10000x10000|10000x10000||4000x4000(?)
|Max clip length (min)|1min|1min|-|-
|Max MarmosetViewer size (mb)|15|50||-
|Embeding YT link|yes|yes||-

## Resolutions
### Common Display types
- 1920px x 1080px (Full HD)
- 2560px x 1440px (QHD)
- 3840px x 2160px (4k)
- 7680px x 4320px (8k)
- 15360px x 8640px (16k)

Try to not above 3840 × 2160 res for final art pieces, for showcases higher is fine.

### Triple image
Split render into 3 separate images to see more detail without having to zoom, and bypass file size/res limits.

- 5760 x 3240 (1920 x 1080 * 3)
- 7680 x 4320 (2560 x 1440 * 3)
- 11520 x 6480 (3840 x 2160 * 3)

## Rendering in Blender
### Camera managing addon
...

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

## Emi...
### Open exr + Open exr
- Have transparent background on
- In the compositor output 2 exrs, one with the image with back background and one with transparency
- In PS open the color image with: Split alpha on
- Delete the A layer
- Then open the alpha image with: Split alpha off
- Bring both together
- Color on top
- Color blend mode color doge (add)
- bit mode 16

investigate
- converting to 16 bit destroys exr function like exposure, related to problem
- why does 32bit exr look different(washed)
- try to do it with multilayer
- problem may be also related to using to much emis/bloom
- this solution is a fake solution
- works at lower bloom


https://i.imgur.com/ru3WTmy.png



# Compositing
## Where to composite
- Photoshop
- Clip Studio Paint
- Blender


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



<details>
<summary>Example</summary>
<img src="https://i.imgur.com/3QaTKJG.jpg" width="800">
<img src="https://i.imgur.com/0zzCoJO.jpg" width="800">
</details>
