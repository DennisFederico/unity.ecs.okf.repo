---
description: Patterns for bridging pure unmanaged DOTS/ECS with managed GameObjects, Particle Systems, Audio, and UI using SystemBase, UnityObjectRef, and cleanup lifecycles in Unity 6.7 LTS / Entities 6.7.
generated:
  at: 2026-09-07T19:25:00Z
  by: curator/antigravity
verified:
  - at: 2026-12-23T12:00:00Z
    by: curator/claude
  - at: 2026-12-03T11:28:00Z
    by: reviewer/claude
sources:
  - id: unity-entities-systembase
    resource: https://docs.unity3d.com/Packages/com.unity.entities@6.7/manual/systems-systembase.html
    title: Unity Entities 6.7 - SystemBase
  - id: unity-entities-hybrid-components
    resource: https://docs.unity3d.com/Packages/com.unity.entities.graphics@6.7/manual/companion-components.html
    title: Entities Graphics 6.7 - Companion Components
  - id: unity-entities-cleanup-components
    resource: https://docs.unity3d.com/Packages/com.unity.entities@6.7/manual/components-cleanup.html
    title: Unity Entities 6.7 - Cleanup Components
  - id: unity-entities-dynamic-buffers
    resource: https://docs.unity3d.com/Packages/com.unity.entities@6.7/manual/components-buffer-introducing.html
    title: Unity Entities 6.7 - Dynamic Buffers
  - id: unity-particlesystem-isalive
    resource: https://docs.unity3d.com/6000.7/Documentation/ScriptReference/ParticleSystem.IsAlive.html
    title: Unity 6.7 ScriptReference - ParticleSystem.IsAlive
  - id: unity-particlesystem-stop
    resource: https://docs.unity3d.com/6000.7/Documentation/ScriptReference/ParticleSystem.Stop.html
    title: Unity 6.7 ScriptReference - ParticleSystem.Stop
  - id: unity-particlesystem-stopaction
    resource: https://docs.unity3d.com/6000.7/Documentation/ScriptReference/ParticleSystem.MainModule-stopAction.html
    title: Unity 6.7 ScriptReference - ParticleSystem.MainModule.stopAction
  - id: unity-entities-object-refs
    resource: https://docs.unity3d.com/Packages/com.unity.entities@6.7/manual/reference-unity-objects.html
    title: Unity Entities 6.7 - Reference Unity Objects in Your Code
  - id: unity-entities-upgrade-guide
    resource: https://docs.unity3d.com/Packages/com.unity.entities@6.7/manual/upgrade-guide.html
    title: Unity Entities 6.7 - Upgrade Guide
status: stable
tags:
  - dots
  - ecs
  - hybrid
  - systembase
  - gameobjects
  - unityobjectref
  - companion
title: Hybrid ECS & Companion GameObjects
type: Architecture Guide
---
# Hybrid ECS & Companion GameObjects

While core gameplay simulation in DOTS belongs in unmanaged, Burst-compiled `ISystem` structs, production games frequently require integration with engine features that remain fundamentally managed (such as AudioSources, Shuriken Particle Systems, VFX Graph, NavMeshAgents, and third-party SDKs). The **Hybrid ECS** paradigm provides structured patterns to bridge unmanaged Entities with managed GameObjects without sacrificing simulation performance.[^unity-entities-hybrid-components]

---

## 1. Dual Bridging Paradigms

| Paradigm | Master / Authority | Companion / Listener | Primary Use Case |
| :--- | :--- | :--- | :--- |
| **Entities-First** (Companion Pattern) | Unmanaged Entity (owns transform, health, physics) | Managed `GameObject` (follows entity transform) | Audio triggers, visual particle systems, NavMesh companions, complex ragdolls. |
| **GameObject-First** (Bridge Pattern) | Managed `MonoBehaviour` (owns UI, canvas, input) | Unmanaged Entity (receives data updates) | UI Toolkit screens, UGUI HUDs, dialogue trees, game settings menus. |

---

## 2. Unmanaged Managed References (`UnityObjectRef<T>`)

To allow an unmanaged `IComponentData` or `ICleanupComponentData` struct to hold a reference to a managed `UnityEngine.Object` (such as a `GameObject`, `AudioClip`, or `Transform`), Unity provides the `UnityObjectRef<T>` struct.[^unity-entities-object-refs] On Unity 6.7 this is the only supported way to store such a reference: the managed-component APIs (`GetComponentObject`, `AddComponentObject`, `SystemAPI.ManagedAPI`) are compile errors (`CS0619`), and `class`-based `IComponentData` is deprecated.[^unity-entities-upgrade-guide]

