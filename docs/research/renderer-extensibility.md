# Renderer extensibility — can users write their own pipeline?

Status: research / decision pending
Question: should the engine hardcode a rendering architecture, or expose the
renderer so users can build their own pipelines (Unity SRP-style)?

Short answer: **do not hardcode a single architecture, and do not expose raw
Vulkan as the only interface.** Build a layered renderer where the engine ships
a default pipeline implemented on the *same public API* users get. That gives
hardcoded-level performance and simplicity for the default path, plus
Unity-SRP-level extensibility for advanced users, without maintaining two
renderers.

---

## 1. What "users write their own pipeline" can mean

Extensibility is not one feature; it is a ladder. Each rung has a different
cost and audience.

| Level | What the user can do | Who it is for | Engine work |
|---|---|---|---|
| L0 | Change settings of a fixed renderer (quality, resolution, toggles) | Everyone | S |
| L1 | Compose a pipeline from built-in passes via data (pass list/graph, per-pass settings) | TAs, non-programmers | M |
| L2 | Write custom passes in C and insert them into a pipeline | Gameplay/tools programmers | M |
| L3 | Write a whole pipeline in C using the engine's RHI + frame graph | Renderer programmers | L |
| L4 | Access native Vulkan objects and bypass engine abstractions | Advanced/plugin authors | S–M (escape hatch + docs) |
| L5 | Author the pipeline itself as a creation graph | Visionary/experimental | XL, high risk |

These are additive: L3 includes L1/L2; L4 is an escape hatch from any level.
L5 is orthogonal and should not be the primary pipeline mechanism (see §7).

Prior art:

- **Unity SRP**: the built-in pipeline was replaced by Scriptable Render
  Pipelines; users write `ScriptableRenderer` + passes in C# using a public
  context/command-buffer API. The default URP/HDRP are themselves SRPs.
- **Unreal RDG**: a render dependency graph with C++ passes; extensibility is
  via plugins and material graphs, not full pipeline replacement.
- **Godot**: `CompositorEffect` and `RendererRD` allow custom render passes
  while the core renderer stays fixed.
- **Frostbite frame graph**: declarative passes over transient resources with
  automatic barriers and memory aliasing.
- **Machinery**: a render backend with creation graphs emitting draw/compute
  work; pipelines are largely engine-side, graphs handle resource creation and
  materials.

The lesson: the successful designs separate **(a) device/RHI**, **(b) frame
scheduling**, **(c) pass implementations**, and **(d) pipeline selection**.
Extensibility comes from making (b) and (c) public, not from letting users
rewrite (a).

---

## 2. Recommended architecture: four layers + one rule

```
┌─────────────────────────────────────────────────────────────┐
│ Editor / game module / plugins                               │
│   - pipeline assets (L1)                                     │
│   - custom passes (L2)                                       │
│   - custom pipelines (L3)                                    │
│   - native escape hatch (L4)                                 │
├─────────────────────────────────────────────────────────────┤
│ Pipeline system                                              │
│   - register pipeline by stable name                         │
│   - per-view build(ctx) -> frame graph                       │
│   - settings/assets, hot reload                              │
├─────────────────────────────────────────────────────────────┤
│ Pass library (built-in, public headers)                      │
│   shadow · depth prepass · forward+ · skybox · SSAO · bloom  │
│   tonemap · UI · gizmos · debug draw · custom pass wrapper   │
├─────────────────────────────────────────────────────────────┤
│ Frame graph (render graph)                                   │
│   passes, read/write resources, culling, topo sort,          │
│   barriers, transient aliasing, queue scheduling             │
├─────────────────────────────────────────────────────────────┤
│ RHI (Vulkan 1.3 behind opaque handles)                       │
│   device, swapchain, buffers, textures, samplers, pipelines, │
│   bindless sets, command lists, timeline semaphores          │
└─────────────────────────────────────────────────────────────┘
```

