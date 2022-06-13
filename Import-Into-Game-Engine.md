# Overview

# Important notes
- One Skeleton/ Rig can be used for many models

# Export Character
1. Make sure rig is called "Root"
2. Select entire control rig and all connected objects
3. Export as fbx. Make sure to enable "Only Deform bones", disable "Bake Animations", disable "Add Leaf Bones" and set "Smoothing Mode" to "Face"

# Import Character into Unreal
- Enable "Skeletal Mesh", enable "Import Mesh", disable "Import Animations", don't select a skeleton

# Export Character Animation
1. Go in NLA view and make sure under the rig, all actions are pushed into the NLA strip. Check all boxes and uncheck all stars

2. Select entire control rig and all connected objects
3. Export as fbx. Make sure to enable "Only Deform bones", enable "Bake Animations", disable "Add Leaf Bones", enable "NLA Strips" and disable "All Actions"

# Import Character Animation into Unreal
- Enable "Skeletal Mesh", enable "Import Mesh", enable "Import Animations", select the correct skeleton




# Links

- [Skelton System Explainded](https://www.youtube.com/watch?v=FDbpHamn2eY)
- https://www.youtube.com/watch?v=nY4Q8cYBLP8
# Sort In

- Import character fbx without any animation