```csharp
using Unity.Entities;
using UnityEngine;

// 1. Unmanaged component holding a managed GameObject reference
public struct CompanionLink : IComponentData
{
    public UnityObjectRef<GameObject> Target;
}

// 2. Cleanup component to manage the companion's lifecycle
public struct CompanionCleanup : ICleanupComponentData
{
    public UnityObjectRef<GameObject> Instance;
}
```

### Conversion Rules:
`UnityObjectRef<T>` converts implicitly in both directions, and also has a `Value` property. It does **not** contain factory methods:
* **Managed to ECS**:
  ```csharp
  // Implicitly converts GameObject to UnityObjectRef<GameObject>
  companionLink.Target = myGameObject;
  ```
* **ECS to Managed**:
  ```csharp
  // .Value and the cast do the same thing; .Value is easier to find in a search
  GameObject go = companionLink.Target.Value;
  go.transform.position = worldPosition;
  ```

> [!WARNING]
> Do not attempt to invoke non-existent methods like `.FromObject()` or `UnityObjectRef.Instantiate()`.

### Limits:
* **Main Thread Only**: Read `.Value` (or cast) on the main thread in code that is not Burst-compiled. Jobs can copy the struct, but cannot use the object.
* **Not in Blob Assets**: `UnityObjectRef<T>` fields are not supported in blob data. Keep the reference on the component or buffer element next to the `BlobAssetReference<T>` (see [Blob Asset Data Tables](./blob-assets-data-tables.md)).[^unity-entities-object-refs]
* **Session-Scoped Value**: The stored ID is valid only in the current Editor or Player session. Unity converts it when it saves components, buffer elements, and shared components in an entity scene; do not write it to your own save files.[^unity-entities-object-refs]

### Reading Baked Companion Components (`GetCompanion<T>`)
Entities Graphics bakes a fixed set of managed components (such as `Light`, `ReflectionProbe`, `AudioSource`, `ParticleSystem`, `VisualEffect`, `SpriteRenderer`, `DecalProjector`, and `Volume`) to a hidden companion GameObject.[^unity-entities-hybrid-components] To read them in a loop, query `CompanionComponent<T>`:

```csharp
using Unity.Entities;
using UnityEngine;

public struct FlickerLightTag : IComponentData { }

[UpdateInGroup(typeof(PresentationSystemGroup))]
public partial class LightFlickerSystem : SystemBase
{
    protected override void OnUpdate()
    {
        float intensity = 1f + 0.2f * Mathf.Sin((float)SystemAPI.Time.ElapsedTime * 12f);

        foreach (var companion in
            SystemAPI.Query<RefRO<CompanionComponent<Light>>>()
                     .WithAll<FlickerLightTag>())
        {
            // Main thread only, not Burst-compiled
            Light light = companion.ValueRO.CompanionRef.Value;
            light.intensity = intensity;
        }
    }
}
```

If you have only an `Entity`, use the `EntityManager.GetCompanion<T>` extension method. It replaces `GetComponentObject<T>`, and throws if the entity has no `CompanionComponent<T>`:

```csharp
Light light = EntityManager.GetCompanion<Light>(entity);
```

Components that are not in the supported set, such as `Animator` and your own `MonoBehaviour`s, are removed from the companion during baking.[^unity-entities-hybrid-components] For those, bake a prefab reference as `UnityObjectRef<GameObject>` and instantiate it at runtime (section 4).

---

## 3. The `SystemBase` Managed Bridge

While `ISystem` is an unmanaged `struct` compiled by Burst, `SystemBase` is a managed `class` that runs on the Mono/.NET runtime.[^unity-entities-systembase] It can allocate managed memory, call Unity engine APIs, and invoke C# delegates.

### Key Rules for `SystemBase`:
1. **Fully Qualify UnityEngine.Object Methods**: Because `SystemBase` does not inherit from `UnityEngine.Object`, static helper methods like `Instantiate` or `Destroy` must be explicitly qualified (e.g., `UnityEngine.Object.Instantiate(...)`, `UnityEngine.Object.Destroy(...)`).
2. **Accessing Unmanaged World for ECBs**: When obtaining an `EntityCommandBuffer` inside `SystemBase`, use `World.Unmanaged` (do not look for `state.WorldUnmanaged`, which only exists in `ISystem`).

---

## 4. Companion Transform Synchronization Pattern

Below is the canonical `SystemBase` implementation for instantiating companion GameObjects and synchronizing their transforms with ECS simulation entities:

```csharp
using Unity.Entities;
using Unity.Transforms;
using UnityEngine;

[UpdateInGroup(typeof(PresentationSystemGroup))]
public partial class CompanionSyncSystem : SystemBase
{
    protected override void OnUpdate()
    {
        var ecbSingleton = SystemAPI.GetSingleton<BeginPresentationEntityCommandBufferSystem.Singleton>();
        var ecb = ecbSingleton.CreateCommandBuffer(World.Unmanaged);

        // 1. Initialization pass: instantiate companion GameObjects
        foreach (var (link, entity) in 
            SystemAPI.Query<RefRO<CompanionLink>>()
                     .WithNone<CompanionCleanup>()
                     .WithEntityAccess())
        {
            // Resolve the prefab reference and instantiate it
            GameObject prefab = link.ValueRO.Target.Value;
            GameObject instance = UnityEngine.Object.Instantiate(prefab);

            // Attach cleanup component with the live instance reference
            ecb.AddComponent(entity, new CompanionCleanup
            {
                Instance = instance
            });
        }

        // 2. Sync pass: update GameObject transforms to match ECS LocalToWorld
        foreach (var (transform, cleanup) in 
            SystemAPI.Query<RefRO<LocalToWorld>, RefRO<CompanionCleanup>>())
        {
            GameObject instance = cleanup.ValueRO.Instance.Value;
            if (instance != null)
            {
                instance.transform.SetPositionAndRotation(
                    transform.ValueRO.Position, 
                    transform.ValueRO.Rotation
                );
            }
        }
    }
}
```

---

## 5. Deterministic Lifecycle Cleanup

When an entity is destroyed via `ecb.DestroyEntity(entity)`, the entity is not immediately deallocated if it holds an `ICleanupComponentData`.[^unity-entities-cleanup-components] This allows a cleanup system to intercept the deletion and clean up the companion `GameObject`:

```csharp
[UpdateInGroup(typeof(PresentationSystemGroup))]
[UpdateAfter(typeof(CompanionSyncSystem))]
public partial class CompanionCleanupSystem : SystemBase
{
    protected override void OnUpdate()
    {
        var ecbSingleton = SystemAPI.GetSingleton<BeginPresentationEntityCommandBufferSystem.Singleton>();
        var ecb = ecbSingleton.CreateCommandBuffer(World.Unmanaged);

        // Entities that lost CompanionLink but still possess CompanionCleanup are destroyed
        foreach (var (cleanup, entity) in 
            SystemAPI.Query<RefRO<CompanionCleanup>>()
                     .WithNone<CompanionLink>()
                     .WithEntityAccess())
        {
            GameObject instance = cleanup.ValueRO.Instance.Value;
            if (instance != null)
            {
                UnityEngine.Object.Destroy(instance);
            }

            // Remove cleanup component to finalize entity deallocation
            ecb.RemoveComponent<CompanionCleanup>(entity);
        }
    }
}
```

---

## 6. Pooled One-Shot Managed VFX Bursts (`ParticleSystem`)

For transient bursts triggered by ECS simulation (such as projectile impacts or explosions), avoid spawning and destroying managed GameObjects every frame and keep `ParticleSystem` prefabs outside SubScenes (see [Third-Party Asset Intake for DOTS](./third-party-asset-intake.md)). Instead, attach a single-config singleton entity holding `VfxPoolConfig` and a `DynamicBuffer<ImpactVfxEvent>`[^unity-entities-dynamic-buffers], emit events from Burst `ISystem`s in `SimulationSystemGroup`, and drain them in the same frame inside a `PresentationSystemGroup` `SystemBase` bridge:

```csharp
using Unity.Entities;
using Unity.Mathematics;
using UnityEngine;

// Declared in Runtime/Components (baked onto one singleton entity):
public struct VfxPoolConfig : IComponentData
{
    public UnityObjectRef<GameObject> ImpactVfxPrefab;
}

[InternalBufferCapacity(16)]
public struct ImpactVfxEvent : IBufferElementData
{
    public float3 Position;
}

// Producer snippet inside a SimulationSystemGroup Burst ISystem (main thread):
//   var impactEvents = SystemAPI.GetSingletonBuffer<ImpactVfxEvent>();
//   impactEvents.Add(new ImpactVfxEvent { Position = hitPosition });
// (In parallel jobs, record via ecb.AppendToBuffer(singletonEntity, ...) or a BufferLookup;
//  always re-fetch the DynamicBuffer after any structural change.)

[UpdateInGroup(typeof(PresentationSystemGroup))]
public partial class ImpactVfxBridgeSystem : SystemBase
{
    private const int PoolSize = 16;

    private GameObject[] _pool;
    private ParticleSystem[][] _systems;
    private bool[] _inUse;
    private int _cursor;

    protected override void OnCreate()
    {
        RequireForUpdate<VfxPoolConfig>();
        RequireForUpdate<ImpactVfxEvent>();
    }

    protected override void OnUpdate()
    {
        VfxPoolConfig poolConfig = SystemAPI.GetSingleton<VfxPoolConfig>();
        DynamicBuffer<ImpactVfxEvent> events = SystemAPI.GetSingletonBuffer<ImpactVfxEvent>();

        GameObject prefab = poolConfig.ImpactVfxPrefab.Value;
        if (prefab != null)
        {
            EnsurePool(prefab);
        }

        for (int i = 0; i < events.Length; i++)
        {
            if (prefab != null)
            {
                FireBurst(events[i].Position);
            }
        }

        // Always drain transient events every frame, even if prefab is unset or pool is full
        events.Clear();

        RecycleFinished();
    }

    // Lazily binds the first non-null prefab for the lifetime of this system
    private void EnsurePool(GameObject prefab)
    {
        if (_pool != null) return;

        _pool = new GameObject[PoolSize];
        _systems = new ParticleSystem[PoolSize][];
        _inUse = new bool[PoolSize];

        for (int i = 0; i < PoolSize; i++)
        {
            // An active prefab with playOnAwake briefly starts before Stop/SetActive(false); harmless on init
            GameObject go = UnityEngine.Object.Instantiate(prefab);
            go.SetActive(false);

            // Force non-looping and stopAction = None on every clone (never mutate the vendor prefab)
            ParticleSystem[] allPs = go.GetComponentsInChildren<ParticleSystem>(true);
            for (int p = 0; p < allPs.Length; p++)
            {
                allPs[p].Stop(true, ParticleSystemStopBehavior.StopEmittingAndClear);
                var main = allPs[p].main;
                main.loop = false;
                main.stopAction = ParticleSystemStopAction.None;
            }

            _pool[i] = go;
            _systems[i] = allPs;
        }
    }

    private void FireBurst(float3 position)
    {
        int slot = -1;
        for (int n = 0; n < PoolSize; n++)
        {
            int idx = (_cursor + n) % PoolSize;
            if (!_inUse[idx]) { slot = idx; break; }
        }
        if (slot < 0) return; // Pool exhausted: drop transient burst

        _cursor = (slot + 1) % PoolSize;
        GameObject go = _pool[slot];
        ParticleSystem[] allPs = _systems[slot];

        // StopEmittingAndClear clears active particles and trails before teleporting
        for (int p = 0; p < allPs.Length; p++)
        {
            allPs[p].Stop(true, ParticleSystemStopBehavior.StopEmittingAndClear);
        }

        go.transform.position = new Vector3(position.x, position.y, position.z);
        go.SetActive(true);

        for (int p = 0; p < allPs.Length; p++)
        {
            allPs[p].Play(true);
        }

        _inUse[slot] = true;
    }

    private void RecycleFinished()
    {
        if (_inUse == null) return;

        for (int i = 0; i < PoolSize; i++)
        {
            if (!_inUse[i]) continue;

            bool anyAlive = false;
            ParticleSystem[] allPs = _systems[i];
            for (int p = 0; p < allPs.Length; p++)
            {
                if (allPs[p] != null && allPs[p].IsAlive(true))
                {
                    anyAlive = true;
                    break;
                }
            }

            if (!anyAlive)
            {
                _inUse[i] = false;
                if (_pool[i] != null) _pool[i].SetActive(false);
            }
        }
    }

    protected override void OnDestroy()
    {
        if (_pool == null) return;
        for (int i = 0; i < _pool.Length; i++)
        {
            if (_pool[i] == null) continue;
            // Support EditMode test World disposal (Destroy throws outside Play Mode)
            if (Application.isPlaying)
            {
                UnityEngine.Object.Destroy(_pool[i]);
            }
            else
            {
                UnityEngine.Object.DestroyImmediate(_pool[i]);
            }
        }
        _pool = null;
        _systems = null;
        _inUse = null;
    }
}
```

> [!NOTE]
> **`ParticleSystem` Completion & Lifecycle API:** Check `ps.IsAlive(true)` (`withChildren: true`) to detect when a one-shot burst and its child emitters finish (note that `ParticleSystem` exposes a boolean property `isStopped`, **not** an `.IsStopped()` method).[^unity-particlesystem-isalive] Always pair `main.loop = false` with `main.stopAction = ParticleSystemStopAction.None` on pooled clones (a vendor prefab with `StopAction.Destroy` would destroy the clone and cause `MissingReferenceException` on reuse), and call `Stop(true, ParticleSystemStopBehavior.StopEmittingAndClear)` before teleporting so `TrailModule` ribbons do not streak.[^unity-particlesystem-stop][^unity-particlesystem-stopaction]

