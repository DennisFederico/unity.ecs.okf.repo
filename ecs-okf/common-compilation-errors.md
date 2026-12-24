---
description: Diagnostic catalog of APIs removed in Unity 6.5-6.7, canonical namespace imports, Roslyn source generator rules, Burst compiler restrictions, unmanaged struct boundaries, and compilation resolutions in Unity 6.7 LTS / Entities 6.7.
generated:
  at: 2026-09-08T00:10:00Z
  by: curator/antigravity
verified:
  - at: 2026-12-24T16:31:40Z
    by: curator/claude
  - at: 2026-12-23T17:39:41Z
    by: curator/claude
  - at: 2026-12-23T12:00:00Z
    by: curator/claude
  - at: 2026-12-03T09:50:00Z
    by: curator/antigravity
sources:
  - id: unity-entities-source-generator
    resource: https://docs.unity3d.com/Packages/com.unity.entities@6.7/manual/systems-systemapi.html
    title: Unity Entities 6.7 - SystemAPI & Source Generation
  - id: unity-burst-manual
    resource: https://docs.unity3d.com/6000.7/Documentation/Manual/burst/introduction-to-burst.html
    title: Unity 6.7 Manual - Burst Compiler
  - id: unity-entities-troubleshooting
    resource: https://docs.unity3d.com/Packages/com.unity.entities@6.7/manual/common-errors.html
    title: Unity Entities 6.7 - Common Error Messages
  - id: unity-entities-upgrade-guide
    resource: https://docs.unity3d.com/Packages/com.unity.entities@6.7/manual/upgrade-guide.html
    title: Unity Entities 6.7 - Upgrade Guide
  - id: unity-entities-object-refs
    resource: https://docs.unity3d.com/Packages/com.unity.entities@6.7/manual/reference-unity-objects.html
    title: Unity Entities 6.7 - Reference Unity Objects in Your Code
  - id: unity-netcode-upgrade-guide
    resource: https://docs.unity3d.com/Packages/com.unity.netcode@7.2/manual/upgrade-guide.html
    title: Netcode for Entities 7.2 - Upgrade Guide
  - id: unity-burst-strings
    resource: https://docs.unity3d.com/6000.7/Documentation/Manual/burst/csharp-string-support.html
    title: Unity 6.7 Manual - Burst String Support
  - id: unity-upgrade-guide-67
    resource: https://docs.unity3d.com/6000.7/Documentation/Manual/UpgradeGuideUnity67.html
    title: Unity 6.7 Manual - Upgrade to Unity 6.7
status: stable
tags:
  - dots
  - ecs
  - diagnostics
  - compilation-errors
  - namespaces
  - source-generator
  - burst
  - troubleshooting
title: Common Compilation & Burst Errors
type: Troubleshooting Guide
---
# Common Compilation & Burst Errors

Because Unity Entities relies heavily on compile-time C# Roslyn Source Generators and native Burst compilation, code that is legal in standard managed C# can fail to compile in DOTS. This guide catalogs the most common compiler diagnostics, source generator constraints, and API hallucinations with their verified resolutions.[^unity-entities-source-generator]

---

## 1. Canonical Namespace Reference Map (CS0246)

The most frequent compile-time failure for AI developer agents is `CS0246: The type or namespace name 'X' could not be found`. A wrong or missing name below a namespace that exists gives `CS0234` instead. If `CS0234` appears on a correct `using` line, the `.asmdef` does not reference the assembly that declares the namespace.

> [!CAUTION]
> **Prevent Cascading Hallucinations**: When encountering `CS0246`, never attempt to replace DOTS native types with managed approximations (e.g., substituting `Vector3` for `float3`, or `List<T>` for `DynamicBuffer<T>`). Simply verify and add the missing `using` directive at the top of the file:

| Missing Type / Symbol | Required Namespace | Assembly Scope |
| :--- | :--- | :--- |
| `ISystem`, `IComponentData`, `SystemAPI`, `Entity`, `RefRO<T>`, `RefRW<T>` | `using Unity.Entities;` | Unmanaged / Core |
| `float2`, `float3`, `float4`, `quaternion`, `math`, `Random` | `using Unity.Mathematics;` | Native Math |
| `LocalTransform`, `LocalToWorld`, `Parent`, `Child` | `using Unity.Transforms;` | Spatial Hierarchy |
| `[BurstCompile]`, `BurstCompile` | `using Unity.Burst;` | Burst Compiler |
| `NativeArray<T>`, `NativeList<T>`, `Allocator`, `FixedString64Bytes` | `using Unity.Collections;` | Native Collections |
| `GameObject`, `Transform`, `MonoBehaviour`, `Color` | `using UnityEngine;` | Managed Authoring |
| `UIDocument`, `VisualElement`, `Label`, `ProgressBar` | `using UnityEngine.UIElements;` | UI Toolkit |
| `Slider`, `Image` | `using UnityEngine.UI;` | uGUI |
| `Canvas` | `using UnityEngine;` | uGUI |
| `TextMeshProUGUI` | `using TMPro;` | uGUI text |
| `SceneSystem`, `SubScene`, `SubSceneReference` | `using Unity.Scenes;` | Scene Streaming |
| `EntitySceneReference` | `using Unity.Entities.Serialization;` | Scene References |
| Netcode for Entities types | `using Unity.Netcode;` (was `Unity.NetCode` before 7.x)[^unity-netcode-upgrade-guide] | Netcode. The assembly kept its old name: reference `Unity.NetCode` in the `.asmdef` |

> [!NOTE]
> If `CS0246` names `IAspect`, the `using` directive is not the problem: the type was removed (see section 3).

---

## 2. Quick Diagnostic Resolution Matrix

| Diagnostic / Symptom | Root Cause | Verified Resolution |
| :--- | :--- | :--- |
| **CS0101 (Duplicate Definition of the System)** | System struct not marked `partial`, so the generated half is a second type with the same name | Add `partial` keyword: `public partial struct MySystem : ISystem`. |
| **SGFE001** | `SystemAPI.Query` assigned to a variable | Place `SystemAPI.Query` directly inline inside the `foreach` statement. |
| **CS0104 (Ambiguous Reference `PlayerInput`)** | User component named `PlayerInput` clashes with `UnityEngine.InputSystem.PlayerInput` | Name unmanaged input components `PlayerInputState` (or `ShipInputState`) instead of `PlayerInput` (see [Unity Input System in DOTS](./unity-input-system.md)). |
| **CS8377 (Must Be a Non-Nullable Value Type)** | A component with a managed field, or a `class` component, is used as `T` in an ECS API | Use `FixedString64Bytes`, `DynamicBuffer<T>`, or `UnityObjectRef<T>`. |
| **Method Not Found (`FromObject`)** | Hallucinated factory methods on `UnityObjectRef<T>` | Assign the object directly to store it; use `objRef.Value` to read it. |
| **Method Not Found (`AddComponentEnable`)**| Hallucinated enableable baking methods | Call `AddComponent<T>()` followed by `SetComponentEnabled<T>(entity, false)`. |
| **CS0619 (Obsolete, Error)** | An API that Unity 6.6 or 6.7 turned into a compile error | See the replacement table in section 3. |
| **CS0103 (`Entities` / `Job` Does Not Exist)** | `Entities.ForEach` or `Job.WithCode` | Use `SystemAPI.Query` or `IJobEntity` / `IJob` (see section 3). |
| **SGJE0025** | Managed component as an `IJobEntity.Execute` parameter | Convert the component to an unmanaged struct. |
| **EA0017 (Warning)** | `ISharedComponentData` struct with managed fields | Convert the fields to `UnityObjectRef<T>` or `FixedString`. |
| **EA0001** | Blob data read by value | Use `ref`: `ref MyTable table = ref component.Blob.Value;` (see [Blob Asset Data Tables](./blob-assets-data-tables.md)). |
| **Burst BC1000+ Rejection** | Calling managed methods or `UnityEngine.Random` | Use `Unity.Mathematics.Random`, `Unity.Collections`, and unmanaged types. |

*Error codes in this table verified on `com.unity.entities 6.7.0`.*

