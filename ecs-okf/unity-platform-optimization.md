---
description: Native Burst optimization, SIMD auto-vectorization, FloatMode selection, AOT settings, ProfilerMarker instrumentation, mobile/console deployment tuning, and scripting defines in scripted builds in Unity 6.7 LTS / Entities 6.7.
generated:
  at: 2026-09-08T00:15:00Z
  by: curator/antigravity
verified:
  - at: 2026-12-28T17:00:00Z
    by: curator/claude
  - at: 2026-12-27T18:00:00Z
    by: curator/claude
  - at: 2026-12-23T12:00:00Z
    by: curator/claude
sources:
  - id: unity-burst-simd
    resource: https://docs.unity3d.com/6000.7/Documentation/Manual/burst/optimization-loop-vectorization.html
    title: Unity 6.7 Manual - Burst Loop Vectorization
  - id: unity-burst-float-mode
    resource: https://docs.unity3d.com/6000.7/Documentation/Manual/burst/float-precision-determinism.html
    title: Unity 6.7 Manual - Burst Floating-Point Precision & Determinism
  - id: unity-entities-profiling
    resource: https://docs.unity3d.com/Packages/com.unity.entities@6.7/manual/performance-debugging.html
    title: Unity Entities 6.7 - Profiling Overview
  - id: unity-burst-synchronous
    resource: https://docs.unity3d.com/6000.7/Documentation/Manual/burst/compilation-synchronous.html
    title: Unity 6.7 Manual - Burst Compilation in Play Mode
  - id: unity-burst-types
    resource: https://docs.unity3d.com/6000.7/Documentation/Manual/burst/csharp-type-support.html
    title: Unity 6.7 Manual - Burst C# Type Support
  - id: unity-burst-inspector
    resource: https://docs.unity3d.com/6000.7/Documentation/Manual/burst/editor-burst-inspector.html
    title: Unity 6.7 Manual - Burst Inspector Window
  - id: unity-burst-aot
    resource: https://docs.unity3d.com/6000.7/Documentation/Manual/burst/building-aot-settings.html
    title: Unity 6.7 Manual - Burst AOT Settings
  - id: unity-extra-scripting-defines
    resource: https://docs.unity3d.com/6000.7/Documentation/ScriptReference/BuildPlayerOptions-extraScriptingDefines.html
    title: Unity 6.7 Scripting API - BuildPlayerOptions.extraScriptingDefines
  - id: unity-build-window-options
    resource: https://docs.unity3d.com/6000.7/Documentation/ScriptReference/BuildPlayerWindow.RegisterGetBuildPlayerOptionsHandler.html
    title: Unity 6.7 Scripting API - BuildPlayerWindow.RegisterGetBuildPlayerOptionsHandler
  - id: unity-pipeline-build
    resource: https://docs.unity3d.com/Packages/com.unity.pipeline@1.2/manual/commands/build-and-compilation.html
    title: Unity Pipeline 1.2 - Building
status: stable
tags:
  - dots
  - burst
  - simd
  - optimization
  - profiling
  - floatmode
  - mobile
  - performance
title: Unity Platform & Burst Optimization
type: Architecture Guide
---
# Unity Platform & Burst Optimization

Achieving maximum frame rates across hardware targets—from mobile chipsets (ARM NEON) to high-end desktop and console CPUs (x86 AVX2)—requires leveraging Burst native compilation, hardware SIMD vectorization, and zero-allocation performance profiling.[^unity-burst-simd]

---

## 1. Burst Compiler Optimization Directives

> [!NOTE]
> **Burst 2.0 on Unity 6.7:** Burst is part of the Unity Editor. The `com.unity.burst` 2.0.0 package only forwards to the built-in version, and the Burst documentation is in the Unity Manual. Code that uses `Unity.Burst` does not change.

