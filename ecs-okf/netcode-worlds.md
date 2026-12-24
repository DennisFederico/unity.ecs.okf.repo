---
description: Which worlds Netcode for Entities 7 creates by default, how the single HostWorld is server and client at once, and how to keep your own and vendor systems running in it, in Unity 6.7 LTS / Entities 6.7.
generated:
  at: 2026-12-24T16:31:40Z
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

*Verified on `com.rukhanka.animation 2.10.0`*, which shows both.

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

## 6. Best Practices & Guidelines

* **Bootstrap**:
  * *Prefer*: Netcode's default worlds, also for single-player test scenes in a project that has Netcode installed.
  * *Avoid*: A plain local world to "keep it simple": vendor packages may not register their systems there.
* **Roles**:
  * *Prefer*: `[WorldSystemFilter]`, or `IsClient()` for presentation and `IsServer()` for authority.
  * *Avoid*: `IsServer()` as a test for "no visuals here".
* **Vendor Packages**:
  * *Prefer*: A test in a `HostWorld` during asset intake, before you build on the package.
  * *Avoid*: Editing vendor code when a project-owned system can correct it.

---

## 7. Cross-References

- Vendor Package Checks: [Third-Party Asset Intake for DOTS](./third-party-asset-intake.md)
- System Lifecycle & Groups: [High-Performance Systems with ISystem](./ecs-systems.md)
- HUD Data for the Local Player: [UI Performance & DOTS Data Streaming](./unity-ui-performance.md)
- Singleton Rules: [Singleton Components](./singletons.md)
- `Unity.NetCode` Errors: [Common Compilation & Burst Errors](./common-compilation-errors.md)

[^unity-netcode-single-world-host]: Netcode for Entities 7.2 - Single-World Host Mode
[^unity-netcode-binary-worlds-host]: Netcode for Entities 7.2 - Binary-Worlds Host Mode
[^unity-netcode-client-server-worlds]: Netcode for Entities 7.2 - Client and Server Worlds
