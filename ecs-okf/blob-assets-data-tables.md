---
description: Read-only balance and configuration tables authored as ScriptableObjects and baked into blob assets with BlobBuilder, DependsOn, and AddBlobAsset, then read by reference in Burst jobs in Unity 6.7 LTS / Entities 6.7.
generated:
  at: 2026-12-23T12:00:00Z
  by: curator/claude
sources:
  - id: unity-entities-blob-concept
    resource: https://docs.unity3d.com/Packages/com.unity.entities@6.7/manual/blob-assets-concept.html
    title: Unity Entities 6.7 - Blob Assets Concepts
  - id: unity-entities-blob-create
    resource: https://docs.unity3d.com/Packages/com.unity.entities@6.7/manual/blob-assets-create.html
    title: Unity Entities 6.7 - Create a Blob Asset
  - id: unity-entities-baker-overview
    resource: https://docs.unity3d.com/Packages/com.unity.entities@6.7/manual/baking-baker-overview.html
    title: Unity Entities 6.7 - Baker Overview
  - id: unity-pipeline-assets
    resource: https://docs.unity3d.com/Packages/com.unity.pipeline@1.2/manual/commands/assets-and-files.html
    title: Unity Pipeline 1.2 - Asset and File Commands
status: stable
tags:
  - dots
  - ecs
  - blob-assets
  - baking
  - scriptable-objects
  - data-tables
title: Blob Asset Data Tables Baked from ScriptableObjects
type: Architecture Guide
---
# Blob Asset Data Tables Baked from ScriptableObjects

Balance values (health, speed, damage per level) need two forms. People and agents need an asset that they can edit and compare in version control. Jobs need unmanaged memory that they can read in parallel. Author the table as a `ScriptableObject`, and bake it into a **blob asset**: immutable, unmanaged binary data that is safe to read from many threads and compatible with Burst.[^unity-entities-blob-concept]

```
[ScriptableObject .asset]  edited in the Inspector, or as text
        │
        ▼  referenced by an authoring MonoBehaviour in a Subscene
[Baker: DependsOn → BlobBuilder → AddBlobAsset]
        │
        ▼
[Singleton component: BlobAssetReference<T>]
        │
        ▼  ref access
[Burst-compiled systems and jobs]
```

---

## 1. When to Use a Blob Table

| Data | Storage |
| :--- | :--- |
| A few global values | [Singleton component](./singletons.md) |
| Read-only table, or nested arrays that many entities share | **Blob asset** (this card) |
| A list that changes at runtime, per entity | [Dynamic Buffer](./dynamic-buffers.md) |
| References to `UnityEngine` objects (prefabs, materials, clips) | `UnityObjectRef<T>` or a baked `Entity` prefab, on a component or buffer element |

> [!IMPORTANT]
> Blob data cannot contain managed types, and `UnityObjectRef<T>` is not supported inside it. Put the reference on the component or buffer element that contains the `BlobAssetReference<T>`.[^unity-entities-blob-concept]

---

## 2. The Editable Table

Keep the `ScriptableObject` in the authoring assembly. The simulation never reads it.

```csharp
using System;
using System.Collections.Generic;
using UnityEngine;

[CreateAssetMenu(menuName = "Balance/Enemy Table")]
public class EnemyBalanceTable : ScriptableObject
{
    [Serializable]
    public struct Row
    {
        public string Name;
        public float MaxHealth;
        public float MoveSpeed;
        public float[] DamagePerLevel;
    }

    // The row index is the ID that entities store: append rows, do not reorder them
    public List<Row> Rows = new List<Row>();
}
```

* **In the Editor**: A designer changes the values in the Inspector and saves the project.
* **As text**: With **Asset Serialization Mode** set to **Force Text**, the `.asset` file is readable YAML, so an agent can change a value and the change is visible in a diff. If the Editor is open, run `unity command asset refresh` after the edit so that Unity imports it.[^unity-pipeline-assets]
* Do not edit the file as text while the Editor has unsaved changes to the same asset; one of the two edits is lost.

