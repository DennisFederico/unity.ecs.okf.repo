---
description: Architectural division between Main Scenes and Subscenes, runtime scene streaming with SceneSystem, scene instancing with ImportEntity, hierarchy baking, and scene sections in Unity 6.7 LTS / Entities 6.7.
generated:
  at: 2026-09-07T19:15:00Z
  by: curator/antigravity
verified:
  - at: 2026-12-23T12:00:00Z
    by: curator/claude
  - at: 2026-12-03T10:00:00Z
    by: curator/antigravity
sources:
  - id: unity-entities-subscenes
    resource: https://docs.unity3d.com/Packages/com.unity.entities@6.7/manual/conversion-subscenes.html
    title: Unity Entities 6.7 - Subscenes
  - id: unity-entities-load-scene
    resource: https://docs.unity3d.com/Packages/com.unity.entities@6.7/manual/streaming-loading-scenes.html
    title: Unity Entities 6.7 - Loading Scenes
  - id: unity-entities-workflow-intro
    resource: https://docs.unity3d.com/Packages/com.unity.entities@6.7/manual/ecs-workflow-intro.html
    title: Unity Entities 6.7 - ECS Workflow Introduction
  - id: unity-entities-graphics-known-issues
    resource: https://docs.unity3d.com/Packages/com.unity.entities.graphics@6.7/manual/known-issues.html
    title: Entities Graphics - Known Issues (Lighting & Subscenes)
  - id: unity-entities-scene-instancing
    resource: https://docs.unity3d.com/Packages/com.unity.entities@6.7/manual/streaming-scene-instancing.html
    title: Unity Entities 6.7 - Scene Instancing
  - id: unity-entities-scene-sections
    resource: https://docs.unity3d.com/Packages/com.unity.entities@6.7/manual/streaming-scene-sections.html
    title: Unity Entities 6.7 - Scene Sections
  - id: unity-entities-transform-usage-flags
    resource: https://docs.unity3d.com/Packages/com.unity.entities@6.7/manual/transforms-usage-flags.html
    title: Unity Entities 6.7 - Transform Usage Flags
  - id: unity-entities-upgrade-guide
    resource: https://docs.unity3d.com/Packages/com.unity.entities@6.7/manual/upgrade-guide.html
    title: Unity Entities 6.7 - Upgrade Guide
  - id: unity-upgrade-guide-67
    resource: https://docs.unity3d.com/6000.7/Documentation/Manual/UpgradeGuideUnity67.html
    title: Unity 6.7 Manual - Upgrade to Unity 6.7
status: stable
tags:
  - dots
  - ecs
  - subscene
  - scene-system
  - streaming
  - baking
  - scene-architecture
title: DOTS/ECS Scene Architecture & Subscenes
type: Architecture Guide
---
# DOTS/ECS Scene Architecture & Subscenes

In Unity Entities, scenes are partitioned into managed root scenes and unmanaged **Subscenes**. Authoring GameObjects and their associated `Baker<T>` classes will **not** be baked into unmanaged entities unless they reside inside a Subscene. Understanding scene boundaries, hierarchy baking, and runtime scene streaming is fundamental to building scalable DOTS worlds.[^unity-entities-subscenes]

---

## 1. The Subscene Requirement

A Subscene is a standard Unity `.unity` scene asset referenced by a `Unity.Scenes.SubScene` component attached to a GameObject in your root scene:

* **In the Unity Editor**:
  * **Open Subscene**: The subscene is in *Authoring Mode*. GameObjects and MonoBehaviours are visible in the Hierarchy and editable in the Inspector.
  * **Closed Subscene**: The subscene is in *Entity Mode*. Authoring GameObjects are converted into live ECS entities and rendered via the DOTS batch renderer.
* **At Runtime / In Player Builds**:
  * Authoring GameObjects do not exist in player builds.
  * Only the serialized entity binary cache is loaded into memory, providing near-instantaneous load times and zero managed garbage collection overhead.

> [!IMPORTANT]
> Any GameObject carrying an Authoring `MonoBehaviour` placed in the root main scene will **not** be baked. It remains a standard managed GameObject at runtime. All entity authoring must be placed inside a Subscene.

