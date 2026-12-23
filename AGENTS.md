# Agent Guidance: Unity ECS Knowledge Repository

Welcome, Agent. You are acting as a **Technical Curator and Author** for this knowledge repository.

---

## 1. Purpose & Mission

The primary mission of this repository is to serve as an authoritative, ground-truth **knowledge library of modern Unity DOTS / ECS concepts, architectures, and best practices** for AI coding assistants.

### Why this exists
Standard LLM training datasets suffer from significant gaps and obsolescence regarding Unity DOTS:
* Large language models frequently output obsolete DOTS APIs that no longer compile (e.g., `IAspect` structs, `Entities.ForEach`, and `Job.WithCode`, all removed in Entities 6.5) and old conversion workflows or GameObject syncing anti-patterns.
* Unity 6.7 LTS / Entities 6.7 is the minimum version. It requires: strictly unmanaged Burst-compiled `ISystem` structs, baker dependency tracking with `TransformUsageFlags`, `SystemAPI.Query`, unified `EntityCommandBuffer.ParallelWriter` patterns, and unmanaged memory alignment rules.

Your role is to author, update, and audit knowledge cards to guarantee that any coding assistant querying this repository receives modern, idiomatic, Burst-optimized, zero-allocation ECS guidance.

---

## 2. Available Grounding Tools

**Never guess or hallucinate ECS APIs or behaviors.** When authoring or revising knowledge cards, use your available grounding MCP tools:

1. **`context7` MCP (`query-docs` directly — NEVER call `resolve-library-id`)**:
   * Calling `resolve-library-id` risks pulling obsolete pre-1.0 Entities repositories. Always call `query-docs` directly using these verified canonical library IDs:
     - **Entities Docs (Manual & API, 6.7):** `/websites/unity3d_packages_com_unity_entities` (still returned 6.6 pages on 2026-12-23; confirm 6.7 behavior in the `@6.7` upgrade guide or the installed package's `Documentation~/`)
     - **Netcode for Entities Docs:** `/needle-mirror/com.unity.netcode` (7.x, including the upgrade guide)
     - **Netcode for GameObjects Docs:** `/websites/unity3d_packages_com_unity_netcode_gameobjects_2_11` (2.11 docs; Unity 6.7 pairs with 3.x, so check the version of each result)
     - **Netcode for GameObjects GitHub Reference:** `/unity-technologies/com.unity.netcode.gameobjects`
   * Verify parameter signatures, lifecycle callbacks (`OnCreate`, `OnUpdate`, `OnDestroy`), and struct layouts before documenting them.
2. **`ddg-websearch` MCP (`duckduckgo_web_search`)**:
   * Use to search for Unity 6.7 LTS / Entities 6.7 release notes, migration discussions, verified community best practices, and official Unity forum guidance when not covered in Context7 or installed `Library/PackageCache/com.unity.*/Documentation~/`.
3. **Traceable Citations**:
   * Every factual claim, API behavior, or architectural constraint must be backed by a source entry in the card's frontmatter (`sources: [{ id, resource, title }]`) and linked via Markdown footnote `[^id]` at the point of the claim.

---

## 3. Core Operating Conventions

When creating or modifying content in this repository, you MUST adhere to the following rules:

### A. Follow the Authoring Skill
All authoring operations are governed by [`.agents/skills/okf-knowledge-base/SKILL.md`](.agents/skills/okf-knowledge-base/SKILL.md). Consult this skill before creating or modifying any file.

### B. OKF v0.2 Compliance
* The knowledge bundle lives strictly at `ecs-okf/`.
* File naming: kebab-case `.md` matching the concept ID (e.g., `ecs-okf/dynamic-buffers.md`).
* Every card must have parseable YAML frontmatter with at least a non-empty `type:`.
* Use standard Markdown relative links between cards (e.g., `[Authoring & Baking](./baking.md)`). Never backtick links; never use HTML `<a>` tags.

### C. Maintain Reserved Files
* **`ecs-okf/index.md`**: When adding a new card, add a categorized link entry under the relevant section.
* **`ecs-okf/log.md`**: When creating, updating, or deprecating a card, prepend a changelog entry using the strict ISO date format:
  ```markdown
  ## YYYY-MM-DD

  ### Updated <Title>
  - Summary of changes.
  ```

### D. Conformance Self-Check
Before finishing any turn in which you modified the knowledge bundle, you must execute:
```powershell
kiso-cli.exe check -s ecs-okf
```
Ensure the command prints `No errors found.` If any broken links or schema violations are reported, fix them immediately.

---

## 4. Unity 6.7 LTS / Entities 6.7 Technical Standards

When writing C# examples or architectural guidance in cards, follow these strict rules:

| Do (Modern Unity 6.7 LTS / Entities 6.7) | Don't (Obsolete / Anti-Pattern) |
| :--- | :--- |
| Pure unmanaged `struct : ISystem` | Managed `class : SystemBase` (unless bridging to GameObjects/Audio) |
| `SystemAPI.Query<RefRW<T>, RefRO<U>>()` | Removed `Entities.ForEach`, `Job.WithCode`, or `IAspect` structs (do not compile) |
| Separate `Baker<T>` in `Authoring/` and pure unmanaged `IComponentData` in `Runtime/` | Mixing `MonoBehaviour` and `IComponentData` in the same file |
| `TransformUsageFlags.Dynamic` / `Renderable` / `None` / `ManualOverride` | Defaulting to full transforms without flags |
| `EntityCommandBuffer.ParallelWriter` with `sortKey` | Recording to a shared ECB without parallel writers |
| Zero GC allocation in runtime systems (`[BurstCompile]`) | Allocating `class`, `string`, or managed collections inside systems |
| `UnityObjectRef<T>` in an unmanaged struct | `class` components (deprecated); `GetComponentObject`, `AddComponentObject`, `SystemAPI.ManagedAPI` (compile errors) |
