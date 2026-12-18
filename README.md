# unity-skills

AI agent skills for Unity, mirrored from
[Unity-Technologies/skills](https://github.com/Unity-Technologies/skills) with
**`unity-` prefixed skill names**.

A skill whose name does not already contain `unity` gets a `unity-` prefix, so
`ui-uitk` becomes `unity-ui-uitk` and `localization` becomes `unity-localization`.
This keeps the names from colliding with skills from other collections and makes it
obvious to an agent which skills are Unity-specific.

## Install

```bash
npx skills add keijiro/unity-skills
```

Works with Claude Code, GitHub Copilot, Cursor, Cline and
[50+ other agents](https://skills.sh).

## Available skills

<!-- BEGIN SKILLS -->
| Skill | Description |
|---|---|
| `levelplay-unity-integration` | Integrates LevelPlay mediation into a Unity game and proposes where ads belong. |
| `localize-unity-project` | Sets up Unity Localization, including locales, String and Asset Tables, and CJK fonts. |
| `new-unity-project` | Guides creating a new Unity project, from concept, platforms, and monetization to source control and packages. |
| `unity-analyze-profiler-captures` | Investigates why a Unity game or Editor is slow from Profiler captures: finds hitching frames and traces the CPU or GPU hot path to the code. |
| `unity-build-gtk` | Builds graph tools with Unity Graph Toolkit (GTK) on 6.6+, state machines on 6.7+, and importers for runtime assets. |
| `unity-build-live-game` | Builds and operates a live game backend on Unity Gaming Services. |
| `unity-build-multiplayer-game` | Builds Unity online multiplayer, from matchmaking to gameplay sync. |
| `unity-cli` | Controls Unity Editors and projects from the command line, including a running Editor. |
| `unity-configure-2d-pixel-perfect` | Sets up, diagnoses, and fixes pixel perfect 2D rendering with PixelPerfectCamera in URP or Built-in. |
| `unity-craft-game-floors` | Makes a Unity game playable and finished: core loop, art style, lighting, juice, sound, menus, saves, look scoring. |
| `unity-create-2d-physics` | Creates and fixes Unity 2D physics in both systems, 2D Physics Core and the legacy Rigidbody 2D system. |
| `unity-create-tile-palette-or-rule-tiles` | Creates a 2D tile palette from sprites or textures, or makes tiles change based on their neighbours. |
| `unity-create-ui` | Creates, edits, and explains Unity game and editor UI in UI Toolkit, uGUI, or IMGUI, matching the framework the project already uses. |
| `unity-create-xr` | Sets up a Unity project for XR. Use when user asks for XR, OpenXR, Quest graphics or XR rig. |
| `unity-edit-terrain` | Edits Unity terrain: sculpts heights, paints layers, places trees and grass, cuts holes and changes settings. |
| `unity-fix-3d-physics-collisions` | Diagnoses and fixes 3D PhysX collision, trigger, and raycast problems. |
| `unity-generate-editor-search-query` | Generates Unity Search queries and opens the Search window to find assets or scene objects. |
| `unity-implement-in-app-purchases` | Implements, configures, and debugs Unity In-App Purchases, including subscriptions, receipt validation, and direct-to-customer payments via Stripe or Coda. |
| `unity-import-and-optimize-cad-models` | Imports and optimizes CAD models and point clouds with Asset Transformer Toolkit (Pixyz). |
| `unity-initialize-ai-navigation` | Sets up and configures Unity AI Navigation, including NavMesh surfaces, agents, obstacles, and links. |
| `unity-instrument-game-telemetry` | Adds telemetry events to a Unity game with the Insights Events package, covering retention, level difficulty and economy balance. |
| `unity-light-scene` | Sets up, repairs and restyles the lighting of a Unity scene, from the first lights and bake to a new mood or lighting that changes over time. |
| `unity-manage-cloud-build` | Sets up Unity Build Automation build targets and diagnoses failed or slow cloud builds. |
| `unity-manage-sprite-atlas` | Manages SpriteAtlas assets through a prebuild pipeline, covering master and variant atlases, packing settings, and platform overrides. |
| `unity-migrate-birp-to-urp` | Plans, executes, and troubleshoots migration from the Built-in Render Pipeline to URP. |
| `unity-optimize-audio` | Optimizes audio memory, CPU cost, and playback quality through import settings and mixer configuration. |
| `unity-optimize-text-mesh-pro` | Optimizes TextMeshPro rendering, memory, and font setup, including font asset stacks, fallback atlases, SDF quality, and worldspace text. |
| `unity-optimize-web` | Optimizes Unity WebGL and WebGPU builds for smaller downloads, faster loading, and smoother browser performance. |
| `unity-package-management` | Adds, removes, upgrades, and finds Unity (UPM) packages from outside the Editor. |
| `unity-pipeline` | Drives a running Unity Editor or dev Player to compile, run tests, run C#, method-reload code, enter Play Mode and capture screenshots. |
| `unity-project-auditor-fixes` | Runs a Project Auditor scan on a Unity project and fixes the reported issues in small, reviewable batches. |
| `unity-route-audio-to-mixer-groups` | Routes Audio Sources into existing Audio Mixer Groups, classifying each source by what it plays. |
| `unity-setup-vivox-voice-chat` | Adds and configures in-game voice and text chat with Unity Vivox. |
| `unity-shader-graph-create-custom-node` | Generates custom Shader Graph nodes from HLSL code by reflection. |
| `unity-sprite-editor` | Edits sprite rectangles, names, borders, pivots, outlines, and slicing in a texture's import data by generating C# Editor scripts. |
| `unity-sprite-segment-3x3grid` | Segments a Sprite texture into a 3x3 grid and outputs a pattern of cells matching the center cell's color. |
| `unity-transform-cli` | Drives the Asset Transformer SDK (Pixyz) with Transform CLI, outside the Unity Editor. |
| `unity-urp-postprocessing` | Sets up, configures, and debugs URP post-processing with the Volume framework. |
| `unity-validate-urp-render-graph-renderer-feature` | Reviews a Unity 6 URP ScriptableRendererFeature that uses the Render Graph API, checking resource wiring, material binding, execution structure, and best practices. |
<!-- END SKILLS -->

## How this repository works

`skills/`, `LICENSE.md` and `UPSTREAM.md` are **generated** by
`tools/sync_upstream.py`. Editing them here has no effect — the next sync
overwrites them. To change what a skill does, send a PR
[upstream](https://github.com/Unity-Technologies/skills).

A [GitHub Actions workflow](.github/workflows/sync-upstream.yml) checks upstream
once a day and pushes any difference straight to `main`. You can also run it
on demand from the Actions tab. The upstream commit currently mirrored is
recorded in [UPSTREAM.md](UPSTREAM.md).

### What the sync changes

Renaming a skill means more than renaming its folder. All three of these have to
agree, or agents end up chasing names that no longer exist:

1. **The folder name** — `skills/ui-uitk` → `skills/unity-ui-uitk`
2. **The `name:` field** in the skill's `SKILL.md` frontmatter
3. **Cross-references from other skills** — the routing table in `unity-ui` points
   at `unity-ui-uitk` / `unity-ui-ugui` / `unity-ui-imgui`, and
   `unity-tilemap-ruletile-createfromsegment` depends on
   `unity-sprite-segment-3x3grid`, named in its prose and in its C# comments

Names without a hyphen are handled more carefully. `ui` is indistinguishable from
the UXML namespace prefix in `<ui:UXML xmlns:ui="UnityEngine.UIElements">`, and
`localization` is just an English word, so those are only rewritten where the text
is unambiguously a skill reference: inside backticks, inside `**bold**`, inside
`(parentheses)`, in a `skills/`-prefixed path, or immediately before the word
`skill`/`skills`. If upstream adds a single-word skill name that is not on the
allowlist, the sync **fails** instead of guessing.

The sync also **quotes a `description:` that is not valid YAML**. Upstream writes
several as plain scalars containing `": "`, which is a YAML syntax error — for
example `Primary scope: OnCollisionEnter / OnTriggerEnter not firing`. Installers
silently skip those skills, so four of the 31 never install from upstream. Wrapping
the value in single quotes fixes it without changing a character of the text.

### Guardrails

Because the workflow pushes to `main` unattended, the sync refuses to write
anything — leaving CI red rather than committing something broken — if:

- a skill folder has no `SKILL.md`, or its `name:` disagrees with its folder name
- upstream adds a single-word skill name that is not on the allowlist
- two skills would end up with the same name after renaming
- upstream reports no skills at all

After generating, `--check` re-reads the result: it parses every frontmatter with a
real YAML parser and scans for any cross-reference still pointing at an
un-prefixed upstream name.

### Running it locally

```bash
python3 tools/sync_upstream.py --dry-run   # print the rename mapping, write nothing
python3 tools/sync_upstream.py             # regenerate
pip install pyyaml
python3 tools/sync_upstream.py --check     # validate the generated tree
```

> [!NOTE]
> GitHub disables `schedule` triggers on a public repository after 60 days with no
> activity, and emails the owner. Any commit, or one manual run from the Actions
> tab, re-enables it.

## License

Unity Companion License, inherited from upstream. See [LICENSE.md](LICENSE.md).
