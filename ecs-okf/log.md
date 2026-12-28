# Changelog

## 2026-12-28

### Created Choosing an ECS Animation Package
- Added `ecs-okf/ecs-animation-packages.md`: choice by feature, measured frame times for three packages, version-specific defects, and rigs on ghosts compared with separate visual entities.
- Includes the results for Rukhanka 2.11.0: what it fixes, the hips defect of humanoids with a masked layer, and use without `RUKHANKA_WITH_NETCODE`.
- Registered in `index.md`; linked from `crowd-flow-fields.md`, `ecs-fixed-step-and-commands.md`, `netcode-worlds.md`, and `third-party-asset-intake.md`.

### Updated ECS Unit & PlayMode Smoke Testing
- Added a test that fails when Burst is off, how to make the tested code run in Burst, and the check of a player build by screenshot.

### Updated Unity Platform & Burst Optimization
- Added that `==` between spans gives a wrong result in Burst 2.0.0, with replacements.

### Updated Third-Party Asset Intake for DOTS
- Added how to treat `AGENTS.md`, `CLAUDE.md`, and skill files in imported packages.

### Updated Netcode Worlds & the Default HostWorld
- Added that Rukhanka 2.11.0 fixes its culling in host worlds.

## 2026-12-27

### Created Crowd Flow Fields with Agents Navigation
- Added `ecs-okf/crowd-flow-fields.md`: solver iterations and density limits, breakable walls as path cost with a cost table, taking agents out of the crowd without structural changes, and a headless solver test.
- Registered in `index.md`; linked from `ecs-testing.md`.

### Updated Fixed Tick and Command-Driven Input
- Status `draft` to `stable`: added the mapping to Netcode for Entities 7 (`PredictedSimulationSystemGroup`, `IInputComponentData`, `InputEvent`, `GhostInputSystemGroup`), and removed the warning that it was not confirmed.
- Added that `FixedStepSimulationSystemGroup` keeps its own clock with Netcode, so that `Timestep` does not connect it to the network tick.
- Added a smoothing example with `PostTransformMatrix`, and the trap that baking removes this component unless `TransformUsageFlags.NonUniformScale` is requested.

### Updated Netcode Worlds & the Default HostWorld
- Added what runs per tick and per frame, tick merging, game speed and pause, and that `ClientServerTickRate` must be changed, not created.
- Added the default listen port 7979 in solo games, and competing `ICustomBootstrap` classes that behave differently in player builds.

### Updated ECS Unit & PlayMode Smoke Testing
- Added a time-bounded wait for a Netcode host world, tests with the real solver of a package, and section 5 on results that look correct but are not (recompile status, `Time.timeScale`, missing build defines).

### Updated Unity Platform & Burst Optimization
- Added that scripted and CLI builds do not get the scripting defines that packages add through the Build window.

### Updated Third-Party Asset Intake for DOTS
- Added the check for bootstraps in imported samples.

## 2026-12-24

### Created Netcode Worlds & the Default HostWorld
- Added `ecs-okf/netcode-worlds.md`: the default worlds of Netcode for Entities 7, server and client role checks in a `HostWorld`, vendor systems that switch themselves off there, and `DefaultGameObjectInjectionWorld` in binary-worlds mode.
- Registered in `index.md`; linked from `common-compilation-errors.md`, `third-party-asset-intake.md`, `unity-ui-performance.md`, `ecs-systems.md`, and `singletons.md`.

### Updated Common Compilation & Burst Errors (`Unity.NetCode`)
- Reverted the 2026-12-23 change to `CS0234`. `using Unity.NetCode;` itself compiles, because the package keeps obsolete stubs in the old namespace; old type names fail with `CS0246`, `CS0103`, or `CS0619`. Checked with the C# compiler against `com.unity.netcode 7.2.0`.
- Added that the assembly is still named `Unity.NetCode`, and that `CS0234` on a `using` line points to a missing `.asmdef` reference.

### Updated Third-Party Asset Intake for DOTS
- Added section 6 (readable skinned meshes for GPU deformation, baked meshes without triangles, LOD cutoff) and section 7 (player script compile, vendor sample systems, netcode worlds).

### Updated UI Performance & DOTS Data Streaming
- The HUD examples read `Health` from the player entity instead of `GetSingleton<Health>()`, which throws as soon as a second entity has `Health`.

