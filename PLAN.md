# Machina — Game Engine Plan

Working name: **Machina** (`mn_` prefix). Target: a Machinery-inspired,
data-oriented, hot-reloadable game engine with a first-class editor, a public
renderer pipeline API, creation graphs, and a cooked asset pipeline.

Audience: an AI coding agent (or a small team) implementing the engine phase by
phase. This document is the source of truth for scope, architecture, decisions,
and acceptance criteria. Read it fully before writing code.

Companion documents (read when the phase needs them):

- `docs/research/data-model-alternatives.md`
- `docs/research/creation-graphs-alternatives.md`
- `docs/research/renderer-extensibility.md`
- `docs/research/shader-toolchain-alternatives.md`
- `third_party/mu_lib/AGENTS.md` (coding contract for all C code)
- `third_party/mu_lib/.agent-map` (where to look in `mu_lib`)

Status of this plan: decisions locked unless marked **SPIKE** or **DEFERRED**.
Changing a locked decision requires an ADR in `docs/architecture/adr/` and user
approval.

---

## 0. Executive summary

Machina is a C11 engine built on `mu_lib`, Vulkan 1.3, SDL3 (behind our own
platform layer), Nuklear (editor UI), and a hot-reloaded game module. It follows
Machinery's best idea — one authoritative, memory-based authoring data model
that makes editor features generic — while improving on Machinery's weak spots:
simpler code, a public renderer pipeline API (Unity SRP-style) instead of a
closed renderer, a smaller hot-reload surface, modern bindless Vulkan, and
AI-friendly tests/docs.

The engine is split into three processes:

1. **Editor** — authoring, viewport, panels, undo, asset import, play control.
2. **Runtime** — the game; fixed 60 Hz simulation, rendering, audio; launched
   by the editor for Play.
3. **Cooker** — asset import/compile, run by the editor or CI.

The authoring data model is **not** the runtime world. At Play, the editor
cooks the scene into packed runtime data; the runtime builds a custom sparse-set
ECS world. The runtime never reads the authoring database. This split keeps the
editor generic and the frame loop data-oriented.

The renderer is layered: RHI (Vulkan) → frame graph → public pass library →
public C pipeline API. The default pipeline is implemented **only** with public
headers and is built in CI alongside a custom pipeline sample. Users can add
passes, replace the whole pipeline, or drop to a documented Vulkan escape hatch.
Creation graphs author materials/effects first; full graph-defined asset
cooking comes later.

---

## 1. Vision, goals, non-goals

### 1.1 Vision

A small, fast, fully extensible 3D engine where:

- The editor is a real tool, not a demo: hierarchy, inspector, viewport,
  gizmos, asset browser, undo/redo, profiler, pipeline settings, graph editor.
- Gameplay is C, hot-reloaded, with state preserved across rebuilds.
- Rendering is not a black box: the default pipeline is a client of the public
  API; users can write their own pipeline or raw Vulkan pass.
- Data is generic: scenes, assets, materials, and creation graphs share one
  authoring model, one undo system, one serializer.
- Assets are cooked to packed binary; source data is text and git-friendly.
- Everything is measured: no performance claim without a benchmark; no
  optimization without before/after numbers.

### 1.2 Goals, in priority order

1. **Correct, robust hot reload** — rebuild game code and pipeline code without
   restarting or losing state; failures keep the old module alive.
2. **Simplicity and maintainability** — few layers, explicit ownership, no
   speculative abstraction, small files, documented decisions.
3. **AI-friendliness** — deterministic builds, unit/golden/perf gates, stable
   file layout, explicit acceptance criteria, ADRs.
4. **Editor UX** — a usable editor with the full panel set from Phase 2.
5. **Performance** — data-oriented ECS, SoA, arenas, jobs, bindless rendering,
   GPU-driven culling; measured against budgets.
6. **Extensibility** — public RHI/frame graph/pass/pipeline APIs; game modules
   and (later) plugins; raw shader authoring; creation graphs.
7. **Cross-platform** — Linux first, Windows later behind the platform layer.
8. **Collaboration path** — authoring changes are recorded as
   `(object, property, old, new)` so real-time collaboration is possible later.
9. **Modding/plugins** — stable game API first, engine plugins later.
10. **Asset pipeline flexibility** — fixed importers first, creation-graph
    cooking later.

### 1.3 Non-goals for v1 (do not build yet)

- Scripting VM (Lua/Wren/JS/WASM). Gameplay is C hot reload.
- macOS/web support.
- Real-time collaboration (design for it; implement later).
- Full The Truth thread-safety/replication.
- Engine-wide plugin DLLs (game module first; plugins later).
- Skeletal animation, rigid-body dynamics (later phases).
- Runtime shader compilation in shipping builds (cook-time only).
- Custom docking UI (fixed layout + resizable splits).
- Raw Vulkan as the primary API (escape hatch only).
- Full creation-graph asset cooking (GPU/material graphs first).

### 1.4 Improvements over Machinery

| Machinery pain | Machina improvement |
|---|---|
| Closed renderer; pipeline changes are engine work | Public pipeline/pass API; default pipeline dogfoods it; custom pipelines in C; raw escape hatch |
| Large plugin/hot-reload surface | Game module first, state owned by the engine, reload stress-tested; plugins later |
| Heavy data model with unresolved scaling questions | Truth-lite (or reflected structs) chosen by a measured spike; runtime cooks to a separate ECS |
| Creation graphs and assets tightly coupled | Creation graphs scoped to GPU/material authoring first; fixed importers + cooked binary; full graph cooking later |
| Build/tooling complexity | CMake+Ninja presets, pinned FetchContent, one-button scripts, full CI gates |
| Hard-to-follow codebase | Module boundaries, ADRs, small files, `mu_lib` contract, AI workflow |
| Vulkan complexity exposed unevenly | Opaque RHI + validation + frame graph + documented escape hatch |

---

## 2. Locked decisions

| Area | Decision |
|---|---|
| Name / prefix | Machina / `mn_` |
| Language | C11 (`-std=c11`), no C++ in engine except shader backends behind a C interface |
| License | MIT for engine code (see §24 for `mu_lib` license open question) |
| Platforms | Linux first; Windows later; macOS out of scope |
| Window/input | SDL3 behind `mn_platform`; `mu_input` for actions |
| Graphics | Vulkan 1.3, opaque RHI, documented native escape hatch |
| Editor UI | Nuklear; fixed layout + resizable splits + tabs |
| Data model | **SPIKE**: Truth-lite vs reflected structs; measured, then chosen |
| References | Typed IDs primary; path references as a separate property type |
| Runtime ECS | Custom sparse-set ECS (not `mu_ecs`) |
| Frame | Fixed 60 Hz simulation + render interpolation |
| Hot reload | Game module first; engine plugins later |
| Renderer API | Layered public pipeline API; default pipeline public-only; frame graph declarative + raw pass |
| Pipeline authoring | C API first; data-composed pipeline assets later |
| Shaders | **SPIKE**: Slang vs Shokado/Bento; cook-time compilation; raw shaders allowed |
| Creation graphs | Representation follows data-model spike; GPU/material authoring first; full data pipeline later |
| Assets | Fixed importers + cooked binary; text source + binary cooked |
| Build | CMake + Ninja presets; FetchContent from source, pinned |
| Physics | Kinematic + queries first; dynamics later |
| Animation | Transform-only first; skeletal later |
| Audio | `mu_audio` (miniaudio) |
| Jobs | `mu_task_scheduler` + `mu_thread_system` |
| Play mode | Separate runtime process; snapshot at Play; restart to apply |
| IPC | Unix domain socket + length-prefixed binary protocol |
| Editor game code | Editor loads full game module for schemas/inspectors/hooks; no sim systems |
| Testing | Unit + golden images + validation + sanitizers + perf gates |
| Phase 1 demo | Editor + Play vertical slice |

---

## 3. Architecture at a glance

### 3.1 Processes

```
┌────────────────────────────┐         Unix socket         ┌─────────────────────────┐
│ Editor process             │◄───────────────────────────►│ Runtime process         │
│ - Nuklear UI               │  play/pause/step/stop       │ - fixed 60 Hz sim       │
│ - authoring data model     │  logs/stats/selection       │ - custom ECS world      │
│ - viewport (own renderer)  │                             │ - renderer + audio      │
│ - asset import / cook      │                             │ - game module (.so)     │
│ - game module (schemas)    │                             │ - game module (systems) │
└─────────────┬──────────────┘                             └─────────────┬───────────┘
              │ cooks scene snapshot                                    │ loads
              └──────────────────────► cache/play/snapshot.mnscn ◄──────┘
```

- The editor renders its viewport with the same renderer code, in its own
  process.
- Play cooks a snapshot, launches the runtime, connects IPC, and controls it.
- The runtime is a separate executable; stopping it discards the runtime world.
- The cooker is a library used by the editor and a CLI for CI.

### 3.2 Layers and dependency rule

```
Layer 4   mn_editor              mn_runtime
Layer 3   mn_cook                mn_render          (may use layers 2, 1, 0)
Layer 2   mn_data  mn_ecs  mn_assets                 (may use layers 1, 0)
Layer 1   mn_platform                                (may use layer 0)
Layer 0   mn_core
apps/     machina_editor  machina_cooker  machina_runtime (link layers 3 and below)
```

Rules:

- Dependencies point downward only. No cycles. `mn_core` knows nothing about
  rendering/data/editor.
- Peer exceptions: `mn_cook` uses `mn_data` + `mn_ecs` + `mn_assets`;
  `mn_render` uses `mn_assets`; `mn_editor` and `mn_runtime` may use any layer
  at 3 or below.
- `mn_data` and `mn_ecs` do not depend on each other; `mn_cook` bridges them.
- `mn_assets` does not depend on `mn_data` or `mn_ecs`.
- `mn_editor` and `mn_runtime` do not link each other; `mn_cook` is never
  linked into the runtime.
- `mn_render` does not depend on the editor or runtime.
- Public game ABI lives in `engine/game_api/include/` and depends only on
  `mn_core` types + opaque handles.
- Public renderer API headers are separate from internal renderer headers.
- No Vulkan types in public headers except the explicit `mn_rhi_native_*`
  escape hatch returning `void *`.

### 3.3 Authoring → cook → runtime

```
Authoring data model (editor, main thread)
  objects, properties, references, changes, undo
        │
        │ cook (worker threads allowed)
        ▼
Packed scene + asset blobs (binary, versioned)
        │
        │ load in runtime
        ▼
Custom sparse-set ECS world (SoA component tables)
  entities, components, hierarchy, systems
        │
        ▼
Fixed 60 Hz simulation → render list → frame graph → GPU
```