---

## 2. Strict Hierarchy Separation

Maintain a clean structural division between managed Unity systems and unmanaged ECS worlds:

```
Root Main Scene (Managed Unity Realm)
├── Main Camera (URP Camera + UniversalAdditionalCameraData, AudioListener)
├── Directional Light (Primary / Global Sun Light)
├── UI Document / Canvas (UI Toolkit or UGUI)
├── Global Volume (URP Post-Processing & Environment Settings)
└── Entities_SubScene (GameObject with Unity.Scenes.SubScene component)
    └── [References: Level_Entities.unity]

Level_Entities.unity (Unmanaged DOTS Realm - Inside Subscene)
├── GameConfig (Singleton Authoring: Spawners, Level Boundaries)
├── PlayerSpawnPoint
├── EnvironmentGeometry (Static Renderable Meshes)
└── Local Baked Lights / Reflection Probes (Optional — tied to streamed chunk only)
```

| Realm | Objects Allowed | Reason |
| :--- | :--- | :--- |
| **Main Scene** | Cameras, **Primary / Global Directional Light**, UI Document/Canvas, Post-Processing Volumes, AudioListeners, companion GameObjects. | Managed engines, global ambient/shadow cascades, and UI/Audio require standard `GameObject` lifecycles in the root scene. |
| **Subscene** | GameObjects with `Baker<T>` components, spawner configs, environment geometry, colliders, and optional local baked lights / Reflection Probes. | Strictly converted to unmanaged entities (or baked companion graphics components) during the baking pipeline. |

> [!WARNING]
> **Keep the Primary Directional Light in the Main Scene:** Per Entities Graphics known issues, if *all* directional lights reside inside a Subscene, ambient lighting goes missing in Editor Play Mode and player builds, and shadow cascade distances diverge from normal scene behavior.[^unity-entities-graphics-known-issues] Automatic lightmap generation is also disabled for Subscenes (use manual **Generate Lighting**), and each shared Subscene can store only one baked lightmap context.

---

## 3. Runtime Scene Streaming via `SceneSystem`

Subscenes can be loaded, streamed, and unloaded dynamically at runtime from unmanaged `ISystem` structs using `SceneSystem`:[^unity-entities-load-scene]

### Step 1: Authoring Scene Reference
```csharp
using UnityEngine;
using Unity.Entities;
using Unity.Entities.Serialization;

#if UNITY_EDITOR
// SceneAsset is an Editor type: without the guard, the Player build does not compile
public class LevelManagerAuthoring : MonoBehaviour
{
    public UnityEditor.SceneAsset NextLevelScene;

    class Baker : Baker<LevelManagerAuthoring>
    {
        public override void Bake(LevelManagerAuthoring authoring)
        {
            var entity = GetEntity(TransformUsageFlags.None);
            AddComponent(entity, new LevelLoaderConfig
            {
                SceneReference = new EntitySceneReference(authoring.NextLevelScene)
            });
        }
    }
}
#endif

public struct LevelLoaderConfig : IComponentData
{
    public EntitySceneReference SceneReference;
}
```

### Step 2: Streaming in an `ISystem`
```csharp
using Unity.Entities;
using Unity.Scenes;
using Unity.Burst;

[BurstCompile]
public partial struct LevelStreamSystem : ISystem
{
    private Entity _loadedSceneEntity;

    [BurstCompile]
    public void OnCreate(ref SystemState state)
    {
        state.RequireForUpdate<LevelLoaderConfig>();
    }

    [BurstCompile]
    public void OnUpdate(ref SystemState state)
    {
        var config = SystemAPI.GetSingleton<LevelLoaderConfig>();

        // 1. Asynchronously load the subscene
        if (_loadedSceneEntity == Entity.Null)
        {
            _loadedSceneEntity = SceneSystem.LoadSceneAsync(
                state.WorldUnmanaged, 
                config.SceneReference
            );
        }

        // 2. Poll loading progress
        if (_loadedSceneEntity != Entity.Null && 
            SceneSystem.IsSceneLoaded(state.WorldUnmanaged, _loadedSceneEntity))
        {
            // Scene is fully loaded and entities are active
        }
    }

    [BurstCompile]
    public void OnDestroy(ref SystemState state)
    {
        // 3. Unload when tearing down
        if (_loadedSceneEntity != Entity.Null)
        {
            SceneSystem.UnloadScene(state.WorldUnmanaged, _loadedSceneEntity);
        }
    }
}
```

