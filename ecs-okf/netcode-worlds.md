---
description: Which worlds Netcode for Entities 7 creates by default, how the single HostWorld is server and client at once, what runs per tick and per frame, the port it opens, custom bootstraps, and vendor systems that switch themselves off, in Unity 6.7 LTS / Entities 6.7.
generated:
  at: 2026-12-24T16:31:40Z
  by: curator/claude
verified:
  - at: 2026-12-28T17:00:00Z
    by: curator/claude
  - at: 2026-12-27T18:00:00Z
    by: curator/claude
sources:
  - id: unity-netcode-single-world-host
    resource: https://docs.unity3d.com/Packages/com.unity.netcode@7.2/manual/single-world-host-mode.html
    title: Netcode for Entities 7.2 - Single-World Host Mode
  - id: unity-netcode-binary-worlds-host
    resource: https://docs.unity3d.com/Packages/com.unity.netcode@7.2/manual/binary-worlds-host-mode.html
    title: Netcode for Entities 7.2 - Binary-Worlds Host Mode
  - id: unity-netcode-client-server-worlds
    resource: https://docs.unity3d.com/Packages/com.unity.netcode@7.2/manual/client-server-worlds.html
    title: Netcode for Entities 7.2 - Client and Server Worlds
  - id: unity-netcode-network-connection
    resource: https://docs.unity3d.com/Packages/com.unity.netcode@7.2/manual/network-connection.html
    title: Netcode for Entities 7.2 - Network Connection
  - id: unity-netcode-upgrade
    resource: https://docs.unity3d.com/Packages/com.unity.netcode@7.2/manual/upgrade-guide.html
    title: Netcode for Entities 7.2 - Upgrade Guide
  - id: unity-netcode-tick-rate-api
    resource: https://docs.unity3d.com/Packages/com.unity.netcode@7.2/api/Unity.Netcode.ClientServerTickRate.html
    title: Netcode for Entities 7.2 API - ClientServerTickRate
  - id: unity-entities-custom-bootstrap
    resource: https://docs.unity3d.com/Packages/com.unity.entities@6.7/api/Unity.Entities.ICustomBootstrap.html
    title: Unity Entities 6.7 API - ICustomBootstrap
  - id: unity-entities-disable-bootstrap
    resource: https://docs.unity3d.com/Packages/com.unity.entities@6.7/api/Unity.Entities.DisableBootstrapOverridesAttribute.html
    title: Unity Entities 6.7 API - DisableBootstrapOverridesAttribute
  - id: rukhanka-changelog
    resource: https://docs.rukhanka.com/changelog
    title: Rukhanka Animation - Changelog
status: stable
tags:
  - dots
  - ecs
  - netcode
  - multiplayer
  - worlds
  - hostworld
  - bootstrap
  - vendor-packages
title: Netcode Worlds & the Default HostWorld
type: Architecture Guide
---
# Netcode Worlds & the Default HostWorld

When `com.unity.netcode` 7 is installed, its bootstrap creates the worlds of your game. By default a game that hosts runs in **one** world, `HostWorld`, that is server **and** client at the same time.[^unity-netcode-single-world-host] Code that treats "server" and "client" as opposites, in your project or in a vendor package, switches itself off there without an error.

---

## 1. Which Worlds You Get

The **Host World Mode Selection** setting of the `NetcodeConfig` asset decides what a client-hosted game creates. Without a `NetcodeConfig` asset, single-world mode applies.

| Mode | Worlds for a hosting player | `IsServer()` | `IsClient()` | `IsHost()` |
| :--- | :--- | :--- | :--- | :--- |
| **Single world** (default)[^unity-netcode-single-world-host] | `HostWorld` | `true` | `true` | `true` |
| **Binary worlds**[^unity-netcode-binary-worlds-host] | `ServerWorld` | `true` | `false` | `false` |
| | `ClientWorld` | `false` | `true` | `false` |
| **Plain local world** (`CreateLocalWorld`, or automatic bootstrap disabled) | the default world | `false` | `false` | `false` |

