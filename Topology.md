# Table Of Content

- [Topology Types](#Topology-Types-)
- [Poles](#Poles-)
- [Terminating/ Rerouting Edge Loops](#Terminating-Rerouting-Edge-Loops-)
- [The Optimal Triangle/ Quad Shape](#The-Optimal-Triangle-Quad-Shape-)


[**Glossary Topology Terms**](https://github.com/Epicrex/3DArtistsHandbook/wiki/Technical-Terms#topology)

# Topology Types [^](#Table-Of-Content)

There are different types of topology which depend on use case. 

### For Games Industry (For Real Time Use):

First their is the high res mesh. This mesh has to play nice with sDiv, bevels and other modifiers that the mesh needs to utilize. It's only used for baking and as a base for the retopology of the low res mesh. Then there is the low res mesh, the low res mesh is the game ready topology and needs to be optimized, and doesn't have to work with modifiers (sDiv, bevels). 

### For Films Industry (For Pre Rendered Content):

The high res mesh is the same as in the games industry, only used of baking and as a retopology base. The low however needs to be modifier/ sDiv friendly and isn't to restricted on poly optimization. Though baking is used in the film industry it definitely is used allot less. The reason for why it has to be sDiv/ bevel friendly, is because for a movie one can't have sharp edge silhouettes, so for rendering a subDiv is added.

# Poles [^](#Table-Of-Content)
### What Are Poles
Poles also called stars consist of two types: `N-Poles (3 edges)` and `E-Poles (5+ edges)`.

A pole is a set of edges that merge into a single vertex. Avoiding poles with six or more edges on a curved surfaces is something that you should incorporate into your modeling workflow. It is best practice to try to avoid poles when modeling.

### When Do Poles Happen
- (E) When extruding
- (E) When using triangles and Ngons (it is possible to integrate them without poles)
- (N) At edges (a cube for example has 8 N-Poles)
- (N) Surfaces with greater than 90° angle to connecting

A good way to find poles is to use selection tools or to add a subD which will immediately reveal all poles as super dense topology areas

### Pole Conclusion
Poles can create shading issues when animating and and will result in problems when using subD modifiers. Poles also create uneven topology density when subdividing. 3/5 edge poles should appear sparingly. 6 and more should ideally never appear except for on flat surfaces and only when there is no other way. To avoid poles one simply has to redo the topology at that spot. However often the pole is needed and can then be relocated.

### Placing/ Relocating Poles
Good spots for poles are hidden areas, like under the armpit, between the legs and so on. Other criteria for good poles is how curved the surface is the less curved the better for a pole. It is also important to move poles away from heavy deformation areas. Instead of dealing with poles when they are a problem it is good to anticipate them and plan their locations. It's relatively easy to judge where poles happen by looking at where the mayor topology flows intersect each other. When poles do happen they can also be relocated:
<details>
<summary>Example</summary>

<img src="https://user-images.githubusercontent.com/85735034/166419675-e6751c52-1950-4a9b-956a-66db06637f5c.png" width="850">
<img src="https://user-images.githubusercontent.com/85735034/166419783-4ef97324-2714-49db-a648-86bf5fc413cc.png" width="850">

</details>


# Terminating/ Rerouting Edge Loops [^](#Table-Of-Content)
Terminating edge loops is important when doing the final retopologized version of a mesh. There are 2 patterns to achieve this, these patterns can also be used to increase loops instead of decreasing as well as for rerouting loops.

The first pattern is:

<img src="https://user-images.githubusercontent.com/85735034/180173603-e1fbbf87-f9f2-42e6-91f6-8e997947b2a2.png" width="750">

And the second pattern (diamond reroute):

<img src="https://user-images.githubusercontent.com/85735034/180172441-238d063b-2052-4a07-bbf1-517242a64fe5.png" width="250">

Edge rerouting is best avoided on curved surfaces and best done on flat surfaces. Edge rerouting is unnecessary for the high but added to that it will also make modifiers like sDiv look bad. (There are however exceptions, if one is using a sDiv control workflow, rerouting is quite useful)

# The Optimal Triangle/ Quad Shape [^](#Table-Of-Content)
- The most optimal triangle shape is a triangle with all of it's sides having the same edge length. (Also called equilateral triangle) 
- The most optimal quad shape is a quad with all of it's sides having the same edge length. (Also called square quad)

So with that in mind, in theory the cap topology on the right is better (it also has 2 less triangles). However the difference doesn't really matter that much and the latter topology takes more time to make.


<img src="https://user-images.githubusercontent.com/85735034/179994320-92914b6a-d4cf-4416-8c36-30dbb8b8a8af.png" width="750">

For the high cylinder however the most optimal cap would look something like this (Blender grid fill operation):

<img src="https://user-images.githubusercontent.com/85735034/179998100-4f5e18f2-2ac4-4ae0-bf1e-b5d101e57ca7.png" width="400">

As one can nicely see here, it has the best result with sDiv and bevels:

<img src="https://user-images.githubusercontent.com/85735034/179999171-74fcaa12-1515-42d0-8048-8ded40ff5abe.png" width="750">




#  ⚠ Unfinished, Sort in
- Avoid holding edges, go with creases and bevels
- Evenly space edge loops and try to keep every quad the same size
- Use extra edge loops in areas of heavy deformation. For example transition areas and muscle joints
- denser topology around movement areas
- Add density in key areas and terminate the edge loop when it leaves that are to reduce poligons but still benefit from dense deformation areas
- Align edge loops with axis animation in mind, the axis of animation is mostly also the direction of the muscles. Though this is good practice triangulation makes this much less important

<details>
<summary>Example</summary>

![grafik](https://user-images.githubusercontent.com/85735034/166423608-1e278231-0660-448a-a556-f98003a6f6eb.png)
</details>

- Tris aren't always bad it's more that with a tris always a pole comes which is bad
- try out i and o for loopcut

# Topology Methods
These methods are great for the low object but one should be careful of using them for the high because subD often doesn't play well with topology that isn't nicely quaded with 4 edge poles. And anyway this is to reduce topology count and that doesn't really matter for the high.

# Links
- https://topologyguides.com/

---
- https://www.youtube.com/watch?v=5G9ziFbJJmM
- https://www.youtube.com/watch?v=iuGuxTzA2kY
- https://www.youtube.com/watch?v=gDT0Pz1UtWM&t=1135s