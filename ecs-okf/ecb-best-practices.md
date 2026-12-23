---
description: Parallel recording with EntityCommandBuffer.ParallelWriter, deterministic playback with sort keys, entities returned at record time, and system-managed vs manual ECB lifecycles in Unity 6.7 LTS / Entities 6.7.
generated:
  at: 2026-09-20T17:39:00Z
  by: curator/antigravity
verified:
  - at: 2026-12-23T12:00:00Z
    by: curator/claude
sources:
  - id: unity-entities-ecb
    resource: https://docs.unity3d.com/Packages/com.unity.entities@6.7/manual/systems-entity-command-buffers.html
    title: Unity Entities 6.7 - Entity Command Buffers
  - id: unity-entities-ecb-jobs
    resource: https://docs.unity3d.com/Packages/com.unity.entities@6.7/manual/systems-entity-command-buffer-use.html
    title: Unity Entities 6.7 - Entity Command Buffers in Jobs
  - id: unity-entities-ecb-determinism
    resource: https://docs.unity3d.com/Packages/com.unity.entities@6.7/manual/systems-entity-command-buffer-playback.html
    title: Unity Entities 6.7 - Deterministic Playback and Sort Keys
  - id: unity-entities-ijobentity
    resource: https://docs.unity3d.com/Packages/com.unity.entities@6.7/manual/iterating-data-ijobentity.html
    title: Unity Entities 6.7 - IJobEntity
  - id: unity-entities-upgrade-guide
    resource: https://docs.unity3d.com/Packages/com.unity.entities@6.7/manual/upgrade-guide.html
    title: Unity Entities 6.7 - Upgrade Guide
status: stable
tags:
  - dots
  - ecs
  - ecb
  - parallel-writer
  - determinism
  - sort-key
  - lifecycle
title: EntityCommandBuffer Best Practices & Parallel Writing
type: Architecture Guide
---
# EntityCommandBuffer Best Practices & Parallel Writing

In Unity Entities, recording structural changes across worker threads requires thread-safe command collection, deterministic playback sequencing, and correct lifecycle management. An improper ECB implementation can cause data races, non-deterministic gameplay bugs, or fatal runtime exceptions.[^unity-entities-ecb]

---

## 1. Thread-Safe Parallel Recording (`ParallelWriter`)

Standard `EntityCommandBuffer` instances are single-threaded and cannot be accessed directly from worker threads.[^unity-entities-ecb-jobs] When scheduling parallel jobs (`IJobEntity` or `IJobChunk`), convert the command buffer to an `EntityCommandBuffer.ParallelWriter` via `.AsParallelWriter()`:

```csharp
using Unity.Entities;
using Unity.Transforms;
using Unity.Burst;

[BurstCompile]
[UpdateInGroup(typeof(SimulationSystemGroup))]
public partial struct ProjectileDespawnSystem : ISystem
{
    [BurstCompile]
    public void OnCreate(ref SystemState state)
    {
        state.RequireForUpdate<Lifetime>();
    }

    [BurstCompile]
    public void OnUpdate(ref SystemState state)
    {
        // 1. Retrieve the system-managed ECB singleton
        var ecbSingleton = SystemAPI.GetSingleton<EndSimulationEntityCommandBufferSystem.Singleton>();
        EntityCommandBuffer ecb = ecbSingleton.CreateCommandBuffer(state.WorldUnmanaged);

        // 2. Schedule parallel job passing the ParallelWriter
        var job = new DespawnExpiredJob
        {
            DeltaTime = SystemAPI.Time.DeltaTime,
            ECB = ecb.AsParallelWriter()
        };

        state.Dependency = job.ScheduleParallel(state.Dependency);
    }
}

[BurstCompile]
public partial struct DespawnExpiredJob : IJobEntity
{
    public float DeltaTime;
    public EntityCommandBuffer.ParallelWriter ECB;

    // [ChunkIndexInQuery] provides the sortKey for deterministic playback
    void Execute([ChunkIndexInQuery] int sortKey, Entity entity, ref Lifetime lifetime)
    {
        lifetime.Value -= DeltaTime;

        if (lifetime.Value <= 0f)
        {
            // Record command into the parallel writer with the sortKey
            ECB.DestroyEntity(sortKey, entity);
        }
    }
}
```

---

## 2. Deterministic Playback & Sort Keys

Because worker threads process chunks concurrently and complete in arbitrary order based on CPU scheduling, recorded commands arrive non-sequentially across thread buffers.[^unity-entities-ecb-determinism]