---

## 3. Removed & Obsolete APIs on Unity 6.7

Most training data and older samples use these APIs. They do not compile on Unity 6.7 LTS:[^unity-entities-upgrade-guide]

| API in old code | Diagnostic | Replacement |
| :--- | :--- | :--- |
| `IAspect` | `CS0246` | Query tuples or `IJobEntity` parameters (see [Aspects Migration](./aspects.md)). |
| `Entities.ForEach`, `Job.WithCode` | `CS0103` | `SystemAPI.Query`, `IJobEntity`, `IJob`. |
| `GetComponentObject`, `AddComponentObject`, and `SetComponentObject` on `EntityManager`, `EntityCommandBuffer`, or `Baker`; `SystemAPI.ManagedAPI` | `CS0619` | `struct` component with `UnityObjectRef<T>`; for baked companions, `EntityManager.GetCompanion<T>` (see [Hybrid ECS](./hybrid-ecs.md)). |
| `GetSharedComponentManaged`, `SetSharedComponentManaged`, `AddSharedComponentManaged`, and the other `*SharedComponentManaged` methods | `CS0619` | Unmanaged shared component and the same method without `Managed`. |
| `EntityManager.SetSharedComponentData` | `CS1061` | `SetSharedComponent`. |
| Managed `T` in `SystemAPI.Query<T>` / `GetSharedComponent<T>` | `CS8377` | Convert `T` to an unmanaged struct. |
| `PlaybackPolicy`, `new EntityCommandBuffer(allocator, playbackPolicy)` | `CS0619` | `new EntityCommandBuffer(allocator)`; record again instead of replaying (see [ECB Best Practices](./ecb-best-practices.md)). |
| `PostLoadCommandBuffer` | `CS0619` | `SceneSystem.LoadParameters.ImportEntity` (see [Scene Architecture](./ecs-scene-architecture.md)). |
| `SubScene` as a component on a scene or section entity | `CS0619` from `GetComponentObject<SubScene>`; **no error** from `HasComponent<SubScene>` or `.WithAll<SubScene>()`, which no longer match | `SubSceneReference`; read `.SubScene.Value` on the main thread[^unity-upgrade-guide-67] (see [Scene Architecture](./ecs-scene-architecture.md)). |
| `SubScene.HierarchyColor` | `CS0619` | Remove it. If your own code needs the value, declare a `Color` field of your own. |
| `InstanceID`-based APIs | Compile error | The `EntityId` overloads. `EntityId` is 64-bit: do not store it in an `int`. |
| Netcode for Entities types through `using Unity.NetCode;` | `CS0246` (types) or `CS0103` (static calls such as `ClientServerBootstrap.ServerWorld`); `CS0619` for renamed types such as `NetCodeConfig`. **No error on the `using` line itself** | `using Unity.Netcode;`[^unity-netcode-upgrade-guide] (see the note below) |

> [!NOTE]
> **`Unity.NetCode` against `Unity.Netcode`** (*Verified on `com.unity.netcode 7.2.0`*):
> * The **namespace** is `Unity.Netcode`. The old namespace `Unity.NetCode` still exists, but holds only obsolete stubs, so `using Unity.NetCode;` compiles and the errors appear where the types are used.
> * The **assembly** is still `Unity.NetCode`, with a capital C. Do not "correct" it in an `.asmdef`.
> * `CS0234` on either `using` line means that the `.asmdef` has no reference to `Unity.NetCode`. A fully qualified old name (`Unity.NetCode.GhostOwner`) also gives `CS0234`.

These still compile, with an obsolete warning (`CS0618`): `[WriteGroup]`, `EntityQueryOptions.FilterWriteGroup`, `TypeManager.GetWriteGroups` / `GetWriteGroupTypes`, and `ComponentLookup.GetRefRWOptional` / `GetRefROOptional` (see [Entity Queries & Filtering](./entity-queries.md)).

---

## 4. Roslyn Source Generator Constraints

Unity's source generators intercept `SystemAPI` calls at compile time to generate Burst-compatible lookups. They enforce strict structural patterns:

### Constraint A: Systems Must Be `partial`
* **Error**: `CS0101`: the namespace already contains a definition for the system.
* **Rule**: Any system struct implementing `ISystem` that uses `SystemAPI` must be declared as `public partial struct`:
  ```csharp
  [BurstCompile]
  public partial struct MovementSystem : ISystem // Correct: partial keyword included
  {
      [BurstCompile]
      public void OnUpdate(ref SystemState state) { /* ... */ }
  }
  ```

### Constraint B: Inline `SystemAPI.Query` Declaration
* **Error**: Attempting to store a query in a local variable (`var q = SystemAPI.Query<...>()`) fails with `SGFE001`, because the source generator supports the call only inside a `foreach` statement.
* **Rule**: Always write `SystemAPI.Query` directly within the `foreach` statement:
  ```csharp
  // Correct: declared inline
  foreach (var (transform, speed) in 
      SystemAPI.Query<RefRW<LocalTransform>, RefRO<MovementSpeed>>())
  {
      // ...
  }
  ```
* *Alternative*: If an entity query must be cached across frames or passed to jobs, construct an `EntityQuery` once during `OnCreate` via `SystemAPI.QueryBuilder().Build()`.

### Constraint C: Query Signature Redundancy
* **Symptom**: None; the code compiles, but the call has no effect.
* **Rule**: Do not add `.WithAll<T>()` if `T` is already in the `Query<...>` tuple — including `EnabledRefRW<T>` / `EnabledRefRO<T>`, which already restrict iteration to enabled components by default (see [Enableable Components](./enableable-components.md)). Reserve `.WithAll<V>()` strictly for tag components not present in the tuple.

---

## 5. Unmanaged Struct Boundaries (CS8377)

* **Error**: `CS8377: The type 'MyComponent' must be a non-nullable value type, along with all fields at any level of nesting`. The compiler reports it where the component is **used** (a query, `AddComponentData`, or generated code), not where it is declared.
* **Cause**: An `IComponentData`, `ICleanupComponentData`, or `IBufferElementData` struct contains a managed reference type (e.g., `string`, `class`, `GameObject`, or arrays `int[]`).

### Correct Unmanaged Replacements:

```csharp
using Unity.Entities;
using Unity.Collections;
using UnityEngine;

public struct PlayerData : IComponentData
{
    // 1. Replace string with FixedString
    public FixedString64Bytes Name;

    // 2. Replace GameObject/Transform references with UnityObjectRef
    public UnityObjectRef<GameObject> CompanionPrefab;

    // 3. Unmanaged primitive types are fully supported
    public int Level;
    public float Health;

    // NOTE: For resizable arrays, declare an IBufferElementData struct in a separate file.
    // For read-only tables, use a BlobAssetReference<T>.
}
```

---

## 6. API Conversion Rules (No Hallucinated Methods)

### `UnityObjectRef<T>` Conversion
* **Error**: Calling non-existent factory methods such as `.FromObject()`, `.ToObject()`, or `.Instantiate()`.
* **Rule**: Use the implicit conversion to store and the `Value` property to read.[^unity-entities-object-refs] A cast also compiles:
  ```csharp
  // 1. Managed to ECS (implicit conversion)
  companionLink.Target = authoring.MyGameObject;

  // 2. ECS to Managed (main thread, not in Burst code)
  GameObject go = companionLink.Target.Value;
  ```

### `IEnableableComponent` Baking
* **Error**: Calling non-existent methods like `AddComponentEnable()` or `AddComponent(entity, component, false)`.
* **Rule**: Use standard `AddComponent` followed by `SetComponentEnabled`:
  ```csharp
  // 1. Add component to entity
  AddComponent(entity, new ShieldTag());

  // 2. Disable initial state if needed
  SetComponentEnabled<ShieldTag>(entity, false);
  ```

---

## 7. Burst Compiler Violations (BC1000+)

The Burst compiler translates .NET bytecode into highly optimized native machine code. It rejects any code that interacts with the managed runtime.[^unity-burst-manual] On Unity 6.7, Burst is part of the Editor; the `com.unity.burst` 2.0 package only forwards to it.

