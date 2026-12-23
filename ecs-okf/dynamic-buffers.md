---
description: Defining, baking, querying, updating, and safely re-acquiring resizable array components (IBufferElementData) and parallel job lookups in Unity 6.7 LTS / Entities 6.7.
generated:
  at: 2026-09-07T08:55:00Z
  by: curator/antigravity
verified:
  - at: 2026-12-23T12:00:00Z
    by: curator/claude
  - at: 2026-12-03T17:36:00Z
    by: reviewer/claude
sources:
  - id: unity-entities-buffer-intro
    resource: https://docs.unity3d.com/Packages/com.unity.entities@6.7/manual/components-buffer-introducing.html
    title: Unity Entities 6.7 - Dynamic Buffer Components Introduction
  - id: unity-entities-buffer-create
    resource: https://docs.unity3d.com/Packages/com.unity.entities@6.7/manual/components-buffer-create.html
    title: Unity Entities 6.7 - Create a Dynamic Buffer Component
  - id: unity-entities-buffer-jobs
    resource: https://docs.unity3d.com/Packages/com.unity.entities@6.7/manual/components-buffer-jobs.html
    title: Unity Entities 6.7 - Dynamic Buffers in Jobs
  - id: unity-entities-buffer-set-capacity
    resource: https://docs.unity3d.com/Packages/com.unity.entities@6.7/manual/components-buffer-set-capacity.html
    title: Unity Entities 6.7 - Declare InternalBufferCapacity for a DynamicBuffer
status: stable
tags:
  - dots
  - ecs
  - components
  - dynamic-buffer
  - memory
  - performance
title: Dynamic Buffers
type: Architecture Guide
---
# Dynamic Buffers

A dynamic buffer component is an ECS component that acts as a resizable array. It associates an ordered list of unmanaged data elements with a single entity.[^unity-entities-buffer-create]

---

## 1. Defining Buffer Element Types

Implement `IBufferElementData` on an unmanaged struct. Use `[InternalBufferCapacity(N)]` to reserve inline storage for $N$ elements directly inside the 16KB archetype chunk:[^unity-entities-buffer-set-capacity]

```csharp
using Unity.Entities;

// Archetype tag distinguishing player entities
public struct PlayerTag : IComponentData { }

// Stores up to 8 elements inline inside the chunk.
// If count exceeds 8, ECS reallocates the buffer onto an external native heap.
[InternalBufferCapacity(8)]
public struct InventoryItem : IBufferElementData
{
    public int ItemId;
    public int Quantity;

    // Optional convenience conversion for single-field operations
    public static implicit operator InventoryItem(int itemId) => new InventoryItem { ItemId = itemId, Quantity = 1 };
}
```

---

## 2. Baking Dynamic Buffers

Initialize dynamic buffers inside a `Baker<T>` using `AddBuffer<T>(entity)`:

```csharp
using Unity.Entities;
using UnityEngine;

public class PlayerAuthoring : MonoBehaviour
{
    public int StartingPotions = 3;

    class Baker : Baker<PlayerAuthoring>
    {
        public override void Bake(PlayerAuthoring authoring)
        {
            var entity = GetEntity(TransformUsageFlags.Dynamic);

            // 1. Add identifying tag
            AddComponent<PlayerTag>(entity);

            // 2. Add dynamic buffer component to the player entity
            DynamicBuffer<InventoryItem> inventory = AddBuffer<InventoryItem>(entity);

            // 3. Populate initial elements
            inventory.Add(new InventoryItem 
            { 
                ItemId = 101, 
                Quantity = authoring.StartingPotions 
            });
        }
    }
}
```

---

## 3. Querying & Modifying Buffers (`SystemAPI.Query`)

In `ISystem` updates, query the entity's `DynamicBuffer<T>` alongside other components and tag filters:

```csharp
using Unity.Entities;
using Unity.Transforms;
using Unity.Burst;

[BurstCompile]
public partial struct PlayerInventorySystem : ISystem
{
    [BurstCompile]
    public void OnUpdate(ref SystemState state)
    {
        // Query player entities with their transform and inventory buffer
        foreach (var (transform, inventory) in 
            SystemAPI.Query<RefRO<LocalTransform>, DynamicBuffer<InventoryItem>>()
                     .WithAll<PlayerTag>())
        {
            // 1. Iterate over buffer elements (reverse loop when removing)
            for (int i = inventory.Length - 1; i >= 0; i--)
            {
                if (inventory[i].Quantity <= 0)
                {
                    // Remove depleted items
                    inventory.RemoveAt(i);
                }
                else
                {
                    // Modify the element in place through a ref.
                    // 'inventory[i] = item' does not compile here (CS1654): the
                    // foreach variable is read-only.
                    inventory.ElementAt(i).Quantity--;
                }
            }

            // 2. Append new elements to the player's buffer
            inventory.Add(new InventoryItem { ItemId = 202, Quantity = 1 });
        }
    }
}
```

---

## 4. Cross-Entity Lookups in Parallel Jobs (`BufferLookup<T>`)

When parallel jobs need to inspect or read buffers attached to other entities (e.g., when a player entity loots a target chest or enemy), use `BufferLookup<T>`.[^unity-entities-buffer-jobs] Use a different element type for the source and the destination: a job that writes `DynamicBuffer<T>` and also holds a `BufferLookup<T>` of the same `T` has two containers for the same data, which the job safety system rejects as aliasing.

