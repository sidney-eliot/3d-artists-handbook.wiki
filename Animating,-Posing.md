# Exporting animations
### Actions
This refers to a timeline containing keyframes of an animation. All animations can be in one action or separated into single actions(run, idle, shoot,...), both are fine however separating every animation into a separate action can make things easier.


# Sort in

### Rotation modes
XYZ Euler: The first axis has the highest priority and the last the lowest priority.

Quaternion (WXYZ): Fixes rotation problems but has the drawback that it can't rotate more than 180° because of looking for the fastest path. But this can be fixed by separating it into multiple keyframes that don't rotate more than 180°.


Specific rotations can also be achieved with parenting the object to a empty and making both the parent and child rotate differently for both rotations to be mixed.

<p align="center">

<iframe width="560" height="315" src="https://www.youtube-nocookie.com/embed/lBXFJA6UdaI?controls=0" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture" allowfullscreen></iframe>
</p>