---
description: Canonical patterns for declaring unmanaged IComponentData structs, tags, and shared components in Unity 6.7 LTS / Entities 6.7, including memory alignment rules and replacements for removed managed components.
generated:
  at: 2026-09-04T23:05:00Z
  by: curator/antigravity
verified:
  - at: 2026-12-23T12:00:00Z
    by: curator/claude
sources:
  - id: unity-entities-concepts-components
    resource: https://docs.unity3d.com/Packages/com.unity.entities@6.7/manual/concepts-components.html
    title: Unity Entities 6.7 - Components Concept
  - id: unity-entities-buffer
    resource: https://docs.unity3d.com/Packages/com.unity.entities@6.7/manual/components-buffer.html
    title: Unity Entities 6.7 - Dynamic Buffers
  - id: unity-entities-enableable
    resource: https://docs.unity3d.com/Packages/com.unity.entities@6.7/manual/components-enableable.html
    title: Unity Entities 6.7 - Enableable Components
  - id: unity-entities-cleanup
    resource: https://docs.unity3d.com/Packages/com.unity.entities@6.7/manual/components-cleanup.html
    title: Unity Entities 6.7 - Cleanup Components
  - id: unity-entities-managed
    resource: https://docs.unity3d.com/Packages/com.unity.entities@6.7/manual/components-managed.html
    title: Unity Entities 6.7 - Managed Components (Deprecated)
  - id: unity-entities-shared
    resource: https://docs.unity3d.com/Packages/com.unity.entities@6.7/manual/components-shared-introducing.html
    title: Unity Entities 6.7 - Shared Components
  - id: unity-entities-upgrade-guide
    resource: https://docs.unity3d.com/Packages/com.unity.entities@6.7/manual/upgrade-guide.html
    title: Unity Entities 6.7 - Upgrade Guide
  - id: unity-entities-graphics-companion
    resource: https://docs.unity3d.com/Packages/com.unity.entities.graphics@6.7/manual/companion-components.html
    title: Entities Graphics 6.7 - Companion Components
status: stable
tags:
  - dots
  - ecs
  - components
  - memory
  - csharp
title: DOTS Component Declarations
type: Architecture Guide
---
# DOTS Component Declarations

Components in Unity 6.7 LTS / Entities 6.7 store unmanaged state data. While systems process execution logic, components define contiguous memory layouts optimized for CPU cache streaming and Burst compilation.[^unity-entities-concepts-components]

## 1. Component Categories Overview

| Category | Interface / Type | Official Definition & Purpose | Dedicated Guide |
| :--- | :--- | :--- | :--- |
| **Standard Component** | `IComponentData` | General unmanaged entity state stored contiguously in 16KB archetype chunks. | Section 2 below |
| **Tag Component** | `IComponentData` (0-byte) | Zero-size marker that defines an archetype without consuming chunk payload memory. | Section 3 below |
| **Dynamic Buffer** | `IBufferElementData` | *"A dynamic buffer component is a component that acts as a resizable array."* | [Dynamic Buffers](dynamic-buffers.md) |
| **Shared Component** | `ISharedComponentData` | Value-grouped component where entities with identical values share chunks. | Section 4 below |
| **Enableable Component** | `IEnableableComponent` | State toggling via chunk bitmasks without triggering structural changes. | [Enableable Components](enableable-components.md) |
| **Cleanup Component** | `ICleanupComponentData` | Preserves entity identity across `DestroyEntity` calls until cleanup completes. | [Cleanup Components](cleanup-components.md) |

---

## 2. Standard Component (`IComponentData`) & Struct Packing

Standard components must be unmanaged `struct` types. To minimize compiler-injected padding bytes and optimize cache line density, **order struct fields ascending by data type size**:

```csharp
using Unity.Entities;
using Unity.Mathematics;
using Unity.Collections;

// Optimal Memory Alignment: Fields sorted ascending by size (1B -> 2B -> 4B -> 8B)
// Total size: 24 bytes (0 padding waste)
public struct CharacterStats : IComponentData
{
    public byte TeamId;           // 1 byte  (Offset 0)
    public bool IsInvulnerable;   // 1 byte  (Offset 1)
    public short ArmorLevel;      // 2 bytes (Offset 2 - aligned to 2-byte boundary)
    public int MaxHealth;         // 4 bytes (Offset 4 - aligned to 4-byte boundary)
    public float MoveSpeed;       // 4 bytes (Offset 8 - aligned to 4-byte boundary)
    public int Experience;        // 4 bytes (Offset 12 - aligned to 4-byte boundary)
    public double LastAttackTime; // 8 bytes (Offset 16 - aligned to 8-byte boundary)
}
```

For unmanaged textual data, use fixed-size string buffers:
```csharp
public struct PlayerProfile : IComponentData
{
    public FixedString32Bytes DisplayName; // 32 bytes unmanaged
}
```

---

## 3. Tag Components (Zero-Size Markers)

Tag components declare an empty struct implementing `IComponentData`. They consume **0 bytes** of memory per entity within archetype chunks, but uniquely partition archetypes for fast query inclusion and exclusion:

```csharp
using Unity.Entities;

public struct PlayerTag : IComponentData { }
public struct EnemyTag : IComponentData { }
```

