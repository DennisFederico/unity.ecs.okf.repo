# Index

## Architecture Guide

* [Asset References & Streaming](./unity-asset-streaming.md) - Native ECS Content Archive streaming via EntitySceneReference, hybrid Addressables integration, asynchronous asset lifecycles, and memory release patterns in Unity 6.7 LTS / Entities 6.7.
* [Authoring & Baking](./baking.md) - Converting GameObject authoring scenes and prefabs into optimized unmanaged ECS entities using Baker<T>, TransformUsageFlags, and dependency tracking in Unity 6.7 LTS / Entities 6.7.
* [Blob Asset Data Tables Baked from ScriptableObjects](./blob-assets-data-tables.md) - Read-only balance and configuration tables authored as ScriptableObjects and baked into blob assets with BlobBuilder, DependsOn, and AddBlobAsset, then read by reference in Burst jobs in Unity 6.7 LTS / Entities 6.7.
* [Cleanup Components](./cleanup-components.md) - Managing entity destruction lifecycles and external resource disposal using ICleanupComponentData and UnityObjectRef in Unity 6.7 LTS / Entities 6.7.
* [DOTS Component Declarations](./ecs-components.md) - Canonical patterns for declaring unmanaged IComponentData structs, tags, and shared components in Unity 6.7 LTS / Entities 6.7, including memory alignment rules and replacements for removed managed components.
* [DOTS/ECS Scene Architecture & Subscenes](./ecs-scene-architecture.md) - Architectural division between Main Scenes and Subscenes, runtime scene streaming with SceneSystem, scene instancing with ImportEntity, hierarchy baking, and scene sections in Unity 6.7 LTS / Entities 6.7.
* [Dynamic Buffers](./dynamic-buffers.md) - Defining, baking, querying, updating, and safely re-acquiring resizable array components (IBufferElementData) and parallel job lookups in Unity 6.7 LTS / Entities 6.7.
* [ECS Fundamentals vs OOP](./ecs-fundamentals.md) - Core data-oriented architecture concepts (Entities, Components, Systems, Archetypes, Chunks) and unmanaged memory layout in Unity 6.7 LTS / Entities 6.7.
* [Enableable Components](./enableable-components.md) - High-frequency state toggling without structural changes using IEnableableComponent, EnabledRefRW, and query filters in Unity 6.7 LTS / Entities 6.7.
* [Entity Command Buffers & Sync Points](./ecb-structural.md) - Managing structural changes, understanding synchronization points (sync points), and delegating mutations to Entity Command Buffers (ECBs) in Unity 6.7 LTS / Entities 6.7.
* [Entity Queries & Filtering](./entity-queries.md) - Creating, caching, and filtering entity subsets using SystemAPI.Query and EntityQueryBuilder in Unity 6.7 LTS / Entities 6.7.
* [Entity Spawning & Prefabs](./entity-spawning.md) - High-performance entity spawning via baked prefabs, batch instantiation with NativeArray, code-defined EntityArchetypes, and query filtering in Unity 6.7 LTS / Entities 6.7.
* [EntityCommandBuffer Best Practices & Parallel Writing](./ecb-best-practices.md) - Parallel recording with EntityCommandBuffer.ParallelWriter, deterministic playback with sort keys, entities returned at record time, and system-managed vs manual ECB lifecycles in Unity 6.7 LTS / Entities 6.7.
* [Fixed Tick and Command-Driven Input](./ecs-fixed-step-and-commands.md) - Running simulation on a fixed tick in FixedStepSimulationSystemGroup, driven only by unmanaged command components, so that input is not lost or applied twice, in Unity 6.7 LTS / Entities 6.7. The mapping to Netcode for Entities is not yet confirmed.
* [High-Performance Systems with ISystem](./ecs-systems.md) - Architectural rules, lifecycle callbacks (OnCreate, OnUpdate, OnDestroy), scheduling, update ordering, and Burst compilation for unmanaged ISystem structs in Unity 6.7 LTS / Entities 6.7.
* [Hybrid ECS & Companion GameObjects](./hybrid-ecs.md) - Patterns for bridging pure unmanaged DOTS/ECS with managed GameObjects, Particle Systems, Audio, and UI using SystemBase, UnityObjectRef, and cleanup lifecycles in Unity 6.7 LTS / Entities 6.7.
* [Jobs & Native Collections](./jobs-native-collections.md) - Multithreaded execution using IJobEntity and IJobParallelFor, NativeContainer lifecycles, and thread-safe parallel writers in Unity 6.7 LTS / Entities 6.7.
* [Netcode Worlds & the Default HostWorld](./netcode-worlds.md) - Which worlds Netcode for Entities 7 creates by default, how the single HostWorld is server and client at once, and how to keep your own and vendor systems running in it, in Unity 6.7 LTS / Entities 6.7.
* [Querying Component Combinations (Aspects Migration)](./aspects.md) - Idiomatic patterns for accessing multi-component entities directly via SystemAPI.Query and IJobEntity in Unity 6.7 LTS / Entities 6.7, where IAspect, Entities.ForEach, and Job.WithCode have been removed.
* [Singleton Components](./singletons.md) - Defining, initializing, baking, and querying single-instance ECS components and buffers using SystemAPI in Unity 6.7 LTS / Entities 6.7.
* [UI Performance & DOTS Data Streaming](./unity-ui-performance.md) - High-performance UI streaming from ECS to UI Toolkit and uGUI, companion overhead health bars via UnityObjectRef, zero-allocation dirty checking, and canvas rebuild mitigation in Unity 6.7 LTS / Entities 6.7.
* [Unity Input System in DOTS](./unity-input-system.md) - Bridging the modern Unity Input System with pure ECS using autogenerated C# action wrappers, SystemBase polling, and InitializationSystemGroup synchronization in Unity 6.7 LTS / Entities 6.7.
* [Unity Platform & Burst Optimization](./unity-platform-optimization.md) - Native Burst optimization, SIMD auto-vectorization, FloatMode selection, AOT settings, ProfilerMarker instrumentation, and mobile/console deployment tuning in Unity 6.7 LTS / Entities 6.7.
* [Working with Random in ECS](./random-in-ecs.md) - Deterministic, Burst-compatible pseudo-random number generation using Unity.Mathematics.Random across singletons, per-entity components, and multithreaded jobs in Unity 6.7 LTS / Entities 6.7.
* [Zero-Structural-Change Entity Pooling](./entity-pooling.md) - Architecture guide for zero-structural-change ECS entity pooling in Unity 6.7 LTS / Entities 6.7, composing baked PoolConfig singletons, runtime PoolInitialized tags, one-shot pre-warming across system groups, IEnableableComponent toggling, and viewport-centered recycling.