---

## 3. Runtime Blob Layout

Use `BlobArray<T>` and `BlobString` in place of arrays and strings. They store relative offsets, so the data can be loaded at any address.[^unity-entities-blob-create]

```csharp
using Unity.Entities;

public struct EnemyRowBlob
{
    public BlobString Name;
    public float MaxHealth;
    public float MoveSpeed;
    public BlobArray<float> DamagePerLevel;
}

public struct EnemyTableBlob
{
    public BlobArray<EnemyRowBlob> Rows;
}

// Singleton component that holds the reference
public struct EnemyTable : IComponentData
{
    public BlobAssetReference<EnemyTableBlob> Blob;
}

// On each enemy: index into EnemyTableBlob.Rows
public struct EnemyTypeId : IComponentData
{
    public int Value;
}
```

---

## 4. Baking the Table

```csharp
using Unity.Collections;
using Unity.Entities;
using UnityEngine;

public class EnemyTableAuthoring : MonoBehaviour
{
    public EnemyBalanceTable Table;
}

public class EnemyTableBaker : Baker<EnemyTableAuthoring>
{
    public override void Bake(EnemyTableAuthoring authoring)
    {
        // 1. Bake again when the asset changes, or when a missing asset comes back
        DependsOn(authoring.Table);
        if (authoring.Table == null) return;

        var rows = authoring.Table.Rows;

        // 2. Build the blob
        var builder = new BlobBuilder(Allocator.Temp);
        ref EnemyTableBlob root = ref builder.ConstructRoot<EnemyTableBlob>();
        BlobBuilderArray<EnemyRowBlob> blobRows = builder.Allocate(ref root.Rows, rows.Count);

        for (int i = 0; i < rows.Count; i++)
        {
            blobRows[i].MaxHealth = rows[i].MaxHealth;
            blobRows[i].MoveSpeed = rows[i].MoveSpeed;
            builder.AllocateString(ref blobRows[i].Name, rows[i].Name ?? string.Empty);

            float[] damage = rows[i].DamagePerLevel;
            int levels = damage != null ? damage.Length : 0;
            BlobBuilderArray<float> blobDamage = builder.Allocate(ref blobRows[i].DamagePerLevel, levels);
            for (int level = 0; level < levels; level++)
            {
                blobDamage[level] = damage[level];
            }
        }

        var blob = builder.CreateBlobAssetReference<EnemyTableBlob>(Allocator.Persistent);
        builder.Dispose();

        // 3. Register the blob with the baker: required for reference counting
        AddBlobAsset(ref blob, out _);

        var entity = GetEntity(TransformUsageFlags.None);
        AddComponent(entity, new EnemyTable { Blob = blob });
    }
}
```

* **`DependsOn` comes before the null check**: The baker tracks its own component automatically, but not the contents of an asset that the component references. The dependency must also exist when the asset is missing, so that the baker runs again when it comes back.[^unity-entities-baker-overview]
* **`AddBlobAsset` is required**: Without it, the reference count is not updated and Unity can free the blob while it is in use.[^unity-entities-blob-create] It also removes duplicates: bakers that produce identical data share one blob.
* **Write through the `BlobBuilderArray`**: The `Length` of the `BlobArray` field stays `0` until `CreateBlobAssetReference` runs.[^unity-entities-blob-create]
* **Large tables baked by many entities**: Calculate a hash from the source data, call `TryGetBlobAssetReference(hash, out blob)`, and build the blob only if that returns `false`. Register it with `AddBlobAssetWithCustomHash(ref blob, hash)`.[^unity-entities-blob-create] The hash type is `Unity.Entities.Hash128`: write the full name, because `UnityEngine` also has a `Hash128` (`CS0104`).

Put exactly one `EnemyTableAuthoring` in a Subscene, because the table is read as a singleton.

---

## 5. Reading the Table in a Job