- The editor can render a preview directly from the authoring model or from a
  cooked preview world; use the cooked preview world for consistency.
- The runtime never links the editor data model implementation (except shared
  serialization types).
- Hot reload of game code preserves the ECS world and authoring data; module
  statics are not persistent state.

### 3.4 Frame pipeline (runtime)

```
[1] BEGIN FRAME        reset frame arena, swap frame index
[2] INPUT              platform events -> mu_input snapshot
[3] TIME               accumulator -> N fixed steps (max 5) + alpha
[4] SIMULATE (xN)      game systems, kinematic physics, animation (later)
[5] TRANSFORMS         hierarchy propagation, previous/current, dirty bits
[6] CULL + LOD         frustum culling, relevance buckets
[7] RENDER LIST        build 64-bit sorted draw packets
[8] FRAME GRAPH        passes, barriers, transient aliasing, submit
[9] AUDIO              mix/update (later)
[10] PRESENT
[11] END FRAME         stats, profile flush, arena rewind
```

Editor frame is different: Nuklear input/UI, viewport render, asset hot reload,
IPC poll, autosave; it does not run game simulation.

---

## 4. Repository and build

### 4.1 Directory layout

```
machina/
  CMakeLists.txt
  CMakePresets.json
  LICENSE
  README.md
  AGENTS.md                      # engine-specific rules + pointer to mu_lib/AGENTS.md
  docs/
    PLAN.md                      # this document
    research/                    # alternatives/cost docs
    architecture/
      adr/                       # architecture decision records
      ecs.md, rhi.md, ...        # deep specs as they stabilize
  engine/
    core/            include/ src/
    platform/        include/ src/
    data/            include/ src/
    ecs/             include/ src/
    assets/          include/ src/
    cook/            include/ src/
    render/
      rhi/           include/ src/
      frame_graph/   include/ src/
      passes/        include/ src/
      pipeline/      include/ src/
      shader/        include/ src/
      graph/         include/ src/
    editor/          include/ src/
    runtime/         include/ src/
    game_api/        include/          # public ABI only
  apps/
    editor/main.c
    runtime/main.c
    cooker/main.c
  samples/
    game/                             # sample game module
    custom_pipeline/                  # public-API-only pipeline sample
    scene/                            # sample project/assets
  tests/
    unit/
    golden/
    bench/
    fuzz/
  third_party/                        # FetchContent cache/pins; no edits
  tools/
    build.sh, test.sh, run_editor.sh, cook.sh, format.sh
```

- Engine modules expose `include/mn_<module>.h` plus subheaders; internals in
  `src/`.
- Public game ABI: `engine/game_api/include/mn_game_api.h`.
- Public renderer API: `engine/render/pipeline/include/` and
  `engine/render/passes/include/`; internal RHI headers are not public.
- Tests mirror module names: `tests/unit/test_ecs.c`, `test_data.c`, etc.

### 4.2 Build targets

| Target | Type | Contents |
|---|---|---|
| `mn_core` | static lib | context, memory, log, time, files, strings, math wrappers, jobs, profile |
| `mn_platform` | static lib | SDL3 window/input, dynamic lib, file watcher, IPC |
| `mn_data` | static lib | authoring model (spike winner), undo, serialization |
| `mn_ecs` | static lib | sparse-set ECS, hierarchy, cook target |
| `mn_assets` | static lib | importers, cooked format, asset DB, dependency graph |
| `mn_cook` | static lib | authoring data → packed scene/asset blobs; snapshot cook |
| `mn_render` | static lib | RHI, frame graph, pass library, pipeline API, shader interface, creation graphs |
| `mn_editor` | static lib | Nuklear shell, panels, gizmos, play client |
| `mn_runtime` | static lib | frame loop, systems, game module host |
| `mn_game_api` | interface | public ABI headers |
| `machina_editor` | executable | editor app |
| `machina_runtime` | executable | runtime app |
| `machina_cooker` | executable | cook CLI |
| `machina_tests` | executable | unit tests |
| `game_sample` | shared lib | sample game module |
| `custom_pipeline` | sample | public-API-only pipeline |
| `golden_tests` | executable | headless render tests |

### 4.3 Third-party dependencies

All fetched from source and pinned (FetchContent with exact tags/commits;
submodule fallback for offline builds):

| Dependency | Use | Notes |
|---|---|---|
| `mu_lib` | containers, ECS primitives, math, jobs, input, audio, profile, save | vendor/pin; **license missing — see §24** |
| SDL3 | window, events, gamepad | build from source |
| Nuklear | editor UI | single header |
| cgltf | glTF 2.0 import | single header |
| stb_image | PNG/JPG import | single header |
| miniaudio | audio device + WAV/OGG decode | via `mu_audio` |
| Shokado | shader compiler candidate | pin `0.1.1-alpha` or later |
| Slang | shader compiler candidate | pin release; spike only until chosen |
| glslang | emergency shader fallback | pin release |
| Vulkan-Headers / Volk | Vulkan headers/loader | driver remains system-provided |
| yyjson | text JSON read/write | optional; wrap in `mn_json` |

- CMake option `MN_SHADER_BACKEND=SHOKADO|SLANG|GLSL` (spike builds both).
- FetchContent cache dir configurable; CI caches it.
- No edits in `third_party/`; patches go through a documented patch file or an
  upstream PR.
- Vulkan **driver** cannot be fetched; document the minimum (Vulkan 1.3,
  lavapipe for CI).

### 4.4 CMake presets and flags

Presets: `linux-debug`, `linux-release`, `linux-asan`, `linux-ubsan`,
`linux-tsan` (jobs), `linux-bench`, `windows-*` later.

Correctness profile (per `mu_lib/AGENTS.md`):

```
-std=c11 -O2 -Wall -Wextra -Werror -fno-strict-aliasing
```

Release/bench profile:

```
-std=c11 -O3 -march=native -Wall -Wextra -Werror
```

- No global `-ffast-math`; use `mu_fast_math.h` or intrinsics with a stated
  error budget.
- Sanitizers: `-O1 -g -fsanitize=address,undefined -fno-omit-frame-pointer`;
  TSan for job-system tests.
- `MN_VULKAN_VALIDATION=ON` in debug.
- `MN_BUILD_EDITOR`, `MN_BUILD_TESTS`, `MN_BUILD_GOLDEN`, `MN_BUILD_BENCH`.
- One-button wrappers in `tools/`.

### 4.5 Naming and file conventions

- Functions: `mn_snake_case`; types: `MnPascalCase`; macros/constants:
  `MN_UPPER_SNAKE`; enums: `MN_ENUM_VALUE` or `MnEnumValue` (pick one and keep
  it consistent; recommended `MN_` for enum constants).
- Files: `mn_<module>_<thing>.c/h`; public headers under `include/`.
- Fixed-width types in data/serialized structs (`uint32_t`, `int64_t`, etc.).
- Hot structs ≤ 16 B by value; larger structs by `const T*`; spans by
  `(ptr, count)`.
- Comments explain *why*, not *what*. No dead code, no commented-out blocks.
- One module = one directory; no cross-module private includes.

### 4.6 `mu_lib` integration notes

`mu_lib` is vendored at `third_party/mu_lib`. Its `AGENTS.md` is the coding
contract; this section only records how the engine consumes it.

- Include the umbrella `mu.h` in engine TUs; include opt-in headers directly:
  - `mu/mu_task_scheduler.h` + `mu/mu_thread_system.h` (not in the umbrella).
  - `mu/mu_audio.h` with `MU_AUDIO_IMPLEMENTATION` in exactly one TU
    (`mn_audio.c`), and miniaudio on the include path.
  - `mu/mu_bench.h` only in benchmark TUs (it defines `main`).
  - `mu/mu_rand.h` directly if its RNG is used (not in the umbrella).
  - `mu/mu_ecs.h` is **not** used; Machina has its own sparse-set ECS.
- Compile `mu.c` once in `mn_core` for the modules with out-of-line
  implementations (`mu_bitset`, `mu_bulk_storage`, `mu_chunked_array`,
  `mu_id_pool`, `mu_multi_index`, `mu_sparse_set`, `mu_offset_allocator`,
  `mu_profile`). Compile `mu_profile.c` once if using the profile timeline.
- Follow the AGENTS.md build profiles, benchmark methodology, alignment rules,
  and sanitizer matrix. Do not add `-D_POSIX_C_SOURCE=199309L`; `mu_macros.h`
  defines `_POSIX_C_SOURCE 200809L`, so include a `mu` header before libc.
- Treat `mu/*.h` as read-only; small reusable additions go upstream or into a
  documented patch, not silent edits.
- Resolve the `mu_lib` license before distribution (see §24).

---

## 5. Core runtime

### 5.1 Engine context

One explicit context per process; no mutable globals beyond the context.

```c
typedef struct MnEngine {
    MnAllocator allocator;
    MnLog log;
    MnJobs jobs;
    MnPlatform platform;
    MnData *data;          /* editor only */
    MnAssets assets;
    MnRender *render;
    MnEcs *ecs;            /* runtime/preview */
    MnProfile profile;
    MnFrameArena frame_arena;
    MnConfig config;
    /* ... */
} MnEngine;

bool mn_engine_init(MnEngine *e, const MnEngineDesc *desc);
void mn_engine_frame(MnEngine *e);
void mn_engine_shutdown(MnEngine *e);
```

- Init failures are fatal with a clear log (no half-initialized engine).
- Subsystems expose `init/frame/shutdown`; order is explicit in `mn_engine`.
- The editor and runtime have different subsystem sets; share core/render/assets.

### 5.2 Memory

- One allocator strategy per region; no scattered `malloc` in hot code.
- Frame arena reset at end of frame; scratch arenas per job; persistent arena
  for project/session data; pools/handles for entities/assets.
- Use `mu_frame_allocator.h`, `mu_scratch.h`, `mu_arena`/`mu_allocators.h`,
  `mu_bulk_storage.h`, `mu_id_pool.h`, `mu_slab.h`, `mu_offset_allocator.h`.
- Every allocation path is named and tracked (`mu_alloc_stats.h`); editor
  profiler shows memory by subsystem.
- No allocation in the simulation/render hot path; assert on arena overflow.

### 5.3 Logging, errors, asserts

- `mn_log` wraps `mu_log.h`: levels (trace/debug/info/warn/error/fatal),
  categories (`core`, `platform`, `data`, `ecs`, `assets`, `render`, `editor`,
  `runtime`, `game`), timestamps, file/line, optional callback for editor
  console.
- Fallible boundaries return `MnResult` (`MN_OK`, `MN_ERR_IO`, `MN_ERR_PARSE`,
  `MN_ERR_VERSION`, `MN_ERR_OOM`, `MN_ERR_INVALID`, `MN_ERR_UNSUPPORTED`).