> [!NOTE]
> `LoadSceneAsync` and `UnloadScene` can make structural changes. Do not call them inside a `foreach` over a query; copy the entities or components to an array first.[^unity-entities-load-scene]

### Scene Instancing with Per-Instance Data (`ImportEntity`)
To load the same scene several times, for example as tiles, use `SceneLoadFlags.NewInstance`. Every instance is an exact copy, so pass the data that differs (such as an offset) on an entity through `LoadParameters.ImportEntity`:[^unity-entities-scene-instancing]

```csharp
using Unity.Burst;
using Unity.Collections;
using Unity.Entities;
using Unity.Entities.Serialization;
using Unity.Mathematics;
using Unity.Scenes;
using Unity.Transforms;

public struct TileOffset : IComponentData
{
    public float3 Value;
}

public static class TileLoader
{
    public static Entity LoadTile(ref SystemState state, EntitySceneReference scene, float3 offset)
    {
        // Main-world entity that carries the per-instance data.
        // Keep it alive until the scene is loaded, then destroy it yourself.
        Entity data = state.EntityManager.CreateEntity();
        state.EntityManager.AddComponentData(data, new TileOffset { Value = offset });

        return SceneSystem.LoadSceneAsync(state.WorldUnmanaged, scene, new SceneSystem.LoadParameters
        {
            Flags = SceneLoadFlags.NewInstance,
            ImportEntity = data
        });
    }
}

// Runs in the streaming world, before the entities move to the main world
[BurstCompile]
[WorldSystemFilter(WorldSystemFilterFlags.ProcessAfterLoad)]
public partial struct ApplyTileOffsetSystem : ISystem
{
    private EntityQuery _offsets;

    [BurstCompile]
    public void OnCreate(ref SystemState state)
    {
        _offsets = SystemAPI.QueryBuilder().WithAll<TileOffset>().Build();
        state.RequireForUpdate(_offsets);
    }

    [BurstCompile]
    public void OnUpdate(ref SystemState state)
    {
        using NativeArray<TileOffset> offsets = _offsets.ToComponentDataArray<TileOffset>(Allocator.Temp);

        foreach (TileOffset offset in offsets)
        {
            foreach (var transform in SystemAPI.Query<RefRW<LocalTransform>>().WithNone<Parent>())
            {
                transform.ValueRW.Position += offset.Value;
            }
        }

        // Destroy the imported copy, or it moves into the main world with the scene
        state.EntityManager.DestroyEntity(_offsets);
    }
}
```

> [!WARNING]
> `PostLoadCommandBuffer` was the earlier way to pass this data. It is a compile error (`CS0619`) on Entities 6.7, and so is `SubScene.HierarchyColor`.[^unity-entities-upgrade-guide]

### From a Scene Entity to Its `SubScene` (`SubSceneReference`)
On Unity 6.7, scene and section entities no longer have the managed `SubScene` component. They have the unmanaged `SubSceneReference` component.[^unity-upgrade-guide-67] Read its `SubScene` field on the main thread, in code that is not Burst-compiled:

```csharp
using Unity.Entities;
using Unity.Scenes;

public static class SceneEntityUtility
{
    // sceneEntity: a scene or section entity that a SubScene component manages
    public static SubScene GetSubScene(EntityManager entityManager, Entity sceneEntity)
    {
        return entityManager.HasComponent<SubSceneReference>(sceneEntity)
            ? entityManager.GetComponentData<SubSceneReference>(sceneEntity).SubScene.Value
            : null;
    }
}
```

> [!CAUTION]
> Old code can fail without an error. `GetComponentObject<SubScene>` is a compile error (`CS0619`), but `HasComponent<SubScene>(entity)` and `.WithAll<SubScene>()` still compile, and no longer match scene or section entities. Change them to `SubSceneReference`. *Compile behavior verified on `com.unity.entities 6.7.0`.*