**The one rule: the default pipeline is implemented only with public headers
and the public pipeline API.** No private backdoors. CI enforces it by building
the default pipeline and a `samples/custom_pipeline` against the public include
tree only. This is the SRP trick: if the engine can build its own renderer on
the API, so can a user.

### Why this shape

- **Performance**: the default path is native C over Vulkan; the abstraction
  costs a few indirect calls and a frame-graph compile per frame, not a
  per-draw interpreter.
- **Extensibility**: users replace the *pipeline*, not the engine. They keep
  the RHI, frame graph, resource management, and editor integration.
- **Maintainability**: one renderer to test, not "engine renderer" plus "user
  renderer". The default pipeline is a client of the same API.
- **Simplicity**: users who do not care get a good default. Users who care can
  go as deep as raw Vulkan.
- **AI-friendliness**: the API boundary is explicit, documented, versioned,
  and testable; the default pipeline doubles as the reference implementation.

---

## 3. Layer responsibilities and APIs (sketch)

These are illustrative shapes, not final signatures. All public structs carry
`struct_size` and `api_version`; all handles are opaque; no Vulkan types appear
in public headers except behind the explicit escape hatch.

### 3.1 RHI (device abstraction)

```c
typedef struct rhi_device rhi_device;
typedef struct { uint64_t v; } rhi_buffer;
typedef struct { uint64_t v; } rhi_texture;
typedef struct { uint64_t v; } rhi_sampler;
typedef struct { uint64_t v; } rhi_pipeline;

typedef struct rhi_texture_desc {
    uint32_t width, height, depth, mips, layers;
    rhi_format format;
    rhi_texture_usage usage;
    const char *debug_name;
} rhi_texture_desc;

rhi_texture rhi_texture_create(rhi_device *d, const rhi_texture_desc *desc);
void        rhi_texture_destroy(rhi_device *d, rhi_texture t);
```

Command recording:

```c
typedef struct rhi_cmd rhi_cmd;
rhi_cmd *rhi_cmd_begin(rhi_device *d, rhi_queue q);
void rhi_cmd_begin_render(rhi_cmd *c, const rhi_render_desc *desc);
void rhi_cmd_bind_pipeline(rhi_cmd *c, rhi_pipeline p);
void rhi_cmd_bind_bindless(rhi_cmd *c, uint32_t set);
void rhi_cmd_draw_indexed(rhi_cmd *c, const rhi_draw_desc *desc);
void rhi_cmd_end_render(rhi_cmd *c);
void rhi_cmd_submit(rhi_cmd *c, rhi_fence done);
```

RHI rules:

- Opaque handles with generation bits; no raw pointers in public data.
- Explicit resource lifetime; engine owns swapchain and frame resources.
- Bindless by default in later phases: textures/samplers/buffers indexed from
  a per-frame descriptor set; per-draw data in storage buffers.
- One recording thread per command list; command pools per thread. The API is
  designed so parallel recording can be added without changing call sites.
- Validation: Vulkan validation layers in debug; RHI-level asserts for misuse.

### 3.2 Frame graph

```c
typedef struct fg fg;
typedef struct { uint32_t id; } fg_res;

fg_res fg_texture(fg *g, const rhi_texture_desc *desc, fg_lifetime life);
fg_res fg_import_texture(fg *g, rhi_texture t);

fg_pass *fg_add_pass(fg *g, const char *name, fg_queue q);
void fg_read(fg_pass *p, fg_res r);
void fg_write(fg_pass *p, fg_res r);
void fg_set_execute(fg_pass *p, fg_execute_fn fn, void *user);

void fg_execute(fg *g, rhi_cmd *cmd);
```

The frame graph compiler:

1. Culls passes whose outputs are not consumed.
2. Topologically sorts passes across graphics/compute/transfer queues.
3. Computes resource lifetimes and aliases non-overlapping transient textures
   onto shared memory (offset allocator; 30–50% memory savings is the target,
   measured).
