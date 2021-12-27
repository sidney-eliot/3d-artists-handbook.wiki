## Ambient Occlusion
Ambient Occlusion or AO is a shading and rendering technique used to calculate how exposed each point in a scene is to ambient lighting
It shows subtle variations in lighting and helps your eyes detect surface details that would otherwise be washed out or unnoticeable. Softens the overall lighting in your scene if it's too bright.

<details>
<summary>Example</summary>

<img src="https://i.imgur.com/tdmMtT4.png" width="800">

No Ambient Occlusion

![No Ambient Occlusion](https://i.imgur.com/WkqM2Li.png)

Ambient Occlusion

![Ambient Occlusion](https://i.imgur.com/MkwP0Vn.png)

No Ambient Occlusion

![No Ambient Occlusionon](https://i.imgur.com/vdGTOET.png)

Ambient Occlusion

![Ambient Occlusion](https://i.imgur.com/z6Id944.png)
</details>

## Ray Tracing: Ray Traced Shadows/ Reflection/ Lighting
Ray Tracing is a rendering method that simulates the physical behavior of light rays. It allows accurate rendering of things like shadows, reflections, highlights, and bounced light. However ray tracing doesn't make everything better and sometimes it's good to turn off ray traced shadows and light and only keep ray traced reflections on.


<details>
<summary>Example</summary>

<img src="https://i.imgur.com/x9vLt9I.png" width="800">
<img src="https://i.imgur.com/N7phljH.png" width="800">
<p> Example of ray tracing making lighting and shadows worse</p>
<img src=https://i.imgur.com/bcqJDR8.png" width="800">

</details>

## Anisotropic Filtering
Anisotropic or AF is a method of enhancing the image quality of textures on surfaces that are at oblique viewing angles with respect to the camera
Like bilinear and trilinear filtering, anisotropic filtering eliminates aliasing effects.
<details>
<summary>Example</summary>

<img src="https://i.imgur.com/x1FPwwa.png">
</details>

## Screen Space Refraction
- Adds local reflections to the objects
- Helps Glass, plastic, water, and other transparent/translucent materials.
- Similar to screen space reflection. Screen Space Reflections and Ambient Occlusion are not compatible with Screen Space Refraction. And are disabled on surfaces that use it.


## Screen Space Reflection
A technique for reusing screen-space data to calculate reflections. Used for more subtle reflections like wet surfaces or puddles.

## Transparent and Translucent
- Transparent materials are air, water, clear glass, plastic wrap. With transparent objects almost all light passes directly through them. 
- Translucent materials are frosted glass, sunglasses, notebook paper lampshade. Translucent objects allow some light to travel through them. 
- Mostly one can't see whats behind translucent object but can clearly see whats behind transparent objects

## Bloom
Bloom or light bloom/ glow is a rendering technique to reproduce artifacts of real-world cameras. It produces fringes or feathers of light extending from the borders of bright areas in an image, contributing to the illusion of an extremely bright light overwhelming the camera or eye capturing the scene.

## Motion Blur
Portrays the illusion of speed or movement blurring the objects. Tends to remove temporal aliasing effects. Is also used in static renders.
Not having Motion Blur on can lead to more eye strain, and can even give you motion sickness. It can also  increase the visual quality.

## Lens Flare
<details>
<summary>Example</summary>

<img src="https://i.imgur.com/bRmiQYC.png" width="400">

</details>

## Subsurface Scattering
- Vital for fleshy characters

## Volumetric effects: Volumetric Lighting/ Fog 
- Volumetric Lighting or God Rays let's beams of light shining across the environment
  <details>
  <summary>Example</summary>

  <img src="https://i.imgur.com/awBOT8H.png" width="500">

  </details>

- Volumetric Fog is used for fog, clouds, dust, smoke, or any airborne material capable of partial occlusionand. Has a great synergy with Volumetric Lighting

## Chromatic Aberration
- When a lens fails to focus all the colors into a single point, causing an ever so slight color shift on the edges of some objects
- A color fringing or distortion
<details>
<summary>Example</summary>

<img src="https://i.imgur.com/ftXvlyB.png" width="700">

</details>

## Depth of Field
Blurs out things that are farther away from the focus point that is parented to camera at a defined distance. 
<details>
<summary>Example</summary>

<img src="https://i.imgur.com/VBovAic.png" width="700">

</details>

## DLSS
DLSS or Deep learning super sampling machine-learning and temporal image upscaling technology. Using deep learning to upscale lower-resolution images.
Only for Nvidia graphics cards.

## Anti-Aliasing
Removes aliasing effect. Aliasing is the appearance of jagged edges in a rasterized image (image rendered using pixels). Samples the pixels around the edges and uses them to blend away the appearance of jagged edges.

## Tilt Shift Camera
Used to get straight lines in renders. It can also be done in compositing but that's a worst case. To do it the camera has to be at an 90° angle, then change the shift amount on the desired axis in the camera tab.

Links:
- https://www.youtube.com/watch?v=OeAXYgMwbyw
- https://youtu.be/gvV5sINKnT8?t=102

<details>
<summary>Example</summary>
<img src="https://i.imgur.com/mu9BKud.png">
<img src="https://i.imgur.com/rn26Dwo.png">
<img src="https://i.imgur.com/QISDvat.png">
<img src="https://i.imgur.com/aNHOA12.png">



</details>
