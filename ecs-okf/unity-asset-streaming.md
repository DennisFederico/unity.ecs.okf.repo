---
description: Native ECS Content Archive streaming via EntitySceneReference, hybrid Addressables integration, asynchronous asset lifecycles, and memory release patterns in Unity 6.7 LTS / Entities 6.7.
generated:
  at: 2026-09-07T23:45:00Z
  by: curator/antigravity
verified:
  - at: 2026-12-23T12:00:00Z
    by: curator/claude
sources:
  - id: unity-entities-content-management
    resource: https://docs.unity3d.com/Packages/com.unity.entities@6.7/manual/content-management-intro.html
    title: Unity Entities 6.7 - Content Management Introduction
  - id: unity-entities-scenes-reference
    resource: https://docs.unity3d.com/Packages/com.unity.entities@6.7/manual/streaming-loading-scenes.html
    title: Unity Entities 6.7 - Load a Scene (EntitySceneReference)
  - id: unity-addressables-manual
    resource: https://docs.unity3d.com/Packages/com.unity.addressables@4.2/manual/index.html
    title: Unity Addressables Manual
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
  - addressables
  - streaming
  - entity-scene-reference
  - scene-system
  - memory
title: Asset References & Streaming
type: Architecture Guide
---
# Asset References & Streaming

In Unity Entities, handling external assets requires distinguishing between **pure unmanaged ECS content** (Subscenes, Entities Graphics meshes, baked entity prefabs) and **managed engine assets** (AudioClips, Addressable companion prefabs, dynamic DLC textures). Using the correct content management strategy ensures zero-stall loading and prevents unmanaged memory leaks.[^unity-entities-content-management]

---

## 1. Native ECS Content Archives vs. Addressables

| Content Management Pipeline | Target Assets | Runtime Mechanism | Best Suited For |
| :--- | :--- | :--- | :--- |
| **ECS Content Archives** (Built-in) | Subscenes, Baked Prefabs, Entities Graphics meshes | Serialized raw entity binary chunks streamed via `SceneSystem` | Entire levels, static environments, baked entity swarms, simulation prefabs. |
| **Unity Addressables** (`com.unity.addressables`) | Managed GameObjects, AudioClips, UI sprites, dynamic DLC skins | Asynchronous bundle loading on the managed main thread | On-demand character skins, voiceover audio, downloadable episodic content. |

> [!IMPORTANT]
> **Entities Native Asset Rule**: The Entities manual states that `Resources`, `AssetBundles`, and Addressables either do not work with Entities or are suboptimal for it, and recommends the built-in **content archives**.[^unity-entities-content-management] Use `EntitySceneReference` for scenes, and `WeakObjectReference<T>` for a single asset that you load and release yourself. Use Addressables only for managed content outside the entity world.

---

## 2. Native Subscene Streaming (`EntitySceneReference`)

For world chunks, levels, and large prefab catalogs, use `EntitySceneReference`. This struct serializes as an unmanaged weak reference during baking and resolves into content archives at runtime without keeping heavy managed asset handles in memory.[^unity-entities-scenes-reference]

### Step 1: Authoring Scene Reference
```csharp
using UnityEngine;
using Unity.Entities;
using Unity.Entities.Serialization;

#if UNITY_EDITOR
// SceneAsset is an Editor type: without the guard, the Player build does not compile
public class WorldChunkAuthoring : MonoBehaviour
{
    // Serialized reference to a Subscene asset in the project
    public UnityEditor.SceneAsset ChunkSubscene;

    class Baker : Baker<WorldChunkAuthoring>
    {
        public override void Bake(WorldChunkAuthoring authoring)
        {
            var entity = GetEntity(TransformUsageFlags.None);
            AddComponent(entity, new WorldChunkConfig
            {
                SceneReference = new EntitySceneReference(authoring.ChunkSubscene)
            });
        }
    }
}
#endif

public struct WorldChunkConfig : IComponentData
{
    public EntitySceneReference SceneReference;
}
```

### Step 2: Streaming in an Unmanaged `ISystem`
`SceneSystem.LoadSceneAsync` can make structural changes, so you cannot call it inside a `foreach` over a query.[^unity-entities-scenes-reference] Copy the matching entities first:

```csharp
using Unity.Burst;
using Unity.Collections;
using Unity.Entities;
using Unity.Scenes;

[BurstCompile]
public partial struct WorldChunkLoaderSystem : ISystem
{
    private EntityQuery _pendingChunks;

    [BurstCompile]
    public void OnCreate(ref SystemState state)
    {
        _pendingChunks = SystemAPI.QueryBuilder()
            .WithAll<WorldChunkConfig>()
            .WithNone<LoadedScene>()
            .Build();

        // No update when every chunk is already requested
        state.RequireForUpdate(_pendingChunks);
    }

    [BurstCompile]
    public void OnUpdate(ref SystemState state)
    {
        using NativeArray<Entity> entities = _pendingChunks.ToEntityArray(Allocator.Temp);

        foreach (Entity entity in entities)
        {
            WorldChunkConfig chunk = state.EntityManager.GetComponentData<WorldChunkConfig>(entity);

            // Returns the scene meta entity at once; the content arrives some frames later
            Entity sceneEntity = SceneSystem.LoadSceneAsync(state.WorldUnmanaged, chunk.SceneReference);

            // Add (not Set): the component is not on the entity yet
            state.EntityManager.AddComponentData(entity, new LoadedScene { SceneEntity = sceneEntity });
        }
    }
}

public struct LoadedScene : IComponentData
{
    public Entity SceneEntity;
}
```

Use `SceneSystem.IsSceneLoaded(state.WorldUnmanaged, sceneEntity)` to find out when the content is ready, and `SceneSystem.UnloadScene` with the same entity to unload it. To load one scene several times with different data for each copy, see the scene instancing section in [DOTS/ECS Scene Architecture & Subscenes](./ecs-scene-architecture.md).

On Unity 6.7, scene and section entities have the unmanaged `SubSceneReference` component in place of the managed `SubScene` component.[^unity-upgrade-guide-67] Only entities that a `SubScene` component manages refer to one; for a scene that you load with `LoadSceneAsync`, keep the returned entity.

---

## 3. Hybrid Asset Streaming via Addressables

When an entity requires dynamic managed assets (such as an audio track or companion particle prefab from an Addressable catalog), bridge the load asynchronously through a managed `SystemBase`:[^unity-addressables-manual]

> [!IMPORTANT]
> `AsyncOperationHandle<T>` contains managed fields, so it **cannot** be a field of an `IComponentData` or `ICleanupComponentData` struct (`CS8377`). Keep the handles in the managed system, and store only an integer ID on the entity.

### 1. Request & Cleanup Components
```csharp
using Unity.Collections;
using Unity.Entities;

// Stays on the entity while the asset is needed
public struct AssetLoadRequest : IComponentData
{
    public FixedString64Bytes AddressableKey;
}

// Survives DestroyEntity, so the bridge can release the handle
public struct AssetHandleCleanup : ICleanupComponentData
{
    public int HandleId;
}
```

### 2. Load, Poll & Release in One `SystemBase`
```csharp
using System.Collections.Generic;
using Unity.Entities;
using UnityEngine;
using UnityEngine.AddressableAssets;
using UnityEngine.ResourceManagement.AsyncOperations;

[UpdateInGroup(typeof(PresentationSystemGroup))]
public partial class AddressableLoadBridgeSystem : SystemBase
{
    private sealed class LoadedAsset
    {
        public AsyncOperationHandle<GameObject> Handle;
        public GameObject Instance;
        public bool Spawned;
    }

    private readonly Dictionary<int, LoadedAsset> _assets = new Dictionary<int, LoadedAsset>();
    private int _nextId;

    protected override void OnUpdate()
    {
        var ecbSingleton = SystemAPI.GetSingleton<BeginPresentationEntityCommandBufferSystem.Singleton>();
        var ecb = ecbSingleton.CreateCommandBuffer(World.Unmanaged);

        // 1. Start pending loads
        foreach (var (request, entity) in
            SystemAPI.Query<RefRO<AssetLoadRequest>>()
                     .WithNone<AssetHandleCleanup>()
                     .WithEntityAccess())
        {
            string key = request.ValueRO.AddressableKey.ToString();
            int id = ++_nextId;
            _assets.Add(id, new LoadedAsset { Handle = Addressables.LoadAssetAsync<GameObject>(key) });
            ecb.AddComponent(entity, new AssetHandleCleanup { HandleId = id });
        }

        // 2. Poll: instantiate each companion once its asset is loaded
        foreach (LoadedAsset asset in _assets.Values)
        {
            if (asset.Spawned || !asset.Handle.IsDone) continue;

            asset.Spawned = true;
            if (asset.Handle.Status == AsyncOperationStatus.Succeeded)
            {
                asset.Instance = UnityEngine.Object.Instantiate(asset.Handle.Result);
            }
        }

        // 3. Release: DestroyEntity removed AssetLoadRequest, only the cleanup component is left
        foreach (var (cleanup, entity) in
            SystemAPI.Query<RefRO<AssetHandleCleanup>>()
                     .WithNone<AssetLoadRequest>()
                     .WithEntityAccess())
        {
            if (_assets.Remove(cleanup.ValueRO.HandleId, out LoadedAsset asset))
            {
                Release(asset);
            }
            ecb.RemoveComponent<AssetHandleCleanup>(entity);
        }
    }

    protected override void OnDestroy()
    {
        foreach (LoadedAsset asset in _assets.Values)
        {
            Release(asset);
        }
        _assets.Clear();
    }

    private static void Release(LoadedAsset asset)
    {
        if (asset.Instance != null)
        {
            // Destroy is not allowed outside Play mode, for example in an EditMode test
            if (Application.isPlaying) UnityEngine.Object.Destroy(asset.Instance);
            else UnityEngine.Object.DestroyImmediate(asset.Instance);
        }
        if (asset.Handle.IsValid()) Addressables.Release(asset.Handle);
    }
}
```

