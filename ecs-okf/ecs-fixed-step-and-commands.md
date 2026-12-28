---
description: Running simulation on a fixed tick in FixedStepSimulationSystemGroup, driven only by unmanaged command components, so that input is not lost or applied twice, with smooth rendering between ticks and the mapping to Netcode for Entities 7, in Unity 6.7 LTS / Entities 6.7.
generated:
  at: 2026-12-23T12:00:00Z
  by: curator/claude
verified:
  - at: 2026-12-27T18:00:00Z
    by: curator/claude
sources:
  - id: unity-entities-time
    resource: https://docs.unity3d.com/Packages/com.unity.entities@6.7/manual/systems-time.html
    title: Unity Entities 6.7 - Time Considerations
  - id: unity-entities-fixed-step-api
    resource: https://docs.unity3d.com/Packages/com.unity.entities@6.7/api/Unity.Entities.FixedStepSimulationSystemGroup.html
    title: Unity Entities 6.7 API - FixedStepSimulationSystemGroup
  - id: unity-entities-catch-up-api
    resource: https://docs.unity3d.com/Packages/com.unity.entities@6.7/api/Unity.Entities.RateUtils.FixedRateCatchUpManager.html
    title: Unity Entities 6.7 API - RateUtils.FixedRateCatchUpManager
  - id: unity-entities-update-order
    resource: https://docs.unity3d.com/Packages/com.unity.entities@6.7/manual/systems-update-order.html
    title: Unity Entities 6.7 - System Groups & Update Order
  - id: unity-entities-ecb-playback
    resource: https://docs.unity3d.com/Packages/com.unity.entities@6.7/manual/systems-entity-command-buffer-automatic-playback.html
    title: Unity Entities 6.7 - Automatic ECB Playback
  - id: unity-physics-pipeline
    resource: https://docs.unity3d.com/Packages/com.unity.physics@6.7/manual/physics-pipeline.html
    title: Unity Physics 6.7 - The Physics Simulation Pipeline
  - id: unity-entities-transform-flags
    resource: https://docs.unity3d.com/Packages/com.unity.entities@6.7/manual/transforms-usage-flags.html
    title: Unity Entities 6.7 - Transform Usage Flags
  - id: unity-netcode-commands
    resource: https://docs.unity3d.com/Packages/com.unity.netcode@7.2/manual/command-stream.html
    title: Netcode for Entities 7.2 - Command Stream
  - id: unity-netcode-prediction
    resource: https://docs.unity3d.com/Packages/com.unity.netcode@7.2/manual/intro-to-prediction.html
    title: Netcode for Entities 7.2 - Introduction to Prediction
  - id: unity-netcode-physics
    resource: https://docs.unity3d.com/Packages/com.unity.netcode@7.2/manual/physics.html
    title: Netcode for Entities 7.2 - Physics
status: stable
tags:
  - dots
  - ecs
  - fixed-step
  - input
  - commands
  - determinism
  - netcode
title: Fixed Tick and Command-Driven Input
type: Architecture Guide
---
# Fixed Tick and Command-Driven Input

Two rules keep a simulation repeatable and independent of the frame rate:

1. **Fixed tick**: Gameplay state changes only in `FixedStepSimulationSystemGroup`, with a constant timestep.
2. **Commands**: Gameplay systems read what a player wants to do only from unmanaged command components. They never read input devices, UI, or the time of the rendered frame.

The aim is one simulation structure for a solo game that can later receive its commands from another source, such as a replay, an AI player, or a network.

> [!IMPORTANT]
> Sections 1 to 5 describe a game **without** Netcode for Entities. In a networked game the rules stay the same, but the group and the command types change; see section 7.

---

## 1. How the Fixed-Step Group Runs

`FixedStepSimulationSystemGroup` updates at a fixed interval, and can update more than once per frame.[^unity-entities-time] It is a child of `SimulationSystemGroup` and runs near its start.

