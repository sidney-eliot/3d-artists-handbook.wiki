## Snap one object to another with clean surface transition
<details>
<summary>Example</summary>

![1](https://i.imgur.com/U6qiK9u.png)
</details>

1. Make sure the origin is at the point where the object should connect with the target object
2. Extrude outwards at the connection point. And add a 4 segment bevel at the lowest corner
3. Make a vertex group and assign every edge loop a different weight. Starting a the most outer loop with a weight of 1. Second most outer a weight of 0.8 and so on. After assigning weight 0.2 stop.
4. Add Shrinkwrap mod. Snap mode: Outside surface, Target: Target Object, Vertex Group: vertex group from 4.
5. Turn on face snap. Snap With: Median, Align Rotation to Target. And place object on the target surface
6. Add DataTransfer mod. Source: Target Object, Vertex Group: vertex group from 4., Face Corner Data: Custom Normals



## Bend object along other objects surface
<details>
<summary>Example</summary>

![2](https://i.imgur.com/xAZci9M.png)
</details>

1. Make sure the origin is at the point where the object should connect with the target object
2. Extrude outwards at the connection point. And add a 4 segment bevel at the lowest corner
3. Make a vertex group and assign every edge loop a different weight. Starting a the most outer loop with a weight of 1. Second most outer a weight of 
0.8 and so on. After assigning weight 0.2 stop.
4. Set cursor to object origin. Add a grid, and turn on wireframe for that object. Then press F9 and adjust the grid topo density. The more curve the target has the more dense the gird has to be.
5. Add a surface deform mod to the object. Target: Grid, Click Bind.
6. Apply scale and rotation for grid, object and parent object to grid
7. Add Shrinkwrap mod to gird. Snap Mode: Outside surface, Target: Target Object 
8. Turn on face snap. Snap With: Median, Align Rotation to Target. And place the grid on the target surface
9. Add DataTransfer mod on Object. Source: Target Object, Vertex Group: vertex group from 3., Face Corner Data: Custom Normals

## Recreate a sphere from a single vertex

How to do it with a vertex that is on the level of the origin and at one of the 90 degree angles:
1. Add Screw mod. Angle: 180°, Axis: Depends
2. Add Screw mod. Angle: 360°, Axis: Depends(not the one from screw 1)

How to recreate a sphere with a random vertex from the sphere:

To recreate a sphere you need the mods from above and the Axis, Axis Object mod settings must be correct, applying scale and rotation is also sometimes needed

## Creases
<details>
<summary>Example</summary>

![3](https://i.imgur.com/qNrzuLN.png)
</details>

1. Mark desired edge sharp
2. Add Edge Split mod
3. Add Solidify mod
4. Add Bevel mod

## Interesting Skin Clothing Effect
<details>
<summary>Example</summary>

![4](https://i.imgur.com/BjdIjU3.png)
</details>

1. Add Edge Split mod
2. Add Solidify mod

Other Mods that help get this effect: Sub D, Bevel, Shrink Wrap

## Wireframe mod Example
<details>
<summary>Example</summary>

![5](https://i.imgur.com/ogSh1PT.png)
![6](https://i.imgur.com/VgRW1mH.png)
</details>

## Shrinkwrap for clothing and retopology
- SubD
- Shrinkwrap
- Mirror
Use face snapping (closest)