By default, Burst uses `FloatMode.Strict`: it does not reorder calculations, and it respects NaN and denormal values. For math-heavy jobs that do not need exact ordering, select `FloatMode.Fast`:[^unity-burst-float-mode]

```csharp
using Unity.Burst;
using Unity.Entities;
using Unity.Mathematics;
using Unity.Transforms;

public struct Velocity : IComponentData
{
    public float3 Value;
}

// Put the options on the job that contains the hot loop
[BurstCompile(FloatPrecision.Standard, FloatMode.Fast)]
public partial struct IntegrateVelocityJob : IJobEntity
{
    public float DeltaTime;

    void Execute(ref LocalTransform transform, in Velocity velocity)
    {
        transform.Position += velocity.Value * DeltaTime;
    }
}
```

### Directive Configuration:

| Option | Effect | Use |
| :--- | :--- | :--- |
| `FloatMode.Default` / `Strict` | No reordering; NaN and denormals are respected. | Default. |
| `FloatMode.Fast` | Allows reordering, combined multiply-add, and less precise SIMD instructions. | Visual and gameplay math where the exact order and NaN handling do not matter. |
| `FloatMode.Deterministic` | Gives consistent results on all supported platforms; 64-bit only; some optimizations are off. | Lockstep or rollback simulation across different hardware. |
| `FloatPrecision.Standard` | Default; the same as `Medium` (3.5 ulp). `High` is 1.0 ulp. | Leave at the default in most code. |

> [!WARNING]
> **Determinism:** `FloatMode.Strict` does not guarantee identical results on different platforms. Use `FloatMode.Deterministic` for that. It applies only to Burst-compiled code, does not guarantee identical NaN bit patterns, and hardware-specific intrinsics can still break it.[^unity-burst-float-mode]

### `CompileSynchronously` Is an Editor Setting
Burst compiles Player builds ahead of time (AOT), so `CompileSynchronously` changes nothing in a build. In Play mode, the default is asynchronous: code runs as managed code until its Burst version is ready. `CompileSynchronously = true` makes the frame wait for the compiler, which can cause hitches. Unity recommends it only for a long job that runs once, for profiling (discard the first call), and for debugging the difference between managed and Burst code.[^unity-burst-synchronous]

### Do Not Compare Spans with `==` in Burst Code
Burst supports `Span<T>` and `ReadOnlySpan<T>`.[^unity-burst-types] In C#, `==` between two spans is `true` if both have the same length and point to the same memory; it does not compare the content. But on Burst 2.0.0, `==` between two spans always gave `true`, and `!=` always gave `false`, also for different memory and different lengths. The same code without Burst gave the correct result, and there was no error or warning (*Verified on Unity 6000.7.1f1, in jobs in the Editor and in a Windows player build*).

| You want to know | Use in Burst code |
| :--- | :--- |
| Do both spans have the same content? | `a.SequenceEqual(b)` (`using System;`). `T` must implement `IEquatable<T>`; for other structs, compare in a loop |
| Do both spans point to the same memory? | Compare `Length`. If it is not 0, also compare the pointers from `fixed` (needs `unsafe`) |
| Did my own code choose a second buffer? | A `bool` that you set at that place |

*The first two were verified on the same version.* [ECS Unit & PlayMode Smoke Testing](./ecs-testing.md) shows how to make sure that your tests run Burst code.

---

## 2. SIMD Auto-Vectorization & Data Layout

SIMD (Single Instruction, Multiple Data) allows a CPU to execute an operation on multiple data elements in a single hardware cycle:[^unity-burst-simd]
* **x86 Architectures**: SSE4.2 (128-bit), AVX/AVX2 (256-bit, 8 floats per cycle).
* **ARM Architectures**: ARM NEON (128-bit, 4 floats per cycle on Android, iOS, and Apple Silicon).