| Property | Behavior on Entities 6.7 |
| :--- | :--- |
| Default timestep | 1/60 s; set it with the `Timestep` property[^unity-entities-fixed-step-api] |
| Updates per rendered frame | Zero, one, or several[^unity-entities-catch-up-api] |
| `SystemAPI.Time.DeltaTime` inside the group | The fixed timestep, not the frame time |
| `SystemAPI.Time.ElapsedTime` inside the group | The simulated time of the current tick |
| Catch-up limit | `World.MaximumDeltaTime` (1/3 s by default) limits how much time the group simulates in one frame |
| Allowed timestep | 0.0001 s to 10 s; other values are clamped |

*Default values and limits verified on `com.unity.entities 6.7.0`.*

At 144 FPS most frames have no tick. At 30 FPS a 60 Hz tick runs twice per frame. Both cases break input that is written once per frame and read as "pressed in this frame":

| Ticks in the frame | `WasPressedThisFrame` value copied to a component every frame |
| :--- | :--- |
| 0 | **Lost**: the next frame overwrites the value before a tick reads it. |
| 1 | Correct. |
| 2 or more | **Applied twice**: every tick reads the same `true`. |

> [!CAUTION]
> Keep the work in this group small. If one tick takes longer to calculate than the timestep, each frame must run more ticks, and the simulation falls further behind.[^unity-entities-catch-up-api]

### Change the Tick Rate
```csharp
using Unity.Entities;

[UpdateInGroup(typeof(InitializationSystemGroup))]
public partial class FixedTickRateSystem : SystemBase
{
    protected override void OnCreate()
    {
        var group = World.GetExistingSystemManaged<FixedStepSimulationSystemGroup>();
        if (group != null)
        {
            group.Timestep = 1f / 30f;
        }
        Enabled = false;
    }

    protected override void OnUpdate() { }
}
```

Unity Physics also runs in `FixedStepSimulationSystemGroup`, so this changes the physics rate too.[^unity-physics-pipeline]

---

## 2. The Command Component

Separate the two kinds of input:

* **Continuous values** (stick direction, held buttons): the latest value is correct. Overwrite them every frame.
* **Presses** (jump, interact): must be applied exactly once. Accumulate them until a tick consumes them.

```csharp
using Unity.Entities;
using Unity.Mathematics;

// Unmanaged, and contains intent only: no positions, results, or entity state
public struct PlayerCommand : IComponentData
{
    // Continuous: overwritten every rendered frame
    public float2 Move;
    public bool FireHeld;

    // Press: set by the input bridge, cleared at the end of a fixed tick
    public bool JumpPressed;
}
```

---

## 3. Collect Input Once per Rendered Frame

The bridge runs in `InitializationSystemGroup`, before the fixed ticks of the same frame.[^unity-entities-update-order] `InputSystem_Actions` is the generated wrapper from [Unity Input System in DOTS](./unity-input-system.md).

```csharp
using Unity.Entities;
using UnityEngine;

[UpdateInGroup(typeof(InitializationSystemGroup))]
public partial class PlayerCommandBridgeSystem : SystemBase
{
    private InputSystem_Actions _actions;

    protected override void OnCreate()
    {
        _actions = new InputSystem_Actions();
        _actions.Enable();
        RequireForUpdate<PlayerCommand>();
    }

    protected override void OnUpdate()
    {
        Vector2 move = _actions.Player.Move.ReadValue<Vector2>();
        bool fireHeld = _actions.Player.Attack.IsPressed();
        bool jumpPressed = _actions.Player.Jump.WasPressedThisFrame();

        foreach (var command in SystemAPI.Query<RefRW<PlayerCommand>>())
        {
            command.ValueRW.Move = move;
            command.ValueRW.FireHeld = fireHeld;

            // OR, not assign: keep a press that no tick has consumed yet
            command.ValueRW.JumpPressed |= jumpPressed;
        }
    }

    protected override void OnDestroy()
    {
        _actions.Disable();
        _actions.Dispose();
    }
}
```

If two presses between ticks must count as two, use an `int` counter in place of the `bool`.

---

## 4. Consume Commands in the Fixed Tick

