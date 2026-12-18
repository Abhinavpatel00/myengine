# Machina

Working name for a Machinery-inspired, data-oriented, hot-reloadable 3D game
engine written in C11 on `mu_lib` and Vulkan 1.3.

**Status: planning complete — implementation not started.**

## Start here

| Document | What it covers |
|---|---|
| [`PLAN.md`](PLAN.md) | Master plan: locked decisions, architecture, module rules, formats, phases, acceptance criteria, AI workflow |
| [`AGENTS.md`](AGENTS.md) | Engine-specific coding rules for humans/AI; points to `mu_lib`'s contract |
| [`docs/research/data-model-alternatives.md`](docs/research/data-model-alternatives.md) | Truth-lite vs reflected structs vs full Truth; cost tables and Phase 0 benchmark spike |
| [`docs/research/renderer-extensibility.md`](docs/research/renderer-extensibility.md) | Can users write their own pipeline? Layered RHI / frame graph / pass library / public pipeline API; costs |
| [`docs/research/creation-graphs-alternatives.md`](docs/research/creation-graphs-alternatives.md) | Creation graph representations, scope (GPU authoring first), execution/caching, costs |
| [`docs/research/shader-toolchain-alternatives.md`](docs/research/shader-toolchain-alternatives.md) | Slang vs Shokado/Bento for creation graphs; spike plan and decision rule |

`third_party/mu_lib/AGENTS.md` is the binding C coding contract once `mu_lib`
is fetched. `third_party/mu_lib/.agent-map` is the codebase navigation map.

## Short version of the plan

- **Three processes**: editor (authoring, Nuklear UI), runtime (fixed 60 Hz
  sim, rendering), cooker (asset import/compile). Play launches the runtime as
  a separate process over a Unix-socket IPC protocol with a cooked snapshot.
- **Authoring data model** (Truth-lite or reflected structs, chosen by a
  Phase 0 benchmark spike) is separate from the **custom sparse-set ECS**
  runtime; cook bridges them.
- **Renderer** is layered: opaque Vulkan 1.3 RHI → declarative frame graph →
  public pass library → public C pipeline API. The default pipeline is built
  only with public headers (CI-enforced); native Vulkan is a documented escape
  hatch.
- **Shaders** compile at cook time only; Phase 0 spikes Slang vs
  Shokado/Bento behind one `mn_shader` interface; raw shaders and graph-generated
  shaders share the path.
- **Creation graphs** author materials/shaders/effects first (Phase 5); full
  graph-defined asset cooking comes later.
- **Hot reload** applies to the game module first (`mn_game_*` ABI), with all
  persistent state engine-owned; engine plugins later.
- **Phases 0–7**: foundations/spikes → editor + Play vertical slice → frame
  graph/PBR → public pipeline extensibility → forward+/bindless → creation
  graphs → animation/physics/audio/saves → collaboration/modding/Windows.

## Open items before shipping

- Resolve `mu_lib` licensing (the repository currently has no LICENSE file).
- Run the Phase 0 data-model and shader-backend spikes; record decisions in
  `docs/architecture/adr/`.

## Rebuilding research docs

The `docs/research/` files are standalone analyses; they are reference material
for the plan, not implementation specs. Update them only when a spike produces
new evidence.
# myengine
# myengine
