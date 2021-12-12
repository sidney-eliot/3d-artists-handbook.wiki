## Factors: 
Bit Depth:
- Determines how much information the image can actually hold, which directly influences the dynamic range your image can have. OpenEXR and Radiance HDR can store 32-bit per pixel in each channel, whereas JPEG has only 8-bit. Naturally if you render the frames you don't want to discard a majority of the information, therefore a higher bit depth is desirable. 

Compression:
- Compression speeds up save times. Compression can be lossless or lossy. Lossless allows to reconstruct the original values as is. Lossy compression leverages that the human perception doesn't notice slight quality degradation. It can therefore reach higher compression ratios. Lossless vs lossy does not influence the save speed. The speed of saving the image is also depending on the size of it. 

So lossless compression, a high (enough) compression ratio and fast encoding would therefore be preferable. Lossy makes sense to use if size is important and quality loss isn't a concern.


Alpha:

No Alpha (Occlusion/ Transparency)

Unassociated alpha (also called straight alpha):
- Can't model pixels that are simultaneously emissive and semi-transparent

Associated alpha (also called premultiplied alpha):
- Can store pixels that are simultaneously emissive and semi-transparent
- Suitable for VFX/Compositing



Encoding Performance:
- d

```
EXR(OpenEXR):
- No data loss(scene)
- Stores image in linear color space
- Suitable to store renders that can later be composited
- OpenEXR associated alpha
- Supports 32-bit depth
- Lossless and lossy codecs
- Associated alpha
- Stores all render passes
- Best for compositing 
- Best lossless codec is PIZ and best lossy codec is DWAA. PIZ saves twice as fast as PXR24 but is 5 times as big.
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
```
DDS
```
```
TIF
```
```
BMP
```

Save Speeds (8k)
PNG 150 sec
TGA
EXR Radiance 0.5 sec

Save Sizes (16k)
PNG 650mb (compression 100)
Open EXR 350mb (PIZ lossless)
Open EXR 100mb (DWAA lossy)
Tiff 600mb
JPEG 100mb
HDR Radiance 400mb
BMP 400mb

LINKS
https://blender.stackexchange.com/questions/148231/what-image-format-encodes-the-fastest-or-at-least-faster-png-is-too-slow
https://devtalk.blender.org/t/why-are-there-options-for-non-color-and-raw-color-spaces-for-image-textures-arent-they-the-same/9991/8
https://www.exr-io.com/features/