- Internal invariants use `MN_ASSERT`/`MU_ASSERT` (debug only). Setup failures
  are fatal where they happen; no defensive null checks that cannot fire.
- User-authored data (scenes, graphs, shaders, assets) never asserts; it
  returns errors with source location and object/node ID.

### 5.4 Time, files, strings, math

- Time: `mu_time.h` steady clock; `mn_time_now_ns`, `mn_time_sleep_ms`.
- Files: `mu_files.h` (atomic write, mmap read); project paths resolved through
  `mn_platform`; no raw relative paths in engine code.
- Strings: `mu_string.h`, `mu_intern.h`; interned names for type/property/asset
  keys; stable hashes for IDs.
- Math: `mu_math.h`, `mu_geom.h`, `mu_camera.h`, `mu_ccd.h`; wrap only where the
  engine needs a stable type (`MnVec3` alias of `mu_vec3` is acceptable).
- RNG: `mu_pcg.h` seeded per system; deterministic in simulation.

### 5.5 Jobs and threading

- `mu_task_scheduler.h` + `mu_thread_system.h` (include directly; not in
  `mu.h`). Init with `cores - 1` workers (configurable).
- Main thread owns the frame; jobs for culling, animation sampling, asset
  import, cooking, and later parallel command recording.
- Rules: one writer per table/range; no shared mutable state without a counter;
  thread-local output buffers; deterministic reduction order where simulation
  cares.
- `mu_sched_parallel_for` for range work; `mu_sched_counter` for dependencies;
  `mu_sched_wait_idle` at phase boundaries.
- Render recording is main-thread in Phase 1; RHI is designed for per-thread
  command pools so parallel recording can be added later.
- TSan preset runs job-system tests; no data races accepted.

---

## 6. Platform layer

### 6.1 SDL3 window and events

- `mn_platform_init` initializes SDL video/events/gamepad; no SDL types in
  public engine headers.
- Window: title, size, DPI, resizable, fullscreen, Vulkan surface creation;
  recreate swapchain on resize.
- Events: quit, resize, focus, keyboard, mouse, wheel, text, gamepad; pushed
  into `mu_input` and editor input router.
- Headless mode for CI/golden tests (no window, offscreen swapchain).

### 6.2 Input

- `mu_input.h` is the device-agnostic layer. Write an SDL3 backend:
  map `SDL_Scancode` to logical slots once at startup; push key/mouse/pad
  events with timestamps; sample per frame.
- Action maps are data (`.input` asset or project settings): named actions,
  bindings, deadzones, chords later.
- Editor and runtime use separate input contexts; editor UI captures input
  first (Nuklear), then viewport, then game (runtime only).

### 6.3 Dynamic libraries and hot reload

- `mn_dynlib_open/close/symbol` wraps `dlopen`/`dlsym`/`dlclose` (Windows
  `LoadLibrary` later).
- Hot reload copies each build to a unique path
  (`cache/hotreload/game_<n>.so`) to defeat `dlopen` path caching; loads with
  `RTLD_NOW | RTLD_LOCAL`; on success calls new init, swaps API, then unloads
  the old library after no callbacks remain.
- File watcher debounces 150 ms and waits for size stability before loading.
- Failure keeps the old module; error is logged to the editor console.

### 6.4 File watcher

- Linux: inotify (or a small polling fallback); Windows: ReadDirectoryChangesW
  later.
- Watches project source dirs (`assets/`, `game/`), not `cache/`.
- Emits events: created/modified/deleted/renamed with path + timestamp.
- Debounce and coalesce; never reload on editor's own writes (ignore cache).

### 6.5 IPC (editor ↔ runtime)

- Unix domain socket, created by the editor (listening) at
  `cache/ipc/runtime-<pid>.sock`; path passed to the runtime via CLI.
- Length-prefixed binary messages, little-endian:

```c
typedef struct MnIpcHeader {
    uint32_t magic;     /* 'MNIP' */
    uint16_t version;   /* 1 */
    uint16_t type;      /* MnIpcType */
    uint32_t size;      /* payload bytes */
    uint32_t crc;       /* CRC32C of payload, 0 = none */
} MnIpcHeader;
```

- Message types: `HELLO`, `WELCOME`, `PLAY_STATE`, `LOG`, `STATS`, `SELECTION`,
  `CAMERA`, `PING`, `PONG`, `SHUTDOWN`, `ERROR`.
- Handshake: runtime connects, sends `HELLO` with build id + protocol version;
  editor replies `WELCOME` or closes with an error log.
- Editor sends play/pause/step/stop; runtime sends state changes, logs, frame
  stats (CPU/GPU ms, entity count), optional selection.
- Non-blocking poll in the editor frame; buffered reads/writes; max message
  size enforced; version mismatch is a clean error.
- Protocol is versioned; additive changes only within v1; tests cover partial
  reads, bad magic, bad CRC, oversized messages, disconnect.

---

## 7. Authoring data model

### 7.1 Requirements

See `docs/research/data-model-alternatives.md` for the full analysis. Summary:

- Stable IDs, typed properties, references/sub-objects, arrays.
- Generic inspector, undo/redo, clone/copy-paste, serialization.
- Dependency tracking; broken-reference detection.
- Game-module types registered at load; data survives reload.
- Editor budgets: 60 fps with 10k objects, open scene < 250 ms, property set
  < 1 ms, undo < 1 ms, spawn/destroy 10k < 50 ms, cook 10k < 500 ms.

### 7.2 Phase 0 spike (hard gate)

Implement two prototypes behind one `MnAuthoring` interface:

1. **Truth-lite**: object table + type schemas + property offsets + change
   records + references/sub-objects.
2. **Reflected structs**: plain C structs + static reflection metadata + ECS
   storage + snapshot/diff undo.

Same scene (10k objects, 8 types, hierarchy, references, strings, arrays,
100 graph-like nodes with variable pins). Same benchmark harness
(`mu_bench.h`). Workloads and budgets are in the research doc.

Decision rule:

- Both pass → choose **Truth-lite** (generic graphs/undo/collab path).
- Only reflected passes → choose **reflected structs** + a dynamic property side
  table for creation graphs.
- Both fail → profile/fix; do not proceed until budgets pass.
- Record results in `docs/research/data-model-spike-results.md` and an ADR.

### 7.3 Common authoring interface

The editor, cooker, and serializer must not care which implementation wins.

```c
typedef struct MnObjectId { uint64_t v; } MnObjectId;  /* 0 = invalid */

typedef struct MnAuthoring {
    MnObjectId (*create)(MnAuthoring *a, MnTypeId type);
    void       (*destroy)(MnAuthoring *a, MnObjectId id);
    bool       (*alive)(const MnAuthoring *a, MnObjectId id);

    MnTypeId   (*type_of)(const MnAuthoring *a, MnObjectId id);
    uint32_t   (*property_count)(const MnAuthoring *a, MnTypeId type);
    const MnPropertyDesc *(*property)(const MnAuthoring *a, MnTypeId type, uint32_t index);

    bool (*get)(const MnAuthoring *a, MnObjectId id, MnPropertyId prop, MnValue *out);
    bool (*set)(MnAuthoring *a, MnObjectId id, MnPropertyId prop, const MnValue *in);

    /* change transactions: begin/commit/cancel; undo/redo */
    void (*begin_change)(MnAuthoring *a, const char *label);
    void (*commit_change)(MnAuthoring *a);
    void (*cancel_change)(MnAuthoring *a);
    bool (*undo)(MnAuthoring *a);
    bool (*redo)(MnAuthoring *a);

    /* references */
    uint32_t (*references)(const MnAuthoring *a, MnObjectId id, MnObjectId *out, uint32_t cap);
    uint32_t (*referenced_by)(const MnAuthoring *a, MnObjectId id, MnObjectId *out, uint32_t cap);
} MnAuthoring;
```

- `MnValue` is a tagged union: bool/int/float/vec2/vec3/vec4/color/string/
  object-ref/path-ref/buffer/array/sub-object.
- Property descriptors carry name, type, flags (read-only, hidden, asset-ref,
  entity-ref, min/max, enum), and default.
- All editor edits go through `begin_change`/`commit_change` so undo groups
  drags and multi-edit.
- Game module types register through the same type registry.

### 7.4 Truth-lite design (if chosen)

- Object table: handle table with generations; payload allocated from
  type-sized pools/arenas; contiguous where possible.
- Type registry: stable type ID (hash of name) + schema version; properties
  `{name, type, offset, flags, default}`; variable-size properties (arrays,
  strings, buffers) stored out-of-line with explicit ownership.
- References: typed object IDs; sub-objects are owned IDs; clone walks
  sub-objects recursively and keeps references shared.
- Change record: `{object, property, old_value, new_value, label, transaction}`;
  inverse application for undo; listeners for editor refresh.
- Dependency graph: derived from reference properties; rebuilt on change or
  maintained incrementally; used for broken refs, clone, delete warnings, and
  cooking.
- Serialization: schema-driven text (JSON) + binary; stable key order; type and
  schema version; migration hooks.
- Hot reload: engine owns payloads; game module re-registers schemas; schema
  hash mismatch triggers migration or a clear error.

### 7.5 Reflected structs design (if chosen)

- Component structs are plain C; `MN_REFLECT` metadata lists fields with
  offsets/types/flags; a codegen step or macros produce metadata.
- ECS storage is engine-owned; game module never owns component memory.
- Undo: snapshot changed objects (or per-field diffs) in transactions; cap
  memory with a ring; coalesce drags.
- Dynamic properties (creation graph nodes) use a side table of
  `(node, property_id, MnValue)` or a reflected generic node struct with a
  variable pin array.
- Serialization uses the same metadata; references are tagged fields.
- Hot reload: schema hash per type; layout changes require migration or are
  rejected with a clear error.

### 7.6 IDs, references, paths

- Object IDs: 64-bit `{index, generation}` for scene objects; 128-bit asset
  GUIDs (two 64-bit halves) for files/cross-project references.
- References are typed IDs; a reference property can restrict target type.
- Path references are a separate property type for dynamic lookups (`..`
  owner, sockets, scene-local paths); resolution is explicit and may fail.
- Sub-objects are owned; clone copies them; references are shared.
- Deleting an object with incoming references warns and offers: clear refs,
  reparent, or cancel. Never silently break references.

### 7.7 Undo/redo

- Transaction-based; every editor operation opens a transaction with a label.
- Drag coalescing: one transaction per gizmo drag / slider drag, not per
  mouse move.
- Undo stack per project; memory budget; oldest entries dropped with a warning
  when exceeded.
- Undo must restore selection and object liveness; deleting and undoing
  recreates the same IDs.