### Leveraging SIMD in DOTS:
1. **Contiguous Chunk Storage**: Because ECS stores identical components sequentially inside 16KB memory chunks, Burst can stream contiguous vectors directly into SIMD registers with zero pointer dereferencing.
2. **Native Math Types**: Use `float4`, `float3`, `int4`, and `quaternion` from `Unity.Mathematics`. These unmanaged value types map directly to hardware vector registers:
   ```csharp
   // Hardware SIMD vector instruction (e.g., vmovups / fmla)
   float4 posA = new float4(1f, 2f, 3f, 4f);
   float4 posB = new float4(5f, 6f, 7f, 8f);
   float4 result = math.mad(posA, 2f, posB); // Single-cycle FMA instruction
   ```

---

## 3. Assembly Verification via Burst Inspector

To verify that systems and jobs are achieving native vectorization:
1. In the Unity Editor menu, select **Jobs > Burst > Open Inspector**.[^unity-burst-inspector]
2. Select your `ISystem` method or `IJobEntity` job in the **Compile Targets** list.
3. Inspect the native disassembly pane:
   * **Vectorized Instructions**: Look for packed vector instructions such as `vmovups`, `vfmadd213ps` (x86) or `fmla.4s`, `ld1.4s` (ARM64).
   * **Scalar Instructions**: Individual float instructions (`movss`, `addss`) in the hot loop indicate that it was not vectorized.
   * **Branch Diagnostics**: Check for loop-carried dependencies or complex branching that forces scalar execution.
4. To keep a critical loop vectorized, call `Unity.Burst.CompilerServices.Loop.ExpectVectorized()` inside it. Burst then reports a compile error if the loop is not vectorized (the intrinsic is experimental).[^unity-burst-simd]

---

## 4. Zero-Allocation Profiling (`ProfilerMarker`)

To measure system execution times without introducing garbage collection overhead or managed reflection, instrument systems using unmanaged `ProfilerMarker` structs:[^unity-entities-profiling]

```csharp
using Unity.Entities;
using Unity.Burst;
using Unity.Profiling;

[BurstCompile]
public partial struct CombatResolutionSystem : ISystem
{
    // Static readonly marker compiles cleanly without allocations
    private static readonly ProfilerMarker s_CombatMarker = 
        new ProfilerMarker("CombatSystem.ResolveHits");

    [BurstCompile]
    public void OnUpdate(ref SystemState state)
    {
        // Scoped measurement block
        using (s_CombatMarker.Auto())
        {
            // Hot simulation logic...
        }
    }
}
```

### Profiling Rules:
* **Never Use Deep Profiling for Timing**: Deep Profiling injects managed instrumentation into every C# method call, distorting execution times and hiding native Burst performance gains.
* **Profile in Development Builds**: Always measure frame times on the target hardware using a **Development Build** connected to the Unity Profiler.
* **Identify Sync Bubbles**: In the Profiler CPU timeline, search for `WaitForJob` markers on the main thread; these highlight structural change sync points that are stalling worker threads.

---

## 5. Platform Deployment Tuning

### Mobile (Android & iOS)
* **Thermal Throttling**: Cap frame rates on startup (`Application.targetFrameRate = 60;` or `30` on low-end devices) to prevent mobile chipsets from overheating and dropping into sustained thermal throttling.
* **Worker Batch Tuning**: For `IJobParallelFor.Schedule(length, innerloopBatchCount, dependency)`, a larger batch count reduces scheduling overhead when each item is cheap. `IJobEntity.ScheduleParallel` has no batch parameter; it distributes work by chunk.
* **Texture Compression**: Use **ASTC** (Adaptive Scalable Texture Compression) across all modern mobile builds to reduce memory bandwidth pressure.

### Desktop & Console
* **Target Architecture**: Burst AOT Settings (**Edit > Project Settings > Burst AOT Settings**) select SSE2 and SSE4 for 64-bit builds by default. Add AVX2 when your minimum PC hardware supports it, to use 256-bit registers.[^unity-burst-aot]
* **Optimize For**: The default is `Balanced`. Select `Performance` for release builds if the longer compile time is acceptable.[^unity-burst-aot]
* **Multi-Threaded Rendering**: Ensure the Scriptable Render Pipeline (URP) has **SRP Batcher** enabled to batch entity draw calls across the GPU.