4. Inserts barriers and layout transitions from read/write declarations.
5. Submits in batches with timeline semaphores; optional async compute overlap.

Escape hatch: a pass may declare `FG_PASS_RAW` and receive the command list to
issue manual barriers/draws. Automatic and manual scheduling coexist; the raw
pass is treated as a barrier to the compiler.

Per-frame cost target: **< 0.2 ms CPU for 100 passes** on the reference machine;
structure cached and recompiled only when topology or view config changes.

### 3.3 Pass library

Built-in passes are normal public passes, not privileged:

- shadow map (directional/spot/point, cascades)
- depth prepass (optional)
- forward+ opaque + transparent
- skybox / IBL
- SSAO, bloom, tonemap, color grading, FXAA/TAA (later)
- editor viewport overlays, gizmos, grid, selection outline
- UI (Nuklear) as a final pass
- debug draw (lines, wireframes, colliders)
- custom pass wrapper (calls a user callback)

Each pass has a settings struct (public, versioned) and can be used by any
pipeline, including user pipelines.

### 3.4 Pipeline system

```c
typedef struct render_pipeline_desc {
    uint32_t struct_size;
    uint32_t api_version;
    const char *name;                       /* stable ID, not a pointer */
    void (*build)(render_pipeline_build_ctx *ctx, void *user);
    void *user;
} render_pipeline_desc;

bool render_pipeline_register(const render_pipeline_desc *desc);
```

The build context gives the pipeline: view/camera, render targets, frame graph,
pass library, and pipeline settings. A pipeline declares passes; it does not
issue Vulkan calls directly (unless it uses a raw pass).

Pipeline selection:

- Project/renderer settings choose a pipeline by stable name.
- Per-view override (editor viewport vs game view vs thumbnail render).
- Fallback to the default pipeline if a pipeline fails to build; error shown in
  console, never a crash.
- Pipeline assets (data) map to a built-in "composable" pipeline that executes
  a user-ordered list of pass instances; this is L1 for non-programmers.
- C pipelines (L3) are the full-control path.

The default pipelines (forward, forward+, debug) are registered through this
same API at engine startup.

### 3.5 Native escape hatch (L4)

```c
void *rhi_native_device(rhi_device *d);       /* VkDevice */
void *rhi_native_texture(rhi_texture t);      /* VkImage  */
void *rhi_native_buffer(rhi_buffer b);        /* VkBuffer */
```

Rules:

- Clearly documented as **unstable and unsafe**: the user must respect engine
  synchronization and lifetime rules; validation layers catch some mistakes.
- Returning `void *` keeps `vulkan.h` out of public headers; advanced users
  cast.
- Raw usage is allowed inside a raw frame-graph pass, so the engine still knows
  when the work happens.
- Native handles are never serialized, never stored across frames, and never
  handed to another module that may reload.

---

## 4. Options compared

### Option A — Fixed renderer (L0 only)

Engine ships one hardcoded pipeline; users tweak settings.

- **Effort**: S.
- **Performance**: best possible for that pipeline.
- **Extensibility**: none; every new effect is engine code.
- **Risk**: low now, high later (retrofit requires the layers anyway).
- **Verdict**: acceptable only as a temporary phase-1 stepping stone, not the
  architecture.

### Option B — Data-composed pipelines (L0+L1)

Frame graph + built-in passes; users order passes and set parameters via a
pipeline asset. No custom code.

- **Effort**: M (frame graph + pass registry + serialization + editor).
- **Performance**: near-native; frame-graph overhead only.
- **Extensibility**: new effects require engine passes; users can reorder and
  configure but not invent.
- **Risk**: low.
- **Verdict**: a good first public milestone, not the end state.

### Option C — C pass/pipeline API (L0–L3)

Public RHI + frame graph + pass library + pipeline registration; default
pipeline dogfoods the API; custom pipelines in the hot-reloaded game module or
plugins.

