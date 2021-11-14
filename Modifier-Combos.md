### Clean surface transition
<details>
<summary>Example</summary>

![Clean surface transition](https://i.imgur.com/U6qiK9u.png)
</details>

1. Make sure the origin is at the point where the object should connect with the target object
2. Extrude outwards at the connection point
3. Add a 4 segment bevel at the lowest corner
4. Make a vertex group and assign every edge loop a different weight. Starting a the most outer loop with a weight of 1. Second most outer a weight of 0.8 and so on. After assigning weight 0.2 stop.
5. Add shrinkwrap mod. Snap mode: Outside surface, Target: Target Object, Vertex Group: vertex group from 4.
6. Add DataTransfer mod. Source: Target Object, Vertex Group: vertex group from 4., Face Corner Data: Custom Normals


### Bend object along surface
<details>
<summary>Example</summary>

![Bend object along surface](https://i.imgur.com/xAZci9M.png)
</details>