```csharp
using Unity.Burst;
using Unity.Entities;
using Unity.Mathematics;
using Unity.Transforms;

public struct PlayerMotion : IComponentData
{
    public float MoveSpeed;
    public float JumpSpeed;
    public float Gravity;
    public float VerticalVelocity;
}

[BurstCompile]
[UpdateInGroup(typeof(FixedStepSimulationSystemGroup))]
public partial struct PlayerMotionSystem : ISystem
{
    [BurstCompile]
    public void OnUpdate(ref SystemState state)
    {
        // The fixed timestep, because the system is in the fixed-step group
        float dt = SystemAPI.Time.DeltaTime;

        foreach (var (transform, motion, command) in
            SystemAPI.Query<RefRW<LocalTransform>, RefRW<PlayerMotion>, RefRO<PlayerCommand>>())
        {
            float3 position = transform.ValueRO.Position;
            bool grounded = position.y <= 0f;

            if (grounded && command.ValueRO.JumpPressed)
            {
                motion.ValueRW.VerticalVelocity = motion.ValueRO.JumpSpeed;
            }
            else if (!grounded)
            {
                motion.ValueRW.VerticalVelocity -= motion.ValueRO.Gravity * dt;
            }

            float2 move = command.ValueRO.Move * motion.ValueRO.MoveSpeed;
            position += new float3(move.x, motion.ValueRO.VerticalVelocity, move.y) * dt;

            if (position.y <= 0f)
            {
                position.y = 0f;
                motion.ValueRW.VerticalVelocity = 0f;
            }

            transform.ValueRW.Position = position;
        }
    }
}

// Runs last in every tick: the next tick of the same frame does not see the press again
[BurstCompile]
[UpdateInGroup(typeof(FixedStepSimulationSystemGroup), OrderLast = true)]
[UpdateBefore(typeof(EndFixedStepSimulationEntityCommandBufferSystem))]
public partial struct ClearCommandPressesSystem : ISystem
{
    [BurstCompile]
    public void OnCreate(ref SystemState state)
    {
        state.RequireForUpdate<PlayerCommand>();
    }

    [BurstCompile]
    public void OnUpdate(ref SystemState state)
    {
        foreach (var command in SystemAPI.Query<RefRW<PlayerCommand>>())
        {
            command.ValueRW.JumpPressed = false;
        }
    }
}
```

* **One clear system, at the end of the tick**: Several systems can read the same press, and none of them must know which one is the last.
* **No tick, no clear**: When the group does not run, the press stays in the component until the next tick.
* **Systems that set physics velocities**: Add `[UpdateBefore(typeof(PhysicsSystemGroup))]` (`using Unity.Physics.Systems;`), so that the physics step of the same tick uses the new values.

---

## 5. Discrete Orders as a Command Buffer Element

For orders with data (build here, buy this item), use a dynamic buffer. UI, AI, and input code add elements at any time; one fixed-step system processes all of them and clears the buffer. In this example, one builder entity (for example, the player) has both buffers: `BuildOrder`, and `BuildingPrefab` with the baked prefabs:

```csharp
using Unity.Burst;
using Unity.Entities;
using Unity.Mathematics;
using Unity.Transforms;

public struct BuildOrder : IBufferElementData
{
    public int BuildingType;
    public float3 Position;
}

public struct BuildingPrefab : IBufferElementData
{
    public Entity Value;
}

[BurstCompile]
[UpdateInGroup(typeof(FixedStepSimulationSystemGroup))]
public partial struct ProcessBuildOrdersSystem : ISystem
{
    [BurstCompile]
    public void OnCreate(ref SystemState state)
    {
        state.RequireForUpdate<EndFixedStepSimulationEntityCommandBufferSystem.Singleton>();
    }

    [BurstCompile]
    public void OnUpdate(ref SystemState state)
    {
        // Plays back at the end of this tick, not at the end of the frame
        var ecb = SystemAPI.GetSingleton<EndFixedStepSimulationEntityCommandBufferSystem.Singleton>()
            .CreateCommandBuffer(state.WorldUnmanaged);

        foreach (var (orders, prefabs) in
            SystemAPI.Query<DynamicBuffer<BuildOrder>, DynamicBuffer<BuildingPrefab>>())
        {
            foreach (BuildOrder order in orders)
            {
                // Orders can come from any source: validate them in the simulation
                if (order.BuildingType < 0 || order.BuildingType >= prefabs.Length) continue;

                Entity building = ecb.Instantiate(prefabs[order.BuildingType].Value);
                ecb.SetComponent(building, LocalTransform.FromPosition(order.Position));
            }
            orders.Clear();
        }
    }
}
```