- **Effort**: L (on top of B: stable ABI, lifetime rules, hot reload, docs,
  samples, validation).
- **Performance**: native; per-pass indirect call is noise.
- **Extensibility**: full pipeline replacement; custom passes; built-in passes
  reusable; raw escape hatch optional.
- **Risk**: medium — ABI stability, hot reload correctness, synchronization
  rules, documentation. Mitigated by versioned structs, stable IDs, tests, and
  dogfooding.
- **Verdict**: **recommended target.**

### Option D — Raw Vulkan as the public API (L4 only)

No RHI; users receive `VkDevice` and do everything.

- **Effort**: S (engine stops at device creation).
- **Performance**: maximum control.
- **Extensibility**: total, but every user reimplements resource management,
  barriers, swapchain, descriptors, editor integration.
- **Risk**: high — unsafe, backend-locked, hostile to non-experts, no path to
  another API, no validation of intent.
- **Verdict**: not viable as the primary API. Keep as an escape hatch.

### Option E — Graph-authored pipelines (L5)

Creation graphs define the frame structure and emit work.

- **Effort**: XL; per-frame graph evaluation, barrier semantics in a data
  graph, debugging, caching.
- **Performance**: can be good if compiled, but graph evaluation and
  synchronization are harder to make fast than code.
- **Extensibility**: conceptually unlimited, practically awkward for
  frame-critical scheduling.
- **Risk**: very high (Machinery itself kept pipelines engine-side and used
  graphs mainly for resource creation/materials).
- **Verdict**: use creation graphs for materials/shaders/effects, not for the
  frame graph. Revisit only after L1–L3 are mature.

### Recommendation

Ship **B** early, then **C**, keep **D** as an escape hatch, and use creation
graphs for materials/effects (not pipeline scheduling). Never ship A as the
final architecture; use it only to get the first triangle on screen.

---

## 5. What it takes to build Option C (work breakdown)

1. **RHI core** (Vulkan 1.3): instance/device/queues, swapchain, buffers,
   textures, samplers, shader modules, graphics/compute pipelines, descriptor
   sets (bindless later), command pools/lists, fences/timeline semaphores,
   staging uploads. Validation layers + debug messenger.
2. **Resource manager**: handle table with generations, deferred destruction
   (N frames), staging ring, upload queue, texture/mesh caches, memory budget
   tracking.
3. **Frame graph**: declarations, culling, topo sort, lifetimes, aliasing,
   barriers, queue batching, raw pass escape hatch; debug visualization of the
   graph.
4. **Pass library**: shadow, forward, skybox, tonemap, UI, gizmos, debug draw;
   settings structs; shader/pipeline variants.
5. **Pipeline system**: registration, per-view build, settings, fallback,
   pipeline assets for L1, custom pipeline sample, hot reload.
6. **Shader system**: Slang/GLSL → SPIR-V offline compile, reflection-driven
   pipeline layouts and bindless slots, variant/permutation cache, hot reload.
7. **Editor integration**: pipeline settings panel, frame-graph debug view,
   pass timings, shader reload, viewport pipeline override.
8. **Documentation + samples**: "write your first pass", "write your first
   pipeline", "use raw Vulkan in a pass", API reference.
9. **Tests/CI**: frame-graph unit tests, golden images (lavapipe), validation
   clean runs, custom-pipeline sample built against public headers only.

Rough relative effort: RHI L, frame graph L, pass library L, pipeline API M,
shader system L, docs/samples M. This is the largest subsystem of the engine;
phase it and keep the first triangle on a fixed path until the RHI is stable.

---

## 6. Hot reload and ABI rules

- **Stable IDs, not pointers**: pipelines, passes, and node types register by
  name/string hash. Function pointers are never serialized or stored across a
  module unload.
