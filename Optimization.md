# Links
- [Polycount/Optimization Article Links](http://wiki.polycount.com/wiki/PolygonCount#Typical_Triangle_Counts)
- [Beautiful, Yet Friendly Part 1](http://www.ericchadwick.com/examples/provost/byf1.html)
- [Beautiful, Yet Friendly Part 2](http://www.ericchadwick.com/examples/provost/byf2.html)


---

A Very Technical Side of Mesh Rendering:

- [GPU Performance for Game Artists](http://www.fragmentbuffer.com/gpu-performance-for-game-artists/)

# Performance (Framerate)
- Use as few materials as possible
- Use as few texture maps as possible. By using atlas maps to get many small items together in one texture/material/shader
- Batch a lot of small objects together on run time to reduce drawcall amount. (This has nothing to do with merging object in modeling software)
- 99% of the scene should use one and the same shader
- Don't use alpha. 99% of the stuff people use alpha for these days could be done with actual geometry and it would both look better and perform better
- Use as little transparent stuff as possible (fire for example needs it) 
- Clean poly flow will ensure better triangle strip generation. Which saves memory and transform time. Yes sometimes MORE geometry can result in less memory use and less performance loss if done right!
- Character mesh optimization has different rules than those environments (this is partially because world geometry is mostly static)

 
# Industry Examples (Characters)

- [Games polycount list 1](https://polycount.com/discussion/126662/triangle-counts-for-assets-from-various-videogames)
- [Games polycount list 2](https://polycount.com/discussion/141061/polycounts-in-next-gen-games-thread)


I didn't add platform because basically all are both PC and Console.

|Example|Texture Maps|Polycount(tris)/ LOD's|Map Channels/ Bit Depths|Links
|:-:|:-:|:-:|:-:|:-:
|Overwatch - Blizzard - 2016|4 LOD's: LOD 0 = 45k, LOD 1 = 22k, LOD 2 = 11k, LOD 3 = 5.5k. Plus around 15k for weapon|2k (Emissive is usually reduced to 1024 or 512) The same set is made for weapons at 1024x1024. Heroes with visible skin also get a blood map (24-bit RGB) that our skin shader uses to fake sub-surface scattering. All textures must be under 30MB after block compression|Color (24-bit RGB) + Ambient Occlusion (8-bit gray), combined into a 32-bit RGBA map. Specular (8-bit gray) + Roughness (8-bit gray), combined into a 16-bit map. Emissive (8-bit gray)|[Source](https://polycount.com/discussion/170394/technical-study-overwatch-image-heavy)
|Resident Evil Village - Capcom - 2021|Lady Dimitrescu is 350k. And the Duke is 300k
|League of Legend - Riot|
|Killzone Shadow Fall - Guerrilla Games - 2013|LOD1 = 40k, LOD7 = 150
|Call of Duty: Ghosts - 2013|LOD0 = 23k
|The Order 1886 - 2015|100k
|Rainbow Six Siege - 2015|40k|3 2k maps
|Street Fighter 5 - Capcom - 2016|80k (more than half of that in head)
|Dishonored 2 - Arcane Studio - 2016||||[Artstation](https://www.artstation.com/artwork/QwAqr)
|Final Fantasy 15 - Square Enix - 2016|100k per character of that 20k for hair|||[Source](http://gematsu.com/2014/12/final-fantasy-xv-detailed-famitsu)
|Nier: Automata - PlatinumGames - 2017|100k
|Horizon : Zero Dawn - Guerrilla Games - 2017|Thunderjaw = 550k, Alloy's Hair = 100k|||[Source](https://www.technobuffalo.com/horizon-zero-dawn-eyes-on-preview-post-post-apocalyptic), [Artstation](https://www.artstation.com/artwork/EDbk4)
|Fortnite - Epic Games - 2017|LOD0 = 23k
|Fractured Space - 2016|Spaceship = 30-280k
|Star Citizen|Spaceship = 30mil

# The Optimal Triangle Shape
The most optimal triangle shape is a triangle with all of it's sides having the same edge length.

So with that in mind, in theory the cap topology on the right is better. However the difference doesn't really matter that much and the latter topology takes more time.
![grafik](https://user-images.githubusercontent.com/85735034/179994320-92914b6a-d4cf-4416-8c36-30dbb8b8a8af.png)
