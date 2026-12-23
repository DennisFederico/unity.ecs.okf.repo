---
description: Ground-up DOTS/ECS scene and SubScene assembly playbook for Unity 6.7 LTS / Entities 6.7 using native com.unity.pipeline 1.2+ commands, ECS-only script eval steps, placement checks, and Play Mode baking verification.
generated:
  at: 2026-12-03T10:00:00Z
  by: curator/antigravity
verified:
  - at: 2026-12-23T12:00:00Z
    by: curator/claude
sources:
  - id: unity-entities-subscenes
    resource: https://docs.unity3d.com/Packages/com.unity.entities@6.7/manual/conversion-subscenes.html
    title: Unity Entities 6.7 - Subscenes
  - id: unity-entities-graphics-known-issues
    resource: https://docs.unity3d.com/Packages/com.unity.entities.graphics@6.7/manual/known-issues.html
    title: Entities Graphics - Known Issues (Lighting & Subscenes)
  - id: unity-pipeline-docs
    resource: https://docs.unity3d.com/Packages/com.unity.pipeline@1.2/manual/index.html
    title: Unity Pipeline 1.2 - Agent Control & Command Reference
status: stable
tags:
  - dots
  - ecs
  - subscene
  - unity-cli
  - pipeline
  - scene-assembly
  - baking
  - playbook
title: Agentic ECS Scene Assembly
type: Playbook
---
# Agentic ECS Scene Assembly

Assembling a Unity 6.7 LTS / Entities 6.7 scene from the ground up requires strict separation between the managed **Main Scene** and the baked **SubScene** (see [DOTS/ECS Scene Architecture & Subscenes](./ecs-scene-architecture.md)). This playbook builds on [Agentic Scene Assembly](./agentic-scene-assembly.md) and documents the **ECS-specific steps, caveats, and verification checks** not covered by the general `unity-pipeline` skill.[^unity-entities-subscenes][^unity-pipeline-docs]

> [!NOTE]
> **Anti-Drift Rule:** This card names native `com.unity.pipeline 1.2+` commands and only the arguments carrying ECS meaning (such as `--template empty`). Consult the `unity-pipeline` skill and `unity command --format json` for full flag syntax, `--project-path` targeting, and exit-code handling.

---

## 1. Ground-Up ECS Scene Assembly Sequence

### Step 1: Create & Populate the Entity SubScene (`--template empty`)
Create the SubScene asset first so it exists on disk before the Main Scene references it:

1. **Create Blank SubScene:** Run native `unity command scene create` with `--template empty` at `Scenes/<SceneName>_Entities.unity`. Use this name by default, so that each SubScene is easy to match with its Main Scene; follow the project's convention if it has a different one.
   * *Why `--template empty`:* Guarantees **0** default Main Cameras and **0** default Directional Lights inside the SubScene.
2. **Populate ECS Authoring Hierarchy:** Instantiate authoring prefabs (`prefab instantiate`), create pure-data singleton GameObjects (`gameobject create`), and attach Authoring `MonoBehaviour` / `Baker<T>` components (`component add` / `component set_properties`, or `script run --file AgentScripts/...` outside `Assets/` for bulk wiring).
3. **Save SubScene:** Run native `unity command scene save`.

### Step 2: Create & Configure the Managed Main Scene (`--template default`)
Create the root managed scene holding rendering, camera, lighting, UI, and hybrid companions:

1. **Create Main Scene:** Run native `unity command scene create` with `--template default` (seeds `Main Camera` + primary `Directional Light`).
2. **Verify URP Camera & Primary Lighting:**
   * Ensure `Main Camera` carries `UniversalAdditionalCameraData` in URP projects and is positioned/rotated for the target perspective.
   * Keep the **primary / global Directional Light in the Main Scene** (placing all directional lights inside a SubScene causes missing ambient lighting and shifted shadow cascades in Play Mode and builds).[^unity-entities-graphics-known-issues]
3. **Add UI & Managed Bridges:** Configure UI Toolkit (`UIDocument` + `PanelSettings` with runtime theme) or uGUI `Canvas`, plus any managed bridge GameObjects.

### Step 3: Link & Open the SubScene Anchor (ECS-Only `script eval --file`)
Because `com.unity.pipeline 1.2` still has no native `subscene` commands, link and open the `Unity.Scenes.SubScene` anchor via a short `.cs` file outside `Assets/` executed with `unity command script eval --file`:

```csharp
using UnityEditor;
using UnityEditor.SceneManagement;
using UnityEngine;
using Unity.Scenes;
using Unity.Scenes.Editor;

var subAsset = AssetDatabase.LoadAssetAtPath<SceneAsset>("Assets/Scenes/<SceneName>_Entities.unity");
var anchor = new GameObject("Entities_SubScene");
var sub = anchor.AddComponent<SubScene>();
sub.SceneAsset = subAsset;   // Use C# setter so _SceneGUID is populated cleanly
sub.AutoLoadScene = true;

EditorSceneManager.SaveOpenScenes();
SubSceneUtility.EditScene(new[] { sub }); // Opens SubScene in Hierarchy for live baking
EditorSceneManager.SaveOpenScenes();
return "Linked and opened SubScene";
```

* *Why use `sub.SceneAsset` in C#:* Assigning the C# `SceneAsset` property updates both `_SceneAsset` and `_SceneGUID` deterministically; raw serialized property edits can leave `_SceneGUID` unset until Inspector validation.
* **Save & Register in Build Settings:** Run native `unity command editor save_all` (open scenes only; use `editor save_project` for assets and settings) followed by **`unity command scene add_to_build`** for the Main Scene (do *not* add the SubScene itself as a standalone Build Settings scene unless intentionally loaded directly). Verify `ProjectSettings/EditorBuildSettings.asset` updated on disk.

---

## 2. Mandatory ECS Placement Audit (Before Play Mode)

Run these deterministic checks before declaring scene rigging complete:

1. **Zero Authoring Scripts in Main Scene:** Inspect `scene get_hierarchy` on the Main Scene and confirm **0** `*Authoring` `MonoBehaviour` components live outside the SubScene (anything in the Main Scene is **never** baked into entities).[^unity-entities-subscenes]
2. **SubScene Hygiene:** Inspect `scene get_hierarchy` on the SubScene and confirm **0** Cameras, **0** primary Directional Lights, **0** AudioListeners, and **0** `UIDocument` / `Canvas` components.
3. **Build Settings Persistence:** Confirm the Main Scene is listed and enabled at the expected build index in `ProjectSettings/EditorBuildSettings.asset` on disk.

---

## 3. Play Mode Baking & Visual Verification Loop

1. **Capture Pre-Run Console Cursor:** Run `unity command console status` to record the baseline cursor.
2. **Enter Play Mode:** Run `unity command editor.playmode start` (automatically enables Run In Background for the session) and wait with `unity wait ready`. If a command exits with `12`, `17`, or `18`, see the exit-code table in [Agentic Scene Assembly](./agentic-scene-assembly.md) before you continue.
3. **Verify Baked ECS World (`script eval --file`):** Query `World.DefaultGameObjectInjectionWorld.EntityManager` (calling `.Dispose()` explicitly on any `EntityQuery` or `NativeArray` — avoid `using var` in Roslyn script mode) to assert:
   * Expected baked singletons (`GameConfig`, `GameState`, spawner/pool configs) exist.
   * Pool initialization flags report `Initialized == true` and entity counts match config (using `EntityQuery` with `EntityQueryOptions.IgnoreComponentEnabledState`, which excludes baked `Prefab` entities).
   * Player/core entities exist at expected initial transforms.
4. **Capture Visual Sanity Frame:** Run `unity command capture game_view --output-path ...` to verify camera framing, asset orientation, and lighting visually.
5. **Confirm Zero Console Errors & Stop:** Run `unity command console get` from your saved cursor at error level (must be **0** errors), then exit Play Mode with `unity command editor.playmode stop`.

---

## 4. Cross-References

- General CLI Scene Protocol & Visual Handoff: [Agentic Scene Assembly](./agentic-scene-assembly.md)
- Main Scene vs. SubScene Architecture: [DOTS/ECS Scene Architecture & Subscenes](./ecs-scene-architecture.md)
- Authoring & Baking: [Authoring & Baking](./baking.md)
- Baked Prefabs & Spawning: [Entity Spawning & Prefabs](./entity-spawning.md)

[^unity-entities-subscenes]: Unity Entities 6.7 - Subscenes
[^unity-entities-graphics-known-issues]: Entities Graphics - Known Issues (Lighting & Subscenes)
[^unity-pipeline-docs]: Unity Pipeline 1.2 - Agent Control & Command Reference
