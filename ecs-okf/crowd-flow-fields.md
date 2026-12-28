---
description: Moving hundreds of agents toward shared goals with the continuum-crowds flow field of Agents Navigation - Crowds, covering solver settings, breakable walls as path cost instead of obstacles, taking agents out of the crowd, and headless solver tests, in Unity 6.7 LTS / Entities 6.7.
generated:
  at: 2026-12-27T18:00:00Z
  by: curator/claude
sources:
  - id: crowds-group
    resource: https://lukaschod.github.io/agents-navigation-docs/manual/crowds/crowd-group.html
    title: Agents Navigation - Crowd Group
  - id: crowds-surface
    resource: https://lukaschod.github.io/agents-navigation-docs/manual/crowds/crowd-surface.html
    title: Agents Navigation - Crowd Surface
  - id: crowds-obstacle
    resource: https://lukaschod.github.io/agents-navigation-docs/manual/crowds/crowd-obstacle.html
    title: Agents Navigation - Crowd Obstacle
  - id: crowds-discomfort
    resource: https://lukaschod.github.io/agents-navigation-docs/manual/crowds/crowd-discomfort.html
    title: Agents Navigation - Crowd Discomfort
  - id: agents-settings
    resource: https://lukaschod.github.io/agents-navigation-docs/manual/settings.html
    title: Agents Navigation - Settings
status: stable
tags:
  - dots
  - ecs
  - navigation
  - flow-field
  - crowds
  - horde
  - pathfinding
  - vendor-packages
title: Crowd Flow Fields with Agents Navigation
type: Architecture Guide
---
# Crowd Flow Fields with Agents Navigation

With one path per agent, the cost of path-finding grows with the number of agents. A **flow field** is calculated once for each group and goal, and every agent of the group reads its direction from it. The *Agents Navigation - Crowds* extension calculates such a field for ECS agents.

*Unless a source is linked, statements and numbers in this card were verified on `com.projectdawn.navigation 4.5.0` and `com.projectdawn.navigation.crowds 1.3.2`, by reading the source, with solver tests, or in builds with about 500 agents.* This card describes only that package. Check it again after an update.

---

## 1. When to Use a Flow Field

| Situation | Use |
| :--- | :--- |
| Many agents, few shared goals | Flow field |
| Each agent has its own goal | One path per agent (NavMesh) |
| Walls that agents can break when the way around is too long | Flow field with path cost (section 4) |

Agents that share goal, speed, and path preferences form one `CrowdGroup`. Groups are the expensive part, so use as few as possible.[^crowds-group] One group cost about 0.1 ms of thread time per tick on a 60 x 60 grid on a fast PC.

---

## 2. Setup

* **Surface**: `CrowdSurface` is a grid; `Width` and `Height` are cell counts.[^crowds-surface] `Size` is the extent in metres, so one cell measures `Size / (Width, Height)`. The default `Size` is only 1 x 1. The grid lies in the local XY plane. Rotate the surface by **+90° about X** to place it on the ground.
* **Cell size**: 1 m worked for characters of human size. With 2 m cells, agents got stuck at openings.
* **Goal**: The default `CrowdGoalSource.AgentDestination` adds the destination of **every** agent as a goal. For one shared target, use `CrowdGoalSource.Script` and add the goal area yourself.
* **Goals under obstacles**: The solver skips goal cells that an obstacle covers. If the target is itself an obstacle, use a goal area that is one cell larger than the target on every side.
* **Update group**: The systems run in `FixedStepSimulationSystemGroup` by default.[^agents-settings] 30 ticks per second gave the same movement quality as 60 at half the cost.
* **Test worlds**: The package needs `BeginFixedStepSimulationEntityCommandBufferSystem`. Create it when you build a world by hand.

---

## 3. Solver Settings That Matter

### Iterations: more than the number of cells
`IterationsPerFrame` (default 1,024) limits how many cells one update solves. A larger grid is solved over several updates, with two problems:

* The field reacts late: 0.17 s with 1,024 iterations and 0.03 s with 4,096 on a 60 x 60 grid at 30 ticks per second.
* **Each interruption discards one candidate cell.** If that cell is the only way through a gap of one cell, the field behind the gap is not reached.

**Set `IterationsPerFrame` higher than `Width * Height`**, for example 4,096 for 60 x 60 cells, so that one update solves the whole field. That took about 0.25 ms per group.

Set the value in an *Agents Navigation Settings* asset and assign it in **Project Settings > Agents Navigation**. Unity then adds the asset to the preloaded assets; without an assigned asset, the defaults apply.[^agents-settings] The system reads the value once, when it is created.

### Density: raise the limits for a dense horde

