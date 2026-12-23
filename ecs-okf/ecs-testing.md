---
description: Playbook for headless EditMode ECS unit testing and deterministic PlayMode scene-boot smoke testing in Unity 6.7 LTS / Entities 6.7 using NUnit, isolated Worlds, manual ECB playback, and Unity CLI test execution.
generated:
  at: 2026-12-03T12:10:00Z
  by: curator/antigravity
verified:
  - at: 2026-12-23T12:00:00Z
    by: curator/claude
  - at: 2026-12-03T12:55:00Z
    by: reviewer/claude
sources:
  - id: unity-test-framework
    resource: https://docs.unity3d.com/Packages/com.unity.test-framework@1.9/manual/index.html
    title: Unity Test Framework - Manual & Assembly Setup
  - id: unity-entities-worlds
    resource: https://docs.unity3d.com/Packages/com.unity.entities@6.7/manual/concepts-worlds.html
    title: Unity Entities 6.7 - Worlds Overview
  - id: unity-entities-time
    resource: https://docs.unity3d.com/Packages/com.unity.entities@6.7/manual/systems-time.html
    title: Unity Entities 6.7 - System Time & TimeData
  - id: unity-entities-prefabs
    resource: https://docs.unity3d.com/Packages/com.unity.entities@6.7/manual/baking-prefabs.html
    title: Unity Entities 6.7 - Baking Prefabs
  - id: unity-pipeline-tests
    resource: https://docs.unity3d.com/Packages/com.unity.pipeline@1.2/manual/commands/build-and-compilation.html
    title: Unity Pipeline 1.2 - Compiling and Running Tests
status: stable
tags:
  - dots
  - ecs
  - testing
  - editmode
  - playmode
  - nunit
  - world
  - playbook
title: ECS Unit & PlayMode Smoke Testing
type: Playbook
---
# ECS Unit & PlayMode Smoke Testing

Because Unity ECS simulation logic lives in unmanaged `IComponentData` structs and Burst-compiled `ISystem`s, most gameplay rules can be unit-tested in **EditMode in milliseconds** inside an isolated `World` without loading a scene or entering Play Mode. Pairing fast EditMode unit tests with a lightweight **PlayMode scene-boot smoke test** catches both logic regressions and SubScene baking / Build Settings failures.[^unity-test-framework][^unity-entities-worlds]

> [!CAUTION]
> **No `Unity.Entities.Testing` Public Namespace:** `Unity.Entities.Testing` does **not** exist anywhere in `com.unity.entities` (*Verified on `com.unity.entities 6.7.0`*). While `ECSTestsFixture` is a `public abstract class` inside the test-only `Unity.Entities.Tests` assembly, it is not a supported public API for game code — exposing it requires adding `com.unity.entities` to `"testables"` in `manifest.json`, which also pulls Unity's own internal Entities test suite into your Test Runner. Create a lightweight isolated `new World("...")` directly with NUnit (`NUnit.Framework`) instead.

---

## 1. Test Assembly Layout (`.asmdef`)

Separate headless EditMode unit tests from PlayMode tests using two Assembly Definition files referencing `nunit.framework.dll` and gated by `UNITY_INCLUDE_TESTS`:[^unity-test-framework]

| Folder | `includePlatforms` | Key References | Purpose |
| :--- | :--- | :--- | :--- |
| `Assets/Tests/EditMode/` | `["Editor"]` | Game runtime/authoring/hybrid `.asmdef`s, `Unity.Entities`, `Unity.Transforms`, `Unity.Mathematics`, `Unity.Collections`, `Unity.Burst`, `UnityEngine.TestRunner`, `UnityEditor.TestRunner` | Fast, deterministic headless `World` unit tests (< 0.1 s for dozens of tests). |
| `Assets/Tests/PlayMode/` | `[]` *(all platforms)* | Same as EditMode; add `Unity.InputSystem` only if disabling/testing an input bridge, and `Unity.Scenes` / `Unity.Entities.Hybrid` only if referencing SubScene or hybrid APIs directly | Scene-boot smoke tests verifying Build Settings, SubScene baking, and pool init. |