---

## 7. GameObject-First Access (`DefaultGameObjectInjectionWorld`)

When standard `MonoBehaviour` scripts (such as UI buttons, HUD controllers, or settings menus) need to read from or dispatch commands to the ECS world:

```csharp
using UnityEngine;
using Unity.Entities;

public class PlayerHealthUI : MonoBehaviour
{
    void Update()
    {
        World world = World.DefaultGameObjectInjectionWorld;
        if (world == null || !world.IsCreated) return;

        var entityManager = world.EntityManager;

        // 1. Complete pending worker jobs before accessing unmanaged data
        entityManager.CompleteAllTrackedJobs();

        // 2. Query singleton player health safely
        using EntityQuery query = entityManager.CreateEntityQuery(typeof(PlayerTag), typeof(Health));
        if (query.HasSingleton<Health>())
        {
            Health health = query.GetSingleton<Health>();
            // Update UI sliders or text labels
        }
    }
}
```

---

## 8. Best Practices & Guidelines

* **System Selection**:
  * *Prefer*: `ISystem` for pure simulation, math, movement, and physics.
  * *Prefer*: `SystemBase` strictly for companion synchronizations, audio triggering, pooled managed VFX bursts, and UI bridging.
* **Type Conversion**:
  * *Prefer*: Implicit casting to store `UnityEngine.Object` in `UnityObjectRef<T>`.
  * *Prefer*: `unityObjectRef.Value` when accessing members on managed instances (main thread only).
  * *Prefer*: `EntityManager.GetCompanion<T>(entity)` for managed components that Entities Graphics bakes as companions.
* **Lifecycle Management**:
  * *Prefer*: `ICleanupComponentData` to destroy companion GameObjects when their parent entity is deleted.
  * *Prefer*: Forcing `main.loop = false` and `main.stopAction = ParticleSystemStopAction.None` on instantiated VFX clones (never editing vendor prefabs), calling `Stop(true, ParticleSystemStopBehavior.StopEmittingAndClear)` before teleporting, draining transient event buffers every frame, and guarding `Destroy` vs. `DestroyImmediate` in `OnDestroy()`.
* **Job Safety in MonoBehaviours**:
  * *Prefer*: Calling `world.EntityManager.CompleteAllTrackedJobs()` before reading or writing ECS data from `MonoBehaviour` updates.
* **Common Pitfalls**:
  * *Avoid*: Calling factory methods on `UnityObjectRef<T>` (they do not exist).
  * *Avoid*: Calling unqualified `Instantiate()` inside `SystemBase` (must prefix with `UnityEngine.Object.`).
  * *Avoid*: Storing managed object references directly in `IComponentData` without `UnityObjectRef<T>` (`CS8377` when the component is used).
  * *Avoid*: `GetComponentObject`, `AddComponentObject`, and `SystemAPI.ManagedAPI` (compile error `CS0619`).

---

## 9. Cross-References

- Unmanaged Components: [DOTS Component Declarations](./ecs-components.md)
- Cleanup Lifecycle: [Cleanup Components](./cleanup-components.md)
- Systems Architecture: [High-Performance Systems with ISystem](./ecs-systems.md)
- Scene Setup: [DOTS/ECS Scene Architecture & Subscenes](./ecs-scene-architecture.md)
- Third-Party Prefab & VFX Audits: [Third-Party Asset Intake for DOTS](./third-party-asset-intake.md)
- Compiler Diagnostics: [Common Compilation & Burst Errors](./common-compilation-errors.md)
- UI Performance: [UI Toolkit & DOTS Integration](./unity-ui-performance.md)

[^unity-entities-systembase]: Unity Entities 6.7 - SystemBase
[^unity-entities-hybrid-components]: Entities Graphics 6.7 - Companion Components
[^unity-entities-cleanup-components]: Unity Entities 6.7 - Cleanup Components
[^unity-entities-dynamic-buffers]: Unity Entities 6.7 - Dynamic Buffers
[^unity-particlesystem-isalive]: Unity 6.7 ScriptReference - ParticleSystem.IsAlive
[^unity-particlesystem-stop]: Unity 6.7 ScriptReference - ParticleSystem.Stop
[^unity-particlesystem-stopaction]: Unity 6.7 ScriptReference - ParticleSystem.MainModule.stopAction
[^unity-entities-object-refs]: Unity Entities 6.7 - Reference Unity Objects in Your Code
[^unity-entities-upgrade-guide]: Unity Entities 6.7 - Upgrade Guide