```csharp
using Unity.Entities;
using Unity.Burst;
using Unity.Collections;

public struct TargetLootEntity : IComponentData
{
    public Entity Value;
}

// Buffer on the chest or enemy; a separate type from the player's InventoryItem
public struct LootItem : IBufferElementData
{
    public int ItemId;
    public int Quantity;
}

[BurstCompile]
public partial struct PlayerLootJob : IJobEntity
{
    // Read-only access to any entity's LootItem buffer
    [ReadOnly] public BufferLookup<LootItem> LootLookup;

    public void Execute(in TargetLootEntity target, ref DynamicBuffer<InventoryItem> playerInventory)
    {
        // Safely inspect the target entity's loot buffer across threads
        if (LootLookup.TryGetBuffer(target.Value, out DynamicBuffer<LootItem> loot))
        {
            for (int i = 0; i < loot.Length; i++)
            {
                // Copy items into the player inventory
                playerInventory.Add(new InventoryItem
                {
                    ItemId = loot[i].ItemId,
                    Quantity = loot[i].Quantity
                });
            }
        }
    }
}

[BurstCompile]
public partial struct LootSystem : ISystem
{
    private BufferLookup<LootItem> _lootLookup;

    [BurstCompile]
    public void OnCreate(ref SystemState state)
    {
        _lootLookup = state.GetBufferLookup<LootItem>(isReadOnly: true);
    }

    [BurstCompile]
    public void OnUpdate(ref SystemState state)
    {
        // Always refresh lookup handles before scheduling parallel jobs
        _lootLookup.Update(ref state);

        new PlayerLootJob
        {
            LootLookup = _lootLookup
        }.ScheduleParallel();
    }
}
```

---

## 5. Modifying Buffers via EntityCommandBuffer (ECB)

When structural modifications or deferred commands are required, use ECB buffer operations:

```csharp
var ecb = SystemAPI.GetSingleton<EndSimulationEntityCommandBufferSystem.Singleton>()
                   .CreateCommandBuffer(state.WorldUnmanaged);

// newEntity: returned by ecb.CreateEntity() or ecb.Instantiate(), or an existing entity
// 1. Record the buffer now; it is added to the entity at playback
DynamicBuffer<InventoryItem> deferredBuffer = ecb.AddBuffer<InventoryItem>(newEntity);

// 2. Append an element to an existing entity's buffer at playback
ecb.AppendToBuffer(playerEntity, new InventoryItem { ItemId = 303, Quantity = 5 });
```

---

## 6. Buffer Invalidation Across Structural Changes

> [!CAUTION]
> **Re-Acquire `DynamicBuffer<T>` After Any Structural Change:** Structural changes (`EntityManager.CreateEntity`, `AddComponent`, `RemoveComponent`, `DestroyEntity`, `ecb.Playback()`, etc.) can move chunks or reallocate backing arrays, immediately invalidating **every** previously acquired `DynamicBuffer<T>` handle. Under `ENABLE_UNITY_COLLECTIONS_CHECKS` (enabled by default in the Editor and Development builds), reading or writing a stale handle throws a safety-check exception; in release builds without safety checks, it **silently reads or corrupts freed/reallocated memory**.[^unity-entities-buffer-intro]

This commonly trips both main-thread `EntityManager` setup code and EditMode test Arrange steps (for example, calling `em.AddBuffer<T>(entityA)` and then `em.CreateEntity()` before populating `entityA`'s buffer):

```csharp
EntityManager em = state.EntityManager;
DynamicBuffer<InventoryItem> inventory = em.GetBuffer<InventoryItem>(playerEntity);

// Any structural change invalidates 'inventory' immediately
Entity spawned = em.CreateEntity();

// WRONG: throws safety-check exception because 'inventory' is stale
// inventory.Add(new InventoryItem { ItemId = 1, Quantity = 1 });

// CORRECT: re-acquire the buffer handle after structural changes (or finish all structural setup first)
inventory = em.GetBuffer<InventoryItem>(playerEntity);
inventory.Add(new InventoryItem { ItemId = 1, Quantity = 1 });
```

* **`AsNativeArray()` Alias Invalidation:** A `NativeArray<T>` returned by `buffer.AsNativeArray()` aliases the buffer's underlying memory and becomes invalid both after any structural change **and** after any reallocating buffer operation (`Add`, `Insert`, `Resize`, `TrimExcess`).

---

## 7. Best Practices & Memory Guidelines

* **Capacity Sizing**:
  * *Prefer*: Tuning `[InternalBufferCapacity(N)]` to cover the common case (e.g., 4–8 elements). Elements remain contiguous in the 16KB chunk without external allocations.
  * *Avoid*: Setting internal capacity excessively high when only a few entities utilize multiple elements (wastes chunk space and reduces archetype density).
* **Preallocating & Batch Operations**:
  * *Prefer*: Using `buffer.EnsureCapacity(count)` or `buffer.Resize(count, NativeArrayOptions.UninitializedMemory)` when batch-inserting elements to prevent repeated native heap reallocations.
* **Parallel Job Lookups**:
  * *Prefer*: `[ReadOnly] BufferLookup<T>` for cross-entity buffer access in parallel jobs to maintain deterministic, race-free execution.

---

## 8. Cross-References

- Component Taxonomy: [DOTS Component Declarations](./ecs-components.md)
- Systems Lifecycle: [High-Performance Systems with ISystem](./ecs-systems.md)
- Parallel Scheduling: [Jobs & Native Collections](./jobs-native-collections.md)
- Structural Commands: [Entity Command Buffers](./ecb-structural.md)
- Headless Test Setup: [ECS Unit & PlayMode Smoke Testing](./ecs-testing.md)

[^unity-entities-buffer-intro]: Unity Entities 6.7 - Dynamic Buffer Components Introduction
[^unity-entities-buffer-create]: Unity Entities 6.7 - Create a Dynamic Buffer Component
[^unity-entities-buffer-jobs]: Unity Entities 6.7 - Dynamic Buffers in Jobs
[^unity-entities-buffer-set-capacity]: Unity Entities 6.7 - Declare InternalBufferCapacity for a DynamicBuffer
