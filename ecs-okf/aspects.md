---
description: Idiomatic patterns for accessing multi-component entities directly via SystemAPI.Query and IJobEntity in Unity 6.7 LTS / Entities 6.7, where IAspect, Entities.ForEach, and Job.WithCode have been removed.
generated:
  at: 2026-09-07T10:38:00Z
  by: curator/antigravity
verified:
  - at: 2026-12-23T12:00:00Z
    by: curator/claude
sources:
  - id: unity-entities-aspects-api
    resource: https://docs.unity3d.com/Packages/com.unity.entities@1.4/api/Unity.Entities.IAspect.html
    title: Unity Entities 1.4 - IAspect Interface (Obsolete)
  - id: unity-entities-upgrade-guide
    resource: https://docs.unity3d.com/Packages/com.unity.entities@6.7/manual/upgrade-guide.html
    title: Unity Entities 6.7 - Upgrade Guide
status: stable
tags:
  - dots
  - ecs
  - components
  - queries
  - deprecation
  - migration
title: Querying Component Combinations (Aspects Migration)
type: Architecture Guide
---
# Querying Component Combinations (Aspects Migration)

The `IAspect` interface was marked obsolete in Entities 1.4[^unity-entities-aspects-api] and **removed in Entities 6.5**, together with `Entities.ForEach` and `Job.WithCode`.[^unity-entities-upgrade-guide] Code that still uses them does not compile on Unity 6.7 LTS. Access component combinations directly through `SystemAPI.Query` tuples and `IJobEntity` parameters.

Direct component queries remove the wrapper layer: each read and write is visible in the query tuple or the `Execute` signature.

### Removed API → Replacement

| Removed API | Error on Entities 6.7 | Replacement |
| :--- | :--- | :--- |
| `IAspect` | `CS0246` (type not found) | List the components in the `SystemAPI.Query` tuple or as `Execute` parameters; move shared logic into a static method or a method on the component. |
| `Entities.ForEach` | `CS0103` (name does not exist) | `foreach` over `SystemAPI.Query` on the main thread; `IJobEntity` for scheduled work. |
| `Job.WithCode` | `CS0103` (name does not exist) | An `IJob` struct, or plain code in `OnUpdate`. |

*Error codes verified on `com.unity.entities 6.7.0`.*

> [!NOTE]
> Some Entities 6.7 manual pages (for example the `IJobEntity` parameter table) still list `IAspect`. That text is out of date: the type is no longer in the package.

---

## 1. Modern Idiom: Direct `SystemAPI.Query` Tuples

Instead of defining an aspect struct, decompose component dependencies directly into a `SystemAPI.Query` tuple:

```csharp
using Unity.Entities;
using Unity.Transforms;
using Unity.Mathematics;
using Unity.Burst;

public struct MovementSpeed : IComponentData
{
    public float Value;
}

public struct Health : IComponentData
{
    public float Current;
    public float Max;
}

[BurstCompile]
public partial struct CharacterMovementSystem : ISystem
{
    [BurstCompile]
    public void OnUpdate(ref SystemState state)
    {
        float dt = SystemAPI.Time.DeltaTime;

        // Query components directly using RefRW and RefRO tuples
        foreach (var (transform, speed, health) in 
            SystemAPI.Query<RefRW<LocalTransform>, RefRO<MovementSpeed>, RefRW<Health>>())
        {
            // Update position
            transform.ValueRW.Position += new float3(0, 0, speed.ValueRO.Value * dt);

            // Access companion component state
            if (health.ValueRO.Current < health.ValueRO.Max * 0.5f)
            {
                health.ValueRW.Current += 5.0f * dt;
            }
        }
    }
}
```

---

## 2. Multithreaded Idiom: Direct `IJobEntity` Parameters

For parallel processing, declare each component as an explicit parameter in the job's `Execute` signature:

```csharp
using Unity.Entities;
using Unity.Transforms;
using Unity.Mathematics;
using Unity.Burst;

[BurstCompile]
public partial struct CharacterMoveJob : IJobEntity
{
    public float DeltaTime;

    // Parameters define read/write access:
    // 'ref' = read-write, 'in' = read-only
    public void Execute(ref LocalTransform transform, in MovementSpeed speed, ref Health health)
    {
        transform.Position += new float3(0, 0, speed.Value * DeltaTime);

        if (health.Current < health.Max * 0.5f)
        {
            health.Current += 5.0f * DeltaTime;
        }
    }
}
```

---

## 3. Best Practices & Guidelines

* **Direct Component Queries**:
  * *Prefer*: Direct `SystemAPI.Query<RefRW<T1>, RefRO<T2>>` iteration for main-thread linear execution.
  * *Prefer*: `IJobEntity` with `ref` and `in` parameters for multithreaded scheduling.
  * *Avoid*: `IAspect`, `Entities.ForEach`, and `Job.WithCode` in new or migrated code (removed in 6.5; they do not compile).
* **Burst Optimization**:
  * Direct component parameters give the Burst compiler direct pointer access to contiguous chunk arrays, maximizing SIMD vectorization.

---

## 4. Cross-References

- Component Taxonomy: [DOTS Component Declarations](ecs-components.md)
- Systems Architecture: [High-Performance Systems with ISystem](ecs-systems.md)
- Query Architecture: [Entity Queries & Filtering](entity-queries.md)
- Multithreaded Scheduling: [Jobs & Native Collections](jobs-native-collections.md)
- Compiler Diagnostics: [Common Compilation & Burst Errors](common-compilation-errors.md)

[^unity-entities-aspects-api]: Unity Entities 1.4 - IAspect Interface (Obsolete)
[^unity-entities-upgrade-guide]: Unity Entities 6.7 - Upgrade Guide