### Scene Sections
Large subscenes can partition entities into **Scene Sections** during baking.[^unity-entities-scene-sections] In the Editor, sections apply only when the subscene is closed.
* **Section 0**: The default section; it always exists. Put here the essential collision geometry, physics bodies, and gameplay spawn points.
* **Section 1+**: High-detail visual meshes, decorations, and props that can stream in asynchronously without stalling gameplay logic.

---

## 4. Transform Hierarchy Baking (Parent & Child)

When authoring parent-child GameObjects inside a Subscene:
* **Dynamic Hierarchies**: If parent and child GameObjects are both baked with `TransformUsageFlags.Dynamic`, the baker automatically attaches a `Parent` component to the child entity and a `Child` dynamic buffer element to the parent entity. Runtime transform systems propagate movements down the tree.
* **Static Flattening**: If no parent in the hierarchy is `Dynamic`, children baked with `TransformUsageFlags.Renderable` get only a `LocalToWorld` in world space, without `Parent` or `LocalTransform`.[^unity-entities-transform-usage-flags]
* **Renderable Child of a Dynamic Parent**: The child still gets `LocalTransform` and `Parent`, so that it follows the parent. To detach it, use `TransformUsageFlags.WorldSpace`; the child then stays in place when the parent moves.

---

## 5. Best Practices & Guidelines

* **Subscene Placement**:
  * *Prefer*: Placing all DOTS/ECS authoring GameObjects strictly inside a Subscene.
  * *Avoid*: Placing authoring scripts in the root main scene (they will never be baked into entities).
* **Managed/Unmanaged Separation**:
  * *Prefer*: Keeping Cameras, the Primary Directional Light, UI Documents/Canvases, Global Volumes, and AudioListeners in the root main scene.
  * *Prefer*: Keeping gameplay singletons, spawners, and environment geometry inside the Subscene (only placing local lights or reflection probes in a Subscene when tied to streamed level chunks with manual Generate Lighting).
* **Hierarchy Optimization**:
  * *Prefer*: `TransformUsageFlags.Renderable` for the whole static hierarchy (root and children) to avoid runtime `Parent`/`Child` overhead.
  * *Prefer*: `TransformUsageFlags.Dynamic` strictly when child objects must move or rotate relative to their parent at runtime.
* **Streaming Strategy**:
  * *Prefer*: Using `SceneSystem.LoadSceneAsync()` with `EntitySceneReference` for asynchronous runtime streaming.

---

## 6. Cross-References

- ECS Foundations: [ECS Fundamentals vs OOP](ecs-fundamentals.md)
- Authoring & Bakers: [Authoring & Baking](baking.md)
- Runtime Instantiation: [Entity Spawning & Prefabs](entity-spawning.md)
- Agentic Workflows: [Agentic ECS Scene Assembly](./agentic-ecs-scene-assembly.md) and [Agentic Scene Assembly](./agentic-scene-assembly.md)
- Asset Loading: [Asset References & Streaming](./unity-asset-streaming.md)
- Managed Bridges: [Hybrid ECS & Managed Bridges](./hybrid-ecs.md)

[^unity-entities-subscenes]: Unity Entities 6.7 - Subscenes
[^unity-entities-load-scene]: Unity Entities 6.7 - Loading Scenes
[^unity-entities-workflow-intro]: Unity Entities 6.7 - ECS Workflow Introduction
[^unity-entities-graphics-known-issues]: Entities Graphics - Known Issues (Lighting & Subscenes)
[^unity-entities-scene-instancing]: Unity Entities 6.7 - Scene Instancing
[^unity-entities-scene-sections]: Unity Entities 6.7 - Scene Sections
[^unity-entities-transform-usage-flags]: Unity Entities 6.7 - Transform Usage Flags
[^unity-entities-upgrade-guide]: Unity Entities 6.7 - Upgrade Guide
[^unity-upgrade-guide-67]: Unity 6.7 Manual - Upgrade to Unity 6.7
