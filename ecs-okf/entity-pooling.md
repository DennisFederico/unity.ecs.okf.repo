---
description: Architecture guide for zero-structural-change ECS entity pooling in Unity 6.7 LTS / Entities 6.7, composing baked PoolConfig singletons, runtime PoolInitialized tags, one-shot pre-warming across system groups, IEnableableComponent toggling, and viewport-centered recycling.
generated:
  at: 2026-12-03T14:35:00Z
  by: curator/antigravity
verified:
  - at: 2026-12-23T12:00:00Z
    by: curator/claude
  - at: 2026-12-03T17:36:00Z
    by: reviewer/claude
sources:
  - id: unity-entities-enableable
    resource: https://docs.unity3d.com/Packages/com.unity.entities@6.7/manual/structural-changes-enableable-components.html
    title: Unity Entities 6.7 - Manage Structural Changes with Enableable Components
  - id: unity-entities-ecb-systems
    resource: https://docs.unity3d.com/Packages/com.unity.entities@6.7/manual/systems-entity-command-buffer-automatic-playback.html
    title: Unity Entities 6.7 - Automatic EntityCommandBuffer Playback
  - id: unity-entities-update-order
    resource: https://docs.unity3d.com/Packages/com.unity.entities@6.7/manual/systems-update-order.html
    title: Unity Entities 6.7 - System Update Order & Groups
  - id: unity-entities-prefab-instantiation
    resource: https://docs.unity3d.com/Packages/com.unity.entities@6.7/manual/ecs-workflow-example-prefab-instantiation.html
    title: Unity Entities 6.7 - Prefab Instantiation Workflow
status: stable
tags:
  - dots
  - ecs
  - pooling
  - enableable
  - performance
  - system-groups
  - ecb
  - architecture
title: Zero-Structural-Change Entity Pooling
type: Architecture Guide
---
# Zero-Structural-Change Entity Pooling

For high-turnover ECS objects (projectiles, obstacles, enemies, pickups), calling `ecb.Instantiate` and `ecb.DestroyEntity` every frame causes repeated archetype chunk allocations and synchronization points. **Zero-structural-change entity pooling** pre-instantiates a fixed batch of baked prefabs once, then activates and recycles slots in place by flipping an `IEnableableComponent` bit and parking transforms.[^unity-entities-enableable][^unity-entities-prefab-instantiation]

---

## 1. Building-Block Composition Map

Entity pooling composes existing DOTS mechanics rather than duplicating them:

| Pool Concern | Canonical Mechanic | Reference Card |
| :--- | :--- | :--- |
| **One-shot pre-warm** | `em.Instantiate(prefab, NativeArray<Entity>)` (or `ecb.Instantiate`) | [Entity Spawning & Prefabs](./entity-spawning.md) |
| **In-place toggle** | `IEnableableComponent` + `EnabledRefRW<T>` / `.WithDisabled<T>()` | [Enableable Components](./enableable-components.md) |
| **System group & ECB timing** | `EndInitialization` vs. `BeginSimulation` ECB playback | [Entity Command Buffers & Sync Points](./ecb-structural.md) |
| **Managed VFX / companion pools** | Fixed `GameObject[]` pool inside `PresentationSystemGroup` `SystemBase` | [Hybrid ECS & Companion GameObjects](./hybrid-ecs.md) |
| **Counting pooled entities in tests** | `EntityQuery` + `EntityQueryOptions.IgnoreComponentEnabledState` | [ECS Unit & PlayMode Smoke Testing](./ecs-testing.md) |

---

## 2. Controlling Frame Timing via System Groups & ECB Playback

SubScenes stream asynchronously via `SceneSystemGroup` inside `InitializationSystemGroup`, so `PoolConfig` typically appears several frames after boot (the **config frame**).

**Recommended default (direct `EntityManager` one-shot pre-warm):** Only the one-shot pre-warm performs structural work; **Activate, Simulate, and Recycle are pure in-place writes** and need **no ECB and no playback point**. Running `PoolInitSystem` in `InitializationSystemGroup` using `state.EntityManager` directly (`em.Instantiate` + `em.AddComponent<PoolInitialized>`) pays a single sync point once at SubScene load, makes both the pooled entities and `PoolInitialized` immediately visible to `SimulationSystemGroup` on that same config frame, and avoids ECB timing complexity altogether.

