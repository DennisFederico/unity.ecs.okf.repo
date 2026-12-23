---
description: Standard Unity 6.7 LTS scene creation and hierarchy assembly protocol using official Unity CLI and com.unity.pipeline 1.2+ commands, with zero disposable Editor scripts and human visual handoff.
generated:
  at: 2026-10-18T18:07:00Z
  by: curator/antigravity
verified:
  - at: 2026-12-23T12:00:00Z
    by: curator/claude
  - at: 2026-12-03T10:00:00Z
    by: curator/antigravity
sources:
  - id: unity-pipeline-docs
    resource: https://docs.unity3d.com/Packages/com.unity.pipeline@1.2/manual/index.html
    title: Unity Pipeline 1.2 - Agent Control & Command Reference
  - id: unity-pipeline-scenes
    resource: https://docs.unity3d.com/Packages/com.unity.pipeline@1.2/manual/commands/scenes.html
    title: Unity Pipeline 1.2 - Scene Commands
  - id: unity-pipeline-settings
    resource: https://docs.unity3d.com/Packages/com.unity.pipeline@1.2/manual/commands/project-settings.html
    title: Unity Pipeline 1.2 - Project Settings Commands
  - id: unity-pipeline-tests
    resource: https://docs.unity3d.com/Packages/com.unity.pipeline@1.2/manual/commands/build-and-compilation.html
    title: Unity Pipeline 1.2 - Compiling and Running Tests
status: stable
tags:
  - unity-cli
  - pipeline
  - scene-assembly
  - automation
  - playbook
title: Agentic Scene Assembly
type: Playbook
---
# Agentic Scene Assembly

When AI developer agents create or modify Unity scenes programmatically, they drive the running Unity Editor through the official Unity CLI (`unity`) and `com.unity.pipeline` (`1.2+`) rather than writing throwaway Editor C# scripts.[^unity-pipeline-docs]

> [!IMPORTANT]
> **Building a DOTS / ECS Scene?** Standard Unity scenes alone do **not** bake `Baker<T>` authoring components into entities — any authoring GameObject placed in the root scene stays a regular GameObject invisible to ECS systems. Follow [Agentic ECS Scene Assembly](./agentic-ecs-scene-assembly.md) in addition to this playbook for SubScene creation, linking, placement checks, and Play Mode baking verification.

---

## 1. Anti-Drift Boundary (`unity-pipeline` Skill Delegation)

This card documents the **scene assembly workflow and guardrails**. Exact CLI flags, the full exit-code table, `--project-path` targeting, and command discovery (`unity command --format json`) are owned by the official `unity-pipeline` skill and package docs — always consult `unity-pipeline` (and pass `--project-path <repo>` on every call) instead of guessing command flags.[^unity-pipeline-docs]

These exit codes decide what to do next (*Verified on Unity CLI 1.4.0*):

| Exit | Meaning | Next step |
| :--- | :--- | :--- |
| `2` | Bad arguments | Correct the command. |
| `6` | The command failed, and no more specific code applies | Read the error message. |
| `7` | Network failure: a required service could not be reached | Check the connection, then retry. |
| `8` | `unity test` only: the tests ran, and some failed | Fix the tests. `unity command test run` reports failed tests with `6`. |
| `12` | No running Editor answered. `unity command` and `unity recompile` also cannot connect in **Safe Mode**, because the Pipeline package is not loaded | Run `unity status`. The compile state is unknown: do not report "compiles without errors". |
| `14` | Timeout | Retry with a longer `--timeout`. |
| `17` | The Editor is loading, compiling, reloading, or in **Safe Mode** | Run `unity status`. In Safe Mode, fix the compile errors; in the other cases, wait and retry. |
| `18` | A modal dialog blocks the Editor | List and answer it with `unity command editor dialog`, then retry. |

**Safe Mode:** C# compile errors can start the Editor in Safe Mode. Waiting does not help: run `unity status --format json`, fix the errors that it lists in `safeMode.compileErrors`, and the Editor leaves Safe Mode.

**Waiting:** Add `--wait` to `unity command <name>` to wait for the work that the command starts, also through a domain reload. Use `unity wait ready` to wait until the Editor is ready. Do not write your own polling loop.

---

## 2. Core Rule: Zero Disposable Editor Scripts in `Assets/`

AI developer agents must **never** create temporary `[MenuItem]` or `EditorSceneManager` C# files inside `Assets/` to build scenes or prefabs.