## 2026-12-23

### Updated Common Compilation & Burst Errors (`CS0234`)
- Corrected the diagnostic for `using Unity.NetCode;` from `CS0246` to `CS0234`, and added to section 1 that a wrong name below an existing namespace gives `CS0234`.

### Updated Cards After the Independent Unity 6.7 Review
- `ecs-scene-architecture.md`, `unity-asset-streaming.md`, `common-compilation-errors.md`: added `SubSceneReference`, which replaces the managed `SubScene` component on scene and section entities, and the trap that `HasComponent<SubScene>` and `.WithAll<SubScene>()` still compile but no longer match.
- `agentic-scene-assembly.md`, `agentic-ecs-scene-assembly.md`, `ecs-testing.md`: added Safe Mode to exit code `17`, and `safeMode.compileErrors`.
- `entity-queries.md`, `common-compilation-errors.md`: added `TypeManager.GetWriteGroups` / `GetWriteGroupTypes`, the `SetComponentObject` and `EntityCommandBuffer` variants, and the exact code for `SubScene.HierarchyColor` (`CS0619`).
- `ecb-best-practices.md`: corrected a spawn sample that left a zero quaternion in `LocalTransform.Rotation`.
- `blob-assets-data-tables.md`: removed an unnecessary `[ReadOnly]`; named `Unity.Entities.Hash128` for custom hashes.
- `unity-input-system.md`, `hybrid-ecs.md`: disposed per-frame queries, disabled the input wrapper before `Dispose`, and changed the companion loop to query `CompanionComponent<T>`.
- `ecs-scene-architecture.md`, `unity-asset-streaming.md`: added `[BurstCompile]` and array disposal to the scene systems, and an EditMode-safe `Destroy`.
- `ecs-fixed-step-and-commands.md`: made the order of the clear system explicit, and named the physics namespace and the order-buffer setup.

### Created Blob Asset Data Tables Baked from ScriptableObjects
- Added `ecs-okf/blob-assets-data-tables.md`: `ScriptableObject` table to blob asset (`DependsOn`, `BlobBuilder`, `AddBlobAsset`), `ref` access in Burst jobs (`EA0001`), custom-hash de-duplication, and blob lifetime.
- Registered in `index.md`; linked from `baking.md`, `ecs-components.md`, `singletons.md`, `hybrid-ecs.md`, and `common-compilation-errors.md`.

### Created Fixed Tick and Command-Driven Input
- Added `ecs-okf/ecs-fixed-step-and-commands.md` (status `draft`): `FixedStepSimulationSystemGroup` behavior, a command component with accumulated presses, order buffers, and fixed-step ECB playback. The card states that the Netcode for Entities mapping is not yet confirmed.
- Registered in `index.md`; linked from `ecs-systems.md`, `unity-input-system.md`, `unity-platform-optimization.md`, and `ecs-testing.md`.

### Updated All Cards (Unity 6.7 LTS baseline)
- Moved version wording and documentation links to Unity 6.7 LTS / Entities 6.7 and `com.unity.pipeline` 1.2; replaced links that no longer resolved. Version numbers that state history are unchanged.

### Updated Querying Component Combinations (Aspects Migration)
- Changed "deprecated" to removed in 6.5; added a replacement table for `IAspect`, `Entities.ForEach`, and `Job.WithCode`.

### Updated EntityCommandBuffer Best Practices & Parallel Writing
- Corrected section 3: `ecb.CreateEntity` / `Instantiate` return a valid entity at record time, not a placeholder.
- Corrected the sort-key advice: `[ChunkIndexInQuery]` is the default; `[EntityIndexInQuery]` has a performance cost.
- Added the single-playback rule and the removal of `PlaybackPolicy`.

### Updated Entity Command Buffers & Sync Points
- Replaced the non-existent `SetSharedComponentData` with `SetSharedComponent`; corrected the deferred-entity comment.

### Updated Entity Spawning & Prefabs
- Replaced the "deferred placeholders" text with record-time entity rules; rechecked `GetAllEntities` on 6.7.0.

### Updated DOTS Component Declarations
- Added section 5: managed component APIs that no longer compile, their diagnostics, and unmanaged replacements.
- Corrected the claim that `UnityEngine` math types prevent auto-vectorization.

