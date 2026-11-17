# MMD Model to VRM — Complete Production Workflow

> **Purpose:** A practical production guide for converting an MMD model into a VRM model for use in MateEngine.
>
> **Audience:** Users who already know the basics of Blender and Unity. This guide explains the purpose of each stage, what to check, and how to diagnose common problems. It is not a beginner's introduction to Blender, Unity, or character rigging.

---

## Reading This Guide

This workflow is organized around a staged conversion process:

1. Prepare and inspect the MMD model in Blender.
2. Clean up the skeleton and deformation.
3. Import the model into Unity and configure a Humanoid Avatar.
4. Export an initial VRM.
5. Re-import the VRM and configure secondary motion, expressions, and colliders.
6. Export the final VRM and test it in MateEngine.

**Important:** The original workflow is primarily based on **UniVRM 0.x (VRM 0.x)**. UniVRM 1.0 uses a different component and data structure for expressions and Spring Bone. Do not follow 0.x component instructions in a 1.0 project, or vice versa. If you use VRM 1.0, follow the separate 1.0 notes in this guide and the official UniVRM documentation.

### What this guide does not assume

- It does not assume every MMD bone must be retained.
- It does not assume every model needs skirt, hair, or accessory physics.
- It does not prescribe universal Spring Bone values. Suitable values depend on bone scale, chain length, mass-like feel, and desired motion.
- It does not assume that every custom Shape Key naming convention is a VRM standard. Expression names and bindings must be configured explicitly.
- It does not guarantee that a model that exports successfully will behave identically in every VRM application. Always test in the target application.

---

# Required Software

## Core software

- Blender
- MMD Tools for Blender
- VRM Add-on for Blender (optional, for inspecting or editing VRM data in Blender)
- Unity
- UniVRM
- MateEngine

## Version planning

Choose a compatible toolchain before starting. Avoid changing Blender, Unity, or UniVRM versions halfway through a model unless you have a reason and have backed up the project.

| Tool | Version guidance |
|---|---|
| Blender | Use a version supported by the installed MMD Tools and VRM Add-on |
| MMD Tools | Match the add-on branch/version to Blender |
| Unity | Use the Unity version required by the UniVRM package and MateEngine workflow |
| UniVRM | Use either a consistent 0.x setup or a consistent 1.0 setup |
| MateEngine | Test with the version you intend to use |

The current MMD Tools project distinguishes its supported branches by Blender version. For example, its current documentation lists the 4.x branch for Blender 4.2+ and a legacy 2.x branch for Blender 3.6. Check the add-on's release notes before installation.

### UniVRM 0.x and 1.0 are not interchangeable

| Area | UniVRM 0.x | UniVRM 1.0 |
|---|---|---|
| Expression system | `VRMBlendShapeProxy` / BlendShapeAvatar | Expression data on `Vrm10Instance` |
| Spring Bone | `VRMSpringBone` and related components | Spring settings managed through `VRMInstance` |
| Setup workflow | Older VRM0 exporter and components | VRM1 exporter and components |
| Project organization | Older UniVRM folder/component layout | Updated package and runtime structure |

If you are following the original workflow in this document, use UniVRM 0.x consistently unless you intentionally convert the instructions to VRM 1.0.

---

# 1. MMD Model Preparation in Blender

## 1.1 Back up and organize the source files

Before importing the model:

1. Keep an untouched copy of the original `.pmx` or `.pmd` file.
2. Keep the model's texture folder together with the model.
3. Check whether the model uses external textures, toon textures, sphere textures, or other MMD-specific material resources.
4. Create a separate working folder for the Blender project and exported files.
5. Save a new `.blend` file before making structural changes.

A useful folder structure is:

```text
Project/
├─ Source/
│  ├─ Model.pmx
│  └─ Textures/
├─ Blender/
│  └─ Model_Working.blend
├─ Unity/
│  └─ VRM_Project/
└─ Export/
   ├─ Test/
   └─ Final/
```

