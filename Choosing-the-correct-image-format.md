## Factors: 
Bit Depth:
- Determines how much information the image can actually hold, which directly influences the dynamic range your image can have. OpenEXR and Radiance HDR can store 32-bit per pixel in each channel, whereas JPEG has only 8-bit. Naturally if you render the frames you don't want to discard a majority of the information, therefore a higher bit depth is desirable. 

Compression:
- Compression speeds up save times. Compression can be lossless or lossy. Lossless allows to reconstruct the original values as is. Lossy compression leverages that the human perception doesn't notice slight quality degradation. It can therefore reach higher compression ratios. Lossless vs lossy does not influence the save speed. The speed of saving the image is also depending on the size of it. 

So lossless compression, a high (enough) compression ratio and fast encoding would therefore be preferable. Lossy makes sense to use if size is important and quality loss isn't a concern.

Alpha (Straight vs. Premultiplied):
- Another area where image formats differ is the alpha. Some image formats don't support it at all and those that do use either unassociated alpha (also called straight alpha) or associated alpha (also called premultiplied alpha). ,. While unassociated alpha allows to store occlusion ("transparency") it cannot model pixels that are simultaneously emissive and semi-transparent which associated alpha can. This is why the latter is suitable for VFX/Compositing and the others are not. For more information see the following answer by Troy Sobotka.

Encoding Performance:
- d

```
EXR(OpenEXR):
- No data loss(scene)
- Stores image in linear color space
- Suitable to store renders that can later be composited
- OpenEXR associated alpha
```
```
HDR (Radiance HDR):
```
```
PNG
-  PNG, as you noticed, is notoriously slow and has a poor compression ratio.
-  PNG uses unassociated alpha
```
```
JPG
```
```
TGA
```
```
JPEG
- JPEG for instance doesn't have an alpha channel,
```
DDS
```
TIF
```
BMP
```



LINKS
https://blender.stackexchange.com/questions/148231/what-image-format-encodes-the-fastest-or-at-least-faster-png-is-too-slow
https://devtalk.blender.org/t/why-are-there-options-for-non-color-and-raw-color-spaces-for-image-textures-arent-they-the-same/9991/8
https://www.exr-io.com/features/