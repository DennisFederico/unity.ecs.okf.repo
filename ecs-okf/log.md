# Changelog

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