- Tests: randomized edit sequences, undo/redo round-trip equals initial state,
  memory bounded.

### 7.8 Serialization

- Text source is authoritative: JSON with stable key order, 2-space indent,
  trailing newline, UTF-8; floats round-trip; 64-bit IDs as hex strings.
- Binary cooked assets are derived; never hand-edited.
- Every document has `format`, `version`, `generator`, and content hash.
- Migration: version ladder per document type; unknown fields preserved when
  possible (forward compatibility).
- See §16 for formats.

### 7.9 Hot reload of types

- Game module registers types on load: name, schema version, properties,
  defaults, editor metadata.
- Engine stores payloads; on reload, re-bind schema offsets; if schema hash
  differs, run migration or refuse with a clear error.
- Never store raw pointers to module memory in engine data.
- Stress test: change a field, reload 100 times, verify data and no leaks.

---

## 8. Custom sparse-set ECS

### 8.1 Entities

```c
typedef struct MnEntity { uint64_t v; } MnEntity;  /* index + generation */
#define MN_ENTITY_NONE ((MnEntity){0})
```

- Index + generation packed in 64 bits; generation increments on destroy;
  stale handles are rejected in debug and ignored in release.
- Entity allocator: free list + generation array; dense live list for
  iteration.
- World owns component storages, entity records, hierarchy, and deferred
  command buffers.

### 8.2 Component storage

- One sparse set per component type:

```c
typedef struct MnComponentStorage {
    MnComponentType type;      /* size, alignment, name, destructor */
    uint32_t *sparse;          /* entity index -> dense index (paged/hash) */
    MnEntity *dense_entities;  /* dense index -> entity */
    uint8_t  *dense_data;      /* dense index * size */
    uint32_t  count, capacity;
} MnComponentStorage;
```

- Sparse map: paged array (`index >> 12` pages) or `mu_sparse_set` for
  membership; choose the paged array for O(1) and low memory; handle growth.
- Dense payloads are contiguous; iteration is cache-friendly.
- Component types registered at startup/game-module load with stable IDs;
  engine components are typed wrappers, game components use generic storage.
- Add/remove are deferred during iteration; immediate outside iteration with an
  explicit flag.

### 8.3 Queries

- Query = list of required component type IDs (+ optional excluded).
- Iterate the smallest dense set; check membership in the others; no
  per-entity virtual calls.
- Optional bitset mask cache for large queries; rebuild on structural change.
- Query results can be iterated directly or appended to an entity list for
  parallel work.
- Tests: add/remove during iteration is deferred; stale entities skipped;
  empty/one-component queries; 10k-entity performance.

### 8.4 Deferred structural changes

```c
typedef struct MnEcsCommands MnEcsCommands;
void mn_ecs_spawn(MnEcsCommands *c, MnEntity *out);
void mn_ecs_destroy(MnEcsCommands *c, MnEntity e);
void mn_ecs_add(MnEcsCommands *c, MnEntity e, MnComponentType t, const void *data);
void mn_ecs_remove(MnEcsCommands *c, MnEntity e, MnComponentType t);
void mn_ecs_drain(MnEcs *w);   /* at defined frame points */
```

- Drain points: after simulation, before transform/render list; after game
  systems; never mid-iteration.
- Commands are stored in flat arrays (SoA by command type) in the frame arena.

### 8.5 Hierarchy and transforms

- Per-entity: `parent`, `first_child`, `next_sibling`, `prev_sibling` arrays
  (entity indices), plus `local_transform` and `world_transform` SoA arrays.
- Transform components: position (vec3), rotation (quat), scale (vec3);
  previous/current for render interpolation.
- Dirty bitset marks changed subtrees; propagation walks a topological order
  (BFS/DFS order maintained on reparent) and updates world matrices.
- Reparenting is deferred; cycle detection; keep local transform when
  reparenting (or preserve world transform, editor choice).
- Tests: deep hierarchies, reparent, destroy subtree, interpolation.

### 8.6 Cook from authoring data

- Input: cooked scene blob (or authoring model in editor preview).
- Create entities in deterministic order; add components; resolve references to
  entity IDs; build hierarchy; load asset handles.
- Output: ECS world + asset handle table + scene metadata (camera, lights).
- Cook is deterministic: stable object order, stable IDs, content hash.
- Cook runs on worker threads where possible; final ECS assembly on one thread.

### 8.7 Engine components for v1

| Component | Fields |
|---|---|
| `MnTransform` | position, rotation, scale, parent (via hierarchy), dirty |
| `MnHierarchy` | parent, first_child, next_sibling |
| `MnCamera` | projection (perspective/ortho), fov, near/far, priority, target |
| `MnMeshRenderer` | mesh asset, material asset(s), visible, cast_shadow, layer |
| `MnLight` | type (directional/point/spot), color, intensity, range, spot angles, shadows |
| `MnSkybox` | material/cubemap asset, intensity |
| `MnName` | interned string |
| `MnMetadata` | tags/flags, editor-only visibility |
| `MnKinematicBody` | velocity, collision layer/mask, character controller settings |
| `MnAudioSource` | clip asset, gain, pitch, loop, spatial settings |
| `MnScript` (later) | game-module component data, not a VM |

Game modules add their own components through the registry.

---

## 9. Runtime frame loop

### 9.1 Fixed timestep

```c
#define MN_SIM_HZ 60
#define MN_SIM_DT (1.0f / MN_SIM_HZ)
#define MN_MAX_STEPS 5

accumulator += frame_dt;
int steps = 0;
while (accumulator >= MN_SIM_DT && steps < MN_MAX_STEPS) {
    mn_simulate(world, MN_SIM_DT);
    accumulator -= MN_SIM_DT;
    ++steps;
}
float alpha = accumulator / MN_SIM_DT;
mn_render(world, alpha);
```

- Clamp `frame_dt` (e.g. 250 ms) to avoid spiral of death.
- Simulation is deterministic given `(state, input, dt)`; no wall-clock or
  unseeded randomness in sim.
- Rendering interpolates transforms between previous/current.

### 9.2 Runtime systems order

1. Input snapshot (from `mu_input`).
2. Game module `update(dt)` (gameplay systems).
3. Kinematic movement / character controller.
4. Deferred ECS commands drain.
5. Transform hierarchy propagation.
6. Animation sampling (later).
7. Camera update.
8. Culling + LOD.
9. Render list build.
10. Frame graph execute.
11. Audio update.
12. Stats/profile.

- Systems are free functions over tables; registered order is explicit.
- Spawn/destroy/add/remove are deferred and drained at defined points.
- Game module can register systems into phases; engine systems have fixed slots.

### 9.3 Interpolation

- Store previous/current local transforms; world transforms computed for both
  or interpolate local then propagate.
- Render list uses interpolated world matrices.
- Camera uses current state (no interpolation) or configurable.

### 9.4 Determinism

- Fixed dt, PCG seeds per system, deterministic iteration order (entity index
  order, stable sort).
- Jobs may reorder work but not results; reductions use fixed order or
  deterministic merge.
- Replays/save games later use the same tick/input model.

### 9.5 Game module ABI and hot reload

See §15.

---

## 10. Renderer

### 10.1 RHI (Vulkan 1.3)

- Opaque handles with generations for buffers, textures, samplers, pipelines,
  descriptor sets, command lists.
- Instance/device/queues (graphics, compute, transfer), swapchain, surface,
  debug messenger.
- Resources: buffers (vertex/index/uniform/storage/indirect), textures (2D,
  cube, array, mips), samplers, shader modules, graphics/compute pipelines,
  pipeline cache.
- Descriptors: Phase 1 per-material sets + frame ring; Phase 4 bindless.
- Commands: command pools per frame/thread, primary command lists, render pass
  or dynamic rendering (Vulkan 1.3 `vkCmdBeginRendering`), viewport/scissor,
  bind pipeline/descriptors, draw/draw_indexed/draw_indirect, dispatch.
- Synchronization: 2–3 frames in flight, fences, timeline semaphores, image
  layout transitions via frame graph; staging ring for uploads.
- Memory: custom sub-allocator over `vkAllocateMemory` (slab/offset allocator)
  or VMA behind a C wrapper (decide in Phase 0; default: custom allocator using
  `mu_offset_allocator.h` + dedicated allocations for large resources).
- Deferred destruction: `mu_deferred_free.h`-style N-frame ring for GPU
  resources.
- Validation: layers in debug; debug names for all resources; `VK_EXT_debug_utils`.
- Errors: fatal at init; recoverable at runtime (device lost → clean shutdown).
- Public API: opaque `MnBuffer`, `MnTexture`, etc.; no `Vk*` types in public
  headers. Escape hatch: `void *mn_rhi_native_device(MnRhi*)`,
  `void *mn_rhi_native_texture(MnTexture)`, documented unstable.

### 10.2 Frame graph

- Declarative passes with read/write resources, queue, side effects, and a
  raw-pass escape hatch.
- Resource types: imported (swapchain, persistent) and transient (created and
  aliased).
- Compiler:
  1. Cull passes with no consumed outputs.
  2. Topologically sort; detect cycles.
  3. Compute lifetimes; alias non-overlapping transient memory.
  4. Insert barriers/layout transitions from declarations.
  5. Batch submissions; timeline semaphores; optional async compute.
- Raw pass receives the command list; treated as a barrier by the compiler.
- Debug: dump graph (passes, resources, lifetimes, barriers), editor panel.
- Budget: < 0.2 ms CPU for 100 passes on the reference machine; cache topology
  and recompile only on change.
- Tests: cycle detection, culling, barrier insertion, aliasing non-overlap,
  resource versioning, empty graph.

### 10.3 Pass library

Public passes, each with a settings struct and no private engine access:

- shadow (directional cascades; point/spot later)
- depth prepass (optional)
- forward opaque (PBR)
- transparent (later)
- skybox / IBL
- SSAO, bloom, tonemap, color grading, FXAA/TAA (phased)
- editor grid, gizmos, selection outline
- UI (Nuklear) pass
- debug draw (lines, colliders, bounds)
- custom pass wrapper (user callback)
- graph work pass (creation-graph draw/dispatch output, Phase 5)

### 10.4 Pipeline system and public API

```c
typedef struct MnRenderPipelineDesc {
    uint32_t struct_size;
    uint32_t api_version;
    const char *name;                 /* stable ID */
    void (*build)(MnPipelineBuildCtx *ctx, void *user);
    void *user;
} MnRenderPipelineDesc;

bool mn_render_pipeline_register(const MnRenderPipelineDesc *desc);
```

- Build context: view/camera, render targets, frame graph, pass library,
  settings, asset access.
- Pipelines declare passes into the frame graph; no direct Vulkan calls unless
  they use a raw pass.
