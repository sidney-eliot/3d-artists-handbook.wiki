# All Methods
- [Hair Cards](https://github.com/Epicrex/3DArtistsHandbook/wiki/Hair/#hair-cards)
- [Curve Hair](https://github.com/Epicrex/3DArtistsHandbook/wiki/Hair/#stylized-hair-curves-arrays)
- [Sculpted Hair](https://github.com/Epicrex/3DArtistsHandbook/wiki/Hair/#sculpted-hair)
- [Particle System Hair](https://github.com/Epicrex/3DArtistsHandbook/wiki/Hair/#particle-sytem-hair)

# HAIR CARDS
## About Hair Cards
Hair cards, is a hair method where texture maps of hair strands are mapped to a flat hair mesh(including different passes like normals). These textures are then added to planes per material and the planes are then subdivided.

Hair cards are great for games because of it's low topology count and working well with physics/ animation. Used for both super realistic and stylized hair.

### Poly Count
Vastly depends on hair style, can range from 1k tris to 10k tris. And in horizon alloys hair has 100k tris.

### Industry Examples

## Creating Hair Cards

<details>
<summary>Creating Hair Cards</summary>

### Different Ways To Make Hair
There are a couple of ways of getting hair cards. The easiest is to look for pre made ones. Another good way is to use software like [Hair strand Designer](https://www.artstation.com/marketplace/p/j7PY/hair-strand-designer-v1-67-5-full-perpetual-license-free-demo-and-sample-set). Software like this creates all different maps for you. The last and most time costly way is to use particle systems to create hair and then to render some of the maps and use PS or other software to generate the others.

### What To Put On The Hair Card
The hair card contains the hair but also eyebrows and eyelashes.
For hair strands there should be following:
- (1) **Main Hard**
- (2) **Big Breakup**
- (2) **Small Breakup**
- (2) **Transitional Hair** (At the borders, helps connect hair to head)
- (1-2) **FLyAways** (Wild hair strands, help break silhouette)
- (0-1) **Scalp Card** (This is optional because the scalp can also be baked into the head texture, but if you want areas where one sees no hair and directly the skin or want to be more flexible, go with scalp card instead of texture bake)

[Hair card types/ breakup](https://youtu.be/tiuNm7ZD9qw?list=PLveghVPT3X7Yh8DqV-OySOLxzwQC_fQAu&t=153)

### Needed Texture Maps
The textures that are most essential are: Alpha, Color, Normal, AO, Gradient

<details>
<summary>All hair textures maps explained</summary>

<img src="https://i.imgur.com/lSjmzl3.png">

### Mask
Decides which parts of the hair are rendered and which not(so only black and white texture map). In blender this would be alpha clip and in unreal masked blend. This is the best alpha mode performance wise.

### Alpha
Decides which parts of the hair are rendered and which not however the difference to the mask being that here values between black and white accepted. In blender this would be alpha hashed and in unreal translucent blend.

### Mask and Alpha synergy
There is no way of getting around using an alpha texture however one can make the performance better by also making a mask texture. The mask texture then exclude a good amount of the texture from being rendered which would have used extra performance. 

--- 

### Color (length)
For albedo color

### Color (group)


### ID grayscale


### ID color


### Gradient
Also often referred to as root and is responsible for giving the hair gradients that run from the root to the tip

---

### Normal
Explained in texture page.

### AO
Adds shadows into crevices and to those spots where shadows should be

### Depth
Can be used for parallax displacement mapping to give the hair more depth, or just like AO add a tint for some general depth for better performance than AO but not looking as good.


### Flow
2D vector maps similar to normal maps. However, unlike normal maps, the data is not representing a surface normal but instead a general flow from one direction to another. This can create many effects, but for hair it's used for anisotropy highlights.


</details>

### Things To Check Before Rendering
- Use a clean studio HDRI and no other light sources. Rotate the HDRI so that the main light source is coming from the other side of the camera
- Make sure the camera resolution is 2048 x 2048 or 4096 x 4096
- Render with the correct image extension (more about that [here](https://github.com/Epicrex/3DArtistsHandbook/wiki/0.4_Texture-Maps_Theory))
- Do not render with transparent background (the alpha texture is for that)
- Try to keep the render settings high
- In Blender use Cycles. In Maya use Renderman or Arnlod
- Make sure to turn off all form of color correction (Blender: Color Management, Compositor)
- Place a flat colored neutral gray(#7F7F7F) background behind the hair (this is done to help the anti-aliasing by bouncing softer light and thus producing crisper edges)

<details>
<summary>Links</summary>

- [Rendering setup procedurally (Daniel Bystedt)](https://youtu.be/oqjKMd9CYI4?list=PLveghVPT3X7Yh8DqV-OySOLxzwQC_fQAu&t=1297)
- [Rendering setup](https://youtu.be/db7Xfg_oSYE?list=PLveghVPT3X7Yh8DqV-OySOLxzwQC_fQAu&t=735)
- [Rendering setup](https://www.youtube.com/watch?v=_WbNUly6EYM&list=PLveghVPT3X7Yh8DqV-OySOLxzwQC_fQAu&index=18)
</details>


### Creating The Different Texture Maps
- [Creating maps](https://youtu.be/tiuNm7ZD9qw?list=PLveghVPT3X7Yh8DqV-OySOLxzwQC_fQAu&t=1015)
- [Creating maps Substance Painter](https://youtu.be/6xBMcnx2Kkk?list=PLveghVPT3X7Yh8DqV-OySOLxzwQC_fQAu&t=120)
- [Full Process](https://www.youtube.com/watch?v=u6IP74f8pBo&list=PLveghVPT3X7Yh8DqV-OySOLxzwQC_fQAu&index=32)

</details>

## Placing Hair Cards

<details>
<summary>Placing Hair Cards</summary>

<details>
<summary>Texture map setup in Blender</summary>

- Roughness: Color map > Color Ramp > P. BSDF
- Alpha: Alpha map(Alpha plug) > P. BSDF (Blend Mode and Shadow Mode to Alpha Hashed)
</details>

<details>
<summary>Texture map setup in Marmoset</summary>

</details>

<details>
<summary>Texture map setup in Unreal</summary>

</details>

### Placing Strategies
- It often helps to sculp a sphere of the rough shape of the hairstyle to be able to place the hair cards easier
- Start with a base to cover the scalp and then start designing the hair. Another way to do this to bake hair into the head texture map so that the scalp is not bare skin
- When placing the hair it is fine to move the hair both in object and edit mode
- When placing the hair card slowly start adding loops horizontally and vertical. Curving the mesh around the head is important and makes this method really look good, flat hair card meshes will result in bad looking hair

### Things to watch out for
- Use as much of the hair strand as possible
- Watch out that when moving the vertices you don't move them in UV space, in blender sliding verts would do this and should thus be avoided
- Never extrude the hair card only add new detail in with loop cuts
- Keep a UV window open and try to make all faces in UV space have equal sizes
- Try to have hair cards not clip through each other

</details>


# STYLIZED HAIR (Curves/ Arrays)
## About
## How to use
<details>
<summary>How to use</summary>

- To control the hair one can use bezier curves or path curves
- Enable Curve Handles
- Add Circle Curve rotate on x by 90° (When scaling apply scale, but do not apply rotation or location)
- Set bevel profile to the circle curve under curve Object Data Tab>Geometry>Bevel>Object
- To change the hair shape edit the circle curve in edit mode
- Ctrl + T to change rotation, Alt + S to change scale, Alt + S + 0 for perfect tip
- Lower Curve and circle curve resolution to around 3 and use sub d mod on the hair curve
- Make sure to use resolution increase instead of subD on Bevel Profile object for hair curve

</details>

# SCULPTED HAIR
## About sculpted hair
## How to use
# PARTICLE SYTEM HAIR
## About Particle Hair
Particle Hair can be very time consuming and frustrating to make, as well as no being the best option for games. However it is useful for making hair cards. Particle hair is great if the hair will be involved in allot of physics actions like wind blowing around the hair.

Following software support particle hair: Blender, Marmoset Toolbag (XGen), Maya(XGen), Unreal Engine

## Particle hair in blender

<details>
<summary>Particle hair in blender</summary>

- Add part of head to vertex group
- Subdivide particle close to scalp with root select and +
- Change Number, Length and Segments
- Turn on B-spline
- In particle edit mode increase path size 
- While combing change distance and preserve root distance
(Distance: The distance to keep from the Emitter)

Children:
- Change Clump and roughness

</details>

# Links
<details>
<summary>Videos</summary>

- [Playlist](https://www.youtube.com/playlist?list=PLveghVPT3X7Yh8DqV-OySOLxzwQC_fQAu)
- https://www.youtube.com/watch?v=tiuNm7ZD9qw&list=PLveghVPT3X7Yh8DqV-OySOLxzwQC_fQAu
</details>
<details>
<summary>Finished hair styles</summary>

- https://blendermarket.com/products/35-hair-cards-for-blender-blend-files-

</details>