Do not overwrite the source model during cleanup.

## 1.2 Import the MMD model

1. Open Blender and enable MMD Tools.
2. Use the MMD Tools model-import command to import the `.pmx` or `.pmd` file.
3. Keep the mesh, armature, morphs, and other data that are needed for the conversion.
4. If the importer offers optional import categories, understand what each category does before disabling it. In particular, disabling morphs can remove facial or body morph data that may be needed later.
5. Check the import log if the model fails to load or reports missing resources.

After import, save the Blender project immediately.

## 1.3 Inspect the model before editing

Inspect the model in Object Mode, Edit Mode, and Pose Mode.

### Mesh and material checks

- Are all expected mesh parts present?
- Are textures linked and displayed correctly?
- Are any materials missing, incorrectly transparent, or unexpectedly dark?
- Are there duplicated or overlapping mesh parts?
- Are normals facing the correct direction?
- Are there obvious holes or broken seams?

### Armature checks

- Is there one main armature for the character?
- Is the root hierarchy understandable?
- Are the main body bones present?
- Are left/right pairs correctly identified?
- Are there helper, twist, IK, append, or accessory bones?
- Are there separate bone chains for hair, clothing, ribbons, or accessories?

### Deformation checks

In Pose Mode, rotate the major joints gradually:

- Shoulders and upper arms
- Elbows and wrists
- Hips and upper legs
- Knees and ankles
- Neck and head

Watch for stretched vertices, collapsing joints, detached mesh sections, and unexpected twisting. Fix serious deformation issues before moving to Unity; they are harder to diagnose after conversion.

## 1.4 Understand MMD-specific bones

MMD models may contain more than the standard humanoid skeleton. Common examples include:

- IK controller bones
- IK target bones
- Twist or helper bones
- Append/inheritance bones
- Physics-related bones
- Hair, skirt, ribbon, and accessory chains
- Display or control bones that do not directly deform the mesh

Do not delete bones simply because they are not part of the Humanoid mapping. First determine whether they affect mesh deformation, accessory movement, or a required animation.

A safer approach is:

1. Identify the bone's purpose.
2. Check whether any vertices are weighted to it.
3. Check whether another bone inherits or depends on its transform.
4. Check whether it belongs to an IK or secondary-motion chain.
5. Only then decide whether it should be retained, converted, disabled, or removed.

## 1.5 Optimize the bone hierarchy

The goal is not to make the skeleton as small as possible. The goal is to create a clean, predictable hierarchy that exports correctly and preserves the intended deformation.

Recommended checks:

- Keep a clear root and armature hierarchy.
- Preserve the bones required for the Humanoid mapping.
- Keep useful deform bones and accessory chains.
- Remove only confirmed-unused helper or control bones.
- Avoid unnecessary bone-parenting changes.
- Ensure that every deforming mesh section still has valid weights.
- Check that accessory bones remain connected to the intended parent.

After editing, test the same joint poses again. Compare the result with the untouched source model.

## 1.6 Weight-paint inspection

Weight problems are among the most common causes of poor deformation after conversion.

For important joints:

1. Select the mesh.
2. Switch to Weight Paint mode.
3. Select the corresponding vertex group.
4. Inspect whether the influence is limited to the intended area.
5. Check for accidental weights on unrelated bones.
6. Correct sharp or uneven transitions where necessary.
7. Re-test the joint in Pose Mode.

Pay special attention to shoulders, hips, elbows, knees, neck, and accessory attachment points.

**Checkpoint:** Do not proceed until the mesh deforms acceptably under basic test poses.

---

# 2. Importing the Model into Unity and Creating the First VRM

## 2.1 Prepare the Unity project

1. Create or open a Unity project compatible with the selected UniVRM package.
2. Install the matching UniVRM version.
3. Wait for Unity to finish importing and compiling packages.
4. Check the Console for package errors before importing the character.
5. Keep the project dedicated to this model or to a small group of related models when possible.