- Pipeline selection: project settings, per-view override (editor viewport,
  game view, thumbnail), fallback to default on failure.
- Default pipelines: `forward` (Phase 1/2), `forward_plus` (Phase 4), `debug`.
- The default pipeline is built **only** with public headers; CI enforces it.
- Custom pipeline sample in `samples/custom_pipeline` uses only public headers.

### 10.5 Default pipeline (Phase 2)

Order: shadow → depth prepass (optional) → forward opaque (PBR) → skybox →
transparent → post (bloom/tonemap) → UI/gizmos.

- PBR metallic-roughness, directional light + point/spot lights, cascaded
  directional shadows, IBL (diffuse irradiance + specular prefiltered
  cubemap), HDR tonemap.
- Bindless/clustered in Phase 4.
- Editor viewport uses the same pipeline with a view override.

### 10.6 Dogfooding rule

- The default pipeline source may include only public renderer headers.
- CI builds `machina_editor` and `samples/custom_pipeline` against the public
  include tree; any private include is a build failure.
- The custom pipeline sample must render the sample scene with a different pass
  order and hot-reload live.

### 10.7 Native escape hatch

```c
void *mn_rhi_native_device(MnRhi *rhi);      /* VkDevice */
void *mn_rhi_native_texture(MnTexture t);    /* VkImage */
void *mn_rhi_native_buffer(MnBuffer b);      /* VkBuffer */
```

- Documented as unstable/unsafe; use inside a raw frame-graph pass so the
  engine still knows when the work happens.
- Never serialize native handles; never store across module reloads.
- Validation layers catch some misuse; the user owns synchronization/lifetime.

### 10.8 Phase 4 rendering

- Bindless descriptors (texture/sampler/buffer arrays), per-draw data in
  storage buffers.
- Forward+ clustered lighting (compute light culling).
- GPU-driven culling (compute + indirect draws) after CPU path is measured.
- Transient aliasing, async compute, transfer queue.
- TAA/SSAO/bloom; texture compression (BC7/ASTC) later.
- LOD/relevance buckets; instancing.
- Perf budgets and golden images for each feature.

---

## 11. Shaders

### 11.1 Interface

No engine code outside `engine/render/shader/` includes Slang or Shokado
headers.

```c
typedef struct MnShaderModule MnShaderModule;

typedef struct MnShaderDesc {
    const char *source;          /* generated or raw */
    const char *entry_point;
    MnShaderStage stage;
    const MnShaderMacro *macros;
    uint32_t macro_count;
    const char *debug_name;
} MnShaderDesc;

typedef struct MnShaderReflection {
    MnShaderResource *resources; uint32_t resource_count;
    MnShaderIo *inputs, *outputs; uint32_t input_count, output_count;
    MnShaderPushConstant *push_constants; uint32_t push_constant_count;
    uint32_t workgroup[3];
} MnShaderReflection;

MnShaderModule *mn_shader_compile(const MnShaderDesc *desc);
bool mn_shader_reflect(MnShaderModule *m, MnShaderReflection *out);
void mn_shader_destroy(MnShaderModule *m);
```

- Backend selected at build time: `MN_SHADER_BACKEND=SHOKADO|SLANG|GLSL`.
- Phase 0 spike implements the same material in Slang and Shokado/Bento,
  measures compile latency, reflection completeness, hot reload, footprint,
  diagnostics, and AI-friendliness; decision recorded in an ADR.
- The interface isolates the winner; a second backend may remain for offline
  cooking or fallback.

### 11.2 Compilation model

- Cook-time compilation only in shipping builds; editor compiles on change.
- Shipping loads SPIR-V blobs from cooked assets.
- Raw shader assets are allowed (Bento/Slang source, depending on backend);
  graph-generated shaders use the same path.
- Variants: feature macros/specialization + content hash; cache compiled
  SPIR-V by hash; hot reload invalidates only affected pipelines.
- Reflection drives pipeline layouts, descriptor bindings, push constants,
  vertex input, and workgroup sizes.
- Errors: source location + generated-code line mapping back to graph node ID;
  shown in console and graph editor.

### 11.3 Raw and graph shaders

- Users can create a raw shader asset, bind it in a material/pipeline, and
  reload it.
- Creation graphs generate shader modules (Phase 5); the generated source/IR is
  debuggable and cached.
- Document the binding conventions (set/binding numbers, push constant layout,
  vertex input locations) as a public contract.

---

## 12. Creation graphs

### 12.1 Scope

Phase 5: **GPU/material authoring** — materials, shaders, skybox/IBL, post FX,
compute effects. Phase 7+: full data-pipeline graphs (import/process/cook) if
demand is proven.

### 12.2 Representation (decision rule)

- If the data-model spike chooses **Truth-lite**: author graph nodes/links as
  objects, compile to a flat IR (hybrid). Editor/undo/save/references are
  generic; runtime consumes the IR.
- If it chooses **reflected structs**: graph is a reflected type with a
  dynamic pin/property side table; compile to the same flat IR.
- Either way, the compiler output is a stable flat IR/op list; the renderer
  never reads authored graph data directly.

### 12.3 Node registry

```c
typedef struct MnGraphNodeDesc {
    uint32_t struct_size;
    uint32_t api_version;
    const char *name;              /* stable ID */
    MnGraphPinDesc *inputs; uint32_t input_count;
    MnGraphPinDesc *outputs; uint32_t output_count;
    MnGraphPropertyDesc *properties; uint32_t property_count;
    MnGraphCompileFn compile;      /* emit IR ops */
    void *user;
} MnGraphNodeDesc;
```

- Pin types: CPU image, GPU image, CPU buffer, GPU buffer, shader/pipeline,
  draw call, dispatch, geometry, material, scalar/vector, bounding volume.
- Node types (first set): import image, import mesh, upload image, filter image
  (compute), sample/bind texture, PBR shader, draw call, render target, output
  image, output draw call.
- Nodes are registered by engine and game modules; stable IDs across reload.

### 12.4 Compiler and cache

- Validate pins, detect cycles, topo sort, emit flat ops, compute validity
  hashes (node settings + input hashes + external resource hashes).
- Cache compiled output and heavy node results; invalidate on graph or external
  asset change.
- Pull evaluation from output nodes; memoize; never block the frame for
  cook-time graphs.
- Errors are data: node ID, pin, message; shown in the graph editor.
- Tests: golden op lists, cycle/type errors, cache invalidation, deterministic
  compile, save/load round-trip.

### 12.5 Graph editor

- Generic Nuklear graph widget: pan/zoom, node boxes, pins, wire drag,
  selection, multi-select, copy/paste, undo, frame-all, search.
- Node property panel reuses the inspector.
- Used first for material/skybox graphs; later for full creation graphs.
- Delivered in Phase 2 as a generic widget; creation-graph semantics in
  Phase 5.

### 12.6 First samples and acceptance

- Skybox graph: equirect image → cubemap filter → skybox draw.
- PBR material graph: base color/normal/roughness/metallic textures + params →
  shader → draw call.
- Live edit parameters and connections; no rebuild; pipeline swaps.
- Golden images for both; compile-time budget; graph editor undo tests.

---

## 13. Asset pipeline

### 13.1 Source formats

| Type | Source | Cooked |
|---|---|---|
| Mesh | glTF 2.0 (cgltf) | vertex/index buffers, AABB, LODs later |
| Texture | PNG/JPG (stb_image) | RGBA8/sRGB, mips; BC7/ASTC later |
| Audio | WAV/OGG (miniaudio) | PCM/compressed stream |
| Shader | Bento/Slang/GLSL source | SPIR-V + reflection |
| Scene | text JSON | packed scene blob |
| Material | text JSON | uniform data + shader refs |
| Creation graph | text JSON | compiled IR + resources |
| Input | text JSON | action map table |
| Project | text JSON | settings |

### 13.2 Cooked binary format

```c
typedef struct MnAssetHeader {
    uint32_t magic;          /* 'MNAS' */
    uint16_t version;        /* 1 */
    uint16_t type;           /* MnAssetType */
    uint32_t flags;
    uint64_t content_hash;
    uint64_t source_id;      /* 128-bit GUID halves */
    uint64_t source_id_hi;
    uint32_t chunk_count;
    uint32_t dependency_count;
    /* chunk table follows, then dependencies, then 16/64-byte aligned data */
} MnAssetHeader;
```

- Little-endian; 16/64-byte aligned payloads; CRC32C per chunk; versioned;
  migration hooks.
- Dependencies are asset IDs + content hashes; cooker rejects cycles and stale
  dependencies.
- Deterministic cook: stable order, no timestamps in the binary, content hash
  covers inputs + settings + tool version.

### 13.3 Asset IDs and metadata

- 128-bit GUID per source asset, stored in a sidecar `.meta` file (JSON):
  GUID, importer, settings, dependencies, content hash.
- Content hash (64-bit) for cache keys and runtime dedupe.
- References in scenes/graphs use GUIDs; runtime resolves to handles.
- Renaming/moving source files keeps GUIDs; deleting reports broken refs.

### 13.4 Importers

- `mn_asset_import_gltf`, `..._texture`, `..._audio`, `..._shader`.
- Importers are pure functions `(source bytes, settings) -> cooked chunks` and
  can run on worker threads.
- Validation: malformed files return errors with line/offset; never crash.
- Tests: sample assets, malformed/truncated files, fuzzing.

### 13.5 Dependency graph and hot reload

- `mu_dag.h` or a custom CSR graph for asset dependencies.
- File watcher → reimport changed source + dependents → update asset DB →
  notify editor/runtime (editor reloads; runtime snapshot only).
- Shader changes recompile variants; material changes update uniforms; mesh/
  texture changes update GPU resources.
- Cache in `cache/assets/`; safe to delete; rebuilt deterministically.

### 13.6 Cooker CLI

```
machina_cooker --project samples/scene --out cache/cooked --watch
```

- Modes: one-shot, watch, validate-only, clean.
- Used by editor Play (snapshot) and CI.
- Exit codes: 0 success, 1 validation error, 2 IO error.

---

## 14. Editor

### 14.1 Nuklear shell

- Fixed layout with resizable splitters and tabs:
  - left: hierarchy + asset browser (tabs)
  - center: viewport (tabs for scene/preview)
  - right: inspector + pipeline settings (tabs)
  - bottom: console + profiler (tabs)
  - top: menu bar, play controls, status
- Layout persisted per project; reset command.
- Theme: dark default, DPI-aware fonts, icons via a small atlas (Nuklear font
  baker or stb_truetype).
- Input routing: Nuklear first (if UI hovered/active), then viewport, then
  shortcuts.
- Modal dialogs: save changes, delete confirmation, import settings.

### 14.2 Panels