```csharp
using Unity.Burst;
using Unity.Entities;

public struct EnemyLevel : IComponentData
{
    public int Value;
}

public struct ContactDamage : IComponentData
{
    public float Value;
}

[BurstCompile]
public partial struct UpdateContactDamageJob : IJobEntity
{
    // No [ReadOnly]: blob data is immutable, and the reference is not a native container
    public BlobAssetReference<EnemyTableBlob> Table;

    void Execute(ref ContactDamage damage, in EnemyTypeId type, in EnemyLevel level)
    {
        // Always 'ref': the row contains relative offsets
        ref EnemyRowBlob row = ref Table.Value.Rows[type.Value];

        if (level.Value >= 0 && level.Value < row.DamagePerLevel.Length)
        {
            damage.Value = row.DamagePerLevel[level.Value];
        }
    }
}

[BurstCompile]
public partial struct ContactDamageSystem : ISystem
{
    [BurstCompile]
    public void OnCreate(ref SystemState state)
    {
        // The table arrives when the Subscene finishes loading
        state.RequireForUpdate<EnemyTable>();
    }

    [BurstCompile]
    public void OnUpdate(ref SystemState state)
    {
        state.Dependency = new UpdateContactDamageJob
        {
            Table = SystemAPI.GetSingleton<EnemyTable>().Blob
        }.ScheduleParallel(state.Dependency);
    }
}
```

### Access Rules
* **By reference only**: `EnemyRowBlob row = table.Rows[0];` is a compile error (`EA0001`) because the row contains a `BlobArray` and a `BlobString`. A copy would have offsets that point to the wrong memory. Elements without such fields, such as `float`, can be copied. *Verified on `com.unity.entities 6.7.0`.*
* **No `in BlobAssetReference<T>` parameters**: The `in` modifier prevents access to `.Value`. Pass the reference by value or by `ref`.[^unity-entities-blob-concept]
* **Do not change the data**: Blob data is immutable. Copy a value to a component when it must change, for example current health.

---

## 6. Lifetime

| Blob created by | Who releases it |
| :--- | :--- |
| A baker, loaded with an entity scene | Unity. The blob is reference counted, and released when no component references it.[^unity-entities-blob-create] |
| Your code at runtime, with `CreateBlobAssetReference` | You. Call `Dispose()` on the reference, for example in `OnDestroy`.[^unity-entities-blob-create] |

> [!CAUTION]
> Do not call `Dispose()` on a blob that came from a baked scene. If the scene can unload while you use the table, read the reference from the component each frame instead of keeping a copy in a system field.

---

## 7. Best Practices & Guidelines

* **Authoring**:
  * *Prefer*: One `ScriptableObject` per table, with stable row indices that entities store as an ID.
  * *Avoid*: Balance constants in system code, where designers cannot change them.
* **Baking**:
  * *Prefer*: `DependsOn` first, then the null check, then `BlobBuilder`, and `AddBlobAsset` at the end.
  * *Avoid*: Reading a `ScriptableObject` in a baker without `DependsOn` (edits do not reach the baked data).
* **Runtime**:
  * *Prefer*: `ref` locals for every blob struct, and a range check on indices that come from other data.
  * *Avoid*: Loading the `ScriptableObject` at runtime to feed simulation systems.

---

## 8. Cross-References

- Baker Rules & Dependencies: [Authoring & Baking](./baking.md)
- Component Types: [DOTS Component Declarations](./ecs-components.md)
- Singleton Access: [Singleton Components](./singletons.md)
- Resizable Data: [Dynamic Buffers](./dynamic-buffers.md)
- Jobs: [Jobs & Native Collections](./jobs-native-collections.md)
- Compiler Diagnostics: [Common Compilation & Burst Errors](./common-compilation-errors.md)

[^unity-entities-blob-concept]: Unity Entities 6.7 - Blob Assets Concepts
[^unity-entities-blob-create]: Unity Entities 6.7 - Create a Blob Asset
[^unity-entities-baker-overview]: Unity Entities 6.7 - Baker Overview
[^unity-pipeline-assets]: Unity Pipeline 1.2 - Asset and File Commands