Do not mix UniVRM 0.x and 1.0 packages in the same workflow.

## 2.2 Import the prepared model

Import the model and all required texture files into Unity.

Check:

- Meshes are present.
- Materials are assigned.
- Textures are linked.
- The character faces the expected forward direction.
- The model's scale is reasonable.
- No mesh is missing because of an incorrect file path.

If the model was exported from Blender as FBX, confirm that the export includes the intended armature and meshes. Keep the original Blender file as the editable source.

## 2.3 Configure the Humanoid Avatar

Select the character's FBX/model asset and open its Rig settings.

1. Set Animation Type to `Humanoid`.
2. Apply the setting if required.
3. Open Avatar Configuration.
4. Map the required humanoid bones.
5. Check the skeleton visualization.
6. Resolve missing or incorrectly assigned required bones.
7. Confirm the character's T-Pose.
8. Apply the Avatar configuration.

### T-Pose and mapping checks

- The character should stand upright.
- The arms should be in a valid reference pose.
- Left and right bones must not be swapped.
- The upper/lower arm and leg chains should be mapped correctly.
- The head, neck, hips, and spine should be assigned sensibly.
- Optional bones should only be assigned when they genuinely correspond to the relevant humanoid function.

If the Avatar fails validation, return to Blender or correct the mapping before exporting.

## 2.4 Configure materials

Review each material in Unity. The exact shader properties depend on the shader and UniVRM version.

Check the following:

### Rendering mode

- **Opaque:** Use for surfaces that should not be transparent.
- **Cutout:** Use for hard-edged transparency such as many hair cards or eyelashes.
- **Transparent:** Use for surfaces that need blended transparency. This may require sorting and depth-write adjustments.

### Additional checks

- Base color and texture assignment
- Alpha channel and cutoff threshold
- Face culling / double-sided rendering
- Normal maps, if used
- Emission, if used
- Outline or toon-shading settings
- Material render queue and transparency sorting

Do not change every material to Transparent. Use the least complex rendering mode that produces the intended appearance.

**Checkpoint:** Compare the Unity model with the Blender model under similar lighting. Fix missing textures, incorrect alpha, reversed faces, or material differences before exporting.

## 2.5 Set VRM metadata and license information

Before distributing the model, complete the VRM metadata fields required by the exporter.

At minimum, review:

- Model title
- Author / creator information
- Version
- Contact or reference information, where appropriate
- Allowed usage
- Redistribution permissions
- License and credit requirements

Only use a license that you are authorized to apply. Converting a model does not transfer ownership or grant permission to redistribute it.

## 2.6 Export the first VRM

Export an initial VRM before configuring secondary motion and expressions.

This first export is a baseline file for testing:

- Does the exporter complete?
- Can the VRM be imported again?
- Are the model, materials, and Humanoid mapping preserved?
- Does MateEngine load the basic model?

Use a clear filename, such as:

```text
Character_VRM_Test01.vrm
```

Do not treat this as the final release. It is a checkpoint that helps isolate conversion problems from later physics or expression problems.

---

# 3. Re-importing and Verifying the VRM

## 3.1 Re-import the exported VRM

Import the first VRM into the same Unity project or a clean test project using the matching UniVRM version.

Compare the re-imported model with the pre-export model.

Check:

- Overall scale and orientation
- Humanoid bone mapping
- Mesh deformation
- Material appearance
- Texture references
- Shape Key / Blend Shape availability
- Accessory and hair bone hierarchy

If something is wrong at this stage, fix the source or export settings before adding more components.

## 3.2 Inspect the generated hierarchy

Expand the imported VRM hierarchy.

For UniVRM 0.x, secondary-motion objects are commonly organized under a GameObject named `secondary`. The exact hierarchy may vary by UniVRM release and model.

