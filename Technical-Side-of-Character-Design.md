# Important conventions to follow
- Use A pose, it is the most neutral pose and the closet pose to industry standard rigs like the UE rig. T pose is also bad because it makes sculpting the shoulders very hard
- Make sure measurements are correct, around 1.7m for an average character (This will make shadows, physics and more more accurate. And has many other benefits)
- Make sure character is pointing to the front
- Work on the left side of the character (from the characters perspective) and mirror to the right, this helps with blender addons, marmoset skew painting and more. In ZBrush however work on the right side because of mirror and weld
- Keep center of model always at center of world. In 3D modeling applications this is easy, but in software like ZBrush it's a bit more of a challenge
- Keep entire base mesh and use hide modifier to remove parts
- Keep as many backups as possible of older versions of objects/ the entire file(storage is cheap, your time isn't)
- Consider using an empty called "WorldOrigin" as a world origin for all modifiers that need a central point like mirrors. This has many benefits, things like allowing for the origin to be not at the center and for use of multi mirrors. One can think of it as the root bone for rigging(Make sure to hide and disable this empty so it is never touched)








# Pitfalls to watch out for
- Always make sure to remove shrinkwrap offset before applying the modifier
- Always apply transforms when it makes sense (For example it is good practice apply scale before beveling if possible)
- Apply all mirrors before rigging

# Question to ask when doing a model for others
- What texture res
- Polycount budget
- Map types
- Texture dimensions, mostly 1x1 but sometimes games use different ratios
- If a base body below the armor is important (for switching outfits)





## Ultimate Workflow for everything


### Model Creation
Finish the model without caring about topology, however for modifiers to work well good topology still helps. While creating the model try keeping low/ non destructive versions of parts as a backup to safe time later on, but don't waste to much time with it. 

### Retopology
Retopologize the entire model. Deciding what detail to banish into the baked normal map is very hard and will be revisited in the baking part. Make sure to follow naming conventions. Lets say we have a sword the high made of 2 parts and the low retopo made of 1 part

- Sculpt body and head without any details as 2 separate Objects
- Retopologize body and head as one piece
- Use multires on base mesh and add details
- Bake add skin texture paint and other things that are on the bare body
- Bake a texture out of the multires and textures
- Make cloths, hair, eyes, jaw
- Rigging




# Resources


# Sort In


Links
- https://marmoset.co/posts/stylized-character-presentation-in-toolbag/
- https://marmoset.co/category/toolbag-tutorials/character/
- https://discover.therookies.co/2021/05/06/real-time-character-production-workflow-for-games/
- https://www.therookies.co/projects/26638
- https://www.therookies.co/projects/22802
- https://www.therookies.co/projects/28231
- https://www.therookies.co/projects/29411
- https://www.therookies.co/projects/24581
- https://www.therookies.co/projects/29502
- https://3dtotal.com/tutorials/t/3d-character-sculpting-a-guide#article-introduction
- https://marmoset.co/posts/level-up-your-character-presentation-with-animation-in-toolbag/
- https://80.lv/

other
- https://www.therookies.co/projects/24395

# Sort in 

- Have as much as logically possible merged together, to make rigging easy
- Have as little overlaying geo as possible, to avoid rigging issues