### Common Burst Incompatibilities:
1. **Managed Random**: Calling `UnityEngine.Random` inside Burst jobs causes compilation failure.
   * *Resolution*: Use `Unity.Mathematics.Random`.
2. **Managed Strings**: Storing a `string`, passing one to your own method, or calling `ToString()` on a struct.
   * *Resolution*: Use `FixedString` types, or move UI text to a managed `SystemBase`.
   * *Supported*: `Debug.Log` / `LogWarning` / `LogError` with a string literal, or with an interpolated string whose arguments are built-in value types or `Unity.Mathematics` vectors (for example `Debug.Log($"Wave {wave}")`).[^unity-burst-strings]
3. **Boxing Allocations**: Casting structs to `object` or calling non-generic interfaces.
   * *Resolution*: Pass concrete unmanaged structs by `in` or `ref`.
4. **Static State Access**: Accessing mutable static managed fields inside Burst jobs.
   * *Resolution*: Pass data into jobs via unmanaged component lookups or job fields.

---

## 8. Best Practices & Guidelines

* **Removed APIs First**:
  * *Prefer*: Checking the section 3 table when a familiar API gives `CS0619`, `CS0246`, or `CS0103`.
  * *Avoid*: Suppressing the error or adding packages to bring an old API back.
* **Namespaces First**:
  * *Prefer*: Checking missing `using` directives before altering types.
  * *Avoid*: Replacing `float3` with `Vector3` or `FixedString` with `string` when encountering type errors.
* **Declaration Discipline**:
  * *Prefer*: Declaring systems as `public partial struct MySystem : ISystem`.
  * *Prefer*: Declaring `IComponentData` structs as pure unmanaged types without managed heap types.
* **Query Patterns**:
  * *Prefer*: Writing `SystemAPI.Query` directly inline in `foreach` statements.
  * *Prefer*: `SystemAPI.QueryBuilder()` for caching `EntityQuery` instances in `OnCreate()`.
* **Burst Safety**:
  * *Prefer*: `Unity.Mathematics.Random` with explicit non-zero seeds for randomized gameplay simulation.
  * *Avoid*: `UnityEngine.Random` or managed `string` variables in Burst-compiled methods.
* **Conversion Discipline**:
  * *Prefer*: Direct assignment and `.Value` for `UnityObjectRef<T>`.
  * *Avoid*: Searching for or calling non-existent factory methods like `.FromObject()`.

---

## 9. Cross-References

- Runtime Safety Errors: job dependency and parallel-write exceptions are described in the Entities manual.[^unity-entities-troubleshooting]
- Component Rules: [DOTS Component Declarations](ecs-components.md)
- Systems Lifecycle: [High-Performance Systems with ISystem](ecs-systems.md)
- Query Building: [Entity Queries & Filtering](entity-queries.md)
- Enableable Queries: [Enableable Components](enableable-components.md)
- Input Bridge Naming: [Unity Input System in DOTS](unity-input-system.md)
- Mathematics & Random: [Working with Random in ECS](random-in-ecs.md)
- Companion Bridging: [Hybrid ECS & Companion GameObjects](hybrid-ecs.md)
- Netcode Worlds: [Netcode Worlds & the Default HostWorld](./netcode-worlds.md)
- Performance & SIMD: [Unity Platform & Burst Optimization](unity-platform-optimization.md)

[^unity-entities-source-generator]: Unity Entities 6.7 - SystemAPI & Source Generation
[^unity-burst-manual]: Unity 6.7 Manual - Burst Compiler
[^unity-entities-troubleshooting]: Unity Entities 6.7 - Common Error Messages
[^unity-entities-upgrade-guide]: Unity Entities 6.7 - Upgrade Guide
[^unity-entities-object-refs]: Unity Entities 6.7 - Reference Unity Objects in Your Code
[^unity-netcode-upgrade-guide]: Netcode for Entities 7.2 - Upgrade Guide
[^unity-burst-strings]: Unity 6.7 Manual - Burst String Support
[^unity-upgrade-guide-67]: Unity 6.7 Manual - Upgrade to Unity 6.7