* **Why:** Writing scripts inside `Assets/` forces asset imports and domain reloads, risks leaving the Editor in Safe Mode on syntax errors, and pollutes project assemblies.
* **Preferred hierarchy:**
  1. **Native Pipeline commands first** (`scene`, `gameobject`, `component`, `prefab`, `asset` groups) — undoable, validated, zero compile cost.
  2. **Bulk construction (`script run --file`)** — place helper `.cs` files **outside `Assets/`** (e.g., `AgentScripts/Build.cs`) and invoke a static entry point with `unity command script run --file ... --entry ...`.
  3. **Targeted scripting (`script eval --file`)** — for short editor API calls not yet exposed natively. Keep anything beyond one line in a file outside `Assets/`:
     - Never pass both `--code` and `--file` together (fails with `INVALID_COMMAND_ARGS`).
     - In Roslyn script mode, prefer explicit `.Dispose()` over C# 8 `using var` declarations when handling `NativeArray` / `EntityQuery` handles.

---

## 3. Standard Scene Assembly Workflow (`com.unity.pipeline 1.2+`)

1. **Preflight Connectivity:** Verify the Editor is `"state": "ready"` (`unity status --format json`) and keep the unfocused Editor ticking (`unity command editor set_auto_tick --enabled true`).
2. **Create the Scene:** Use native `unity command scene create` (`--template default` for Main Camera + Directional Light, or `--template empty` for a blank scene).
3. **Populate Hierarchy & Wire Components:** Use native `gameobject create`, `prefab instantiate`, `component add`, `component set_properties`, and `gameobject set_transform`.
4. **Save & Register in Build Settings:**
   - Save open scenes via `unity command scene save` or `unity command editor save_all`.
   - Register playable scenes in Build Settings via native **`unity command scene add_to_build`** (idempotent).
   - **Save settings and assets explicitly:** `settings.* set` commands change the Editor's memory only; they do not write to `ProjectSettings/`.[^unity-pipeline-settings] Run `unity command editor save_project` to write them. That command also writes **every other unsaved asset and setting**, including changes that somebody else made in the Editor, and it does not save scenes. `editor save_all` saves only the open scenes.[^unity-pipeline-scenes]
   - **Verify persistence on disk:** After scene or Build Settings updates, confirm the `.unity` asset and `ProjectSettings/EditorBuildSettings.asset` updated on disk rather than relying solely on in-memory Editor state.
5. **Run Tests & Play Mode Checks Safely:**
   - **Open-Editor Test Lock Rule:** Do not run batch `unity test .` while an Editor has the project open: the run cannot start and exits with code `6`. When an Editor is open and `playMode == stopped`, run UTF suites through `unity command test run` (PlayMode requires `--async-tests` + polling `unity command test status`, or `--wait`). The project must contain `com.unity.test-framework` 1.1.33 or later; without it, the test commands fail.[^unity-pipeline-tests]
   - **Play Mode & Visual Capture:** Enter Play Mode with `unity command editor.playmode start` (which automatically enables Run In Background for the session), confirm `console get` reports zero errors since your pre-run cursor, capture a Game View frame with `unity command capture game_view --output-path ...` when verifying layout/framing/VFX, and exit with `unity command editor.playmode stop`.

---

## 4. Visual Setup Handoff Protocol

Configuring URP Global Volumes, Post-Processing profiles (Bloom, Tonemapping, Color Adjustments), Skyboxes, and complex artistic lighting rigs purely via script is fragile. After structural assembly and verification complete, hand off final visual polish via a concise checklist:

```markdown
### Visual Setup Handoff Checklist
- [ ] **Global Volume:** Add/tune a Global Volume in the Main Scene with URP Post-Processing (Bloom/Tonemapping).
- [ ] **Lighting & Backdrop:** Tune Directional Light angle/intensity, Skybox, and ambient/reflection settings.
- [ ] **Materials:** Verify final material shading in Game View.
```

---

## 5. Cross-References

- ECS SubScene Assembly: [Agentic ECS Scene Assembly](./agentic-ecs-scene-assembly.md)
- ECS Scene Partitioning: [DOTS/ECS Scene Architecture & Subscenes](./ecs-scene-architecture.md)
- Authoring & Baking: [Authoring & Baking](./baking.md)

[^unity-pipeline-docs]: Unity Pipeline 1.2 - Agent Control & Command Reference
[^unity-pipeline-scenes]: Unity Pipeline 1.2 - Scene Commands
[^unity-pipeline-settings]: Unity Pipeline 1.2 - Project Settings Commands
[^unity-pipeline-tests]: Unity Pipeline 1.2 - Compiling and Running Tests