> [!TIP]
> In the fixed-step group, use `BeginFixedStepSimulationEntityCommandBufferSystem` or `EndFixedStepSimulationEntityCommandBufferSystem`.[^unity-entities-ecb-playback] An ECB from `EndSimulationEntityCommandBufferSystem` plays back once per frame, so a second tick in the same frame does not see the changes of the first tick.

---

## 6. Smooth Rendering

Entities move only when a tick runs. If the frame rate is higher than the tick rate, the movement can look uneven. Do not move gameplay systems to the variable-rate group to correct this. Remember the previous and the current tick position, and show a position between them. The simulation must never read the shown position.

You can show it on a separate visual entity, or on the same entity with `PostTransformMatrix`, which changes only `LocalToWorld` and leaves `LocalTransform` to the simulation:

```csharp
using Unity.Burst;
using Unity.Entities;
using Unity.Mathematics;
using Unity.Transforms;

public struct TickPose : IComponentData
{
    public float3 Previous;
    public float3 Current;
}

public struct TickClock : IComponentData
{
    public double Time;
    public float Step;
}

// Last in every tick: store the positions and the time of this tick
[BurstCompile]
[UpdateInGroup(typeof(FixedStepSimulationSystemGroup), OrderLast = true)]
[UpdateBefore(typeof(EndFixedStepSimulationEntityCommandBufferSystem))]
public partial struct StoreTickPoseSystem : ISystem
{
    [BurstCompile]
    public void OnCreate(ref SystemState state)
    {
        state.EntityManager.CreateSingleton<TickClock>();
    }

    [BurstCompile]
    public void OnUpdate(ref SystemState state)
    {
        ref var clock = ref SystemAPI.GetSingletonRW<TickClock>().ValueRW;
        clock.Time = SystemAPI.Time.ElapsedTime;
        clock.Step = SystemAPI.Time.DeltaTime;

        foreach (var (pose, transform) in SystemAPI.Query<RefRW<TickPose>, RefRO<LocalTransform>>())
        {
            pose.ValueRW.Previous = pose.ValueRO.Current;
            pose.ValueRW.Current = transform.ValueRO.Position;
        }
    }
}

// Every rendered frame: move only the picture
[BurstCompile]
[UpdateInGroup(typeof(SimulationSystemGroup))]
[UpdateAfter(typeof(FixedStepSimulationSystemGroup))]
[UpdateBefore(typeof(TransformSystemGroup))]
public partial struct SmoothTickPoseSystem : ISystem
{
    [BurstCompile]
    public void OnCreate(ref SystemState state)
    {
        state.RequireForUpdate<TickClock>();
    }

    [BurstCompile]
    public void OnUpdate(ref SystemState state)
    {
        var clock = SystemAPI.GetSingleton<TickClock>();
        if (clock.Step <= 0f) return; // No tick has run yet
        float alpha = math.saturate((float)(SystemAPI.Time.ElapsedTime - clock.Time) / clock.Step);

        foreach (var (matrix, transform, pose) in
            SystemAPI.Query<RefRW<PostTransformMatrix>, RefRO<LocalTransform>, RefRO<TickPose>>())
        {
            float3 shown = math.lerp(pose.ValueRO.Previous, pose.ValueRO.Current, alpha);
            matrix.ValueRW.Value = float4x4.Translate(transform.ValueRO.InverseTransformPoint(shown));
        }
    }
}
```

This example is for entities without a parent and with a scale of 1, and it does not smooth the rotation. When a baker requests `PostTransformMatrix` as shown below, baking moves the whole scale into it, also a uniform one, and this example would overwrite that scale. Set `Previous` and `Current` to the start position when you spawn or teleport an entity; otherwise it slides there from the old position.

**Three traps:**

* **Baking removes `PostTransformMatrix`.** If a baker adds the component to an entity with uniform scale, baking removes it again, without an error (*Verified on `com.unity.entities 6.7.0`*). Request it with a flag, and baking adds and keeps it:[^unity-entities-transform-flags]
  ```csharp
  var entity = GetEntity(TransformUsageFlags.Dynamic | TransformUsageFlags.NonUniformScale);
  ```