| Panel | Requirements |
|---|---|
| Hierarchy | tree, search, rename, drag-reparent, enable/visible toggles, multi-select |
| Inspector | generic property rows from authoring model; refs picker; arrays; colors; vectors; multi-edit; undo transactions |
| Viewport | render to texture, orbit/fly camera, grid, selection outline, gizmos, play overlay |
| Asset browser | tree/grid, import, reimport, metadata, drag into viewport/hierarchy |
| Console | levels, categories, search, click-to-source, clear/copy |
| Profiler | frame graph, CPU/GPU per pass, memory, jobs, history |
| Pipeline settings | pipeline select, pass toggles/settings, frame-graph debug |
| Graph editor | generic graph widget; material graphs Phase 5 |
| Play controls | play/pause/step/stop, runtime status, logs |

### 14.3 Viewport, picking, gizmos

- Render to an offscreen texture; present in the Nuklear image widget.
- Camera: orbit (MMB), pan (Shift+MMB), zoom (wheel), fly (RMB+WASD) when
  focused; frame selection (F).
- Picking: ray from cursor through camera; test against mesh AABBs then
  triangles (or GPU picking later); use `mu_geom`/`mu_camera`.
- Gizmos: translate/rotate/scale; world/local; snapping (Ctrl); axis/plane
  handles; screen-constant size; draw via debug pass.
- Selection sync with hierarchy/inspector; multi-select; box select later.
- Play mode viewport can show the runtime camera or editor camera (toggle).

### 14.4 Undo integration

- Every editor operation opens a transaction on the authoring model.
- Gizmo drag = one transaction; slider drag = one; text edit = one per commit.
- Selection is part of undo state; object IDs stable across undo/redo.
- Undo/redo shortcuts; menu items; history panel later.
- Tests: randomized operations, undo/redo invariants, memory bound.

### 14.5 Play mode and IPC

- Play button: validate scene → cook snapshot to `cache/play/snapshot.mnscn` +
  asset manifest → launch `machina_runtime --project ... --scene ... --ipc ...`
  → wait for `HELLO`/`WELCOME` → send `PLAY`.
- Pause/step/stop; runtime state shown in status bar; logs streamed to console;
  stats to profiler.
- Stop: send `STOP`, wait for exit, kill after timeout; discard runtime state.
- Runtime window is separate; editor can focus it or embed later.
- Errors: launch failure, protocol mismatch, runtime crash → console error and
  clean state.
- Snapshot edits: not live; stop/play to apply (per decision).

### 14.6 Game module in editor

- Editor loads the game module to register component schemas, custom
  inspectors, and editor-only hooks.
- Editor does **not** run simulation systems or `mn_game_module_update`.
- If the module fails to load, the editor still opens with engine components and
  shows an error; no crash.
- Optional `mn_game_module_editor_update` for custom editor tools, called on the
  editor frame; document that it must not mutate runtime state.

### 14.7 Settings and persistence

- Project settings: renderer pipeline, quality, input map, physics, audio,
  asset dirs, hot reload paths.
- Editor settings: layout, theme, camera speed, autosave interval, recent
  projects.
- Autosave: crash-safe temp file + atomic rename (`mu_files.h`); recover on
  next launch.
- Recent projects, project picker, new project template.

---

## 15. Game module API

### 15.1 ABI rules

- Public header `mn_game_api.h`, C11, no engine private types, opaque handles.
- Versioned structs: `struct_size`, `api_version`; additive changes within a
  major version; breaking changes bump and fail loudly.
- Stable IDs (strings/hashes) for types, systems, assets; no function pointers
  in serialized data.
- Module built as a shared library with the same compiler/ABI as the engine;
  `-fvisibility=hidden` and explicit exports.

### 15.2 Exports

```c
MN_EXPORT bool mn_game_module_init(const MnGameApi *api);
MN_EXPORT void mn_game_module_shutdown(void);
MN_EXPORT void mn_game_module_register(MnGameRegistry *reg);
MN_EXPORT void mn_game_module_update(float dt);
MN_EXPORT void mn_game_module_editor_update(float dt);  /* optional */
```

- `mn_game_module_init` stores the API pointer (engine-owned), validates
  version, initializes module-local scratch (not persistent state).
- `register` registers components, systems, asset importers, graph nodes,
  editor inspectors.
- `update` runs gameplay systems; called inside the fixed step.
- `shutdown` releases module-owned resources; engine-owned data persists.

### 15.3 State ownership

- Persistent state lives in engine-owned ECS/authoring data/assets.
- Module statics are treated as per-load scratch; reset on reload.
- No engine pointer to module memory survives a reload; no module pointer to
  engine memory is serialized.
- Module can allocate via the engine allocator for per-frame scratch; long-lived
  allocations must be registered and freed in shutdown.
- Hot reload sequence:
  1. Detect new `.so`, debounce.
  2. Load new module with `RTLD_NOW`; call `init`; call `register`.
  3. If success, swap API/registry; call old `shutdown`; unload old.
  4. If failure, unload new, keep old, log.
  5. Rebuild pipelines/systems that referenced old callbacks.
- Stress test: 100 reloads with live entities, ASan/LSan clean, no frame hitch
  over 100 ms.

### 15.4 Plugins (later)

- Engine plugins use the same registration/versioning pattern for renderer
  passes, asset importers, graph nodes, editor panels.
- Plugin ABI is a superset of the game API; stable IDs and versioned structs.
- Out of scope until Phase 7; design the registry so it can host them.

---

## 16. Serialization formats

### 16.1 Text source

- JSON (UTF-8), stable key order, 2-space indent, trailing newline.
- Header fields: `format`, `version`, `generator`, `id` (GUID), `content_hash`.
- Floats: shortest round-trip representation; reject NaN/Inf in authored data.
- IDs as hex strings; references as `{ "ref": "0x..." }` or a typed object.
- Arrays preserve order; object properties sorted by property ID/name.
- Unknown fields preserved on load/save when possible (forward compatibility).
- Example scene:

```json
{
  "format": "machina.scene",
  "version": 1,
  "generator": "machina-editor/0.1",
  "objects": [
    {
      "id": "0x0000000100000001",
      "type": "mn_transform",
      "position": [0, 0, 0],
      "rotation": [0, 0, 0, 1],
      "scale": [1, 1, 1]
    },
    {
      "id": "0x0000000100000002",
      "type": "mn_mesh_renderer",
      "parent": "0x0000000100000001",
      "mesh": { "ref": "0x8f2c...:0" },
      "material": { "ref": "0x8f2c...:1" }
    }
  ]
}
```

### 16.2 Binary cooked

- Header + chunk table + dependencies + aligned payloads (§13.2).
- No pointers; offsets are 64-bit; all arrays length-prefixed.
- CRC32C per chunk; optional compression (LZ4 via `mu_compress.h`) later.
- Versioned per asset type; migration ladder; unknown chunks skipped.
- Cooked scene contains entities, components, hierarchy, asset refs, and scene
  metadata; deterministic order.

### 16.3 Save games (Phase 6)

- `mu_save.h` chunks with CRC, migration ladder, atomic A/B writes.
- Save ECS component tables + game-module save data (registered serializer) +
  scene ID + tick.
- Replay: input event ring + seed + tick; deterministic sim.

---

## 17. Physics, animation, audio

### 17.1 Physics (Phase 1 queries, Phase 6 dynamics)

- `mn_physics` interface: world, static/kinematic bodies, character controller,
  ray/sphere/AABB/capsule queries, sweeps, collision layers/masks, triggers.
- Implementation v1: `mu_geom.h`, `mu_ccd.h`, custom kinematic integration.
- Character controller: gravity, step height, slope limit, snap-to-ground,
  push-out; no rigid-body dynamics.
- Later: evaluate Jolt (C++ wrapper) vs a custom data-oriented solver; keep the
  interface so the choice is swappable.
- Tests: 10^6 queries vs brute force, no NaN, slope/step cases, determinism.

### 17.2 Animation (Phase 1 transform, Phase 6 skeletal)

- Phase 1: transform keyframe tracks (position/rotation/scale) using
  `mu_timeline.h` or a small track table; editor timeline later.
- Phase 6: glTF skins, clips, sampling, blending, state machine, root motion,
  events; SoA bone matrices; GPU skinning; blend trees.
- No animation graph in v1; keep animation data as assets + component refs.

### 17.3 Audio (Phase 6)

- `mn_audio` wraps `mu_audio.h` (miniaudio): device init, buses, voices,
  one-shots/loops, gain/pan/pitch, 3D attenuation, asset loading.
- Editor preview; runtime playback; streaming later.
- Tests: device-less null backend for CI, voice stealing, unload safety.

---

## 18. Profiling, debugging, stats

- `mn_profile` wraps `mu_profile.h`/`mu_profile.c`: CPU scopes per system/pass,
  frame history, Chrome trace export.
- GPU timestamps per pass (where supported); frame graph debug view.
- Editor profiler panel: frame graph, CPU/GPU ms, memory by subsystem, job
  stats, draw calls, triangles, entity counts.
- Console: logs with categories, filters, click-to-source.
- Validation layers in debug; object names; GPU markers.
- `MN_STATS` counters (entities, components, assets, pipelines, jobs) exposed
  to editor and IPC.
- Crash handler: signal handler writes a minidump/log; later.
- Benchmark harness: `mu_bench.h`, pinned CPU, warmup, non-zero data, ≥21
  reps, median/CV, report compiler/flags.

---

## 19. Testing and CI

### 19.1 Unit tests

- `tests/unit` with a tiny assert-based harness (no external framework).
- Coverage: core (arenas, strings, files), data model, ECS, hierarchy, cook,
  serialization/migration, frame graph, shader reflection, asset import, IPC,
  input mapping, math wrappers.
- Deterministic; no sleeps except IPC timeout tests; no GPU required for unit
  tests.

### 19.2 Golden images

- Headless renderer with lavapipe (Mesa software Vulkan) or a real GPU in CI.
- Fixed camera/scene/assets; render to offscreen; compare RGBA with tolerance
  (per-channel ±2, or perceptual metric); store golden PNGs.
- Covers: triangle, textured mesh, PBR material, shadows, skybox/IBL, post,
  UI/gizmos, custom pipeline.
- Update goldens only with a reviewed reason; CI fails on diffs.

### 19.3 Validation, sanitizers, fuzzing

- Vulkan validation layers in debug; CI runs samples and fails on validation
  errors.
- ASan/UBSan unit tests; TSan job-system tests; LSan hot-reload stress.
- Fuzz: JSON scene parser, glTF/PNG importers, IPC protocol, shader source
  parser (optional but recommended).

### 19.4 Perf gates

- `mu_bench` benchmarks for: data model ops, ECS iteration, hierarchy
  propagation, culling, render list sort, frame graph compile, draw submission,
  asset cook, hot reload.
