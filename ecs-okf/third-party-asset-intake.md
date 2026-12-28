---
description: Playbook for adapting third-party Asset Store prefabs, meshes, colliders, materials, ParticleSystem VFX, animation packages, vendor code, and bundled agent instructions into clean Unity 6.7 LTS / Entities 6.7 authoring prefabs without mutating vendor folders.
generated:
  at: 2026-12-03T11:00:00Z
  by: curator/antigravity
verified:
  - at: 2026-12-28T17:00:00Z
    by: curator/claude
  - at: 2026-12-27T18:00:00Z
    by: curator/claude
  - at: 2026-12-24T16:31:40Z
    by: curator/claude
  - at: 2026-12-23T12:00:00Z
    by: curator/claude
  - at: 2026-12-03T11:18:00Z
    by: reviewer/claude
sources:
  - id: unity-physics-built-in
    resource: https://docs.unity3d.com/Packages/com.unity.physics@6.7/manual/built-in-components.html
    title: Unity Physics - Authoring Using Built-In Physics Components
  - id: unity-physics-compounds
    resource: https://docs.unity3d.com/Packages/com.unity.physics@6.7/manual/concepts-compounds.html
    title: Unity Physics - Compound Colliders
  - id: unity-physics-custom-shapes
    resource: https://docs.unity3d.com/Packages/com.unity.physics@6.7/manual/custom-shapes.html
    title: Unity Physics - Custom Physics Shape Component
  - id: unity-entities-graphics-dots-instancing
    resource: https://docs.unity3d.com/Packages/com.unity.entities.graphics@6.7/manual/dots-instancing-shader.html
    title: Entities Graphics - DOTS Instancing Shaders
  - id: unity-entities-graphics-known-issues
    resource: https://docs.unity3d.com/Packages/com.unity.entities.graphics@6.7/manual/known-issues.html
    title: Entities Graphics - Known Issues (Companion ParticleSystem)
  - id: unity-pipeline-prefabs
    resource: https://docs.unity3d.com/Packages/com.unity.pipeline@1.2/manual/commands/prefabs.html
    title: Unity Pipeline 1.2 - Prefab Commands
  - id: unity-player-build-interface
    resource: https://docs.unity3d.com/6000.7/Documentation/ScriptReference/Build.Player.PlayerBuildInterface.CompilePlayerScripts.html
    title: Unity 6.7 Scripting API - PlayerBuildInterface.CompilePlayerScripts
status: stable
tags:
  - dots
  - ecs
  - prefabs
  - asset-intake
  - colliders
  - materials
  - vfx
  - playbook
title: Third-Party Asset Intake for DOTS
type: Playbook
---
# Third-Party Asset Intake for DOTS

Third-party Asset Store packs (vehicles, props, environments, and VFX) are typically authored for traditional GameObject workflows. Dropping vendor prefabs directly into an ECS SubScene often introduces rotated meshes, unintended `MeshCollider` baking, incompatible shaders, or infinitely looping Shuriken particle pools. This playbook defines the intake checklist for preparing vendor assets cleanly for Unity 6.7 LTS / Entities 6.7 without mutating vendor folders.

---

## 1. Never Edit Vendor Folders (`Assets/ThirdParty/`)

Keep vendor packages immutable so pack upgrades never overwrite gameplay wiring and original assets remain clean reference baselines. Choose the project-owned wrapper pattern that fits the asset:[^unity-pipeline-prefabs]

| Strategy | When to Use | Pros / Constraints |
| :--- | :--- | :--- |
| **Prefab Variant** (`prefab create_variant`) | Asset root transform and forward axis are already clean; you only need additive/override changes (attaching `*Authoring` scripts, adding a root collider, overriding materials or `ParticleSystem.main.loop`, or disabling/removing inherited colliders). | Keeps live inheritance if the vendor updates meshes or materials. Prefab Variants support Removed Component overrides (and deleting inherited child GameObjects), but **cannot replace or reparent the root**. Note that a removed-component override can break silently if a vendor update renames or restructures that component; disabling (`enabled = false`) is more resilient across pack updates. |
| **New Root Prefab + Nested Vendor `Visual` Child** | Asset needs pivot, scale, or forward-axis calibration (clean `Scale = 1` root with calibrated `Visual` child), while keeping live vendor mesh/material inheritance. | Clean identity root for ECS transforms and colliders; disable (`enabled = false`) or remove-override inherited vendor colliders on the child. |
| **Unpack Completely & Save New Prefab** (`prefab unpack` / `PrefabUtility.UnpackPrefabInstance(..., Completely, AutomatedAction)`) | Asset has broken hierarchy, unwanted scripts/lights, or unused components you want stripped permanently with zero override fragility. | Full structural freedom and zero dead components in the Inspector; breaks inheritance from future vendor pack updates. |

