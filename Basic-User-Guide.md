# Welcome to the VonTools Wiki!  

VonTools is a rigging assistance addon designed to improve rigging and technical animation workflows. This documentation is accurate as of **version 0.1.2**.  

---

## Features Overview  

### Rigging Tools  

1. **Bone Search**  
   - **Description:** Searches for a specific bone in the currently selected armature and selects it.  
   - **How to Use:**  
     - Input the exact bone name in the search field.  
     - The addon will look for and select the matching bone.  

2. **Add Custom Bone**  
   - **Description:** Assigns a custom bone shape from presets or user-added shapes.  
   - **How to Use:**  
     - In Pose Mode, select the desired bone(s).  
     - Choose a mesh from the dropdown menu.  
     - Select whether the shape should appear as a solid or wireframe.  

3. **Save Control**  
   - **Description:** Saves a custom bone shape to the addon.  
   - **How to Use:**  
     - Select a mesh in the viewport.  
     - Press the `Save Control` button to store it as a custom bone shape.  

4. **Mass Set Constraint Space**  
   - **Description:** Adjusts the constraint spaces for selected bones or specific constraint types.  
   - **Warning:**  
     - This tool doesn’t adjust settings based on constraint type.  
     - Double-check your constraints, especially for `Local`, `World`, or `Custom` spaces, as these are universally available.  

5. **Colorize Rig**  
   - **Description:** Colors the rig to visually distinguish the left and right sides of the body, aiding animators.  

6. **Weight Hammer**  
   - **Description:** Averages vertex weights to clean up rogue vertices and improve deformation quality.  

7. **Clear Vertex Weights**  
   - **Description:** Clears all vertex weights from the selected vertices.  

---

### VRChat Tools  

1. **Save Bone Name to Dictionary**  
   - **Description:** Saves bone names to a JSON dictionary for standardization across armatures.  
   - **How to Use:**  
     - Select a bone that isn’t being recognized.  
     - Press the button and choose a dictionary to save the bone name.  
     - Assign a standardized name from the list of pre-existing names.  

2. **Initialize Armatures**  
   - **Description:** Merges two skeletal meshes into a single armature.  
   - **How to Use:**  
     - Select the armatures to merge (select the target armature last).  
     - Press the `Initialize Armatures` button.  
     - The addon will:  
       - Standardize bone names (prompting for conflicts).  
       - Create any missing bones in the active mesh.  
       - Attach meshes from the other armature(s) to the active armature.  
       - Update armature modifiers and parenting while preserving weights and relative positions.  

   - **Note:**  
     - This process is not perfect and may require manual adjustments, especially for bone positioning.  

---

## Reporting Bugs and Suggestions  

- **Bugs:**  
  - Report any issues via the **Issues** tab on this repository.  

- **Suggestions:**  
  - Share suggestions either through the appropriate channels or by contacting the person who provided this addon.  

---

Thank you for using VonTools!  
