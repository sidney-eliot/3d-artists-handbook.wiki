# Important conventions to follow
- Use A pose
- Keep entire base mesh and use hide modifier to remove parts
- Have as much as logically possible merged together, to make rigging easy
- Apply all mirrors before rigging
- Have as little overlaying geo as possible, to avoid rigging issues
- Make sure measurements are correct, around 1.7m for an average character (This will make shadows, physics,... more accurate. And has many other benefits)
- Make sure character is pointing to the front
- Keep as many backups as possible of older versions of objects
- Work on the right side  of the model and mirror to the left, this helps with blender addons, marmoset skew painting and more
- Keep center of model always at center of world. In 3D modeling applications this is easy, but in software like Zbrush this is allot harder
- Use an empty called "WorldOrigin" as a world origin for all modifiers that need a central point like mirrors. This has many benefits, things like allowing for the origin to be not at the center and for use of multi mirrors. One can think of it as the root bone for rigging(Make sure to hide and disable this empty so it is never touched)
- Always make sure to remove shrinkwrap offset before applying the mod

# Question to ask when doing a model for others
- What texture res
- Polycount budget
- Map types
- Texture dimensions, mostly 1x1 but sometimes games use different ratios

# Sort In
## Workflow 1
- Sculpt body and head without any details as 2 separate Objects
- Retopologize body and head as one piece
- Use multires on base mesh and add details
- Bake add skin texture paint and other things that are on the bare body
- Bake a texture out of the multires and textures
- Make cloths, hair, eyes, jaw
- Rigging

## Workflow 2
### Model Creation
Finish the model without caring about topology, however for modifiers to work well good topology still helps. While creating the model try keeping low/ non destructive versions of parts as a backup to safe time later on, but don't waste to much time with it. 

### Retopology
Retopologize the entire model. Deciding what detail to banish into the baked normal map is very hard and will be revisited in the baking part. Make sure to follow naming conventions. Lets say we have a sword the high made of 2 parts and the low retopo made of 1 part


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

# Sort in



other
- https://www.therookies.co/projects/24395