- CI runs a smoke subset; full benchmarks on a dedicated machine.
- Budgets in §20; regressions > 10% fail or require an ADR.

### 19.5 Public API gate

- Build `samples/custom_pipeline` with only public headers and the engine
  static libs; no private includes.
- Build the default pipeline the same way.
- ABI test: compile a game module against public `mn_game_api.h`, load/reload/
  unload in CI.

### 19.6 CI matrix

- Linux GCC and Clang; Debug and Release; ASan/UBSan; TSan job tests.
- `-Wall -Wextra -Werror`; header self-containment checks.
- Windows later; golden tests can run on lavapipe.
- Cache FetchContent and build artifacts.

---

## 20. Performance budgets and measurement

Reference machine: document CPU/GPU/RAM/OS/compiler/flags in
`docs/benchmarks/reference.md`.

| Area | Budget |
|---|---|
| Runtime frame | 16.6 ms at 1080p on reference scene |
| Simulation (10k entities) | < 2 ms |
| Transform propagation (10k) | < 1 ms |
| Culling (10k) | < 0.5 ms |
| Render list build/sort (10k) | < 0.5 ms |
| Frame graph compile (100 passes) | < 0.2 ms |
| Render CPU submission | < 4 ms |
| Editor UI (10k objects) | 60 fps |
| Open scene (10k) | < 250 ms |
| Property set | < 1 ms |
| Undo | < 1 ms |
| Spawn/destroy 10k | < 50 ms |
| Cook 10k objects | < 500 ms |
| Hot reload | < 1 s, no hitch > 100 ms |
| Memory | budget per subsystem in profiler; no leaks |

- Measure before/after; report median + CV, cold/warm separately.
- No optimization claim without a number; no SIMD/branchless/SoA cargo cult —
  verify with measurements (AGENTS.md).

---

## 21. Phased roadmap

Effort sizes are relative (S < M < L < XL), not calendar promises. Each phase
ends with a demo, tests, docs, and a decision log.

### Phase 0 — Foundations and decision spikes (M)

**Goal**: a triangle on screen and evidence for the two big choices.

Tasks:

1. Repo layout, CMake presets, FetchContent pins, LICENSE, README, AGENTS.md,
   CI skeleton.
2. `mn_core`: context, allocators/arenas, log, time, files, strings, math
   wrappers, PCG, profile.
3. `mn_platform`: SDL3 window/events, Vulkan surface, dynamic library, file
   watcher, IPC skeleton, headless mode.
4. RHI bring-up: instance/device/swapchain/clear/triangle; validation layers;
   debug names; frames in flight.
5. Data-model spike: Truth-lite vs reflected structs, same scene, benchmarks,
   budgets, decision record.
6. Shader spike: Slang vs Shokado/Bento, same material, SPIR-V + reflection +
   pipeline + hot reload, decision record.
7. Frame-graph prototype: 3 passes, barriers, culling, compile-time benchmark.
8. Hot-reload spike: game module with engine-owned state; 100 reloads.
9. ADRs for: data model, shader backend, RHI memory strategy, IPC protocol.

**Acceptance**:

- Triangle renders at 60 fps; validation clean.
- Spike results docs complete with numbers; decisions recorded.
- 100 hot reloads without crash/leak.
- CI green (build, unit smoke, validation).
- No warnings under the correctness profile.

### Phase 1 — Vertical slice (XL)

**Goal**: the Phase 1 demo: editor + Play.

Split into 1A (runtime/render) and 1B (editor/play).

1A runtime/render:

- RHI buffers/textures/samplers/pipelines/descriptors/commands/frames.
- Sparse-set ECS, hierarchy, deferred commands, engine components.
- Cook scene → ECS; asset import glTF/PNG/WAV; cooked binary; asset registry.
- Runtime loop: fixed 60 Hz, interpolation, transform, camera, render list.
- Basic forward renderer: textured/lit mesh, directional light, skybox color,
  UI pass; PBR arrives Phase 2.
- Game module ABI + sample game (WASD camera, one spinning entity).
- Hot reload in runtime with state preservation.

1B authoring/editor:

- Authoring data model (spike winner) + common interface.
- Text scene format, save/load, undo/redo, clone/delete.
- Cook snapshot for Play.
- Nuklear shell + fixed layout + panels: hierarchy, inspector, viewport,
  asset browser, console, profiler, play controls.
- Viewport camera, picking, translate/rotate/scale gizmos, grid.
- Play client: launch runtime, IPC, play/pause/step/stop, logs/stats.
- Editor loads game module for schemas/inspectors (no sim).

**Acceptance**:

- Editor opens the sample scene; hierarchy/inspector/viewport work.
- Add/remove/transform entities; undo/redo; save/load.
- Press Play → separate runtime window renders the scene; WASD camera; pause/
  step/stop; logs/stats in editor.
- Rebuild game module → runtime/editor reload; state preserved.
- Reimport a texture → viewport updates; recompile a shader → pipeline updates.
- 60 fps editor with 10k objects; validation clean; unit/golden tests pass.
- No leaks in ASan/LSan; hot-reload stress passes.

### Phase 2 — Editor depth, frame graph, PBR (L)

**Goal**: a real editor and a production frame graph.

- Frame graph: culling, topo sort, lifetimes, transient aliasing, barriers,
  queues, raw pass; debug view; unit tests.
- Pass library: shadow, forward PBR, skybox/IBL, tonemap, UI, gizmos, debug
  draw.
- Default pipeline on public API; pipeline settings panel.
- PBR metallic-roughness; directional shadows; IBL; HDR tonemap; bloom/SSAO
  later.
- Asset browser depth: import settings, reimport, dependencies, drag-drop.
- Generic graph editor widget (pan/zoom/nodes/pins/wires/undo).
- Profiler panel: per-pass CPU/GPU, memory, jobs.
- Golden images for PBR/shadows/IBL/UI.

**Acceptance**:

- Default pipeline includes public headers only; CI enforces.
- Frame graph budgets/tests pass; no validation errors.
- Sample scene looks correct (golden images).
- Editor panel set complete; graph widget demo.
- 60 fps editor; runtime budgets.

### Phase 3 — Extensibility (L)

**Goal**: users can write their own pipeline.

- Public pipeline/pass API finalized; versioned structs; docs.
- Custom pipeline sample (public headers only) with different pass order.
- Pipeline hot reload (rebuild `.so`, swap, fallback).
- Pipeline assets (data-composed built-in passes) for non-programmers.
- Raw shader assets; shader hot reload; binding conventions documented.
- Native escape hatch (`mn_rhi_native_*`) + raw pass sample.
- Public API reference docs + tutorials.

**Acceptance**:

- `samples/custom_pipeline` renders the scene, replaces default, hot reloads.
- Default pipeline and custom sample build with public headers only.
- Pipeline asset can reorder/toggle passes without code.
- Docs cover "write a pass", "write a pipeline", "use raw Vulkan".
- CI builds public-only targets; ABI test passes.

### Phase 4 — Performance and modern rendering (XL)

**Goal**: forward+ bindless, GPU-driven, measured.

- Bindless descriptors (textures/samplers/buffers), per-draw storage buffers.
- Forward+ clustered lighting (compute culling).
- GPU-driven culling + indirect draws.
- Transient aliasing, async compute, transfer queue.
- TAA/SSAO/bloom; texture compression (BC7/ASTC); LOD/relevance.
- Profiling: GPU timestamps, counters, frame graph stats.
- Perf gates and memory budgets.

**Acceptance**:

- 10k draw calls/entities at target frame time on reference scene.
- Golden images for new features; no validation errors.
- Memory savings from aliasing measured and reported.
- Perf budgets pass; regressions gated.

### Phase 5 — Creation graphs (XL)

**Goal**: live-editable material/skybox graphs.

- Graph representation per data-model decision (hybrid/flat IR).
- Node registry, pin type checking, compiler, flat IR, validity hash, cache.
- Graph editor integration (generic widget from Phase 2).
- First node set: import/upload/filter image, sample texture, PBR shader, draw
  call, render target, outputs.
- Material/skybox samples; live edit; hot reload; golden images.
- Error mapping to nodes; graph undo/redo; save/load.
- Docs: "author a material graph", "add a node type".

**Acceptance**:

- Skybox and PBR material graphs live-editable with no rebuild.
- Compile/cache tests; cycle/type errors; deterministic op lists.
- Golden images match; graph editor undo works.
- Node registry extensible by game module.

### Phase 6 — Gameplay systems (L)

**Goal**: animation, physics dynamics, audio, saves.

- Skeletal animation: glTF skins/clips, sampling, blending, state machine,
  root motion, events; GPU skinning; editor preview.
- Physics: decide Jolt vs custom behind `mn_physics`; rigid bodies, joints,
  character controller; tests.
- Audio: `mn_audio` production features, 3D attenuation, streaming, editor
  preview.
- Save games (`mu_save.h`), migration, replay/determinism.
- Sample game: animated character, physics props, audio, save/load.

**Acceptance**:

- Animated character and physics sample run at budget.
- Save/load round-trip; replay determinism test.
- Audio plays in runtime/editor; no device in CI (null backend).
- Golden/perf tests updated.

### Phase 7 — Collaboration, modding, Windows, shipping (XL)

Split 7A/7B.

7A collaboration/modding:

- Truth change sets → collaboration protocol (if Truth-lite chosen); conflict
  handling; remote editing prototype.
- Plugin API (renderer passes, importers, graph nodes, editor panels); mod
  loading; stable ABI; samples.
- Full creation-graph data pipeline (if demand): import/process/cook nodes.

7B platform/shipping:

- Windows port (SDL3, Win32 dynlib, named-pipe IPC, file watcher, Vulkan).
- Packaging: editor/runtime/cooker, project template, sample game.
- Docs: user manual, API reference, tutorials, architecture.
- Performance hardening, crash reporting, telemetry (opt-in).
- Release checklist and versioning.

**Acceptance**:

- Windows build runs editor/runtime/sample.
- Plugin/mod sample loads and hot reloads.
- Collaboration prototype documented (two editors or an ADR if deferred).
- Packaged demo runs on a clean machine.

---

## 22. Risks and mitigations