Locate the Spring Bone-related components and identify which bones they control.

Do not delete generated objects or components merely because their names are unfamiliar. First confirm whether they contain required VRM data.

## 3.3 Re-import workflow caution

If you make changes to the imported VRM, preserve a clear distinction between:

- The original source model
- The first exported VRM
- The configured working VRM
- The final exported VRM

Avoid deleting folders that contain the only copy of edited settings or generated assets. Use versioned backups instead.

---

# 4. Spring Bone Configuration

Spring Bone simulates secondary motion on selected bone chains. It is commonly used for hair, ribbons, skirt parts, accessories, and other elements that should respond to movement.

It does not automatically create arbitrary wind animation. Its motion is driven by the supported spring simulation and runtime forces.

## 4.1 Identify suitable bone chains

Before adding components, list the bone chains that should move.

Examples:

- Hair tips
- Side locks
- Back hair
- Ribbons
- Skirt sections
- Dangling accessories

For each chain, identify:

- The root bone
- The child bones in order
- The final bone
- Whether the chain should collide with the body or another accessory
- Whether it should move independently from other chains

Do not place unrelated chains into one group if they need substantially different physics settings.

## 4.2 Create Spring Bone groups (UniVRM 0.x)

1. Locate the VRM 0.x Spring Bone setup in the imported model hierarchy.
2. Add or configure Spring Bone components as appropriate for the installed UniVRM version.
3. Assign the intended root bone or bone chain.
4. Check that the chain follows the correct parent-child order.
5. Separate chains that need different motion characteristics.
6. Enter Play Mode to observe the result.

The exact Inspector layout can differ between UniVRM releases. Follow the component names and fields shown by the installed version.

## 4.3 Understand the main physics parameters

The parameter names below describe common UniVRM 0.x Spring Bone controls. Exact labels and behavior should be checked against the installed package.

| Parameter | General effect | If the value is too high / too low |
|---|---|---|
| Stiffness Force | Tendency to return toward the rest direction | Too high can make motion rigid; too low can make the chain feel loose |
| Gravity Power | Strength of the gravity influence | Too high can pull the chain unnaturally; too low may make gravity barely noticeable |
| Gravity Dir | Direction of the gravity influence | An unsuitable direction can make the chain lean incorrectly |
| Drag Force | Damping of movement | Too much damping can suppress motion; too little can cause prolonged oscillation |

### A practical tuning method

Do not change every parameter at once.

1. Start with a single short chain.
2. Use conservative settings.
3. Adjust stiffness until the chain returns toward its intended rest direction.
4. Adjust gravity direction and power to create the desired resting bias.
5. Adjust drag to control how quickly the movement settles.
6. Test the chain while moving and rotating the model.
7. Change one parameter at a time and record the result.

There is no universal parameter preset. A long ribbon and a short hair strand should not automatically use identical values.

## 4.4 Group chains by behavior

Useful grouping examples:

- Long hair: softer response and a longer chain.
- Short hair: smaller movement and faster settling.
- Ribbons: controlled directional movement.
- Small accessories: limited movement to avoid excessive wobble.
- Skirt sections: separate groups where different sections need different settings.

Keep the number of components manageable. Too many overlapping Spring Bone groups can make debugging difficult.

## 4.5 Spring Bone limitations

Spring Bone is not the same as a general-purpose wind system or a full cloth solver.

- It operates on configured bone chains.
- It does not automatically animate every part of the mesh.
- It does not guarantee continuous wind-driven motion while the character is stationary.
- A model's runtime application may implement or expose only part of the available VRM behavior.

If the desired effect is continuous wind motion while the body remains still, verify that the target runtime supports the required behavior. Do not assume that changing gravity direction is equivalent to a dynamically changing wind force.

**Checkpoint:** Test each chain separately before configuring collisions.

---

# 5. Blend Shapes and Facial Expressions

