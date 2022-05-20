# Exporting animations
### Actions
This refers to a timeline containing keyframes of an animation. All animations can be in one action or separated into single actions(run, idle, shoot,...), both methods are fine however separating every animation into a separate actions can make things easier.
### File format
The only 2 file formats one can really use are .fbx and .abc(Alembic). 
### Prepping Mesh Before Export
- Make sure all scales are set to 1
### Export options
- Only selected
- Forward/ Up: Depends on destination software
![coordinate-comparison-chart-full](https://user-images.githubusercontent.com/85735034/169546373-f2a39d41-1338-4ce2-b06d-99b2ba395406.jpg | width=100))


# Sort in

### Rotation modes
XYZ Euler: The first axis has the highest priority and the last the lowest priority.

Quaternion (WXYZ): Fixes rotation problems but has the drawback that it can't rotate more than 180° because of looking for the fastest path. But this can be fixed by separating it into multiple keyframes that don't rotate more than 180°.


Specific rotations can also be achieved with parenting the object to a empty and making both the parent and child rotate differently for both rotations to be mixed.