*Verified on `com.unity.netcode 7.2.0`.* The checks are extension methods in `Unity.Netcode`. A client or a server that does not host gets only its own world.

---

## 2. Which Systems Run in a HostWorld

A `HostWorld` is filled with the systems for `ServerSimulation`, `ClientSimulation`, and `Presentation` (*Verified on `com.unity.netcode 7.2.0`*):

| `[WorldSystemFilter]` of the system | Runs in `HostWorld` | Runs in a plain local world |
| :--- | :--- | :--- |
| None, in `SimulationSystemGroup` | Yes | Yes |
| `ServerSimulation` | Yes | No |
| `ClientSimulation` | Yes | No |
| `LocalSimulation` only | **No** | Yes |
| `LocalSimulation \| ClientSimulation` | Yes | Yes |

Declare roles with `[WorldSystemFilter]` instead of disabling systems at run time.[^unity-netcode-client-server-worlds]

---

## 3. Role Checks: Ask for the Role You Need

```csharp
// WRONG: also true in a HostWorld, so client visuals never start for the host
if (World.IsServer()) Enabled = false;

// CORRECT: switch off only where there is no client role
if (!World.IsClient()) Enabled = false;
```

* `IsServer()` does not mean "no client here", and `IsClient()` does not mean "no authority here".
* Use `IsHost()` for behavior that is specific to the single-world host.

---

## 4. Vendor Systems That Switch Themselves Off

Vendor packages written for separate server and client worlds often contain the wrong check from section 3. Two symptoms, both without an error message:

* **One feature is missing in the `HostWorld`**, for example culling or visual effects. A vendor system disabled itself because `IsServer()` is `true`.
* **Nothing from the package runs in a plain local world.** With Netcode installed, the package registers its systems only in worlds with a server or client role.

*Verified on `com.rukhanka.animation 2.10.0`*, which shows both. Version 2.11.0 fixes its culling in host worlds.[^rukhanka-changelog] With `RUKHANKA_WITH_NETCODE` defined, it still runs nothing in a plain local world (*from the source of 2.11.0*).

**Diagnose** in Play Mode: list the systems of the running world with their `Enabled` state (Entities Systems window), and search the package source for `IsServer(`, `IsClient(`, and `WorldFlags`.

**Fix** without editing vendor code: keep Netcode's default worlds, and turn the system on again from a project-owned system.

```csharp
using Unity.Entities;
using Unity.Netcode;

// VendorCullingSystem disables itself in every world with a server role.
// Turn it back on where the world is also a client.
[UpdateInGroup(typeof(InitializationSystemGroup))]
public partial class VendorHostWorldFix : SystemBase
{
    protected override void OnUpdate()
    {
        if (World.IsHost())
        {
            var culling = World.GetExistingSystemManaged<VendorCullingSystem>();
            if (culling != null) culling.Enabled = true;
        }
        Enabled = false; // Once is enough
    }
}
```

The fix runs in the first `OnUpdate`, not in `OnCreate`, so that every vendor system already exists. Check it again after each vendor update, and remove it when the vendor fixes the check.

---

## 5. Finding the Right World & the Right Player

* **`World.DefaultGameObjectInjectionWorld` is the first world created.** In single-world mode it is the `HostWorld`. In binary-worlds mode it is the **`ServerWorld`**, so a HUD or input bridge that uses it reads the server's data. `ClientServerBootstrap.ClientWorld` returns the correct world in both modes (*Verified on `com.unity.netcode 7.2.0`*).
* **A `HostWorld` holds every player.** Client systems can see the entities and inputs of all players, so a query for `PlayerTag` alone matches several entities. Add `GhostOwnerIsLocal` to select the local player.[^unity-netcode-single-world-host]

---

## 6. What Runs per Tick and What Runs per Frame

In a `HostWorld`, only the prediction group follows the network tick:

| Group | Server-only world | `HostWorld` |
| :--- | :--- | :--- |
| `SimulationSystemGroup` | Per server tick | **Once per rendered frame** |
| `PredictedSimulationSystemGroup` | Per server tick | Per tick: zero, one, or several times per frame |
| `FixedStepSimulationSystemGroup` | Own clock, 1/60 s by default | Own clock, 1/60 s by default |

*Verified on `com.unity.netcode 7.2.0`.* A gameplay rule in `SimulationSystemGroup` therefore depends on the frame rate of the host. Put rules in the prediction group; [Fixed Tick and Command-Driven Input](./ecs-fixed-step-and-commands.md) shows the mapping, and explains the fixed-step group.

### Slow Frames, Game Speed & Pause
`ClientServerTickRate` controls what happens when more than one tick is due in a frame:[^unity-netcode-tick-rate-api]

* `MaxSimulationStepsPerFrame` (default 1): how many separate ticks can run in one frame.
* `MaxSimulationStepBatchSize` (default 4): how many due ticks can be **merged into one longer tick**.

With the defaults, a host that falls behind runs one tick with a longer `DeltaTime`. The same happens when `Time.timeScale` makes the game faster, because Netcode counts scaled time. At 30 ticks per second, 30 FPS, and double speed, each tick simulates 67 ms instead of 33 ms, and fast objects can pass through thin ones.

To keep every tick equally long, allow several steps and no merging:

```csharp
using Unity.Burst;
using Unity.Entities;
using Unity.Netcode;

[BurstCompile]
[WorldSystemFilter(WorldSystemFilterFlags.ServerSimulation)]
[UpdateInGroup(typeof(InitializationSystemGroup))]
public partial struct TickRateSetupSystem : ISystem
{
    [BurstCompile]
    public void OnCreate(ref SystemState state)
    {
        ref var rate = ref SystemAPI.GetSingletonRW<ClientServerTickRate>().ValueRW;
        rate.SimulationTickRate = 30;        // the default is 60
        rate.NetworkTickRate = 30;           // snapshots per second
        rate.MaxSimulationStepsPerFrame = 4; // up to 4 separate ticks per frame
        rate.MaxSimulationStepBatchSize = 1; // never merge ticks into a longer one
        state.Enabled = false;
    }
}
```

* **Change the singleton, do not create it.** Netcode 7 creates `ClientServerTickRate` with the world, before the `OnCreate` of any system, and fills it from the `NetcodeConfig` asset. `EntityManager.CreateSingleton` throws in the Editor and in development builds, and the old values stay. A release build has no such check: it creates a **second** entity, Netcode no longer finds a single one, and uses its defaults (*Verified on `com.unity.netcode 7.2.0` and `com.unity.entities 6.7.0`*). You can also set the values in the asset, without code.
* **Choose the steps**: at least `speed * SimulationTickRate / lowest FPS`, rounded up. For 3x speed at 30 ticks per second and 30 FPS that is 3; at 60 ticks per second it is 6.
* **Limit**: Ticks that do not fit into a frame stay due. The game falls behind, and later runs the maximum number of steps per frame until it has caught up. Every step also costs CPU time in the same frame.
* **Pause**: `Time.timeScale = 0` stops the ticks. Commands that are sent during the pause run after it.
* **Only for a host without remote players.** `Time.timeScale` changes only the local application; remote clients continue at normal speed.

---

## 7. The Bootstrap: Open Port & Competing Bootstraps

### A solo game also listens on the network
`ClientServerBootstrap.AutoConnectPort` is 7979 by default, and the listen address is any IPv4 address. A server or host world therefore opens UDP port 7979 on all network interfaces as soon as it exists, also in a single-player game.[^unity-netcode-network-connection] Before version 7 the default was 0.[^unity-netcode-upgrade] Set the port to 0 in your own bootstrap, and listen only when the player opens the game to others:

```csharp
using Unity.Netcode;
using UnityEngine.Scripting;

[Preserve] // Found only by reflection
public class GameBootstrap : ClientServerBootstrap
{
    public override bool Initialize(string defaultWorldName)
    {
        AutoConnectPort = 0; // Create the worlds, but do not listen or connect yet
        return base.Initialize(defaultWorldName);
    }
}
```