### Scripted Builds Miss Package Defines
Packages can add scripting defines to a build. Entities collects them (for example `NETCODE_DEBUG` for a development build, `UNITY_CLIENT` or `UNITY_SERVER`, and the additional defines from the Netcode project settings) in a handler of the **Build window**.[^unity-build-window-options] A build that does not go through this window does not get them, and reports no error (*Verified on `com.unity.entities 6.7.0`, `com.unity.netcode 7.2.0`, and `com.unity.pipeline 1.2.0`*). This applies to `unity command build run` and to your own call of `BuildPipeline.BuildPlayer`.

Name the defines yourself:

* **Own build script**: set `BuildPlayerOptions.extraScriptingDefines`.[^unity-extra-scripting-defines] They apply only to the player.
* **Unity CLI**: add the defines to a Build Profile (`unity command build set_profile` with `--scripting-defines`), and build with `unity command build run --profile-name <Name> --output-path <Path> --confirm true`.[^unity-pipeline-build] This activates the profile, so its defines also apply to the Editor and cause a script recompile.

If code depends on such a define, log at startup whether it is active, and check the log of the finished build.

---

## 6. Best Practices & Guidelines

* **Compiler Configuration**:
  * *Prefer*: `FloatMode.Fast` on math-heavy jobs where the profiler shows a benefit.
  * *Prefer*: `FloatMode.Deterministic` for simulation that must match across platforms.
  * *Avoid*: `CompileSynchronously = true` as a general setting (no effect in builds, hitches in Play mode).
* **Data Design**:
  * *Prefer*: `Unity.Mathematics` types (`float4`, `float3`, `quaternion`) to enable automatic SIMD vectorization.
  * *Avoid*: Storing data in scattered pointer arrays or non-contiguous structures.
* **Profiling Discipline**:
  * *Prefer*: `ProfilerMarker` inside unmanaged systems for accurate CPU timing.
  * *Prefer*: Standalone Development Player profiling over Editor profiling.
  * *Avoid*: Deep Profiling when taking real-world performance benchmarks.

---

## 7. Cross-References

- Core Architecture: [ECS Fundamentals vs OOP](ecs-fundamentals.md)
- Systems Architecture: [High-Performance Systems with ISystem](ecs-systems.md)
- Fixed Tick Simulation: [Fixed Tick and Command-Driven Input](./ecs-fixed-step-and-commands.md)
- Parallel Jobs: [Jobs & Native Collections](jobs-native-collections.md)
- Math & Determinism: [Working with Random in ECS](random-in-ecs.md)
- Compilation Diagnostics: [Common Compilation & Burst Errors](common-compilation-errors.md)

[^unity-burst-simd]: Unity 6.7 Manual - Burst Loop Vectorization
[^unity-burst-float-mode]: Unity 6.7 Manual - Burst Floating-Point Precision & Determinism
[^unity-entities-profiling]: Unity Entities 6.7 - Profiling Overview
[^unity-burst-synchronous]: Unity 6.7 Manual - Burst Compilation in Play Mode
[^unity-burst-types]: Unity 6.7 Manual - Burst C# Type Support
[^unity-burst-inspector]: Unity 6.7 Manual - Burst Inspector Window
[^unity-burst-aot]: Unity 6.7 Manual - Burst AOT Settings
[^unity-extra-scripting-defines]: Unity 6.7 Scripting API - BuildPlayerOptions.extraScriptingDefines
[^unity-build-window-options]: Unity 6.7 Scripting API - BuildPlayerWindow.RegisterGetBuildPlayerOptionsHandler
[^unity-pipeline-build]: Unity Pipeline 1.2 - Building