Both `.asmdef` files should set `"overrideReferences": true`, `"precompiledReferences": ["nunit.framework.dll"]`, `"autoReferenced": false`, and `"defineConstraints": ["UNITY_INCLUDE_TESTS"]`.

---

## 2. Headless EditMode ECS Unit Testing

An isolated `World` gives complete control over entities, `DeltaTime`, and system execution order:[^unity-entities-worlds]

```csharp
using NUnit.Framework;
using Unity.Core;
using Unity.Entities;
using Unity.Mathematics;
using Unity.Transforms;

namespace MyGame.Tests.EditMode
{
    public class MotionAndPoolTests
    {
        [Test]
        public void MovementSystem_MovesActiveEntityAndIgnoresDisabledSentinel()
        {
            // 1. Always wrap isolated Worlds in 'using' so unmanaged memory is disposed even on failure
            using var world = new World("MotionTests");
            world.SetTime(new TimeData(elapsedTime: 0.0, deltaTime: 0.5f));
            EntityManager em = world.EntityManager;

            // 2. Spawn active entity + disabled sentinel (verifies systems ignore parked pool entries)
            Entity active = em.CreateEntity();
            em.AddComponentData(active, LocalTransform.FromPosition(float3.zero));
            em.AddComponentData(active, new Velocity2D { Value = new float2(4f, 0f) });
            em.AddComponent<ActiveTag>(active);

            Entity parked = em.CreateEntity();
            em.AddComponentData(parked, LocalTransform.FromPosition(new float3(0f, -1000f, 0f)));
            em.AddComponentData(parked, new Velocity2D { Value = new float2(9f, 9f) });
            em.AddComponent<ActiveTag>(parked);
            em.SetComponentEnabled<ActiveTag>(parked, false);

            // 3. Create & tick the unmanaged ISystem directly
            SystemHandle handle = world.GetOrCreateSystem<Motion2DSystem>();
            handle.Update(world.Unmanaged);

            // 4. Assert expected mutations and untouched sentinel
            Assert.AreEqual(2f, em.GetComponentData<LocalTransform>(active).Position.x, 1e-4f);
            Assert.AreEqual(0f, em.GetComponentData<LocalTransform>(parked).Position.x, 1e-4f);
            Assert.AreEqual(-1000f, em.GetComponentData<LocalTransform>(parked).Position.y, 1e-4f);
        }
    }
}
```

### Critical EditMode Rules & Traps
1. **Manual ECB System Playback (Order & Matching Type):** A bare `new World("...")` contains **no** default `BeginSimulationEntityCommandBufferSystem` or `EndSimulationEntityCommandBufferSystem` (see [Entity Command Buffers & Sync Points](./ecb-structural.md)). You **must** create the **exact ECB system type** that the system under test requests (`BeginSimulation...` vs. `EndSimulation...`) **before** calling `Update` on the system under test — because the ECB system's `.Singleton` entity is created in the ECB system's `OnCreate()` (otherwise `SystemAPI.GetSingleton<...Singleton>()` throws). Then call `ecbHandle.Update(world.Unmanaged)` afterward to play back recorded commands:
   ```csharp
   // Order matters: create the matching ECB system BEFORE updating the system under test
   SystemHandle ecbHandle = world.GetOrCreateSystem<BeginSimulationEntityCommandBufferSystem>();
   SystemHandle spawnHandle = world.GetOrCreateSystem<DeferredSpawnSystem>();

   spawnHandle.Update(world.Unmanaged); // Records commands into ECB
   ecbHandle.Update(world.Unmanaged);   // Plays back commands so assertions see new entities
   ```