- **Versioned structs**: `struct_size` + `api_version` in every public desc;
  additive changes within a major version; breaking changes bump the version
  and fail loudly at registration.
- **Engine owns GPU resources**: module reload destroys only module-created
  pipelines/callbacks; textures, buffers, and render targets owned by the
  engine survive.
- **Reload sequence**: unload module → unregister its pipelines/passes →
  destroy dependent pipeline objects → load → re-register → rebuild frame graph
  on the next frame.
- **State handoff**: pipeline settings live in data/assets, not module statics;
  a rebuilt module reads the same settings.
- **Failure isolation**: a pipeline that fails to build logs and falls back to
  the default; the editor never crashes because a user pipeline is broken.
- **ABI test**: a sample plugin built against the public headers, loaded,
  reloaded, and unloaded in CI.

---

## 7. Threading model

- **Phase 1**: record command lists on the main thread; GPU executes async.
  Frame graph compiles on the main thread. Simple, debuggable, enough for the
  editor.
- **Phase 2**: per-thread command pools; parallel culling, skinning, and
  render-list building on the job system; parallel command recording for
  independent passes (secondary command buffers or per-thread primaries).
- **Phase 3**: optional dedicated render thread with a command ring; timeline
  semaphores for async compute and transfer.
- RHI must be designed from day one so a command list belongs to one recording
  thread and resources are used only on the queue declared by the pass. Do not
  bake "main thread only" into the API.

---

## 8. Performance guardrails

- Default pipeline must be within a small margin of a hand-written renderer;
  measure CPU frame time with `mu_bench`, not vibes.
- Frame-graph compile: cache topology; recompile only on pipeline/view changes;
  budget < 0.2 ms for 100 passes.
- No per-draw virtual calls: sort draw packets into flat arrays (64-bit keys,
  radix sort from `mu_sort.h`), submit in batches.
- Bindless + indirect draws in phase 4; GPU-driven culling later.
- Transient aliasing measured, not assumed; report saved bytes.
- Shader variants cached by content hash; no runtime shader compilation in
  shipping builds (offline compile).
- Validation layers in debug; GPU markers and per-pass timings in the editor.

---

## 9. Phasing

- **P1 — First pixels**: SDL3 window + Vulkan swapchain + RHI basics +
  hardcoded forward pass (triangle → textured mesh → camera) + Nuklear UI pass.
  No frame graph yet. Acceptance: 60 fps, validation clean.
- **P2 — Frame graph + default pipeline**: declarative frame graph with
  barriers and culling; pass library; default forward pipeline reimplemented on
  the public API; editor viewport. Acceptance: default pipeline uses public
  headers only; frame-graph unit tests pass.
- **P3 — Extensibility**: public pipeline/pass registration; pipeline assets
  (L1); custom pass and custom pipeline samples; hot reload of pipeline code;
  fallback and error reporting. Acceptance: sample custom pipeline renders a
  scene with a different pass order and reloads live.
- **P4 — Quality + performance**: PBR, shadows, IBL, forward+ clustered,
  bindless, transient aliasing, async compute, GPU-driven culling. Acceptance:
  golden images, perf budgets, memory savings measured.
- **P5 — Creation graphs**: material/shader graphs feed pipelines; graph output
  draw/dispatch nodes scheduled by a pass. Full graph-defined pipelines are out
  of scope unless P1–P4 prove the demand.

---

## 10. Open decisions

1. Pipeline authoring priority: C API first vs data-composed pipeline assets
   first vs both in P3.
2. Native escape hatch: include Vulkan handles in the public API (documented
   unstable) or keep the RHI fully opaque.
3. Shader language/toolchain: Slang vs GLSL vs HLSL/DXC.
4. Render threading: main-thread recording first vs dedicated render thread
   from day one.
5. Frame graph API style: declarative passes with automatic barriers (plus raw
   escape hatch) vs immediate command lists only.
6. How much of the pass library is public vs engine-internal in P2.