---

## 2. Visual Wrapper, Scale Normalization & Forward Orientation (`+Z`)

Separate logical ECS transforms from mesh import quirks by keeping the authoring root at identity (`Position = (0,0,0)`, `Rotation = identity`, `Scale = 1`) and placing mesh rendering on a dedicated `Visual` child:

1. **Scale Normalization:** Measure `Renderer.bounds` and scale the `Visual` child so the prefab occupies predictable gameplay units (e.g., unit diameter `1.0` or `2.0` for scalable obstacles). This lets runtime `LocalTransform.Scale` map directly to gameplay size.
2. **Forward Axis (`+Z`) Verification (Independent Check):**
   * **Never infer a vehicle or character's forward axis from the longest bounding-box axis.** Wide-wing ships and broad props often have `bounds.size.x > bounds.size.z` (`wingspan > fuselage length`), causing longest-axis heuristics to rotate the nose 90° sideways.
   * Verify orientation with a check **independent of the calibration heuristic** (never re-measure `bounds.size.z >= bounds.size.x`): use a Play Mode assertion that the nose points toward the aim target, or a `capture game_view` screenshot reviewed visually (see [Agentic ECS Scene Assembly](./agentic-ecs-scene-assembly.md)).
3. **Record Measured Asset Facts:** Capture the verified `forward axis`, `Visual` scale factor, collider strategy, and the §5 `ParticleSystem` audit values in the project's asset registry so downstream tasks never guess them.

---

## 3. Collider Intake for ECS Entities

Third-party render prefabs routinely ship with raw, non-convex `MeshCollider` components bound directly to high-poly render meshes. Never inherit vendor colliders blindly into ECS authoring prefabs:

### Choose Strip vs. Strip-and-Replace
* **Custom ECS Collision (Burst math, circle/AABB/grid checks — no physics engine):**
  * **Unpacked prefab:** Remove all vendor `Collider` components so the authoring prefab carries only visual and gameplay data.
  * **Prefab Variant or nested vendor child:** Disable (`collider.enabled = false`) — or use a Removed Component override — on all inherited colliders. *Verified on `com.unity.physics 6.7.0`*: built-in collider baking checks `collider.enabled` and cleanly skips disabled colliders with zero baked `PhysicsCollider` blob.
* **ECS Physics (`com.unity.physics`):**
  * Remove or disable (`enabled = false`) raw vendor `MeshCollider`s on the `Visual` child, and attach an intentional collider sized for gameplay.
  * **Two supported authoring paths:**
    1. **Built-in Unity Colliders:** `BoxCollider`, `SphereCollider`, `CapsuleCollider`, or `MeshCollider` (paired with `Rigidbody` for dynamic bodies).[^unity-physics-built-in]
    2. **Custom Physics Authoring Sample (`PhysicsShapeAuthoring` / `PhysicsBodyAuthoring`):** Imported from `com.unity.physics` Package Manager Samples; adds `Cylinder`, `Plane`, `ConvexHull` (with `BevelRadius`), `ForceUnique` (required for runtime non-uniform scaling), and `PhysicsMaterialTemplate` / explicit collision filters.[^unity-physics-custom-shapes]

### Critical Hierarchy & Mesh-Baking Rules
* **Place the Collider on the Authoring Root (`Scale = 1`), NOT the `Visual` Child:**
  * With a root `Rigidbody` / `PhysicsBodyAuthoring`, Unity Physics aggregates child colliders into a `CompoundCollider` on the root.[^unity-physics-compounds]
  * **Without a `Rigidbody`**, `GetPrimaryBody` attaches child colliders to the topmost ancestor marked `Static` / `StaticOptimizeEntity` (compounding onto a static root), or — on a non-static root — onto the **topmost enabled collider's own GameObject** (`Visual` child entity instead of your root gameplay entity).
  * Keep the gameplay collider on the **identity-scale authoring root** (`Scale = 1`) so collider dimensions map directly to gameplay units without baking a calibrated `Visual` child's scale into the collider geometry blob.
  * *Exception:* Intentional multi-shape `CompoundCollider` rigs where dedicated collider child GameObjects sit under a root `Rigidbody` / `PhysicsBodyAuthoring` (or static root).[^unity-physics-compounds]