**Deferred ECB option (system-group playback timing):** When a team prefers ECB-only structural changes (for example, recording commands from jobs or dynamically expanding pools), where the system and ECB live determines whether entities materialize on **the config frame** or **the next frame**:[^unity-entities-ecb-systems][^unity-entities-update-order]

| System Group | ECB Playback Point | Behavior for `SimulationSystemGroup` Spawners |
| :--- | :--- | :--- |
| **`InitializationSystemGroup`** *(recommended if using ECB)* | **`EndInitializationEntityCommandBufferSystem`** | Pooled entities materialize at the end of Initialization — **ready for spawners in `SimulationSystemGroup` on that same config frame**. |
| **`SimulationSystemGroup`** | **`BeginSimulationEntityCommandBufferSystem`** | Commands recorded during Simulation play back at the start of the **next frame** — spawners on the config frame see 0 disabled slots until the next frame. |
| **`SimulationSystemGroup`** | **`EndSimulationEntityCommandBufferSystem`** | Commands play back after all Simulation systems finish — ready for `PresentationSystemGroup` on the config frame and Simulation on the next frame. |

> [!WARNING]
> **Never Mix `ecb.Instantiate` with Direct `em.AddComponent<PoolInitialized>`:** Keep both calls on `EntityManager` or both on the same `EntityCommandBuffer`. Calling `em.AddComponent<PoolInitialized>` immediately while deferring `ecb.Instantiate` both pays an immediate sync point and exposes `PoolInitialized` **before** the pooled entities exist, tripping spawners and smoke tests.

### Recommended Per-Frame Pool Pipeline
1. **`InitializationSystemGroup`:** `PoolInitSystem` (one-shot `EntityManager` pre-warm, or `EndInitializationEntityCommandBufferSystem`) + managed input/viewport bridges.
2. **`SimulationSystemGroup`:**
   * **Activate / Spawn / Fire** (`[UpdateBefore(typeof(MotionSystem))]`)
   * **Simulate / Integrate Motion** (`MotionSystem`)
   * **Collide, Expire & Cull** (`[UpdateAfter(typeof(MotionSystem))]`)
   * **Follow-Up Split / Spawn** (`[UpdateAfter(typeof(CollisionSystem))]`, skipping just-recycled parent via `.WithEntityAccess()`)
3. **`PresentationSystemGroup`:** Managed VFX burst pools (`SystemBase`) and HUD/camera bridges.

---

## 3. Canonical `PoolConfig` Singleton, Bakers & 4-Phase Lifecycle

### Step 1: Unmanaged Components (`Runtime/Components/`)
```csharp
using Unity.Entities;
using Unity.Mathematics;

// Pure baked config on one singleton authoring entity (TransformUsageFlags.None)
public struct PoolConfig : IComponentData
{
    public Entity Prefab;
    public int PoolSize;
}

// Runtime-only tag added to the config entity once pre-warm runs (never baked)
public struct PoolInitialized : IComponentData { }

// Attached to the baked prefab (disabled by default in its Baker)
public struct PoolItemActive : IComponentData, IEnableableComponent { }

public struct PoolItemData : IComponentData
{
    public float RemainingLifetime;
    public float2 Velocity;
}
```
*(For multi-variant pools such as 5 obstacle meshes, attach a `DynamicBuffer<PoolPrefabVariant>` alongside `PoolConfig` and round-robin `variants[i % variants.Length]` during pre-warm.)*

### Step 2: Authoring & Bakers (`Authoring/`)
```csharp
using Unity.Entities;
using UnityEngine;

public class PoolConfigAuthoring : MonoBehaviour
{
    public GameObject Prefab;
    public int PoolSize = 64;

    class Baker : Baker<PoolConfigAuthoring>
    {
        public override void Bake(PoolConfigAuthoring authoring)
        {
            Entity entity = GetEntity(TransformUsageFlags.None);
            AddComponent(entity, new PoolConfig
            {
                Prefab = GetEntity(authoring.Prefab, TransformUsageFlags.Dynamic),
                PoolSize = authoring.PoolSize
            });
        }
    }
}

public class PoolItemAuthoring : MonoBehaviour
{
    class Baker : Baker<PoolItemAuthoring>
    {
        public override void Bake(PoolItemAuthoring authoring)
        {
            Entity entity = GetEntity(TransformUsageFlags.Dynamic);
            AddComponent<PoolItemActive>(entity);
            SetComponentEnabled<PoolItemActive>(entity, false); // IBaker.SetComponentEnabled
            AddComponent<PoolItemData>(entity);
        }
    }
}
```