### Updated Hybrid ECS & Companion GameObjects
- Corrected the `UnityObjectRef<T>` conversion rules (implicit in both directions, `.Value`), and added its limits and the reason it is required.
- Added `EntityManager.GetCompanion<T>` for baked companion components.

### Updated Common Compilation & Burst Errors
- Added a table of removed and obsolete APIs, and rows for `CS0619`, `CS0103`, `CS8377`, `SGJE0025`, `EA0017`, and `EA0001`.
- Corrected `CS0208` to `CS8377`, the `SGFE001` entry, the claim that a redundant `WithAll` is an error, the namespaces of `Canvas`, `TextMeshProUGUI`, and `EntitySceneReference`, and the Burst string rules.
- Added the `Unity.NetCode` to `Unity.Netcode` rename.

### Updated Entity Queries & Filtering
- Added section 3 for deprecated write groups and `GetRefRWOptional` / `GetRefROOptional`; corrected the redundant `WithAll` note and a missing `using`.

### Updated DOTS/ECS Scene Architecture & Subscenes
- Added scene instancing with `LoadParameters.ImportEntity` (replaces `PostLoadCommandBuffer`).
- Corrected static flattening rules for `Renderable` and `WorldSpace`; added the `UNITY_EDITOR` guard for `SceneAsset`.

### Updated Asset References & Streaming
- Rewrote the scene loader: `LoadSceneAsync` cannot run inside a query `foreach`, and the component must be added, not set.
- Rewrote the Addressables bridge: `AsyncOperationHandle<T>` cannot be a component field.
- Added the `UNITY_EDITOR` guard, `WeakObjectReference<T>`, and the `PostLoadCommandBuffer` replacement.

### Updated Authoring & Baking
- Corrected the `TransformUsageFlags` table (`WorldSpace`, sizes, `NonUniformScale`, `ManualOverride`); moved `DependsOn` before the null check; noted that `AddComponentObject` does not compile.

### Updated Unity Platform & Burst Optimization
- Corrected `CompileSynchronously`, `FloatMode`, and determinism guidance; the Burst Inspector menu path; and the `IJobEntity.ScheduleParallel` batch-size claim.
- Added Burst 2.0, AOT settings, and `Loop.ExpectVectorized`.

### Updated High-Performance Systems with ISystem
- Added `FixedStepSimulationSystemGroup`, the built-in Burst note, and the removal of `Entities.ForEach` / `Job.WithCode`.

### Updated ECS Fundamentals vs OOP
- Corrected chunk capacity: at most 128 entities.

### Updated Dynamic Buffers
- Corrected an in-place update that does not compile (`CS1654`), and a lookup job that read and wrote the same buffer type.

### Updated Unity Input System in DOTS
- Replaced the fixed-step advice (reset flags per frame) with accumulation until a tick consumes the press.

### Updated Agentic Scene Assembly
- Replaced the exit-code text with a table (`12`, `17`, `18` added); added `--wait`, `unity wait ready`, `editor save_project`, and the test-framework requirement.

### Updated Agentic ECS Scene Assembly
- Confirmed that Pipeline 1.2 has no SubScene command; made `<SceneName>_Entities.unity` the default name; added wait and exit-code handling.

### Updated ECS Unit & PlayMode Smoke Testing
- Added the different failure exit codes of `unity command test run` (`6`) and `unity test` (`8`), the test-framework requirement, and `--wait`.

### Updated UI Performance & DOTS Data Streaming
- Replaced the explicit-cast guidance with `UnityObjectRef<T>.Value`; clarified that uGUI components are not baked companions.

### Updated Working with Random in ECS
- Noted that `Unity.Mathematics` is a built-in module on 6.7; added `Random.CreateFromIndex`.

### Updated Cleanup Components
- Added the `UnityObjectRef<T>` source and shutdown handling in `OnDestroy`.

### Updated Enableable Components
- Rechecked the verified-behavior notes on `com.unity.entities 6.7.0`.

### Updated Zero-Structural-Change Entity Pooling
- Rechecked the physics scale assertion on `com.unity.physics 6.7.0`.

### Updated Third-Party Asset Intake for DOTS
- Rechecked the collider and mesh notes on `com.unity.physics 6.7.0`.