*Querying with Tags:*
```csharp
// Iterates only entities that possess PlayerTag
foreach (var (transform, speed) in 
    SystemAPI.Query<RefRO<LocalTransform>, RefRO<MoveSpeed>>().WithAll<PlayerTag>())
{
    // ...
}
```

---

## 4. Shared Components (`ISharedComponentData`)

Shared components group entities that possess identical values into dedicated chunks:

```csharp
using Unity.Entities;

public struct RenderLayer : ISharedComponentData
{
    public int LayerIndex;
}
```

### Shared Component Guidelines:
* *Prefer*: Low-cardinality values that partition large entity sets (e.g., subscene identifiers, rendering material IDs, team affiliations).
* *Avoid*: High-cardinality data or frequently mutated values (e.g., entity health or positions), which fragments memory into tiny, underutilized chunks.
* *Avoid*: Managed fields (`string`, classes). Shared components can contain only unmanaged fields[^unity-entities-shared]; a managed field gives analyzer warning `EA0017`, and every `*SharedComponentManaged` method is a compile error. Use `GetSharedComponent` / `SetSharedComponent` / `AddSharedComponent`.

---

## 5. Managed Components Are Not Available

A `class` that implements `IComponentData` is deprecated, and on Unity 6.7 the APIs that read or write it cause **compile errors**.[^unity-entities-managed][^unity-entities-upgrade-guide] Do not declare new ones.

| Managed pattern | Diagnostic on Entities 6.7 | Unmanaged replacement |
| :--- | :--- | :--- |
| `EntityManager.GetComponentObject` / `AddComponentObject`, `Baker.AddComponentObject`, `SystemAPI.ManagedAPI` | `CS0619` | A `struct` component with `UnityObjectRef<T>` for each `UnityEngine.Object`. |
| `GetSharedComponentManaged` and the other `*SharedComponentManaged` methods | `CS0619` | Unmanaged shared component; the same method without `Managed`. |
| Managed `T` in `SystemAPI.Query<T>` or `GetSharedComponent<T>` | `CS8377` | Convert `T` to an unmanaged struct. |
| Managed component as an `IJobEntity.Execute` parameter | `SGJE0025` | Convert it to an unmanaged struct. |

Choose the replacement by the type of the field:

* **`UnityEngine.Object` reference** → `UnityObjectRef<T>`.
* **`string`** → `FixedString32Bytes` … `FixedString4096Bytes`.
* **`List<T>` or array that changes at runtime** → [Dynamic Buffer](./dynamic-buffers.md).
* **Read-only table or nested data** → blob asset (see [Blob Asset Data Tables](./blob-assets-data-tables.md)).
* **Baked companion component** (`Light`, `AudioSource`, `ParticleSystem`, …) → `EntityManager.GetCompanion<T>(entity)` on the main thread[^unity-entities-graphics-companion] (see [Hybrid ECS & Companion GameObjects](./hybrid-ecs.md)).

---

## 6. Best Practices & Type Constraints

* **Unmanaged & Blittable**:
  * *Prefer*: SIMD-friendly types from `Unity.Mathematics` (`float3`, `quaternion`, `int2`, `float4`).
  * *Avoid*: Types from `UnityEngine` (`Vector3`, `Quaternion`) inside components. They compile, but `Unity.Mathematics` is the library that provides Burst-compatible math functions for them.
* **Asset & Object References**:
  * *Prefer*: `UnityObjectRef<T>` when an unmanaged component must store an unmanaged reference to a UnityEngine asset/authoring instance.
  * *Avoid*: Direct managed references (`GameObject`, `Transform`, `Material`) inside `IComponentData` structs, and `class`-based `IComponentData`.
* **State Toggling**:
  * *Prefer*: `IEnableableComponent` when toggling states frequently.
  * *Avoid*: Frequently adding and removing Tag components at runtime, which triggers costly archetype chunk migrations and sync points.

---

## 7. Cross-References

- Architecture: [ECS Fundamentals vs OOP](ecs-fundamentals.md)
- Resizable Arrays: [Dynamic Buffers](dynamic-buffers.md)
- Performance-Safe Toggling: [Enableable Components](enableable-components.md)
- Lifecycle & Destruction: [Cleanup Components](cleanup-components.md)
- Single-Instance Configuration: [Singleton Components](singletons.md)
- Read-Only Data Tables: [Blob Asset Data Tables Baked from ScriptableObjects](./blob-assets-data-tables.md)
- Authoring Conversion: [Baking & Authoring](baking.md)

[^unity-entities-concepts-components]: Unity Entities 6.7 - Components Concept
[^unity-entities-buffer]: Unity Entities 6.7 - Dynamic Buffers
[^unity-entities-enableable]: Unity Entities 6.7 - Enableable Components
[^unity-entities-cleanup]: Unity Entities 6.7 - Cleanup Components
[^unity-entities-managed]: Unity Entities 6.7 - Managed Components (Deprecated)
[^unity-entities-shared]: Unity Entities 6.7 - Shared Components
[^unity-entities-upgrade-guide]: Unity Entities 6.7 - Upgrade Guide
[^unity-entities-graphics-companion]: Entities Graphics 6.7 - Companion Components
