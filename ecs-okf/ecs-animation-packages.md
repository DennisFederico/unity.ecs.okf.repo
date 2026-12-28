---
description: How to choose a skeletal animation package for ECS characters, with measured frame times for a hero and a horde, CPU and GPU engine limits, known defects per version, and how to combine animated rigs with Netcode for Entities ghosts, in Unity 6.7 LTS / Entities 6.7.
generated:
  at: 2026-12-27T18:00:00Z
  by: curator/claude
verified:
  - at: 2026-12-28T17:00:00Z
    by: curator/claude
sources:
  - id: rukhanka-engines
    resource: https://docs.rukhanka.com/animation-engines
    title: Rukhanka Animation - Animation Engines
  - id: rukhanka-netcode
    resource: https://docs.rukhanka.com/netcode
    title: Rukhanka Animation - Working with Netcode
  - id: rukhanka-changelog
    resource: https://docs.rukhanka.com/changelog
    title: Rukhanka Animation - Changelog
  - id: rukhanka-upgrading
    resource: https://docs.rukhanka.com/upgrading_rukhanka
    title: Rukhanka Animation - Upgrading
  - id: vat-baker-store
    resource: https://assetstore.unity.com/packages/slug/367924
    title: Unity Asset Store - VAT Baker
  - id: gpu-animation-lite-store
    resource: https://assetstore.unity.com/packages/slug/246164
    title: Unity Asset Store - Gpu Animation Entities LITE
status: stable
tags:
  - dots
  - ecs
  - animation
  - skinning
  - vertex-animation-texture
  - horde
  - netcode
  - vendor-packages
title: Choosing an ECS Animation Package
type: Architecture Guide
---
# Choosing an ECS Animation Package

Asset Store packages animate skinned characters in ECS in two ways. They either **evaluate a skeleton** each frame (Rukhanka Animation System 2) or **play back a baked texture** (VAT Baker, Gpu Animation Entities). This card helps you to choose one for a hero and one for a horde. Package behavior changes quickly: check every version-specific statement again after an update.

---

## 1. Decide by What the Character Needs

| The character needs | Use |
| :--- | :--- |
| Inverse kinematics, root motion, events that move bones, bone positions in gameplay code | Skeleton evaluated on the **CPU** |
| Blending between clips, many characters, no bone access in gameplay code | Skeleton evaluated on the **GPU** |
| Very many distant characters, few clips, simple transitions | Baked **vertex or matrix texture** |

Rukhanka 2 contains both engines. Both support generic and humanoid rigs, weighted blending, avatar masks, and animation events; for humanoids with avatar masks, see the defect in section 3. Only the CPU engine supports inverse kinematics, root motion, procedural animation, blend shapes, bone position writeback, and physics.[^rukhanka-engines] So one package can animate a hero (CPU engine) and a horde (GPU engine). Both engines deform the mesh on the GPU.[^rukhanka-engines]

To switch an entity at run time, change the enabled state of `GPUAnimationEngineTag`. Do this only on entities that have the component.[^rukhanka-engines]

---

## 2. Measured Cost

One humanoid character type, all characters visible, top-down camera. Average time of a whole frame:

| Package and version | 500 characters | 1,000 characters | Process memory, 500 characters |
| :--- | :--- | :--- | :--- |
| Same scene with one character | 0.76 ms | | |
| Rukhanka 2.10.0, GPU engine, with a local fix for humanoid rigs | 1.26 ms | 1.87 ms | 966 MB |
| VAT Baker 1.2.0 (shaders patched) | 0.92 ms | 1.11 ms | 762 MB |
| Gpu Animation Entities LITE 1.4.0 | 1.10 ms | 1.65 ms | 768 MB |

*Measured on Unity 6000.7.1f1 in a Windows Mono release build at 3440 x 1440 on an RTX 5080.* This is one run per package on one fast PC, so ignore differences of about 0.1 ms. IL2CPP was not measured.

