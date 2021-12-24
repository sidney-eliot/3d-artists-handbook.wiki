### Rotation modes
XYZ Euler: The first axis has the highest priority and the last the lowest priority.

Quaternion (WXYZ): Fixes rotation problems but has the drawback that it can't rotate more than 180° because of looking for the fastest path. But this can be fixed by separating it into multiple keyframes that don't rotate more than 180°.


Specific rotations can also be achieved with parenting the object to a empty and making both the parent and child rotate differently for both rotations to be mixed.