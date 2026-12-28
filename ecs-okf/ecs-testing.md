---
description: Playbook for headless EditMode ECS unit testing and deterministic PlayMode scene-boot smoke testing in Unity 6.7 LTS / Entities 6.7 using NUnit, isolated Worlds, manual ECB playback, waiting for a Netcode host, Unity CLI test execution, and checks for compile state, Burst, and player builds.
generated:
  at: 2026-12-03T12:10:00Z
  by: curator/antigravity
verified:
  - at: 2026-12-28T17:00:00Z
    by: curator/claude
  - at: 2026-12-27T18:00:00Z
    by: curator/claude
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
  - id: unity-netcode-single-world-host
    resource: https://docs.unity3d.com/Packages/com.unity.netcode@7.2/manual/single-world-host-mode.html
    title: Netcode for Entities 7.2 - Single-World Host Mode
  - id: unity-time-scale
    resource: https://docs.unity3d.com/6000.7/Documentation/ScriptReference/Time-timeScale.html
    title: Unity 6.7 Scripting API - Time.timeScale
  - id: unity-burst-menu
    resource: https://docs.unity3d.com/6000.7/Documentation/Manual/burst/editor-burst-menu.html
    title: Unity 6.7 Manual - Burst Menu
  - id: unity-editor-prefs
    resource: https://docs.unity3d.com/6000.7/Documentation/ScriptReference/EditorPrefs.html
    title: Unity 6.7 Scripting API - EditorPrefs
  - id: unity-burst-synchronous
    resource: https://docs.unity3d.com/6000.7/Documentation/Manual/burst/compilation-synchronous.html
    title: Unity 6.7 Manual - Burst Compilation in Play Mode
  - id: unity-burst-discard
    resource: https://docs.unity3d.com/6000.7/Documentation/Manual/burst/compilation-burstdiscard.html
    title: Unity 6.7 Manual - Excluding Code from Burst Compilation
  - id: unity-burst-start
    resource: https://docs.unity3d.com/6000.7/Documentation/Manual/burst/getting-started.html
    title: Unity 6.7 Manual - Get Started with Burst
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
7. **Use the Real Solver of a Package, Not a Mock:** Many packages keep their algorithm in plain native structures that need no `World`. Create the structure on a small grid, run it, and assert the behavior that your game depends on. Such a test also shows after a package update whether your assumptions still hold. [Crowd Flow Fields with Agents Navigation](./crowd-flow-fields.md) has a complete example. If a system of the package needs a `World`, create one with only that system and its ECB systems (rule 1).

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
* **Reset `Time.timeScale` in `[TearDown]`:** A changed value stays for the next test of the same run.

### Waiting for a Netcode Host World
With Netcode for Entities, the default world of a hosting game is a `HostWorld`.[^unity-netcode-single-world-host] It exists before the first network tick has run, so wait for a valid tick too:

```csharp
using System.Collections;
using NUnit.Framework;
using Unity.Entities;
using Unity.Netcode;
using Unity.Netcode.NetcodeTime; // NetworkTime
using UnityEngine;
using UnityEngine.TestTools;

public class HostBootTests
{
    [UnityTest]
    public IEnumerator Host_StartsAndTicks()
    {
        yield return WaitForHost(10f);

        World host = ClientServerBootstrap.ServerWorld;
        Assert.IsTrue(host.IsClient(), "The host world must also have the client role.");
    }

    private static IEnumerator WaitForHost(float seconds)
    {
        float deadline = Time.realtimeSinceStartup + seconds;
        while (Time.realtimeSinceStartup < deadline)
        {
            World world = ClientServerBootstrap.ServerWorld;
            if (world != null && world.IsCreated && world.IsHost())
            {
                using var query = world.EntityManager.CreateEntityQuery(
                    ComponentType.ReadOnly<NetworkTime>());
                if (query.TryGetSingleton<NetworkTime>(out var time) && time.ServerTick.IsValid)
                {
                    yield break;
                }
            }
            yield return null;
        }
        Assert.Fail($"No host world with a running network tick after {seconds} s.");
    }
}
```