To guarantee identical, deterministic execution across runs, the ECB system merges all worker recordings and sorts them by their `sortKey` integer before playback:

```
Worker Thread 1 (Chunk 3): [Cmd: Destroy E10 (sortKey: 3)]
Worker Thread 2 (Chunk 0): [Cmd: Spawn E1   (sortKey: 0)] ──► [ECB Sorter] ──► [Ordered Playback]
Worker Thread 3 (Chunk 1): [Cmd: Destroy E4  (sortKey: 1)]                      1. sortKey 0
                                                                                2. sortKey 1
                                                                                3. sortKey 3
```

### Choosing the Correct Sort Key

| Parameter Attribute | Scope | Overhead | Best Suited For |
| :--- | :--- | :--- | :--- |
| **`[ChunkIndexInQuery]`** | Per-chunk integer | Minimal | **Default choice.** One thread processes a whole chunk, so commands that share a key keep the order in which the job recorded them. |
| **`[EntityIndexInQuery]`** | Packed index of the entity in the query | Higher: internally runs `EntityQuery.CalculateBaseEntityIndexArray[Async]`, which *"negatively affects performance"*[^unity-entities-ijobentity] | Only when the job needs the packed entity index itself, for example to write to a `NativeArray` with one slot per entity. |

If you need a value that is unique per entity (for example a random seed), combine `[ChunkIndexInQuery]` with `[EntityIndexInChunk]` instead of `[EntityIndexInQuery]`.[^unity-entities-ijobentity]

> [!IMPORTANT]
> **Never Pass Hardcoded Zero**: Passing a constant integer (such as `0`) as the `sortKey` across parallel threads collapses deterministic ordering. The ECB system cannot resolve which thread recorded first, resulting in non-deterministic command playback order between frames.

---

## 3. Entities Returned at Record Time & Command Chaining

`ecb.CreateEntity` and `ecb.Instantiate` return a **valid, already allocated `Entity`** at the moment you record the command.[^unity-entities-ecb] The entity has no chunk and no components until the buffer plays back:

> [!NOTE]
> **Changed in Entities 6.6:** Earlier versions returned a temporary placeholder with a negative index that `Playback` remapped to the real entity. That remapping no longer exists. Do not write code that checks for `entity.Index < 0`.[^unity-entities-upgrade-guide]

```csharp
[BurstCompile]
public partial struct SpawnWaveJob : IJobEntity
{
    public EntityCommandBuffer.ParallelWriter ECB;

    void Execute([ChunkIndexInQuery] int sortKey, in SpawnerConfig spawner)
    {
        // 1. Returns a valid Entity; it has no components until playback
        Entity newEntity = ECB.Instantiate(sortKey, spawner.Prefab);

        // 2. Record further commands on the same Entity
        // FromPosition sets Rotation to identity; 'new LocalTransform { ... }' without
        // Rotation leaves an invalid (0, 0, 0, 0) quaternion
        ECB.SetComponent(sortKey, newEntity, LocalTransform.FromPosition(spawner.SpawnPosition));

        ECB.AddComponent(sortKey, newEntity, new ActiveTag());
    }
}
```

### Rules for Entities That Are Not Played Back Yet:
* **Chaining Allowed**: Pass the returned `Entity` to later ECB calls (`AddComponent`, `SetComponent`, `SetBuffer`, `DestroyEntity`).
* **Storing Allowed**: You can keep the `Entity` in a native container, or in an `Entity` field of a component or buffer. The value stays the same after playback.[^unity-entities-ecb]
* **No Reads Before Playback**: You **cannot** query the entity, or read its components, before the buffer plays back. `EntityManager` and `SystemAPI` calls on it fail because the entity is not in a chunk yet.
* **Other Buffers**: You can use the entity in a different ECB, but the buffer that created it must play back first.
* **`Instantiate` Returns the Root Only**: Children in the prefab's `LinkedEntityGroup` are allocated at playback, so their `Entity` values are not available at record time.

---

## 4. System-Managed vs Manual ECB Lifecycle

Understanding who owns the lifecycle of an `EntityCommandBuffer` is critical to avoiding crashes and native memory leaks. In modern Unity ECS, runtime systems (`ISystem`, `SystemBase`) MUST exclusively use System-Managed ECBs. These buffers operate on a strict **record-and-forget** model: your systems record commands into the buffer and exit. The owning `EntityCommandBufferSystem` automatically manages playback and disposal at system group boundaries. Manually instantiated ECBs are restricted to isolated unit tests and custom editor utilities.