Blend Shapes (also called Shape Keys in Blender) allow the mesh to change shape without changing the armature pose. They are commonly used for mouth shapes, blinking, eye direction, and emotions.

## 5.1 Inspect the available facial morphs

Before creating new expressions, identify which morphs already exist.

Common MMD morph categories include:

- Eye morphs
- Eyebrow morphs
- Mouth morphs
- Facial emotion morphs
- Other model-specific morphs

Test the existing morphs in Blender. Confirm that each one affects the intended mesh region and does not produce unexpected deformation.

## 5.2 Configure standard VRM expressions (UniVRM 0.x)

In the UniVRM 0.x workflow, expressions are configured through BlendShapeAvatar / BlendShapeClip data and the `VRMBlendShapeProxy`.

Common preset expressions include:

| Preset | Typical purpose |
|---|---|
| `NEUTRAL` | Default facial state |
| `A` | Mouth shape for the A vowel |
| `I` | Mouth shape for the I vowel |
| `U` | Mouth shape for the U vowel |
| `E` | Mouth shape for the E vowel |
| `O` | Mouth shape for the O vowel |
| `BLINK` | Both eyes closed |
| `BLINK_L` | Left eye blink |
| `BLINK_R` | Right eye blink |
| `JOY` | Happy expression |
| `ANGRY` | Angry expression |
| `SORROW` | Sad expression |
| `FUN` | Additional positive expression |
| `LOOKUP` | Look upward, if implemented using Blend Shapes |
| `LOOKDOWN` | Look downward, if implemented using Blend Shapes |
| `LOOKLEFT` | Look left, if implemented using Blend Shapes |
| `LOOKRIGHT` | Look right, if implemented using Blend Shapes |

Not every model needs every preset. Eye direction may be implemented through eye bones instead of Blend Shapes.

## 5.3 Build expressions from individual morphs

A VRM expression can combine several underlying Blend Shapes.

For example, a happy expression may combine:

- A mouth-corner morph
- A cheek morph
- An eye-smile morph

A blink expression may combine the left and right eye-close morphs.

When configuring an expression:

1. Select the appropriate BlendShapeClip.
2. Add the intended mesh and Blend Shape bindings.
3. Set each binding's weight.
4. Preview the expression.
5. Check for conflicts with other expressions.
6. Save the asset and test it in Play Mode.

Use the installed UniVRM version's Inspector and naming conventions. Do not assume that a Shape Key is automatically assigned to a VRM expression just because its name resembles a preset.

## 5.4 Lip-sync setup

For voice-driven lip movement, the five vowel expressions are particularly important.

Check each mouth shape individually:

- `A` should open the mouth clearly.
- `I` should produce a narrow mouth shape.
- `U` should produce a rounded mouth shape.
- `E` should produce the intended wider vowel shape.
- `O` should produce a rounded, open mouth shape.

Avoid making every vowel use the same open-mouth morph. The shapes should be visually distinguishable.

Test transitions between vowels. Look for:

- Mouth clipping
- Teeth or tongue disappearing
- Jaw deformation
- Lip shapes that are too subtle
- Expressions that remain active after the input stops

## 5.5 Shape Key naming conventions

The original project may use custom names such as:

```text
FCL_ALL_Neutral
FCL_MTH_A
FCL_MTH_I
FCL_MTH_U
FCL_MTH_E
FCL_MTH_O
FCL_EYE_Close
FCL_MTH_Joy
FCL_BRW_Angry
FCL_MTH_Sorrow
FCL_MTH_Open
FCL_EYE_Close_L
FCL_EYE_Close_R
FCL_EYE_LookUp
FCL_EYE_LookDown
FCL_EYE_LookLeft
FCL_EYE_LookRight
```

These are **example project naming conventions**, not universal VRM requirements. Keep a naming table that maps each Shape Key to the VRM expression that uses it.

Example:

| Shape Key | Intended expression |
|---|---|
| `FCL_MTH_A` | `A` |
| `FCL_EYE_Close` | `BLINK` |
| `FCL_MTH_Joy` | `JOY` |
| `FCL_BRW_Angry` | `ANGRY` |

If the model uses a different naming scheme, keep its names and create the correct bindings rather than renaming everything blindly.

## 5.6 Verify expression bindings

For each expression:

1. Open the BlendShapeAvatar / expression configuration.
2. Select the expression.
3. Inspect every mesh and Shape Key binding.
4. Confirm the correct weight is assigned.
5. Preview the expression at full weight.
6. Preview transitions or combinations where supported.
7. Test the expression through the target application.

**Checkpoint:** Test neutral, all five vowels, blink, and at least one emotion before moving on.

---

# 6. Blend Shape Proxy Optimization and Re-export

This stage is intended for projects that need to reorganize or correct facial morphs after the initial VRM export.

## 6.1 Inspect the imported VRM's facial data

If using the VRM Add-on for Blender:

1. Import the configured VRM.
2. Inspect the mesh Shape Keys.
3. Inspect the VRM expression / Blend Shape Proxy data exposed by the add-on.
4. Record the existing expression-to-Shape-Key relationships before changing them.

The exact controls exposed by the Blender add-on depend on its version. If a feature is not available in the installed add-on, perform the equivalent expression setup in Unity instead.

## 6.2 Convert combined expressions carefully

If an expression is composed of several individual morphs, decide whether it should remain a combined VRM expression or whether its underlying Shape Keys need to be separated for easier editing.

Do not duplicate or rename Shape Keys without checking their actual mesh deformation.

A safe process:

1. Save a new working copy.
2. Record the original expression bindings.
3. Make one change at a time.
4. Preview the resulting facial shape.
5. Re-import the model into Unity.
6. Re-check the expression bindings.

## 6.3 Update expression bindings

After modifying Shape Keys:

- Reassign the relevant bindings.
- Remove references to Shape Keys that no longer exist.
- Check for duplicate bindings.
- Verify that the expression still affects the correct mesh.
- Test the result in Play Mode.

Export a new version only after the bindings have been checked.

Suggested filename:

```text
Character_VRM_Expressions02.vrm
```

---

# 7. Collider and Advanced Spring Bone Setup

Colliders help keep simulated bone chains from passing through the body or other parts of the model. They should be added only where they improve the result.

## 7.1 Plan collider placement

Before creating colliders, identify where the moving chains may intersect the body.

Examples:

- Head or neck area for hair
- Upper torso for front hair or accessories
- Waist or hips for skirt sections
- Other accessory surfaces where a chain should not pass through

Use as few colliders as practical. Excessive or overlapping collision shapes can make motion difficult to tune.

## 7.2 Create collider objects (UniVRM 0.x)

1. Open the character hierarchy in Unity.
2. Locate the bone that should act as the collider's parent.
3. Create an empty GameObject under that bone.
4. Reset or adjust its local transform as appropriate.
5. Give it a descriptive name, such as:
   - `Head_Collider`
   - `Chest_Collider`
   - `Waist_Collider`
   - `Hair_Collider`
6. Add the Spring Bone Collider component supported by the installed UniVRM version.
7. Configure its shape and dimensions.

The object should follow the intended body part when the character moves.

## 7.3 Adjust collider position and radius

Tune the collider against the model's actual geometry.

Check:

- The collider is centered on the intended body region.
- Its radius is large enough to prevent obvious penetration.
- It is not so large that it pushes hair or clothing far away.
- It follows the correct parent bone.
- It does not interfere with unrelated Spring Bone chains.

Use a visible collider gizmo where available. Test from the front, side, and back.

## 7.4 Create and assign collider groups

1. Create or configure the relevant Spring Bone Collider Group.
2. Add the intended collider objects.
3. Select the Spring Bone component that needs collision.
4. Assign the appropriate Collider Group.
5. Enter Play Mode.
6. Check whether the chain is prevented from passing through the body.
7. Adjust placement and radius if necessary.