### Step 3: Phase 1 — One-Shot Pre-Warm (`InitializationSystemGroup`, Direct `EntityManager`)
```csharp
using Unity.Burst;
using Unity.Collections;
using Unity.Entities;
using Unity.Mathematics;
using Unity.Scenes;
using Unity.Transforms;

[BurstCompile]
[UpdateInGroup(typeof(InitializationSystemGroup))]
[UpdateAfter(typeof(SceneSystemGroup))]
public partial struct PoolInitSystem : ISystem
{
    private EntityQuery _uninitializedQuery;

    [BurstCompile]
    public void OnCreate(ref SystemState state)
    {
        // Stops OnUpdate from running altogether once PoolInitialized is added
        _uninitializedQuery = SystemAPI.QueryBuilder()
            .WithAll<PoolConfig>()
            .WithNone<PoolInitialized>()
            .Build();
        state.RequireForUpdate(_uninitializedQuery);
    }

    [BurstCompile]
    public void OnUpdate(ref SystemState state)
    {
        // Copy matching config entities first — never perform structural changes inside SystemAPI.Query
        using var configEntities = _uninitializedQuery.ToEntityArray(Allocator.Temp);
        EntityManager em = state.EntityManager;

        for (int c = 0; c < configEntities.Length; c++)
        {
            Entity configEntity = configEntities[c];
            PoolConfig pool = em.GetComponentData<PoolConfig>(configEntity);
            if (pool.Prefab == Entity.Null || pool.PoolSize <= 0)
            {
                // Invalid config: tag anyway (or log in Editor) so PoolInitSystem stops waking every frame
                em.AddComponent<PoolInitialized>(configEntity);
                continue;
            }

            // One-shot structural pre-warm (Burst-compatible; clones LinkedEntityGroup)
            using var instances = new NativeArray<Entity>(pool.PoolSize, Allocator.Temp);
            em.Instantiate(pool.Prefab, instances);

            for (int i = 0; i < instances.Length; i++)
            {
                Entity e = instances[i];
                // scale 0f: non-physics prefabs only (physics bodies keep scale 1 and park by position)
                em.SetComponentData(e, LocalTransform.FromPositionRotationScale(
                    new float3(0f, -1000f, 0f), quaternion.identity, 0f));
                em.SetComponentData(e, new PoolItemData { RemainingLifetime = 0f, Velocity = float2.zero });
                // Belt-and-braces: prefab is already baked disabled via IBaker.SetComponentEnabled
                em.SetComponentEnabled<PoolItemActive>(e, false);
            }

            em.AddComponent<PoolInitialized>(configEntity);
        }
    }
}
```
*Why a runtime `PoolInitialized` tag instead of a baked `bool`?* Keeping `PoolConfig` pure config prevents Play Mode Live Baking edits from re-applying baked defaults (`Initialized = false`) and pre-warming a duplicate pool, and lets `RequireForUpdate` skip `OnUpdate` completely once warmed. Note that runtime-instantiated pool entities are **not** owned by the SubScene section and outlive SubScene unload — if your game unloads and reloads SubScenes, destroy existing pooled entities on unload (or guard initialization on a persistent non-SubScene singleton).

### Step 4: Phase 2 (Activate) & Phase 3–4 (Simulate + Recycle)
```csharp
// Variables such as dt, spawnPos, spawnRot, targetScale, maxLifetime, initialVelocity,
// viewportCenterXZ, and despawnRadius come from SystemAPI.Time or gameplay singletons.

// Phase 2 — Activate one parked slot inside a SimulationSystemGroup spawner/weapon system (no ECB):
foreach (var (transform, data, active) in
    SystemAPI.Query<RefRW<LocalTransform>, RefRW<PoolItemData>, EnabledRefRW<PoolItemActive>>()
             .WithDisabled<PoolItemActive>())
{
    transform.ValueRW = LocalTransform.FromPositionRotationScale(spawnPos, spawnRot, targetScale);
    data.ValueRW = new PoolItemData { RemainingLifetime = maxLifetime, Velocity = initialVelocity };
    active.ValueRW = true;
    break; // Acquire one slot per trigger
}

// Phase 3 & 4 — Simulate active slots only (EnabledRefRW excludes disabled by default) & recycle (no ECB):
foreach (var (transform, data, active) in
    SystemAPI.Query<RefRW<LocalTransform>, RefRW<PoolItemData>, EnabledRefRW<PoolItemActive>>())
{
    if (!active.ValueRO) continue; // Optional zero-cost guard

    data.ValueRW.RemainingLifetime -= dt;
    float distFromCamera = math.distance(transform.ValueRO.Position.xz, viewportCenterXZ);

    if (data.ValueRO.RemainingLifetime <= 0f || distFromCamera > despawnRadius)
    {
        active.ValueRW = false;
        data.ValueRW.Velocity = float2.zero;
        // scale 0f: non-physics prefabs only (physics bodies keep scale 1 and park by position)
        transform.ValueRW = LocalTransform.FromPositionRotationScale(
            new float3(0f, -1000f, 0f), quaternion.identity, 0f);
    }
}
```