| `CrowdSurface.Density` | Default | Worked for a horde that surrounds a target |
| :--- | :--- | :--- |
| `Min` | 0.32 | 2 |
| `Max` | 1.6 | 20 |
| `Exponent` | 0.3 | 0.3 |

With the defaults, a standing crowd counts as almost impassable. The agents behind it change direction again and again. Increase `Min` and `Max` until this stops.

### The limit of 10,000
The solver uses 10,000 as "unreachable". If the total cost of a route gets near this value, the solver throws an exception, which can end a player build. The default density settings came close with a dense crowd (up to 9,763). Placing an obstacle while a field is only partly solved can also cause it. High density limits, moderate path costs, and a solve in one update avoid both cases.

---

## 4. Breakable Walls: Path Cost Instead of Obstacles

A `CrowdObstacle` makes cells unwalkable.[^crowds-obstacle] If breakable walls are obstacles and close every route, the field does not reach the agents outside, and they do not come to the wall. A `CrowdDiscomfort` only discourages agents,[^crowds-discomfort] so a closed ring of walls still has a cheapest place to break through.

* **The discomfort weight must not be zero.** It is zero by default, and agents then ignore discomfort.[^crowds-discomfort] Set `CrowdGroup.CostWeights.Discomfort`.
* **Do not put an obstacle and discomfort on the same cell.** The obstacle wins, and the discomfort has no use.
* **Use equal gradient values**, for example `Gradient = new float2(3f, 3f)`, so that all cells of the wall cost the same. The default changes from the center to the edge.

### How much a wall costs
The cost of a cell grows with the **square** of the discomfort. On flat, empty ground, crossing a cell of 1 m costs as much as walking this far:

```text
metres = ((D * v + T + W * c) / (D * v + T))²
```

`D`, `T`, and `W` are the weights for distance, time, and discomfort, `v` is `CrowdGroup.Speed.Max`, and `c` is the discomfort of the cell.

| Discomfort `c` (weights 0.2 / 0.8 / 1, speed 1.2) | Crossing costs as much as walking |
| :--- | :--- |
| 0 | 1 m |
| 1 | 3.8 m |
| 2 | 8.5 m |
| 3 | 15 m |
| 5 | 34 m |
| 10 | 113 m |

So with `c = 3`, agents accept a detour of about 14 m before they choose the wall. Lower the discomfort when the wall is damaged, and weak places attract the horde. For agents that go straight through walls, use a second `CrowdGroup` with a small discomfort weight; each additional group costs one more field.

### What you must add yourself
* **Something must stop the agents at the wall.** Discomfort does not block movement. Stop agents in front of a standing wall and let them attack it.
* **Direction next to a wall.** The direction comes from the difference between neighbouring cells. Next to an expensive cell it points away from the wall, although the best route goes through it. Within about one cell of a wall, compare the potential of the cells yourself and turn the agent toward the wall when that is the cheaper way.

---

## 5. Obstacle Shapes

* A `Quad` obstacle ignores the rotation of the entity, and blocks every cell that it touches.
* The solver keeps only the **center** of an agent out of blocked cells. It ignores the radius, so wide agents overlap walls. Add a margin to the obstacle, or handle it in your movement code.
* Take the outline of a model at body height. The bounds of a whole tree or lamp post block far more ground than its trunk.

---

## 6. Taking an Agent Out of the Crowd

Dead, attacking, or climbing agents must not follow the field. None of these changes is a structural change:

| Change | Follows the field | Counts in the density | Other agents avoid it | Kept out of obstacle cells |
| :--- | :--- | :--- | :--- | :--- |
| None | Yes | Yes | Yes | Yes |
| Enable `AgentCrowdDisabled` | No | **Yes** | **Yes** | No |
| Also set `Agent.Layers = NavigationLayers.None` | No | No | No | No |

These changes do not stop the agent itself. It keeps its last velocity until you call `AgentBody.Stop()`, and living agents still push it while its own `AgentCollider` is enabled.

```csharp
using ProjectDawn.Navigation;
using Unity.Burst;
using Unity.Entities;

public struct Dying : IComponentData, IEnableableComponent { }

// Agents that die stop, leave the crowd, and no longer collide with anyone
[BurstCompile]
[UpdateInGroup(typeof(FixedStepSimulationSystemGroup))]
public partial struct RemoveDyingFromCrowdSystem : ISystem
{
    [BurstCompile]
    public void OnUpdate(ref SystemState state)
    {
        foreach (var (agent, body, crowdDisabled, entity) in
            SystemAPI.Query<RefRW<Agent>, RefRW<AgentBody>, EnabledRefRW<AgentCrowdDisabled>>()
                .WithAll<Dying>()
                .WithDisabled<AgentCrowdDisabled>()
                .WithEntityAccess())
        {
            crowdDisabled.ValueRW = true;
            agent.ValueRW.Layers = NavigationLayers.None; // Others no longer see it
            body.ValueRW.Stop();                          // It no longer moves on

            // It is no longer pushed. The collider is optional on an agent.
            if (SystemAPI.HasComponent<AgentCollider>(entity))
            {
                SystemAPI.SetComponentEnabled<AgentCollider>(entity, false);
            }
        }
    }
}
```