2. **`RequireForUpdate<T>` Silent No-Op Trap:** `SystemHandle.Update(world.Unmanaged)` honors `state.Enabled && ShouldRunSystem()`. If the system under test calls `state.RequireForUpdate<MySingleton>()` in `OnCreate` and the test forgets to create `MySingleton` in the Arrange step, `Update()` **silently does nothing** and assertions fail misleadingly. Always create every required singleton before updating.
3. **Set `TimeData` Explicitly (`using Unity.Core;`):** Without `world.SetTime(new TimeData(elapsed, dt))`, `SystemAPI.Time.DeltaTime` defaults to `0f` and time-dependent systems appear frozen.[^unity-entities-time]
4. **EditMode `world.Dispose()` & Managed `OnDestroy()`:** Disposing an EditMode `World` invokes `SystemBase.OnDestroy()` outside Play Mode. Any managed companion or VFX bridge pool tested in EditMode must call `UnityEngine.Object.DestroyImmediate` when `!Application.isPlaying` (see [Hybrid ECS & Companion GameObjects](./hybrid-ecs.md)).
5. **Include Disabled Sentinels:** Whenever a system queries `IEnableableComponent` / `EnabledRefRW<T>` (see [Enableable Components](./enableable-components.md)), include a disabled sentinel entity with non-zero velocity/position to prove disabled pool entries are never mutated.
6. **Red → Green Discipline:** Confirm every new test fails once against a stub or missing behavior before implementing the fix, preventing tautological assertions that pass regardless of behavior.

---

## 3. PlayMode Scene-Boot Smoke Test (~30 Lines)

Even when EditMode unit tests cover all simulation math, they do not test `ProjectSettings/EditorBuildSettings.asset`, SubScene linking, or runtime baking. Keep PlayMode testing lean and reliable with a mandatory **scene-boot smoke test** using `[UnityTest]`:

```csharp
using System.Collections;
using NUnit.Framework;
using Unity.Collections;
using Unity.Entities;
using UnityEngine;
using UnityEngine.SceneManagement;
using UnityEngine.TestTools;

namespace MyGame.Tests.PlayMode
{
    public class SceneBootSmokeTests
    {
        [UnityTest]
        public IEnumerator Scene0_LoadsBakesSubSceneAndInitializesPools()
        {
            AsyncOperation load = SceneManager.LoadSceneAsync(0, LoadSceneMode.Single);
            Assert.IsNotNull(load, "Build Settings index 0 scene failed to load.");
            while (!load.isDone) yield return null;

            // Condition-based wait with timeout guard (NEVER fixed yield-return-null frame counts)
            float deadline = Time.realtimeSinceStartup + 5f;
            World world = null;
            bool ready = false;

            while (Time.realtimeSinceStartup < deadline)
            {
                world = World.DefaultGameObjectInjectionWorld;
                if (world != null && world.IsCreated)
                {
                    EntityManager em = world.EntityManager;
                    using var poolQ = em.CreateEntityQuery(
                        ComponentType.ReadOnly<PoolConfig>(),
                        ComponentType.ReadOnly<PoolInitialized>());
                    if (poolQ.CalculateEntityCount() == 1)
                    {
                        ready = true;
                        break;
                    }
                }
                yield return null;
            }

            Assert.IsTrue(ready, "Timed out waiting for SubScene baking and pool initialization.");

            // Use EntityQuery (auto-excludes baked Prefab entities), NOT em.GetAllEntities()
            EntityManager finalEm = world.EntityManager;
            using var configQ = finalEm.CreateEntityQuery(
                ComponentType.ReadOnly<PoolConfig>(),
                ComponentType.ReadOnly<PoolInitialized>());
            int expectedPoolSize = configQ.GetSingleton<PoolConfig>().PoolSize;

            using var shipQ = finalEm.CreateEntityQuery(ComponentType.ReadOnly<PlayerTag>());
            using var pooledQ = finalEm.CreateEntityQuery(
                new EntityQueryBuilder(Allocator.Temp)
                    .WithAll<PoolItemData>()
                    .WithOptions(EntityQueryOptions.IgnoreComponentEnabledState));

            Assert.AreEqual(1, shipQ.CalculateEntityCount(), "Expected 1 baked player entity.");
            Assert.AreEqual(expectedPoolSize, pooledQ.CalculateEntityCount(),
                "Expected exact pool count (catches both empty and doubled pools).");
        }
    }
}
```

