# ABOUT ZBRUSH
## General things to be aware of

- It is impossible to have Ngons in ZBrush. ZBrush only works with tris and quads (ZBrush can convert Ngons at import)
- It is good to stay on the left side (right side from the characters perspective). Reason: Mirror and Weld

## Units/ Size
### About Units
ZBrush works with a generic/their own unit system which is called units. It is important that the entire model is always around the size of 2 units cubed (XYZ size). Don't be to specific about this however 5 units is still fine. Staying close to this size helps tools, brushes and DynaMesh to work properly.

### Viewing Units/Size
There are 2 ways of viewing the units of subTools. Either in the Size tab (Tool>Geometry>Size), or by using the legacy transpose tool. The legacy transpose tool will show a different units value than the size tab because it calculates `Units Size * Export Scale` instead of `Units Size`. Use booth depending on what value you want

### Changing Units/Size
Units can be changed through a multitude of ways:

- The Gizmo Tool has the ability to scale one or every subtool at once, combinding that with changing the location from which the scale is performed makes it a good option. More about Gizmo/ Transpose Toll `here`

- The unify button (???Tool>Geometry>Unify) will set the selected subTool's units as close as possible to 2 units cubed, as well as resetting the location. It is possible to repeat this action to all other subtool with the repeat to X button (???), this will however often result in not desired results

- Probably the best way is to use the Scale slider in the x tab (???) which will scale the selected subTool. To nicely scale down all other subTools use the x button in the same tab

Most of these methods will also work for correcting the location. Another great tool for correcting location is the 'Set To Ground' macro this however only works for one subTool.


## World Center
### Primary and Secondary center points
ZBrush has a primary center point and a secondary center point. The primary center point is the world center, and is locked to the x-0 y-0 z-0 point. The secondary center point is the floor, it has the x and z axis locked to 0, but the y(up) axis can freely move.

The floor dynamically repositions to always be below to the lowest point of the lowest subTool when floor elv is set to -1(Draw>Elv). When Floor elv is set to 0 then the floor has all axis locked at 0 0 0 and stops dynamically adjusting making the floor always be at the world center. Dynamic floor is great for quickly doing changes like extending the leg size. Because ZBrush currently has no good way of quickly placing the entire tool on the static floor at world center, one should use dynamic floor

### What's the difference between the two
- Mirror actions will always look at the world center


## Export Scale/ Offset
A multiplier for the export scale and a distance offset
- Export scale of 0 is a unset value and acts the same as export scale of 1
- Export scale/ offsets is individual for every tool
- A subTool of `2 units` with a `export scale of 0/1` will import into blender as `2m` ???
- A subTool of `2 units` with a `export scale of 3` will import into blender as `6m` ???
- Y `Offset of 1` will place the characters feet perfectly on the world origin and -1 will make the head be under the world origin (this is not influenced by the export scale or object unit amount)
- Always make sure X and Z offset is 0

# An example of a great workflow
The reason why GoZ/GoB is so good is because it allows for the seamless use of all of blenders modeling and sculpting tools as well as all of ZBrushes modeling and sculpting tools.

- Subtool history will be lost when re-importing a object into ZBrush
- If you rename a object sent from ZBrush to Blender, and send it back to ZBrush it will not overwrite the subtool but create a new one, which can sometimes be desired


1. Step one is setting up the scale between ZBrush and Blender. One can either use the methods mentoined above to change the ZBrush export scale or change the scale multiplier in the GOB addon. We will leave the ZBrush scale at 1, all offsets at 0 and use the GOB addon scale multiplier. Now to find out the correct scale multiplier value we need to do following calculation or eyeball it: `ZBrush tool units/ desired size in meters = scale muliplier`. For this example we will use `3.7 / 1.7 = `

2. Step two is deciding what to send to Blender. By choosing one of the GoZ buttons. GOZ will export selected subTool, to send all subTools use ??? and to only send visible subTools click ???.

3. In blender toggle import mode with the GoB import button(top right). With import mode active Blender will listen to ZBrush's GoZ exports

4. When done with the changes in Blender, make sure the mesh is clean and click the GoB export button(top right). If you don't rename the object in Blender it will replace the subTool with the newly imported one, if you rename it ZBrush will import it as a new subTool. Note that the history of



# Sort In

## Exporting/ Importing
Obj has less options at export, FBX however can chose to export polygroups, only selected and more. Also, importing OBJ's will merge all objects into one subTool, fbx imports every object as a separate subTool.

- Origin does not matter when exporting to ZBrush, the relation from the object volume to the world origin is what matters

### GOB/GOZ
GOB uses the ZBrush export scale
1. Starting point in ZBrush: 
     - Entire tool around 2 units cubed
     - Export scale at 1 and offset at 0 (currently GOB does not use offset)

2. Starting point in Blender (GoB addon settings):
     - Change `Scale` to Manual and the `Scale Factor` to the number that makes the model be the correct size

           Example: 2 units in ZBrush need a Scale Factor of 1.175 to be 1.7m in blender

     -  Choose the correct import things, for Polygroups only use `Polygroups to Face Map`
     - Disable merge vericies and delete non manifold faces

3. Send model to blender




## 
To get the desired size for exporting instead of changing the unit size, you should change the export scale.




Let's say we import an object into ZBrush that is 1.8m high. ZBrush will make it's units as close to 2 as possible so one can nicely work with it, the important thing however is that it will change the export scale for that object to for this example 0.8. It will also properly adjust the offset values.

If the model starts in ZBrush then the export scale needs to be at that that multiplier that the model size is correct. For example if a character has a size of 2 units in ZBrush and we want the character as 1.7m in blender, then because the unit to meter conversion is 1 to 1 we need to set the export scale from 1 to 0.85. To get the value one can either change the value and check with the transform tool or use 1.7 / 2 = 0.85. (At export ZBrush then does: 2 * 0.85 = 1.7)