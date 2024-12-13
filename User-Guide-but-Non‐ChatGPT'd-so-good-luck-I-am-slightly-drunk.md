Welcome to the VonTools wiki! 
Vontools is a rigging assistance addon made to improve rigging and technical animation workflows. 
This wiki is accurate as of version 0.1.2 

**What each button does:** 
Rigging tools 
- Bone Search: Input a string and it will look through the currently selected armature for that specific bone and select it if it is found (String must be exact) 
- Add Custom Bone: Allows the user to set a custom boneshape based on existing presets that either come with the addon or are added by the user themselves with the next button. To use, select a bone or bones in pose mode and then select the mesh you want them to look like in the dropdown menu and choose whether they should be solid shapes or wireframes. 
- Save Control: Allows user to save a custom bonehshape to the addon by selecting a mesh and pressing the button. 
- Mass Set Constraint Space: Allows user to change the constraint spaces of all constraints on selected bones or specific types of constraint on selected bones -- WARNING -- Currently does not change options based on type of constraint. Please double check possible constriant spaces where you are unsure. For reference, Local World and Custom spaces are avalible on all. 
- Colorize Rig: Should colour the rig based on the left and right side of the body for easier visualisation for animators 
- Weight Hammer: Averages out selected vertex weights to the nearby verteicies. Will assist in cleaning up rogue verts and less than stellar areas of deformation - Clear Vertex Weights: Clears all vertex weights from selected verticies. 

VRChat Tools 
- Save Bone Name To Dict: Allows the saving of bonenames to a json dictionary that will be read by the next button in order to standardize names between different armatures to facilitiate merging them. To use, select the bone that is not being properly identified, then press the button and choose which dictionary to add the name of that bone to and what the standardized name should be from the list of pre-existing names. 
- Initialize armatures: This does a lot of things which will be listed in more detail, but in short. It merges 2 skeletal meshes. To use, select the armatures you want to merge (Selecting the one you want to merge all the meshes and bones to last) then press the button. It will automatically attempt to standardize the names; however, any it finds multiple options for it will provide a dropdown menu to allow you to choose what it should be called. It will then create any bones that could not be found in the active mesh before attaching the meshes from the other armatures to the active armature, including changing the armature modifiers and the parent. This should preserve weights and the relative position to the origin of the armature itself. KEEP IN MIND, this is rough and it cannot magically predict the location of certain bones, so tweaking will still be needed. 

Any bugs or issues that are found please inform me in the "Issues" tab. Any suggestions mention... Somewhere I guess or message whoever sent you this addon and they can pass it up the chain