### Critical PlayMode Rules & Traps
* **Use `WaitUntil` / Time-Bounded Loops, Never Fixed Frame Counts:** Editor frame rates vary drastically between focused, unfocused, and headless runs. Fixed `for (int i = 0; i < 15; i++) yield return null;` loops cause flaky displacement/cooldown failures. Always wait on a condition with an explicit timeout (`Time.realtimeSinceStartup`).
* **Exclude Baked `Prefab` Entities:** `EntityManager.GetAllEntities()` includes baked `Unity.Entities.Prefab` source entities (inflating pool counts). Every `EntityQuery` already excludes `Prefab` and `Disabled` entities by default (`IncludePrefab` and `IncludeDisabledEntities` are opt-ins); add `EntityQueryOptions.IgnoreComponentEnabledState` specifically when you also want to count parked entities whose enableable component is disabled — or explicitly guard `!em.HasComponent<Prefab>(e)` when iterating `GetAllEntities()` (see [Entity Spawning & Prefabs](./entity-spawning.md)).[^unity-entities-prefabs]
* **Isolate Hardware Input Bridges:** In any scripted PlayMode test that injects synthetic input singletons, disable your managed `SystemBase` input bridge (`world.GetExistingSystemManaged<PlayerInputBridgeSystem>().Enabled = false;`) so hardware mouse/keyboard state does not overwrite test data, and **restore it unconditionally in `[TearDown]`**.

---

## 4. Running Tests via Unity CLI

Follow the open-Editor vs. closed-Editor lock rule (see [Agentic Scene Assembly](./agentic-scene-assembly.md) and the `unity-pipeline` skill):[^unity-pipeline-tests]

* **Package Requirement:** The project must contain `com.unity.test-framework` 1.1.33 or later. Without it, `test list`, `test run`, and `test cancel` fail, and `test status` reports `no_tests`.[^unity-pipeline-tests]
* **Editor Open (`playMode == stopped`):** Do not start batch `unity test .` for the same project; the run cannot start and exits with code `6`. Run tests through Pipeline instead:
  * EditMode: `unity command test run --mode editor --filter <Filter>`
  * PlayMode: `unity command test run --mode playmode --async-tests --filter <Filter> --wait`. Entering Play Mode reloads the domain, so a synchronous PlayMode run is refused; `--wait` waits through the reload. Without `--wait`, poll `unity command test status`.
  * Unsaved scenes stop the run with exit `2`. Save them first, or pass `--save`. Note that saving scenes this way also writes other unsaved assets.
* **No Editor Open (CI / Batch):** Run `unity test . --mode EditMode` or `--mode PlayMode`.

The two commands report failures with **different exit codes**:

| Result | `unity command test run` (Editor open)[^unity-pipeline-tests] | `unity test` (batch) |
| :--- | :--- | :--- |
| All tests passed | `0` | `0` |
| Some tests failed | `6` | `8` |
| No verdict (compile error, crash) | `6`; `12` or `17` if the Editor does not answer, is busy, or is in Safe Mode | `6` |
| No test matches the filter | `2` | See the report |
| Timeout | `14` | `14` |

*`unity test` codes verified on Unity CLI 1.4.0.* Exits `12` and `17` are not test results: the compile state is unknown until `unity status` answers. For an Editor in Safe Mode, `unity status --format json` lists the compile errors in `safeMode.compileErrors`.

---

## 5. Cross-References

- Entity Pooling Lifecycle: [Zero-Structural-Change Entity Pooling](./entity-pooling.md)
- Enableable Query Testing: [Enableable Components](./enableable-components.md)
- Deferred ECB Playback: [Entity Command Buffers & Sync Points](./ecb-structural.md)
- `Prefab` Entity Filtering: [Entity Spawning & Prefabs](./entity-spawning.md)
- Managed Bridge Cleanup in EditMode: [Hybrid ECS & Companion GameObjects](./hybrid-ecs.md)
- Open-Editor CLI Test Execution: [Agentic Scene Assembly](./agentic-scene-assembly.md)
- Fixed-Step Systems: [Fixed Tick and Command-Driven Input](./ecs-fixed-step-and-commands.md)
- Play Mode Baking Checks: [Agentic ECS Scene Assembly](./agentic-ecs-scene-assembly.md)

[^unity-test-framework]: Unity Test Framework - Manual & Assembly Setup
[^unity-entities-worlds]: Unity Entities 6.7 - Worlds Overview
[^unity-entities-time]: Unity Entities 6.7 - System Time & TimeData
[^unity-entities-prefabs]: Unity Entities 6.7 - Baking Prefabs
[^unity-pipeline-tests]: Unity Pipeline 1.2 - Compiling and Running Tests