**Conclusion**: at 500 characters on such a PC, all three packages are far below a 60 FPS frame budget of 16.7 ms. Choose by appearance and features first. Measure again on your weakest target device before you choose by speed.

---

## 3. What to Check per Package

### Rukhanka Animation System 2
* **Use 2.11.0 or later for humanoid rigs on the GPU engine.** In 2.10.0 they stop with a `Size must match` assertion and are not animated. 2.11.0 fixes this.[^rukhanka-changelog]
* **Use 2.11.0 or later with Netcode for Entities 7.** It adds support for the renamed namespace `Unity.Netcode`, and fixes two errors in a `HostWorld`: culling was switched off, and predicted ghosts played at double speed.[^rukhanka-changelog]
* **Updating from 2.10.x to 2.11.0 is a breaking change.** Animation hashes change, all SubScenes must be rebaked, and the baking API loses its avatar arguments. Do not keep hashes from the older version in assets, save files, or network messages.[^rukhanka-upgrading]
* **2.11.0 interpolates with cubic curves by default.** Define `RUKHANKA_LINEAR_ANIMATION_INTERPOLATION` for the linear mode.[^rukhanka-changelog]
* **Times of 2.11.0** (*measured in release builds, one game scene with 500 characters*): not slower than 2.10.0. The main thread needed 0.14 to 0.21 ms less per frame; the whole frame gained less, because the GPU was the limit. The table in section 2 was not measured again.

#### Defect in 2.11.0: a masked layer moves the hips of a humanoid
A humanoid rig is affected if it plays a second layer whose avatar mask leaves out **Root**, for example an upper-body aiming layer above a run cycle. The hips turn away from the pose that Unity's Animator gives, and the legs turn with them. This happens on the CPU engine and on the GPU engine.

*Measured on `com.rukhanka.animation 2.11.0` against Unity's Animator*, with an override layer at weight 1: two different humanoids were wrong by 14 to 23 degrees on average while they moved. Standing, they were wrong by 5 and 23 degrees. With only one layer, the difference was 0 degrees. Version 2.10.0 was not compared with Unity's Animator.

**Cause** (*from the source of 2.11.0*): the solver takes the position and direction of the body only from layers whose mask includes Root, but the poses of the other bones from all layers. It then turns and shifts the hips to make the two agree.

| The masked layer rotates | Effect on the hips |
| :--- | :--- |
| Spine, chest, upper chest, or shoulder bones | They turn and shift (*turning measured with an upper-body layer; the rest from the source*) |
| Only the neck, arms below the shoulder bone, legs, or feet of an avatar with toes | They shift, but do not turn (*from the source, not measured*) |
| Only the head bone, eyes, jaw, hands, fingers, or toes | None (*from the source, not measured*) |

In an avatar mask, `LeftArm` and `RightArm` include the shoulder bones, and `Head` includes the neck. So an arms-only mask can also turn the hips.

Additive layers use the same code (*from the source, not measured*). Generic rigs do not use this solver.

**What you can do:**
* No setting that avoids it is known. If you add Root to the mask, the upper-body clip also controls the body position and direction, and the base layer loses them.
* For aiming, use one layer and Rukhanka's aim IK (CPU engine only). It runs after the hips are placed (*from the source, not measured*).
* For other upper-body clips, compare the hips with Unity's Animator before you accept the result. The remaining choices are to accept the difference, to wait for a vendor fix, or to change the solver in a local copy of the package.
* Check this again after each update.