---

## 4. Key Pitfalls & Guardrails

* **Why `IEnableableComponent` + Parking Instead of `Unity.Entities.Disabled`:** Adding or removing `Unity.Entities.Disabled` is a structural change (chunk migration). Flipping an `IEnableableComponent` bit is zero-structural-change. To hide rendering without structural changes, Entities Graphics' `MaterialMeshInfo` is itself an `IEnableableComponent`, though it sits on every renderable child entity — so setting `Scale = 0f` on the `LinkedEntityGroup` root (children inherit `LocalToWorld`) is simpler for multi-mesh prefabs. **Parking off-plane (e.g., `Y = -1000f`) plus the disabled enableable bit** keeps slots out of spatial queries (not `Scale = 0f`). **Do not set `Scale = 0f` on `com.unity.physics` bodies:** Unity Physics asserts `scale != 0` (*Verified on `com.unity.physics 6.7.0`*); if the pooled prefab has a `PhysicsCollider`, keep `scale = 1`, park by position, disable `MaterialMeshInfo` (or filter collisions), and zero/freeze dynamic body motion (e.g., zero `PhysicsVelocity` or park as kinematic/filtered so gravity does not integrate while parked).
* **Viewport-Centered Distance Culling (With Hysteresis):** In scrolling or infinite arenas, measure recycle distance from the **active camera / viewport center** — never from world origin `(0, 0, 0)`. Ensure `DespawnRadius > SpawnRadiusMax` with a comfortable hysteresis margin so newly spawned off-screen entities are not immediately recycled.
* **Defensive Empty-Pool Handling:** Even when pre-warming in `InitializationSystemGroup`, never decrement an opening-wave counter unless a disabled slot was actually acquired — this protects against delayed SubScene streaming or temporary pool exhaustion.
* **Same-Frame Disable-in-Place Re-Match Trap:** When System A recycles a parent entity in place (`active.ValueRW = false`) and System B activates children from `.WithDisabled<T>()` later in the same frame, chain `.WithEntityAccess()` and skip `candidate == sourceEntity` (see [Enableable Components](./enableable-components.md)).
* **Pool Headroom & Exhaustion Policy:** Keep `MaxActive < PoolSize` whenever gameplay mechanics can split or spawn bursts of children (e.g., 2–3 children per hit), and explicitly define exhaustion behavior (drop transient projectile/VFX spawns vs. defer wave spawns).

---

## 5. Cross-References

- Enableable Mechanics & Same-Frame Re-Match Trap: [Enableable Components](./enableable-components.md)
- Batch Prefab Instantiation & `Prefab` Filtering: [Entity Spawning & Prefabs](./entity-spawning.md)
- ECB Playback & Sync Points: [Entity Command Buffers & Sync Points](./ecb-structural.md)
- System Groups & Update Order: [High-Performance Systems with ISystem](./ecs-systems.md)
- Managed Shuriken VFX Pools: [Hybrid ECS & Companion GameObjects](./hybrid-ecs.md)
- Testing Pooled Entities: [ECS Unit & PlayMode Smoke Testing](./ecs-testing.md)

[^unity-entities-enableable]: Unity Entities 6.7 - Manage Structural Changes with Enableable Components
[^unity-entities-ecb-systems]: Unity Entities 6.7 - Automatic EntityCommandBuffer Playback
[^unity-entities-update-order]: Unity Entities 6.7 - System Update Order & Groups
[^unity-entities-prefab-instantiation]: Unity Entities 6.7 - Prefab Instantiation Workflow