## Playbook

* [Agentic ECS Scene Assembly](./agentic-ecs-scene-assembly.md) - Ground-up DOTS/ECS scene and SubScene assembly playbook for Unity 6.7 LTS / Entities 6.7 using native com.unity.pipeline 1.2+ commands, ECS-only script eval steps, placement checks, and Play Mode baking verification.
* [Agentic Scene Assembly](./agentic-scene-assembly.md) - Standard Unity 6.7 LTS scene creation and hierarchy assembly protocol using official Unity CLI and com.unity.pipeline 1.2+ commands, with zero disposable Editor scripts and human visual handoff.
* [ECS Unit & PlayMode Smoke Testing](./ecs-testing.md) - Playbook for headless EditMode ECS unit testing and deterministic PlayMode scene-boot smoke testing in Unity 6.7 LTS / Entities 6.7 using NUnit, isolated Worlds, manual ECB playback, and Unity CLI test execution.
* [Third-Party Asset Intake for DOTS](./third-party-asset-intake.md) - Playbook for adapting third-party Asset Store prefabs, meshes, colliders, materials, ParticleSystem VFX, animation packages, and vendor code into clean Unity 6.7 LTS / Entities 6.7 authoring prefabs without mutating vendor folders.

## Troubleshooting Guide

* [Common Compilation & Burst Errors](./common-compilation-errors.md) - Diagnostic catalog of APIs removed in Unity 6.5-6.7, canonical namespace imports, Roslyn source generator rules, Burst compiler restrictions, unmanaged struct boundaries, and compilation resolutions in Unity 6.7 LTS / Entities 6.7.