---

## 4. Deterministic Memory Release via `ICleanupComponentData`

Every loaded Addressable handle **must** be released exactly once.[^unity-addressables-manual] The bridge above does this in two places:

* **Entity destroyed**: `DestroyEntity` removes `AssetLoadRequest` but keeps `AssetHandleCleanup`. Step 3 finds that combination, destroys the companion instance, releases the handle, and removes the cleanup component so that the entity can go away. To release an asset without destroying the entity, remove `AssetLoadRequest`.
* **World shutdown**: `OnDestroy` releases everything that is still loaded.

Destroy the instance before you release the handle, because the instance uses the loaded asset's data.

---

## 5. The Zero-Stall Async Rule

Never invoke synchronous completion methods in performance-critical paths:

* **Stall Risk**: Calling `.WaitForCompletion()` on an `AsyncOperationHandle` halts the main thread until disk or network streaming finishes, inducing noticeable frame rate hitches.
* **Asynchronous Discipline**: Always await completion via `.Completed` delegates, coroutines, or non-blocking polling (`handle.IsDone`).

---

## 6. Best Practices & Guidelines

* **Native Streaming**:
  * *Prefer*: `EntitySceneReference` and `SceneSystem.LoadSceneAsync()` for Subscenes, world chunks, and entity prefabs.
  * *Avoid*: `PostLoadCommandBuffer` (compile error on 6.7); use `LoadParameters.ImportEntity`.[^unity-entities-upgrade-guide]
  * *Avoid*: Using legacy `Resources.Load()` or standalone `AssetBundles` inside DOTS workflows.
* **Managed Companions**:
  * *Prefer*: Addressables for external dynamic assets (audio, skins, UI packs) bridged via `SystemBase`.
  * *Prefer*: An integer ID in an `ICleanupComponentData`, with the `AsyncOperationHandle` in the managed bridge system, to release memory when entities are destroyed.
  * *Avoid*: `AsyncOperationHandle` as a component field (managed type; does not compile).
* **Frame Rate Integrity**:
  * *Prefer*: Non-blocking asynchronous loading patterns.
  * *Avoid*: Calling `.WaitForCompletion()` on Addressables in gameplay or presentation systems.

---

## 7. Cross-References

- Subscenes & Scene System: [DOTS/ECS Scene Architecture & Subscenes](ecs-scene-architecture.md)
- Companion Entities: [Hybrid ECS & Companion GameObjects](hybrid-ecs.md)
- Cleanup Lifecycle: [Cleanup Components](cleanup-components.md)
- Systems Architecture: [High-Performance Systems with ISystem](ecs-systems.md)
- Compilation Diagnostics: [Common Compilation & Burst Errors](common-compilation-errors.md)

[^unity-entities-content-management]: Unity Entities 6.7 - Content Management Introduction
[^unity-entities-scenes-reference]: Unity Entities 6.7 - Load a Scene (EntitySceneReference)
[^unity-addressables-manual]: Unity Addressables Manual
[^unity-entities-upgrade-guide]: Unity Entities 6.7 - Upgrade Guide
[^unity-upgrade-guide-67]: Unity 6.7 Manual - Upgrade to Unity 6.7