The local player of a `HostWorld` needs no port: its connection entity exists without a transport connection.

### Only one bootstrap runs
Entities uses **one** `ICustomBootstrap` per application.[^unity-entities-custom-bootstrap] If two unrelated classes exist, for example yours and one from an imported vendor sample, Entities uses the first that it finds and logs `Multiple custom ICustomBootstrap specified, ignoring ...`. The order can differ between the Editor and a player, so your bootstrap can run in the Editor while the vendor's runs in every build (*Verified on `com.unity.entities 6.7.0`*). Choose one of these:

1. Do not import vendor samples into the game project, or delete their bootstrap.
2. Put `[DisableBootstrapOverrides]` on the vendor class or its assembly.[^unity-entities-disable-bootstrap]
3. Derive your class from the vendor class. A derived class always wins over its base class.

Then check a **player build**, not only Play Mode: log a line in `Initialize`, and make sure that it is in the player log.

---

## 8. Best Practices & Guidelines

* **Bootstrap**:
  * *Prefer*: Netcode's default worlds, also for single-player test scenes in a project that has Netcode installed.
  * *Avoid*: A plain local world to "keep it simple": vendor packages may not register their systems there.
* **Ticks**:
  * *Prefer*: Gameplay rules in the prediction group, and equally long ticks when the game speed can change.
  * *Avoid*: Gameplay rules in `SimulationSystemGroup` of a `HostWorld`, where they run once per rendered frame.
* **Network**:
  * *Prefer*: `AutoConnectPort = 0` in every game with a menu or a solo mode.
  * *Avoid*: Two unrelated bootstraps in one project.
* **Roles**:
  * *Prefer*: `[WorldSystemFilter]`, or `IsClient()` for presentation and `IsServer()` for authority.
  * *Avoid*: `IsServer()` as a test for "no visuals here".
* **Vendor Packages**:
  * *Prefer*: A test in a `HostWorld` during asset intake, before you build on the package.
  * *Avoid*: Editing vendor code when a project-owned system can correct it.

---

## 9. Cross-References

- Vendor Package Checks: [Third-Party Asset Intake for DOTS](./third-party-asset-intake.md)
- Ticks, Commands & Smooth Rendering: [Fixed Tick and Command-Driven Input](./ecs-fixed-step-and-commands.md)
- Waiting for a Host in Tests: [ECS Unit & PlayMode Smoke Testing](./ecs-testing.md)
- Animated Ghosts: [Choosing an ECS Animation Package](./ecs-animation-packages.md)
- System Lifecycle & Groups: [High-Performance Systems with ISystem](./ecs-systems.md)
- HUD Data for the Local Player: [UI Performance & DOTS Data Streaming](./unity-ui-performance.md)
- Singleton Rules: [Singleton Components](./singletons.md)
- `Unity.NetCode` Errors: [Common Compilation & Burst Errors](./common-compilation-errors.md)

[^unity-netcode-single-world-host]: Netcode for Entities 7.2 - Single-World Host Mode
[^unity-netcode-binary-worlds-host]: Netcode for Entities 7.2 - Binary-Worlds Host Mode
[^unity-netcode-client-server-worlds]: Netcode for Entities 7.2 - Client and Server Worlds
[^unity-netcode-network-connection]: Netcode for Entities 7.2 - Network Connection
[^unity-netcode-upgrade]: Netcode for Entities 7.2 - Upgrade Guide
[^unity-netcode-tick-rate-api]: Netcode for Entities 7.2 API - ClientServerTickRate
[^unity-entities-custom-bootstrap]: Unity Entities 6.7 API - ICustomBootstrap
[^unity-entities-disable-bootstrap]: Unity Entities 6.7 API - DisableBootstrapOverridesAttribute
[^rukhanka-changelog]: Rukhanka Animation - Changelog