A collider group should contain only the collision shapes needed by that Spring Bone chain.

## 7.5 Collision troubleshooting

| Symptom | Possible cause | What to inspect |
|---|---|---|
| Hair passes through the head | Collider missing or not assigned | Collider component and group assignment |
| Hair floats too far away | Collider is too large or misplaced | Radius and local position |
| Chain jitters near a collider | Overlapping colliders or aggressive settings | Collider overlap and Spring Bone tuning |
| Collider moves incorrectly | Wrong parent bone or transform | Hierarchy and local transform |
| One chain collides but another does not | Group assignment differs | Spring Bone component's collider list |

**Checkpoint:** Test collision while moving the model, not only in its rest pose.

---

# 8. Final VRM Export

## 8.1 Pre-export checklist

Before exporting, confirm:

- Humanoid mapping is valid.
- T-Pose and model orientation are correct.
- Meshes and materials are present.
- Textures are included or correctly referenced.
- Spring Bone chains are assigned.
- Collider groups are assigned where needed.
- Expression bindings are valid.
- Lip-sync vowels are distinguishable.
- Metadata and license information are complete.
- The Unity Console has no relevant export errors.

## 8.2 Export the final VRM

Select the correct top-level model object and use the exporter for the selected UniVRM version.

For UniVRM 0.x, use the VRM0 exporter provided by the installed package. Exporter labels and options can vary by release.

Review normalization options such as Pose Freeze when prompted. Normalization may be needed when the hierarchy contains non-default rotation or scale, such as after adding accessories. Do not change transforms blindly; inspect the exporter preview and compare the result.

Suggested filename:

```text
Character_VRM_Final.vrm
```

Keep earlier test exports until the final model has passed testing.

---

# 9. MateEngine Testing

A successful VRM export does not guarantee that every feature behaves exactly as expected in MateEngine. The target runtime is the final compatibility test.

## 9.1 Import and initial inspection

1. Import the final VRM into MateEngine.
2. Confirm that the model loads without errors.
3. Check model scale and orientation.
4. Check materials and transparency.
5. Check whether the model's default expression is neutral.
6. Leave the model idle and observe it before testing more complex behavior.

## 9.2 Functional test checklist

| Feature | Test |
|---|---|
| Model loading | Model appears without missing meshes or textures |
| Humanoid setup | Body pose and orientation are correct |
| Facial expressions | Neutral and emotion expressions work |
| Lip-sync | A, I, U, E, O produce distinct mouth shapes |
| Eye behavior | Blink and gaze behavior work if configured |
| Hair physics | Hair chains move naturally |
| Clothing physics | Skirt and clothing chains behave correctly |
| Accessories | Ribbons and small accessories do not wobble excessively |
| Collisions | Moving chains do not visibly pass through the body |
| Stability | No persistent jitter, stretching, or unexpected displacement |

## 9.3 Test one feature at a time

If a problem appears, isolate it:

1. Test the model without secondary motion if possible.
2. Test one Spring Bone chain.
3. Add its collider group.
4. Test expressions separately.
5. Test lip-sync separately.
6. Re-enable the complete configuration.

This makes it easier to identify whether the issue comes from the source model, export, UniVRM setup, or MateEngine runtime behavior.

---

# 10. Troubleshooting Reference

