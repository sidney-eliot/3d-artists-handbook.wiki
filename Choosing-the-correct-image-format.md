Best formats:
Open EXR:
- HDR and linear
- Small size
- Premultiplied Alpha
- 16 Bit(acceptable quality and increases render times) | 32 bit
PIZ lossles compression | DWAA lossy compression

TGA: 
- Not HDR nor linear
- Small size
- Straight Alpha
16 bit includes RGB channels (acceptable quality and increases render times) | 24 Bit includes RGBA channels | 32 bit includes RGB channels
Raw (no compression) | Lossless REL compression (works best on logos and cartoons)



## Factors: 
### Bit Depth:
- Determines how much information the image can actually hold, which directly influences the dynamic range your image can have. Naturally if you render the frames you don't want to discard a majority of the information, therefore a higher bit depth is desirable. 

### Compression/ Encoding Performance:
- Compression speeds up save times. Compression can be lossless or lossy. Lossless allows to reconstruct the original values as is. Lossy compression leverages that the human perception doesn't notice slight quality degradation. It can therefore reach higher compression ratios. Lossless vs lossy does not influence the save speed.

So lossless compression, a high (enough) compression ratio and fast encoding would therefore be preferable. Lossy makes sense to use if size is important and quality loss isn't a concern.


### Alpha (Occlusion/ Transparency/ Opacity):
Unassociated alpha (also called straight alpha or unmatted alpha):
- Can't model pixels that are simultaneously emissive and semi-transparent

Associated alpha (also called premultiplied alpha or matted alpha):
- Can store pixels that are simultaneously emissive and semi-transparent
- Suitable for VFX/Compositing

## Comparison
<img src="https://i.imgur.com/9KgTJ1c.png">

https://i.imgur.com/9KgTJ1c.png

## Conclusion:

For all where size is not important but quality is:
- Open EXR (PIZ)

For all where size is not important but quality is:
- Open EXR (DWAA)

Non game stuff where size is not important but quality is:
- Open EXR (PIZ)

Games where quality is not important but size is:

Games where size is not important but quality is:




## LINKS
https://blender.stackexchange.com/questions/148231/what-image-format-encodes-the-fastest-or-at-least-faster-png-is-too-slow

https://devtalk.blender.org/t/why-are-there-options-for-non-color-and-raw-color-spaces-for-image-textures-arent-they-the-same/9991/8

https://www.exr-io.com/features/

https://www.pluralsight.com/blog/film-games/vfx-file-formats-you-need-to-know