* **Animation packages can write the same component.** Then add `[UpdateAfter(...)]` with the group of the package; see [Choosing an ECS Animation Package](./ecs-animation-packages.md).
* **With Netcode, use the network clock.** The tick and the frame clock drift apart. In a `HostWorld`, use `NetworkTime.InterpolationTickFraction` (`using Unity.Netcode.NetcodeTime;`) as `alpha`, not `ElapsedTime`.

---

## 7. The Same Rules with Netcode for Entities

| Without Netcode | With Netcode for Entities 7 |
| :--- | :--- |
| Rules in `FixedStepSimulationSystemGroup` | Rules in `PredictedSimulationSystemGroup`[^unity-netcode-prediction] |
| `Timestep` | `ClientServerTickRate.SimulationTickRate` (default 60) |
| `PlayerCommand : IComponentData` | A struct that implements `IInputComponentData`[^unity-netcode-commands] |
| `bool JumpPressed`, accumulated and cleared | `InputEvent`: call `Set()` when you collect, read `IsSet` in the tick; no clear system[^unity-netcode-commands] |
| Bridge in `InitializationSystemGroup` | Bridge in `GhostInputSystemGroup`, for entities with `GhostOwnerIsLocal`[^unity-netcode-commands] |
| Each tick runs once | A client can run the same tick **several times** (prediction) |

```csharp
using Unity.Burst;
using Unity.Entities;
using Unity.Mathematics;
using Unity.Netcode;
using Unity.Transforms;
using UnityEngine;

// On the player ghost. In its GhostAuthoringComponent, turn on "Has Owner", keep
// "Support Auto Command Target" on, and set the default ghost mode to Owner Predicted.
// The default mode, Interpolated, does not accept input.
public struct PlayerNetInput : IInputComponentData
{
    public float2 Move;
    public InputEvent Jump;
}

public struct PlayerMoveSpeed : IComponentData
{
    public float Value;
}

// Every rendered frame, on the computer of the player
[UpdateInGroup(typeof(GhostInputSystemGroup))]
public partial class GatherPlayerInputSystem : SystemBase
{
    private InputSystem_Actions _actions;

    protected override void OnCreate()
    {
        _actions = new InputSystem_Actions();
        _actions.Enable();
        RequireForUpdate<PlayerNetInput>();
    }

    protected override void OnUpdate()
    {
        Vector2 move = _actions.Player.Move.ReadValue<Vector2>();
        bool jumpPressed = _actions.Player.Jump.WasPressedThisFrame();

        foreach (var input in SystemAPI.Query<RefRW<PlayerNetInput>>().WithAll<GhostOwnerIsLocal>())
        {
            input.ValueRW = default; // Netcode keeps an event until a tick has used it
            input.ValueRW.Move = move;
            if (jumpPressed) input.ValueRW.Jump.Set();
        }
    }

    protected override void OnDestroy()
    {
        _actions.Disable();
        _actions.Dispose();
    }
}

// Every network tick, on the server and on the predicting client
[BurstCompile]
[UpdateInGroup(typeof(PredictedSimulationSystemGroup))]
public partial struct PredictedPlayerMoveSystem : ISystem
{
    [BurstCompile]
    public void OnUpdate(ref SystemState state)
    {
        float dt = SystemAPI.Time.DeltaTime; // The length of the network tick

        foreach (var (transform, speed, input) in
            SystemAPI.Query<RefRW<LocalTransform>, RefRO<PlayerMoveSpeed>, RefRO<PlayerNetInput>>()
                .WithAll<Simulate>()) // Only entities that this prediction step may change
        {
            float2 step = input.ValueRO.Move * speed.ValueRO.Value * dt;
            transform.ValueRW.Position += new float3(step.x, 0f, step.y);

            if (input.ValueRO.Jump.IsSet)
            {
                // Start the jump
            }
        }
    }
}
```