An attacker that stands at a wall should normally stay in the density, so that the agents behind it choose another place. Enable only `AgentCrowdDisabled` for it, and stop its body. Other agents can then push it into an obstacle cell, because Crowds no longer corrects its position: limit its position in your own system. When you reuse a pooled agent, restore every value that you changed.

---

## 7. Testing Without a Scene

The solver is a plain native structure. An EditMode test can fill a small grid, solve it, and check the result, without a `World` or a scene. Tests like this make the cost table in section 4 repeatable after a package update. The test assembly needs a reference to `ProjectDawn.ContinuumCrowds`.

```csharp
using NUnit.Framework;
using ProjectDawn.ContinuumCrowds;
using Unity.Collections;
using Unity.Mathematics;

public class CrowdWallCostTests
{
    [Test]
    public void WallInCorridor_CostsAsMuchAsItsDiscomfortSays()
    {
        const int size = 20;
        const float discomfort = 2f;
        var plane = NonUniformTransform.FromPositionRotationScale(
            float3.zero, quaternion.RotateX(math.PI / 2f), 1f);
        var world = new CrowdWorld(size, size, plane, Allocator.Persistent);
        var flow = new CrowdFlow(size, size, plane, Allocator.Persistent);
        try
        {
            world.Density = new Density(2f, 20f, 0.3f);
            flow.CostWeights = new CostWeights(0.2f, 0.8f, 1f);
            flow.Speed = new Speed(0.1f, 1.2f);

            // A corridor along z = 5 with one breakable wall at x = 10
            world.SplatObstacleQuad(new float3(10f, 0f, 4.5f), new float3(20f, 2f, 1f));
            world.SplatObstacleQuad(new float3(10f, 0f, 6.5f), new float3(20f, 2f, 1f));
            world.SplatDiscomfortQuad(
                new float3(10.5f, 0f, 5.5f), new float3(1f, 2f, 1f), new float2(discomfort));
            flow.AddGoal(new float3(0.5f, 0f, 5.5f));

            flow.RecalculateSpeedAndCostField(world);
            flow.RecalculatePotentialField(world); // without a limit: solves every cell

            float Potential(int x) => flow.PotentialField[flow.GetCellIndex(new int2(x, 5))];
            float metre = Potential(5) - Potential(4);
            Assert.AreEqual(8.5f, (Potential(10) - Potential(9)) / metre, 0.2f);
        }
        finally
        {
            flow.Dispose();
            world.Dispose();
        }
    }
}
```

---

## 8. Best Practices & Guidelines

* **Solver**:
  * *Prefer*: More iterations than cells, so that one update solves the field.
  * *Avoid*: A 1 m gap together with a field that is solved over several updates.
* **Walls**:
  * *Prefer*: Discomfort for everything that agents can destroy, and obstacles for everything that they cannot.
  * *Avoid*: Very high discomfort to make a wall "almost" unwalkable: it moves route costs toward the limit of 10,000.
* **Groups**:
  * *Prefer*: Few groups with different weights for different behavior.
  * *Avoid*: One group per agent type if the types behave in the same way.

---

## 9. Cross-References

- Fixed Tick for the Navigation Systems: [Fixed Tick and Command-Driven Input](./ecs-fixed-step-and-commands.md)
- Solver Tests & Isolated Worlds: [ECS Unit & PlayMode Smoke Testing](./ecs-testing.md)
- Toggling State Without Structural Changes: [Enableable Components](./enableable-components.md)
- Reusing Agents: [Zero-Structural-Change Entity Pooling](./entity-pooling.md)
- Animating the Horde: [Choosing an ECS Animation Package](./ecs-animation-packages.md)
- Checks Before Using a Vendor Package: [Third-Party Asset Intake for DOTS](./third-party-asset-intake.md)

[^crowds-group]: Agents Navigation - Crowd Group
[^crowds-surface]: Agents Navigation - Crowd Surface
[^crowds-obstacle]: Agents Navigation - Crowd Obstacle
[^crowds-discomfort]: Agents Navigation - Crowd Discomfort
[^agents-settings]: Agents Navigation - Settings