### VAT Baker
[VAT Baker on the Asset Store](https://assetstore.unity.com/packages/slug/367924).[^vat-baker-store] *Verified on VAT Baker 1.2.0 with Unity 6000.7.1f1*:
* It blends between clips, but the pose jumps at the end of the fade.
* It bakes positions and no normals. The lighting does not follow the pose: a character that has fallen down is lit as if it were standing.
* Its URP shaders needed changes to work on Unity 6.7.

### Gpu Animation Entities LITE
[Gpu Animation Entities LITE on the Asset Store](https://assetstore.unity.com/packages/slug/246164).[^gpu-animation-lite-store] *Verified on Gpu Animation Entities LITE 1.4.0 with Unity 6000.7.1f1*:
* It changes clips without a transition.
* On Unity 6.7 its baker saves a mesh without triangles and reports no error.
* Its baked LOD cutoff can hide the characters from a top-down camera.

[Third-Party Asset Intake for DOTS](./third-party-asset-intake.md) contains the general checks for these errors: readable meshes, baked triangle counts, and a player compile.

---

## 4. Animated Characters and Netcode for Entities

You can put the rig on the ghost, or on a separate entity that only shows the ghost.

| | Rig on the ghost | Rig on a separate visual entity |
| :--- | :--- | :--- |
| `RUKHANKA_WITH_NETCODE` (Rukhanka) | Defined | Not needed |
| What is sent | Animator state of every ghost, in addition to its transform | Only what your own component contains, for example one byte for the current action |
| Who evaluates the animator controller | The server, and clients for predicted ghosts | Each host or client world, from the received action |
| Suited for | Few characters whose animation must match exactly | **Hordes**, and all characters whose animation is only visual |

### Rig on the ghost (Rukhanka)
* Define `RUKHANKA_WITH_NETCODE`. Without it, Rukhanka runs only in client and local worlds, and sends no animation data.[^rukhanka-netcode] A `HostWorld` counts as a client world; a dedicated server and thin clients do not animate.
* **Predicted ghosts**: the animator controller runs in `PredictedSimulationSystemGroup`. **Interpolated ghosts**: the client does not run the controller; it uses the animation state that it receives from the server.[^rukhanka-netcode]
* An interpolated ghost therefore stands still if this state does not arrive (*from the source of `com.rukhanka.animation 2.11.0`; not tested in a running game*). Check that the ghost sends the variants of `AnimatorControllerLayerComponent` and `AnimatorControllerParameterComponent`, and that the server runs the controller. Netcode does not send components on **child** entities of a ghost by default.
* **Predicted ghosts**: set the animator parameters before `RukhankaPredictedAnimationSystemGroup`, inside the prediction group (*from the source of 2.11.0; not tested*).
* **Do not leave the define out with rigs on ghosts.** Each client then animates the ghost by itself, without rollback, and the render components stay on the ghost prefabs of a dedicated server (*from the source of 2.11.0; not tested*). Use a separate visual entity instead.
* Measure the snapshot size with your real number of characters before you choose this for a horde.

### Rig on a separate visual entity
Keep the ghost small, and let each world with a client role create the visual entity itself. With Rukhanka you can leave `RUKHANKA_WITH_NETCODE` undefined if no ghost carries a rig: the visual entities still animate in host and client worlds (*Verified on `com.rukhanka.animation 2.11.0` with `com.unity.netcode 7.2.0`, in the Editor and in player builds*).

```csharp
using Unity.Burst;
using Unity.Entities;
using Unity.Netcode;
using Unity.Transforms;
using Rukhanka; // RukhankaAnimationSystemGroup

// On the ghost: the only animation data that is sent
public struct CharacterAction : IComponentData
{
    [GhostField] public byte Value; // for example 0 = idle, 1 = walk, 2 = attack
}

// On the visual entity: which ghost it shows
public struct VisualOf : IComponentData
{
    public Entity Ghost;
}

[BurstCompile]
[WorldSystemFilter(WorldSystemFilterFlags.ClientSimulation)]
[UpdateInGroup(typeof(SimulationSystemGroup))]
[UpdateBefore(typeof(RukhankaAnimationSystemGroup))] // the group of your animation package
public partial struct VisualFollowsGhostSystem : ISystem
{
    [BurstCompile]
    public void OnUpdate(ref SystemState state)
    {
        var transforms = SystemAPI.GetComponentLookup<LocalTransform>();

        foreach (var (visual, entity) in SystemAPI.Query<RefRO<VisualOf>>()
            .WithAll<LocalTransform>().WithEntityAccess())
        {
            // False when the ghost has despawned: another system removes the visual
            if (transforms.TryGetComponent(visual.ValueRO.Ghost, out LocalTransform pose))
            {
                transforms[entity] = pose;
            }
        }
    }
}
```

* Set the animator parameters of the visual entity from `CharacterAction` in the same way, also **before** the group of the animation package. After it, they take effect one frame later.
* You do not need `[UpdateAfter(typeof(PredictedSimulationSystemGroup))]`. That group is `OrderFirst` in `SimulationSystemGroup`, so it always runs before this system.
* The visual entity is not a ghost, so Rukhanka treats it as a local character and updates it every frame.
* You must destroy the visual entity yourself when the ghost despawns. An [ICleanupComponentData](./cleanup-components.md) on the ghost can hold the reference to it.

---

## 5. Writing Transforms Next to an Animation Package

A package that evaluates bones also writes transforms. With its CPU engine, Rukhanka writes the `LocalTransform` of bone entities, and also `PostTransformMatrix` where a bone entity has one (*Verified on `com.rukhanka.animation 2.11.0`*). A system of your own that writes the same component on the same entity must run after the animation systems and before `TransformSystemGroup`:

```csharp
[UpdateInGroup(typeof(SimulationSystemGroup))]
[UpdateAfter(typeof(Rukhanka.RukhankaAnimationSystemGroup))]
[UpdateBefore(typeof(TransformSystemGroup))]
```

See [Fixed Tick and Command-Driven Input](./ecs-fixed-step-and-commands.md) for a smoothing system that writes `PostTransformMatrix`.

---

## 6. Best Practices & Guidelines

* **Choice**:
  * *Prefer*: One package for hero and horde, if it is fast enough on your weakest target device.
  * *Avoid*: A decision based on store pages. Test your own character, camera distance, and clip changes.
* **Horde**:
  * *Prefer*: The GPU engine or baked textures, with the rig on a separate visual entity in a network game.
  * *Avoid*: Gameplay rules that read bone positions of horde characters.
* **Humanoid with an upper-body layer**:
  * *Prefer*: A comparison with Unity's Animator, same clips and parameters, before you accept a package version.
  * *Avoid*: Judging the pose only by looking at it. An error of 15 degrees in the hips is easy to miss from a distance.
* **Updates**:
  * *Prefer*: A note for each local patch with the vendor version that makes it unnecessary, and a rebake of all SubScenes after the update.
  * *Avoid*: Animation hashes in save files or network messages.

---

## 7. Cross-References

- Import Checks for Meshes & Vendor Code: [Third-Party Asset Intake for DOTS](./third-party-asset-intake.md)
- Vendor Systems in a `HostWorld`: [Netcode Worlds & the Default HostWorld](./netcode-worlds.md)
- Smooth Movement Between Ticks: [Fixed Tick and Command-Driven Input](./ecs-fixed-step-and-commands.md)
- Removing Visuals with Their Owner: [Cleanup Components](./cleanup-components.md)
- Movement of a Horde: [Crowd Flow Fields with Agents Navigation](./crowd-flow-fields.md)

[^rukhanka-engines]: Rukhanka Animation - Animation Engines
[^rukhanka-netcode]: Rukhanka Animation - Working with Netcode
[^rukhanka-changelog]: Rukhanka Animation - Changelog
[^rukhanka-upgrading]: Rukhanka Animation - Upgrading
[^vat-baker-store]: Unity Asset Store - VAT Baker
[^gpu-animation-lite-store]: Unity Asset Store - Gpu Animation Entities LITE