### Updated Singleton Components and Jobs & Native Collections
- Version baseline and cross-links only.

## 2026-12-03

### Updated Dynamic Buffers (Group 6 — Buffer Invalidation, peer-reviewed)
- Added §6 ("Buffer Invalidation Across Structural Changes") in `ecs-okf/dynamic-buffers.md` with a `[!CAUTION]` callout (covering `ENABLE_UNITY_COLLECTIONS_CHECKS` exceptions in Editor/Development vs. silent freed-memory corruption in release builds), re-acquisition example (`em.GetBuffer<T>` after structural changes), `AsNativeArray()` reallocation caveat, `unity-entities-buffer-intro` source, Unity 6.6 / Entities 1.4+ description alignment, and normalized `./` §8 links including `ecs-testing.md`.

### Created Zero-Structural-Change Entity Pooling (Group 5 — N2, peer-reviewed)
- Added `ecs-okf/entity-pooling.md` composing pure baked `PoolConfig` singletons with a runtime `PoolInitialized` tag, `PoolConfigAuthoring`/`PoolItemAuthoring` Bakers (`IBaker.SetComponentEnabled`), direct `state.EntityManager` one-shot pre-warm ordered `[UpdateAfter(typeof(SceneSystemGroup))]` (`_uninitializedQuery.ToEntityArray` + invalid-config guard + `em.Instantiate` + `em.AddComponent<PoolInitialized>`) alongside system-group / ECB playback timing (`EndInitialization` vs. `BeginSimulation`/`EndSimulation` + never-mix warning), zero-ECB Activate/Simulate/Recycle loop, `IEnableableComponent` + `MaterialMeshInfo` vs. root `Scale = 0f` (with `com.unity.physics 6.6.0` `scale != 0` assertion and dynamic body freeze caveat) and off-plane parking, viewport-centered culling with hysteresis, and pool headroom; registered in `index.md`, reverse-linked from `enableable-components.md`, unified `PoolItemData` across `entity-pooling.md`, `ecs-testing.md`, and `entity-spawning.md`, and synced `ecs-testing.md` smoke test (`Assert.AreEqual(expectedPoolSize, ...)`) and EditMode ECB snippet.

### Updated Entity Spawning & Prefabs (Group 4 — E4, peer-reviewed)
- Added `[!WARNING]` and examples in `entity-spawning.md` §5 documenting `EntityManager.GetAllEntities()` `UniversalQuery` semantics (includes `Prefab` + `LinkedEntityGroup` children and `Disabled`, excludes system/meta unless opted in, triggers a main-thread sync point — tests/probes only; writing to a `Prefab` alters future `Instantiate()` calls), normalized §7 links to `./` with cross-link to `ecs-testing.md`, and aligned frontmatter to Unity 6.6 / Entities 1.4+.

### Created ECS Unit & PlayMode Smoke Testing (Group 4 — N1, peer-reviewed)
- Added `ecs-okf/ecs-testing.md` documenting modern `.asmdef` setup (`overrideReferences`, `nunit.framework.dll`, `UNITY_INCLUDE_TESTS`), anti-hallucination warning against non-existent `Unity.Entities.Testing` and unsupported `ECSTestsFixture`, headless EditMode isolated `World` + `TimeData` + ordered/matched manual ECB playback + `RequireForUpdate` no-op trap + EditMode `DestroyImmediate` + disabled sentinels, deterministic ~30-line PlayMode scene-boot smoke tests (`LoadSceneAsync(0)`, timeout-guarded waits, default `EntityQuery` `Prefab` exclusion + `IgnoreComponentEnabledState`, input-bridge `[TearDown]`), and open-Editor CLI test execution; registered in `index.md`.

### Updated Authoring & Baking (Group 3 — E5, peer-reviewed)
- Added Third-Party Prefab & Collider Hygiene guidance in `baking.md` §7 (unintended static `PhysicsCollider` + `PhysicsWorldIndex` baking under `com.unity.physics`, disabled-collider skip, custom-collision vs. Unity Physics collider placement, linking `third-party-asset-intake.md`), normalized all §8 relative links to `./` including `agentic-ecs-scene-assembly.md`, and aligned frontmatter to Unity 6.6 / Entities 1.4+.