* **Set the owner.** The server must write the `NetworkId` of the player into the `GhostOwner` of the spawned ghost; otherwise no input arrives.[^unity-netcode-commands]
* **Filter with `Simulate`.** On a client, the prediction group runs older ticks again after each correction from the server. Without the filter, entities that need no correction move twice.
* **Orders** (build, buy) can use the same input component: an `InputEvent` together with the order data. The server checks every order, because a client can send anything.
* **Tick length**: By default a slow frame merges ticks into a longer one. [Netcode Worlds & the Default HostWorld](./netcode-worlds.md) shows how to keep them equally long.

### FixedStepSimulationSystemGroup is not the network tick
With Netcode installed, `FixedStepSimulationSystemGroup` still runs, but on its **own clock** (1/60 s by default). It is not synchronized with the network tick, and a client does not run it again during prediction. Setting `Timestep` to the length of the network tick does not connect the two clocks (*Verified on `com.unity.netcode 7.2.0`*). For rules that depend on commands:

1. **Move them to `PredictedSimulationSystemGroup`.** This is the normal way. `PredictedFixedStepSimulationSystemGroup` inside it is for rules that need a fixed, possibly higher rate. Netcode runs Unity Physics there when a ghost prefab needs predicted physics.[^unity-netcode-physics]
2. **Run the fixed-step group from the network tick**, if the rules run only on the server, and a vendor package is tied to the fixed-step group. Replace the `RateManager` of the group with your own one, and update the group once per network tick, with the time of that tick, from the last system in the prediction group. Run it **inside** each tick. If it runs once after all ticks of a frame, every rule sees only the input of the last tick, and slow frames cause visible corrections on the clients.

---

## 8. Best Practices & Guidelines

* **Commands**:
  * *Prefer*: Components with intent only (direction, press, order), and validation in the simulation.
  * *Avoid*: Commands that contain results (new position, damage amount).
* **Input Timing**:
  * *Prefer*: Overwrite continuous values, accumulate presses, and clear presses at the end of a tick.
  * *Avoid*: `WasPressedThisFrame()`, `UnityEngine.Input`, or UI state in a fixed-step system.
* **Simulation**:
  * *Prefer*: `SystemAPI.Time.DeltaTime` inside the group, and [seeded random generators](./random-in-ecs.md) stored in components.
  * *Avoid*: `UnityEngine.Time.deltaTime` or `UnityEngine.Random` in gameplay code.
* **Netcode**:
  * *Prefer*: `PredictedSimulationSystemGroup` and `IInputComponentData` from the start, if the game will have multiplayer.
  * *Avoid*: Rules in the fixed-step group that read network input.
* **Determinism**:
  * A fixed tick makes results independent of the frame rate. It does not make floating-point results identical on different hardware; see [Unity Platform & Burst Optimization](./unity-platform-optimization.md) for `FloatMode.Deterministic`.

---

## 9. Cross-References

- Input Polling & Action Wrapper: [Unity Input System in DOTS](./unity-input-system.md)
- Worlds, Tick Rate & Pause with Netcode: [Netcode Worlds & the Default HostWorld](./netcode-worlds.md)
- System Groups & Ordering: [High-Performance Systems with ISystem](./ecs-systems.md)
- ECB Playback Points: [EntityCommandBuffer Best Practices & Parallel Writing](./ecb-best-practices.md)
- Deterministic Random: [Working with Random in ECS](./random-in-ecs.md)
- Testing with Fixed Time: [ECS Unit & PlayMode Smoke Testing](./ecs-testing.md)

[^unity-entities-time]: Unity Entities 6.7 - Time Considerations
[^unity-entities-fixed-step-api]: Unity Entities 6.7 API - FixedStepSimulationSystemGroup
[^unity-entities-catch-up-api]: Unity Entities 6.7 API - RateUtils.FixedRateCatchUpManager
[^unity-entities-update-order]: Unity Entities 6.7 - System Groups & Update Order
[^unity-entities-ecb-playback]: Unity Entities 6.7 - Automatic ECB Playback
[^unity-physics-pipeline]: Unity Physics 6.7 - The Physics Simulation Pipeline
[^unity-entities-transform-flags]: Unity Entities 6.7 - Transform Usage Flags
[^unity-netcode-commands]: Netcode for Entities 7.2 - Command Stream
[^unity-netcode-prediction]: Netcode for Entities 7.2 - Introduction to Prediction
[^unity-netcode-physics]: Netcode for Entities 7.2 - Physics