*Verified on `com.unity.netcode 7.2.0`.* Reference the assembly `Unity.NetCode` (old spelling) in the test `.asmdef`. The wait does not include your own content: also wait for your SubScene entities, as in the smoke test above. In binary-worlds mode `IsHost()` is `false`; check `ServerWorld` and `ClientWorld` separately. See [Netcode Worlds & the Default HostWorld](./netcode-worlds.md).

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

## 5. Results That Look Correct but Are Not

### A recompile that reports success with old errors
A recompile request with no changed scripts has nothing to compile. Errors from an earlier compile are then still there, but some commands report success:

* `unity command script recompile` returns `failed` and exits with `6` in this case.[^unity-pipeline-tests]
* `unity command script recompile_status` always exits with `0`.[^unity-pipeline-tests] Read the status in its output, not the exit code.
* For the top-level `unity recompile`, a success with an empty error list was reported in this case on Unity CLI 1.4.0. Run it with `--format json` and check `compilationFailed` in `data`, not only the exit code.

Before you trust a test run or a build, make sure that `unity command console status` reports `groundTruth.compilationFailed` as `false`.

### `Time.timeScale` saved into the project
`Time.timeScale` multiplies the speed of the whole game.[^unity-time-scale] A change in **Edit Mode** goes into `ProjectSettings/TimeManager.asset` with the next save, and every later build starts at that speed (*Verified on Unity 6000.7.1f1*). This happens easily: a script that runs just before Play Mode has started, or just after it has stopped, changes the value in Edit Mode.

A change in Play Mode was undone on exit in tests with and without Domain Reload, but a case in which it stayed was also reported. Do not rely on it:

1. Check `Application.isPlaying` before you change the value.
2. Set the value back to `1f` in the same script, also after Play Mode has stopped.
3. Stop the build if the value is wrong:

```csharp
// In your build script, before BuildPipeline.BuildPlayer
if (UnityEngine.Time.timeScale != 1f)
{
    throw new System.InvalidOperationException(
        $"Time.timeScale is {UnityEngine.Time.timeScale}. Set it to 1 before you build.");
}
```

### Burst code that was tested without Burst
Player builds compile Burst code ahead of time. The Editor can run the same code as plain C#, for two reasons:

* **Burst is off.** `Jobs > Burst > Enable Compilation` controls only the Editor.[^unity-burst-menu] Unity stores it in the `EditorPrefs`, so it applies to all projects of the same user, not only to the open one.[^unity-editor-prefs]
* **Burst is not ready.** By default, code runs as managed code until its Burst version is compiled.[^unity-burst-synchronous] A short test can finish before that.

Code can behave differently in the two modes, so all tests can pass while the build is wrong. One example is `==` between two spans; see [Unity Platform & Burst Optimization](./unity-platform-optimization.md). Add one test that fails when Burst is off:[^unity-burst-discard]

```csharp
using NUnit.Framework;
using Unity.Burst;
using Unity.Collections;
using Unity.Jobs;

public class BurstCheck
{
    [BurstCompile(CompileSynchronously = true)]
    struct ProbeJob : IJob
    {
        public NativeReference<bool> RanInBurst;

        public void Execute()
        {
            bool inBurst = true;
            SetFalseWhenManaged(ref inBurst);
            RanInBurst.Value = inBurst;
        }

        // Burst removes this call, so the value stays true
        [BurstDiscard]
        static void SetFalseWhenManaged(ref bool value) => value = false;
    }

    [Test]
    public void BurstIsOn()
    {
        using var ranInBurst = new NativeReference<bool>(Allocator.TempJob);
        new ProbeJob { RanInBurst = ranInBurst }.Schedule().Complete();
        Assert.IsTrue(ranInBurst.Value, "Tests run without Burst. Turn on Jobs > Burst > Enable Compilation.");
    }
}
```