### Updated Hybrid ECS & Companion GameObjects (Group 3 — E3, peer-reviewed)
- Added §6 ("Pooled One-Shot Managed VFX Bursts") with standalone `VfxPoolConfig` / `ImpactVfxEvent` declarations, `SimulationSystemGroup` Burst producer note, single-config `SystemAPI.GetSingleton` / `GetSingletonBuffer` draining, `EnsurePool` forcing `main.loop = false` and `main.stopAction = ParticleSystemStopAction.None` on clones, `StopEmittingAndClear` before teleporting, `!ps.IsAlive(true)` recycling (`isStopped` property note), EditMode-safe `Destroy` / `DestroyImmediate` teardown, Unity 6.6 ScriptReference sources, and cross-link to `third-party-asset-intake.md`.

### Created Third-Party Asset Intake for DOTS (Group 3 — N3, peer-reviewed)
- Added `ecs-okf/third-party-asset-intake.md` covering immutable vendor asset workflows (Prefab Variant with Removed Component trade-off vs. Root+Visual wrapper vs. Unpack), independent forward-axis verification and measured asset facts, ECS collider intake (remove vs. `enabled = false`, identity-scale root vs. static/child `GetPrimaryBody`, built-in vs. `PhysicsShapeAuthoring`, non-SubScene mesh `Read/Write Enabled`), BRG/`DOTS_INSTANCING_ON` shader checks, and full `ParticleSystem` hierarchy audits (outside SubScenes, `StopEmittingAndClear` before `duration`, `Clear(true)` before teleport); registered in `index.md`.

### Created Agentic ECS Scene Assembly and Updated Agentic Scene Assembly & Scene Architecture (Group 2)
- Added `ecs-okf/agentic-ecs-scene-assembly.md` with ground-up Unity 6.6 / Entities 1.4+ SubScene assembly steps using native `com.unity.pipeline 1.0+` commands (`scene create --template empty|default`, `scene add_to_build`, `editor save_all`), ECS-only `SubScene.SceneAsset`/`SubSceneUtility.EditScene` eval snippet, placement checks, and Play Mode baking verification; registered in `index.md`.
- Refactored `ecs-okf/agentic-scene-assembly.md` into the lean general Unity 6 CLI scene assembly playbook (purging stale pre-1.0 flat commands, adding open-Editor test lock rule, disk-persistence check, `script run`/`eval` traps, and prominent routing to `agentic-ecs-scene-assembly.md` for ECS scenes).
- Updated `ecs-okf/ecs-scene-architecture.md` §2 to reconcile SubScene lighting with official Entities Graphics known issues (Primary / Global Directional Light in Main Scene; local baked lights & Reflection Probes optional in SubScenes with manual Generate Lighting).

### Updated Enableable Components, Common Compilation & Burst Errors, and Unity Input System in DOTS (Group 1)
- Removed contradictory `.WithAll<StunnedTag>()` in `enableable-components.md` §4, added an `EnabledRefRW<T>` row to §3, and documented the same-frame disable-in-place re-match trap (`.WithEntityAccess()` exclusion).
- Renamed canonical input component from `PlayerInput` to `PlayerInputState` in `unity-input-system.md` with a `CS0104` caution against clashing with `UnityEngine.InputSystem.PlayerInput`.
- Added `CS0104` `PlayerInput` diagnostic row and §3C `EnabledRefRW<T>` cross-link in `common-compilation-errors.md`.

## 2026-09-20

### Updated EntityCommandBuffer Best Practices & Parallel Writing
- Reframed Section 4 ("System-Managed vs Manual ECB Lifecycle") to emphasize the record-and-forget pattern for runtime systems.
- Prohibited manual `ecb.Playback()` in runtime systems within the lifecycle comparison table and added a `[!CAUTION]` callout box.
- Updated lifecycle discipline guidelines in Section 5 to reinforce zero manual playback or disposal calls in runtime game systems.

### Transitioned to Standalone OKF v0.2 Bundle

- Decommissioned OpenKnowledge server configurations and CRDT shadow artifacts.
- Relocated knowledge bundle to root `./ecs-okf` as a clean, standalone OKF v0.2 bundle.
- Established baseline catalog of 24 canonical Unity ECS 1.4+ architecture, playbook, and troubleshooting cards.
- Refined `.agents/skills/okf-knowledge-base/` for native file-based authoring and `kiso-cli` validation.