> [!CAUTION]
> **Never Call Playback in Runtime Systems**:
> System-managed buffers obtained from singletons (e.g. `BeginSimulationEntityCommandBufferSystem.Singleton`) are automatically played back by their owning system group. Calling `ecb.Playback()` or `ecb.Dispose()` triggers a fatal runtime `InvalidOperationException`. In runtime systems, simply record commands and exit the method.

| Feature | System-Managed ECB (Runtime Systems) | Manual Custom ECB (Tests / Tooling Only) |
| :--- | :--- | :--- |
| **Creation** | `SystemAPI.GetSingleton<T.Singleton>().CreateCommandBuffer(...)` | `new EntityCommandBuffer(Allocator.TempJob)` |
| **Playback** | Automated at group boundary (**Record-and-Forget**) | Prohibited in runtime systems. Restricted to isolated tests / editor tools: `ecb.Playback(EntityManager)` |
| **Disposal** | Automated by the managing system | Explicit: `ecb.Dispose()` or `ecb.Dispose(JobHandle)` |
| **Primary Use Case** | All gameplay, simulation, and parallel systems | Custom test harnesses, editor tools, or isolated manual playback |

### Critical Lifecycle Constraints:
1. **Never Playback System-Managed ECBs**: Calling `ecb.Playback()` on a system-managed buffer triggers an `InvalidOperationException` when the owning system runs its automated playback pass.
2. **Never Dispose System-Managed ECBs**: The owning `EntityCommandBufferSystem` is responsible for freeing the buffer memory. Manual disposal causes double-free exceptions.
3. **Always Dispose Manual ECBs**: Custom ECBs allocated with `Allocator.TempJob` or `Allocator.Persistent` will leak unmanaged memory if `ecb.Dispose()` is omitted.
4. **Play Back Once**: A manual ECB can play back one time only; a second `Playback` throws. `PlaybackPolicy` and the `EntityCommandBuffer` constructors that take it are compile errors (`CS0619`) since Entities 6.6. To repeat the commands, record them again into a new buffer.[^unity-entities-upgrade-guide]
5. **One Buffer per Job**: Create a separate ECB for each job. If two jobs write to one buffer, their sort keys can overlap and the commands interleave.[^unity-entities-ecb]

---

## 5. Best Practices & Guidelines

* **Parallel Recording**:
  * *Prefer*: Calling `.AsParallelWriter()` when passing an ECB into parallel jobs.
  * *Prefer*: Using `[ChunkIndexInQuery] int sortKey` in `IJobEntity` as the default sort key for parallel recording.
  * *Avoid*: `[EntityIndexInQuery]` as a sort key. It costs more than `[ChunkIndexInQuery]`, and playback is already deterministic with the chunk index.
* **Command Chaining**:
  * *Prefer*: Passing the `Entity` returned by `CreateEntity` / `Instantiate` directly to subsequent `.AddComponent()` or `.SetComponent()` calls.
  * *Avoid*: Reading components from that entity, or querying it, before the command buffer plays back.
* **Lifecycle Discipline**:
  * *Prefer*: System-managed command buffers (`BeginSimulation...` / `EndSimulation...`) for all runtime systems.
  * *Prefer*: Treating system-managed command buffers as append-only recordings with zero manual playback or disposal calls.
  * *Avoid*: Calling `.Playback()` or `.Dispose()` anywhere in runtime game systems.
  * *Avoid*: Passing a constant integer (e.g., `0`) to `ParallelWriter` methods across concurrent threads.
  * *Avoid*: `PlaybackPolicy` (compile error); record a new buffer instead of replaying an old one.
  * *Avoid*: Forgetting to call `.Dispose()` on manually instantiated `new EntityCommandBuffer(...)` instances.

---

## 6. Cross-References

- Sync Points & Foundations: [Entity Command Buffers & Sync Points](ecb-structural.md)
- Systems Architecture: [High-Performance Systems with ISystem](ecs-systems.md)
- Parallel Jobs: [Jobs & Native Collections](jobs-native-collections.md)
- Batch Instantiation: [Entity Spawning & Prefabs](entity-spawning.md)

[^unity-entities-ecb]: Unity Entities 6.7 - Entity Command Buffers
[^unity-entities-ecb-jobs]: Unity Entities 6.7 - Entity Command Buffers in Jobs
[^unity-entities-ecb-determinism]: Unity Entities 6.7 - Deterministic Playback and Sort Keys
[^unity-entities-ijobentity]: Unity Entities 6.7 - IJobEntity
[^unity-entities-upgrade-guide]: Unity Entities 6.7 - Upgrade Guide
