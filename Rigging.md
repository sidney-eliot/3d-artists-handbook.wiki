# Humanoid

## With Rigify
1. Create Human Meta Rig in Add menu
2. Set Viewport Visibility to In Front
3. Align bones in edit mode and make sure x mirror is on
3.1. If you don't want to rig the face delete all face bones including the face bone hiding in the head bone
4. Then make sure the character and the rig both have at least scale applied but if possible all transforms and the origin at the world origin
5. In Object Mode in the Object Data Properties Tab Generate the rig (This will generate another irg called rig and a WGTS collection)
    <details>
    <summary>Possible Errors</summary>
    Bone spine disjoint: <br/>
    Some Bone heads and tail have to overlap, make them overlap by using Snap to Cursor <br/>
    <br/>
    ORG-nose not found: <br/>
    Not all face bones where deleted <br/>
    <br/>
    Armature transforms incorrect: <br/>
    Apply transforms before generating rig 

    </details>
6. Turn off IK stretch for arms legs and head
7. Delete the entire WGTS_rig collection



<details>
<summary>Rigify Rig</summary>

<img src="https://i.imgur.com/0fjB3iw.png" >
</details>

## With Auto Rig Pro