| Problem | Likely area to investigate |
|---|---|
| Model fails to import into Blender | MMD Tools version, source file validity, missing resources |
| Textures are missing in Blender or Unity | Texture paths, file names, import settings |
| Humanoid Avatar is invalid | Missing or incorrectly mapped required bones |
| Model has incorrect orientation | Armature/root transform and export normalization |
| Mesh deforms incorrectly | Weights, bone hierarchy, rest pose, or mapping |
| Materials look different after export | Shader differences, alpha mode, culling, texture assignment |
| Spring Bone does not move | Wrong chain assignment, missing component, disabled runtime support |
| Spring Bone moves too much | Stiffness, gravity, drag, chain length, or scale |
| Hair passes through the body | Collider setup or group assignment |
| Facial expression does not work | Missing Shape Key, incorrect binding, unsupported preset |
| Lip-sync looks unnatural | Vowel shapes are too similar or have incorrect weights |
| VRM exports but MateEngine behaves differently | Runtime feature support or version compatibility |

When reporting a problem, record:

- Blender version
- MMD Tools version
- Unity version
- UniVRM version
- MateEngine version
- The exact error message
- Which stage produced the problem
- Whether the problem also occurs in a separate VRM viewer or test project

---

# Workflow Summary

```text
MMD Model (.pmx / .pmd)
        |
        v
Blender + MMD Tools
        |
        v
Inspect Meshes, Materials, Bones, and Morphs
        |
        v
Correct Weights and Optimize Bone Hierarchy
        |
        v
Unity + UniVRM
        |
        v
Configure Humanoid Avatar and T-Pose
        |
        v
Configure Materials and VRM Metadata
        |
        v
Export Initial VRM
        |
        v
Re-import and Verify the VRM
        |
        v
Configure Spring Bone
        |
        v
Configure Blend Shapes and Expressions
        |
        v
Configure Colliders
        |
        v
Export Final VRM
        |
        v
Test in MateEngine
        |
        v
Final Compatibility Check
```

---

# Compatibility and Version Notes

## UniVRM 0.x

The main instructions in this guide follow the UniVRM 0.x workflow. Common components include:

- `VRMBlendShapeProxy`
- `BlendShapeAvatar` / `BlendShapeClip`
- VRM 0.x Spring Bone components
- VRM 0.x Collider and Collider Group components

The precise Inspector layout and exporter menu can vary between 0.x releases.

## UniVRM 1.0

UniVRM 1.0 reorganizes the runtime model around `Vrm10Instance`. The expression and Spring Bone setup are not a direct one-to-one copy of the 0.x component workflow.

In broad terms:

- The old `VRMBlendShapeProxy` workflow is replaced by the VRM 1.0 expression runtime.
- Spring Bone configuration is managed through the VRM 1.0 instance and its Spring settings.
- Collider and joint setup follows the VRM 1.0 component structure.

If using UniVRM 1.0, follow the official VRM 1.0 tutorial rather than searching for the old `secondary` folder or 0.x component names.

## MateEngine compatibility

MateEngine documentation states that it supports VRM 0.x and VRM 1.x, but the behavior of individual features should still be verified in the MateEngine version being used.

Do not assume that a feature visible in the Unity Inspector is necessarily implemented identically by every runtime.

---

# Official References

- MMD Tools: https://github.com/MMD-Blender/blender_mmd_tools
- MMD Tools documentation: https://github.com/MMD-Blender/blender_mmd_tools/wiki
- UniVRM — How to make a VRM: https://vrm.dev/en/vrm/how_to_make_vrm/
- UniVRM — Set up VRM: https://vrm.dev/en/vrm/how_to_make_vrm/setup_vrm/
- UniVRM — Blend Shape settings: https://vrm.dev/en/univrm/blendshape/univrm_blendshape/
- UniVRM — VRM 1.0 Spring Bone: https://vrm.dev/en/univrm1/vrm1_tutorial/springbone/
- UniVRM — 0.x to 1.0 API changes: https://vrm.dev/en/api/api_update/
- MateEngine Official Wiki: https://github.com/shinyflvre/Mate-Engine/wiki

> **Final note:** Treat each export as a checkpoint. Keep the source MMD model, Blender working file, Unity project, and intermediate VRM exports. A staged workflow makes it much easier to locate problems and revise the model without rebuilding the entire pipeline.