| Risk | Mitigation |
|---|---|
| Scope explosion (Machinery took years) | Phase gates, non-goals, vertical slice first, no feature without acceptance |
| Vulkan complexity | RHI abstraction, validation layers, lavapipe CI, triangle in Phase 0, escape hatch |
| Hot reload crashes/leaks | Engine-owned state, stable IDs, reload sequence, 100x stress, ASan/LSan, fallback to old module |
| Shader backend alpha (Shokado) | Spike vs Slang, interface isolation, pinned version, fallback, upstream patches |
| Data-model spike inconclusive | Fixed budgets, benchmark harness, decision rule, ADR; default Truth-lite if both pass |
| Frame graph bugs | Unit tests, debug view, raw pass escape hatch, golden images |
| Separate-process IPC complexity | Simple versioned protocol, local socket, snapshot play, protocol tests |
| Nuklear limitations | Fixed layout, custom widgets, no docking, later replacement path |
| AI code quality drift | AGENTS.md, small diffs, tests, benchmarks, ADRs, definition of done |
| Performance regressions | Perf gates, budgets, before/after numbers, ADR for regressions |
| Windows port pain | Platform abstraction, avoid POSIX-only APIs outside wrappers, CI later |
| Dependency fetch/build pain | Pin versions, cache, offline vendor fallback, minimal deps |
| License issue (`mu_lib` no LICENSE) | Resolve before distribution; see §24 |
| Collaboration later | Record changes as (object, property, old, new) from day one; don't block on sync |
| Editor game code crash | Load module with error isolation; no sim in editor; fallback to engine components; later subprocess editor tools |

---

## 23. AI workflow and definition of done

### 23.1 How to work

1. Read `PLAN.md`, `AGENTS.md`, the relevant research doc, and the module's
   existing code before writing.
2. Work phase by phase. Do not start the next phase until the current
   acceptance criteria pass and the user approves.
3. For each task:
   - Write or update a test first (unit, golden, or acceptance).
   - Implement the smallest change that satisfies it.
   - Run the correctness profile and sanitizers.
   - Benchmark if the task touches a hot path; report numbers.
   - Update docs/ADRs if a decision or interface changed.
4. Prefer small diffs; one logical change per commit.
5. Never change a locked decision without an ADR and user approval.
6. When a decision is needed, ask the user with 2–4 options, trade-offs, and a
   recommendation.
7. Do not add dependencies without checking the dependency policy and pinning.
8. Do not leave dead code, commented-out blocks, TODOs without an issue, or
   warnings.

### 23.2 Definition of done

A task is done when:

- Code compiles with `-std=c11 -O2 -Wall -Wextra -Werror -fno-strict-aliasing`.
- Unit tests pass; golden/validation tests pass if rendering.
- ASan/UBSan clean; TSan clean for job code.
- Hot-path changes have before/after benchmarks (median + CV, flags reported).
- Public API changes are versioned and documented.
- Docs/ADRs updated.
- The phase acceptance demo still works.
- No new warnings, no leaks, no unmeasured optimization claims.

### 23.3 Commit and branch conventions

- Branches: `phase-0/foundations`, `phase-1/ecs`, etc.
- Commits: `feat(ecs): sparse-set component storage`,
  `fix(render): barrier for transient texture`, `docs(adr): data model choice`.
- Keep the main branch green; use short-lived branches.

### 23.4 Decision log

- Every non-trivial decision gets an ADR: context, options, decision,
  consequences, date.
- Locked decisions table in this plan is the summary; ADRs are the details.
- Spike results live in `docs/research/*-spike-results.md`.

---

## 24. Open questions and deferred decisions

1. **`mu_lib` license** — the repository has no LICENSE file. Confirm with the
   author before distributing Machina; if it cannot be used, either obtain a
   license or replace the needed modules. Do not ship without resolving this.
2. **Data model** — decided by Phase 0 spike (Truth-lite vs reflected structs).
3. **Shader backend** — decided by Phase 0 spike (Shokado/Bento vs Slang;
   glslang fallback).
4. **RHI memory allocator** — custom `mu_offset_allocator`-based vs VMA behind a
   C wrapper; decide in Phase 0 after measuring.
5. **Text JSON library** — yyjson vs a small custom parser; decide in Phase 0;
   wrap in `mn_json` either way.
6. **Physics dynamics** — Jolt vs custom in Phase 6; keep `mn_physics`
   interface.
7. **Collaboration** — protocol and timing in Phase 7; change records designed
   now.
8. **Windows** — Phase 7; keep platform abstractions clean.
9. **Graph editor in Phase 2 vs Phase 5** — widget in Phase 2, semantics in
   Phase 5 (per plan).
10. **Runtime shader compilation** — not in shipping; revisit for modding in
    Phase 7.
11. **Editor game-code isolation** — full module in editor for v1; if crashes
    are a problem, move editor tools to a subprocess later.
12. **Reference GPU** — define the machine for budgets in Phase 0.

---

## 25. Glossary

- **Authoring model** — editor-owned data model for scenes/assets/graphs.
- **Cook** — convert source assets/authoring data to packed runtime binary.
- **Creation graph** — node graph that creates GPU/CPU resources, shaders, and
  draw/dispatch work.
- **Frame graph** — per-frame declarative pass/resource scheduler with
  barriers and aliasing.
- **Pipeline** — a user/engine-defined sequence of passes for a view.
- **RHI** — render hardware interface; opaque Vulkan abstraction.
- **ECS** — entity-component-system; here a custom sparse-set implementation.
- **Game module** — hot-reloaded shared library with gameplay systems/types.
- **Truth-lite** — simplified Machinery-style object/property database.
- **Dogfooding** — the default pipeline uses only the public API.
- **Snapshot play** — editor cooks a scene and launches a separate runtime;
  edits don't apply until restart.

---

## Appendix A — Engine context API sketch

```c
typedef struct MnEngineDesc {
    uint32_t struct_size;
    uint32_t api_version;
    const char *project_dir;
    const char *cache_dir;
    bool headless;
    bool editor;
    uint32_t worker_count;   /* 0 = cores - 1 */
} MnEngineDesc;

typedef struct MnEngine {
    MnAllocator alloc;
    MnLog log;
    MnJobs jobs;
    MnPlatform platform;
    MnAssets assets;
    MnRender *render;
    MnData *data;       /* editor only */
    MnEcs *ecs;         /* runtime/preview */
    MnProfile profile;
    MnFrameArena frame;
    MnConfig config;
} MnEngine;

bool mn_engine_init(MnEngine *e, const MnEngineDesc *desc);
void mn_engine_frame(MnEngine *e);
void mn_engine_shutdown(MnEngine *e);
```

## Appendix B — ECS API sketch

```c
typedef struct MnEcs MnEcs;
typedef struct MnEntity { uint64_t v; } MnEntity;

MnEcs *mn_ecs_create(MnAllocator *a);
void   mn_ecs_destroy(MnEcs *w);

MnEntity mn_ecs_spawn(MnEcs *w);
void     mn_ecs_destroy_entity(MnEcs *w, MnEntity e);
bool     mn_ecs_alive(const MnEcs *w, MnEntity e);

void *mn_ecs_add(MnEcs *w, MnEntity e, MnComponentType t);
void *mn_ecs_get(MnEcs *w, MnEntity e, MnComponentType t);
bool  mn_ecs_has(const MnEcs *w, MnEntity e, MnComponentType t);
void  mn_ecs_remove(MnEcs *w, MnEntity e, MnComponentType t);

typedef struct MnQueryDesc { const MnComponentType *all; uint32_t all_count;
                             const MnComponentType *none; uint32_t none_count; } MnQueryDesc;
typedef struct MnQueryIter { /* ... */ } MnQueryIter;
void mn_ecs_query(MnEcs *w, const MnQueryDesc *q, MnQueryIter *it);
bool mn_ecs_query_next(MnQueryIter *it, MnEntity *e);

void mn_ecs_commands_begin(MnEcs *w, MnEcsCommands *c);
void mn_ecs_commands_end(MnEcs *w, MnEcsCommands *c);  /* drain */
```

## Appendix C — RHI API sketch

```c
typedef struct MnRhi MnRhi;
typedef struct { uint64_t v; } MnBuffer;
typedef struct { uint64_t v; } MnTexture;
typedef struct { uint64_t v; } MnSampler;
typedef struct { uint64_t v; } MnPipeline;

typedef struct MnTextureDesc {
    uint32_t width, height, depth, mips, layers;
    MnFormat format;
    MnTextureUsage usage;
    const char *debug_name;
} MnTextureDesc;

MnBuffer  mn_buffer_create(MnRhi *r, const MnBufferDesc *d);
MnTexture mn_texture_create(MnRhi *r, const MnTextureDesc *d);
void      mn_buffer_destroy(MnRhi *r, MnBuffer b);
void      mn_texture_destroy(MnRhi *r, MnTexture t);

typedef struct MnCmd MnCmd;
MnCmd *mn_cmd_begin(MnRhi *r, MnQueue q);
void mn_cmd_begin_render(MnCmd *c, const MnRenderDesc *d);
void mn_cmd_bind_pipeline(MnCmd *c, MnPipeline p);
void mn_cmd_draw_indexed(MnCmd *c, const MnDrawDesc *d);
void mn_cmd_end_render(MnCmd *c);
void mn_cmd_submit(MnCmd *c, MnFence f);
```

## Appendix D — Pipeline/pass API sketch

```c
typedef struct MnPipelineBuildCtx MnPipelineBuildCtx;

typedef struct MnRenderPipelineDesc {
    uint32_t struct_size;
    uint32_t api_version;
    const char *name;
    void (*build)(MnPipelineBuildCtx *ctx, void *user);
    void *user;
} MnRenderPipelineDesc;

bool mn_render_pipeline_register(const MnRenderPipelineDesc *desc);

typedef struct MnPassDesc {
    uint32_t struct_size;
    uint32_t api_version;
    const char *name;
    void (*execute)(MnPassCtx *ctx, void *user);
    void *user;
} MnPassDesc;

bool mn_render_pass_register(const MnPassDesc *desc);
```

## Appendix E — IPC protocol

```
Handshake:
  runtime -> editor: HELLO { u32 protocol, u64 build_id, string project }
  editor -> runtime: WELCOME { u32 protocol, u64 session_id } | ERROR { string }

Control:
  editor -> runtime: PLAY | PAUSE | STEP | STOP | RELOAD_SCENE
  runtime -> editor: STATE { u8 state, u64 tick }

Telemetry:
  runtime -> editor: LOG { u8 level, string category, string message }
                     STATS { f32 cpu_ms, f32 gpu_ms, u32 entities, u32 draws }
                     SELECTION { u64 entity }
                     ERROR { u32 code, string message }
```

- All strings: `u32 length` + UTF-8 bytes, no NUL.
- CRC32C over payload; reject on mismatch (log).
- Max payload 1 MiB; max message rate 1k/s; drop logs beyond a budget.

## Appendix F — Text scene example

See §16.1.

## Appendix G — Cooked asset header

See §13.2.

## Appendix H — Engine component list

See §8.7.

---

*End of plan. Update this document and the ADRs when decisions change; never
let code and plan drift silently.*