This test proves only that Burst is on. To make sure that **your** code also runs in Burst, it must be compiled synchronously. Choose one way:

* **One job or system**: `[BurstCompile(CompileSynchronously = true)]`. This changes no user setting.
* **A batch run**: pass `--burst-force-sync-compilation` to the Editor.[^unity-burst-start] With the Unity CLI, Editor options come after `--`: `unity test . --mode EditMode -- --burst-force-sync-compilation`. This changes no user setting.
* **An open Editor**: `Jobs > Burst > Synchronous Compilation`, or `BurstCompiler.Options.EnableBurstCompileSynchronously` from a script. This is a user preference for all projects. Change it only from a script outside the test that also restores the old value after a failure or a timeout; a variable inside a PlayMode test is lost at the domain reload.

None of these turns Burst on, so keep the test above. They also do not find a missing `[BurstCompile]`: to prove that one job or system ran in Burst, put the same `[BurstDiscard]` probe into it.

### A build without errors that shows nothing
A wrong pose or an invalid transform (`NaN`) can make a character disappear without an error in any log. Error counts do not find this, and most logic tests do not either. Test calculated transforms with `math.all(math.isfinite(...))`. After a change to rendering, animation, or Burst code, take a screenshot of the **player build** and look at it.

### A build without the package defines
Builds from the CLI or a script can miss defines that the Build window adds; see [Unity Platform & Burst Optimization](./unity-platform-optimization.md). A test of a player build must log which configuration it runs.

---

## 6. Cross-References

- Entity Pooling Lifecycle: [Zero-Structural-Change Entity Pooling](./entity-pooling.md)
- Enableable Query Testing: [Enableable Components](./enableable-components.md)
- Deferred ECB Playback: [Entity Command Buffers & Sync Points](./ecb-structural.md)
- `Prefab` Entity Filtering: [Entity Spawning & Prefabs](./entity-spawning.md)
- Managed Bridge Cleanup in EditMode: [Hybrid ECS & Companion GameObjects](./hybrid-ecs.md)
- Open-Editor CLI Test Execution: [Agentic Scene Assembly](./agentic-scene-assembly.md)
- Fixed-Step Systems: [Fixed Tick and Command-Driven Input](./ecs-fixed-step-and-commands.md)
- Host Worlds, Tick Rate & Bootstraps: [Netcode Worlds & the Default HostWorld](./netcode-worlds.md)
- Solver Test Example: [Crowd Flow Fields with Agents Navigation](./crowd-flow-fields.md)
- Burst Settings & Player Builds: [Unity Platform & Burst Optimization](./unity-platform-optimization.md)
- Play Mode Baking Checks: [Agentic ECS Scene Assembly](./agentic-ecs-scene-assembly.md)

[^unity-test-framework]: Unity Test Framework - Manual & Assembly Setup
[^unity-entities-worlds]: Unity Entities 6.7 - Worlds Overview
[^unity-entities-time]: Unity Entities 6.7 - System Time & TimeData
[^unity-entities-prefabs]: Unity Entities 6.7 - Baking Prefabs
[^unity-pipeline-tests]: Unity Pipeline 1.2 - Compiling and Running Tests
[^unity-netcode-single-world-host]: Netcode for Entities 7.2 - Single-World Host Mode
[^unity-time-scale]: Unity 6.7 Scripting API - Time.timeScale
[^unity-burst-menu]: Unity 6.7 Manual - Burst Menu
[^unity-editor-prefs]: Unity 6.7 Scripting API - EditorPrefs
[^unity-burst-synchronous]: Unity 6.7 Manual - Burst Compilation in Play Mode
[^unity-burst-discard]: Unity 6.7 Manual - Excluding Code from Burst Compilation
[^unity-burst-start]: Unity 6.7 Manual - Get Started with Burst
