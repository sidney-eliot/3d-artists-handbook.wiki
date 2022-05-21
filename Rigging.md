# Humanoid with Rigify

## Theory
Object division:
- Body + Face + Tongue + Eye Lashes + Eye Shade + Eye Moisture
- Jaw Top
- Jaw Bot
- Eye Left
- Eye Right
- Hair
- All Clothing (together or separate)

Bone positions:
- Eye Bone has to be exactly at center of eye
- Jaw bone position is vital

Asymetrical rig can have problems, however with rigifys upgraded rig this is not a problem anymore

## Process
1. Create Human Meta Rig in Add menu
2. Set bone **Viewport Visibility** to **In Front**, toggling bone **Names** can also help (enable text in overlay to see bone names)
3. Align bones in edit mode and make sure x mirror is on
3.1. If you don't want to rig the face delete all face bones including the face bone hiding in the head bone
4. Then make sure the character mesh and the rig both have at least scale applied but if possible all transforms. The origin should also be at the world origin if possible.
5. With the rig selected in object mode, generate the rig (Object Data Properties > Rigify Buttons > Generate Rig). This button does following: Generate another rig called rig and a WGTS collection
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
6. Select Character and everything else that should be influenced by the rig and select the rig last then Make Automatic Weights with Set Parent To Menu 

6. Turn off IK stretch for arms legs and head

7. For cleanup disable the WGTS_rig collection and the metarig and put them in a collection as a backup.

For Face, parent lower teeth to teeth bone same with upper


<details>
<summary>Outliner layout</summary>

<img src="https://i.imgur.com/t5zPIhe.png" >
</details>

<details>
<summary>Rigify Rig</summary>

<img src="https://i.imgur.com/KpzVEZ9.png" >
</details>