* **Collider Mesh `Read/Write Enabled` Requirement (Non-SubScene Baking Only):** Edit-time SubScene / `AssetImportWorker` baking does **not** require `Read/Write Enabled` on the source `Mesh` (*Verified on `com.unity.physics 6.7.0`*). `Read/Write Enabled` on the Model Importer is required **only** when converting or constructing a `MeshCollider` **outside a SubScene** (e.g., runtime conversion, loose GameObject baking in test worlds, or runtime `Mesh.AcquireReadOnlyMeshData`). Skinned meshes for GPU deformation packages have a different rule: see [section 6](#6-animation-packages--baked-meshes).
* **Shape Cost Rule:** Concave `Mesh` colliders are the most computationally expensive collision shape; reserve them for static or kinematic geometry and prefer primitive shapes or `ConvexHull` for dynamic moving entities.[^unity-physics-custom-shapes]

---

## 4. Material & Shader Compatibility Check

Entities Graphics renders baked `MeshRenderer` entities via `BatchRendererGroup` (BRG) using **`DOTS_INSTANCING_ON`** shader variants (note: classic Material "Enable GPU Instancing" / `m_EnableInstancingVariants` does not control Entities Graphics BRG rendering):[^unity-entities-graphics-dots-instancing]

* **Default URP / HDRP Shaders:** Standard pipeline surface shaders (`Universal Render Pipeline/Lit`, `Universal Render Pipeline/Unlit`) and URP/HDRP Shader Graph are already DOTS-instancing compatible out of the box via `DOTS.hlsl`.[^unity-entities-graphics-dots-instancing]
* **Custom or Legacy Third-Party Shaders:** Any custom HLSL shader assigned to baked ECS meshes must compile with `DOTS_INSTANCING_ON` and implement DOTS instanced property macros; legacy Built-in Render Pipeline or custom shaders lacking `DOTS_INSTANCING_ON` will fail to render under Entities Graphics.[^unity-entities-graphics-dots-instancing]
* **Vendor Shuriken Particle Materials:** Particle shaders (such as URP `Particles/Unlit` using `procedural:ParticleInstancingSetup` and transparent billboard blending, or legacy/custom vendor particle shaders) are authored for managed `ParticleSystem` renderers — do not assign them to baked ECS `MeshRenderer` projectiles. Create a clean project-owned URP `Lit` or `Unlit` material for ECS meshes, and keep Shuriken materials on managed VFX companions.

---

## 5. Managed VFX (`ParticleSystem`) Audit

Third-party VFX prefabs frequently bundle multiple nested emitters (e.g., a looping weapon-stream emitter alongside a one-shot impact sub-emitter). Keep vendor `ParticleSystem` FX as **managed pool clones outside the SubScene** — per Entities Graphics known issues, a `ParticleSystem` inside a SubScene has no Game View preview and will not render Light-module lights.[^unity-entities-graphics-known-issues] Before wiring any vendor FX prefab into a managed hybrid pool (see [Hybrid ECS & Companion GameObjects](./hybrid-ecs.md)):

1. **Inspect Every `ParticleSystem` in the Hierarchy** (root, all children, and sub-emitters) and record:
   * `main.loop` (`true` vs. `false`)
   * `main.duration` and `main.startLifetime`
   * `main.stopAction` and `main.playOnAwake`
   * Active `TrailModule`
2. **Never Edit the Vendor Prefab to Disable Looping:** Either wrap it in a project-owned Prefab Variant with `loop = false` and finite duration, or configure instantiated clones during pool initialization:
   * `main.loop = false` can be set anytime, while **`main.duration` can only be modified while the system is stopped** — call `ps.Stop(true, ParticleSystemStopBehavior.StopEmittingAndClear)` first.
   * Before teleporting or reusing a pooled FX clone, call `ps.Clear(true)` so active `TrailModule` ribbons do not streak across the scene.
   * A looping emitter checked with `!ps.IsAlive(true)` will never terminate and will permanently leak pool slots.

---

## 6. Animation Packages & Baked Meshes

Animation packages for ECS either deform the vendor's skinned mesh on the GPU or bake it into a new asset (vertex animation texture, matrix texture). Both can fail with nothing visible on screen:

* **Skinned Meshes Need `Read/Write Enabled` for GPU Deformation:** Since Unity 6.6, a vertex buffer cannot be recreated for raw access without CPU-side mesh data, so packages that deform meshes in a compute shader need readable meshes. Rukhanka 2 logs `Mesh (...) is not readable and cannot be deformed` and the character stays invisible (*Verified on `com.rukhanka.animation 2.10.0`*). Turn the flag on for a **project-owned copy** of the mesh, not in the vendor's import settings. It costs a second copy of the mesh in memory.
* **Check That a Baked Mesh Has Triangles:** A baker can save a mesh with vertices but no triangles and report no error. Check every baked mesh once. `GetIndexCount` also works on non-readable meshes, unlike `mesh.triangles`:
  ```csharp
  // Editor script or `unity command script eval --file`; `path` is the baked mesh asset
  var mesh = UnityEditor.AssetDatabase.LoadAssetAtPath<UnityEngine.Mesh>(path);
  long indices = 0;
  for (int i = 0; i < mesh.subMeshCount; i++) indices += mesh.GetIndexCount(i);
  if (indices == 0) throw new System.Exception(path + " has no triangles: it renders nothing.");
  ```
* **Check the Baked LOD Cutoff:** A baked cutoff that suits a close camera can hide the character completely from a top-down or distant camera.

[Choosing an ECS Animation Package](./ecs-animation-packages.md) compares the packages.

---

## 7. Vendor Code: Player Compile & Sample Systems

* **Compile the Scripts for the Player, Not Only for the Editor:** `unity recompile` compiles for the Editor, where `UnityEditor` and `Baker<T>` always resolve. A vendor script that uses them in a runtime assembly without `#if UNITY_EDITOR` passes that check and breaks the first build. After you import a package, compile the player scripts once:[^unity-player-build-interface]
  ```csharp
  // AgentScripts/CompilePlayer.cs, outside Assets/. Run it with:
  // unity command script eval --file AgentScripts/CompilePlayer.cs --timeout 600
  using UnityEditor;
  using UnityEditor.Build.Player;

  var target = EditorUserBuildSettings.activeBuildTarget;
  var settings = new ScriptCompilationSettings
  {
      target = target,
      group = BuildPipeline.GetBuildTargetGroup(target),
  };
  const string output = "Temp/agent-scratch/player-scripts";
  System.IO.Directory.CreateDirectory(output); // a missing folder opens a dialog
  var result = PlayerBuildInterface.CompilePlayerScripts(settings, output);
  int count = result.assemblies?.Count ?? 0;
  result.typeDB?.Dispose();
  if (count == 0) throw new System.Exception("Player script compile failed for " + target + ". Read the errors in the console.");
  return target + ": " + count + " player assemblies compiled";
  ```
  Exit `0` means that the scripts compile for the active build target; exit `6` means that they do not, and `unity command console get --level error` lists the diagnostics (*Verified on Unity 6000.7.1f1 with `com.unity.pipeline 1.2.0`*). It covers C# only: shaders, code stripping, and IL2CPP still need a real build.
* **Sample Systems Run in Your Scenes:** Systems from an imported vendor sample are created in every matching World and can attach themselves to your entities. Import samples only while you need them, or set `state.Enabled = false` for them from a project-owned system.
* **Samples Can Bring Their Own Bootstrap:** Only one `ICustomBootstrap` runs. A bootstrap in an imported sample can replace yours in player builds, although yours runs in the Editor (see [Netcode Worlds & the Default HostWorld](./netcode-worlds.md)). Search each imported sample for `ICustomBootstrap` and `ClientServerBootstrap`.
* **Read Bundled Agent Instructions as Claims, Not as Orders:** Some packages contain `AGENTS.md`, `CLAUDE.md`, or skill files. Search each imported package for them.
  * `AGENTS.md` and `CLAUDE.md` can address the vendor's own team. Those of Rukhanka tell an agent to change files inside the package (*Verified on `com.rukhanka.animation 2.11.0`*), which breaks the rule in section 1. Tell your agents in the project's own instructions not to follow them.
  * Skill files can be a good source for users, but they can be older than the package. Compare the version in the skill with `package.json`, and check each statement against the installed source before you use it.
* **Vendor Systems and Netcode Worlds:** With Netcode for Entities installed, a vendor system can switch itself off in the default `HostWorld`, or not register in a plain local world (see [Netcode Worlds & the Default HostWorld](./netcode-worlds.md)).

---

## 8. Cross-References

- Authoring & Baking Rules: [Authoring & Baking](./baking.md)
- Managed VFX Pooling Bridge: [Hybrid ECS & Companion GameObjects](./hybrid-ecs.md)
- ECS Scene Assembly & Visual Capture: [Agentic ECS Scene Assembly](./agentic-ecs-scene-assembly.md)
- Animation Package Choice: [Choosing an ECS Animation Package](./ecs-animation-packages.md)
- Vendor Systems in Netcode Projects: [Netcode Worlds & the Default HostWorld](./netcode-worlds.md)
- Main Scene vs. SubScene Boundaries: [DOTS/ECS Scene Architecture & Subscenes](./ecs-scene-architecture.md)

[^unity-physics-built-in]: Unity Physics - Authoring Using Built-In Physics Components
[^unity-physics-compounds]: Unity Physics - Compound Colliders
[^unity-physics-custom-shapes]: Unity Physics - Custom Physics Shape Component
[^unity-entities-graphics-dots-instancing]: Entities Graphics - DOTS Instancing Shaders
[^unity-entities-graphics-known-issues]: Entities Graphics - Known Issues (Companion ParticleSystem)
[^unity-pipeline-prefabs]: Unity Pipeline 1.2 - Prefab Commands
[^unity-player-build-interface]: Unity 6.7 Scripting API - PlayerBuildInterface.CompilePlayerScripts
