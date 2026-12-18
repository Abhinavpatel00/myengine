# Creation Graphs — alternatives, costs, and trade-offs

Status: research / decision pending
Scope: how the engine represents and executes creation graphs (Machinery's core
authoring concept). This document compares representation and execution
strategies so the choice can be made with eyes open.

Sources for the concept: Machinery blog posts "Creation Graphs" (2019-04-04)
and "More on Creation Graphs" (2019-12-02).

---

## 1. What a creation graph is (Machinery's definition)

A **creation graph** is a node graph where:

- Nodes are mechanisms (importers, image filters, shader/pipeline builders,
  draw-call emitters, compute dispatches, CPU data producers).
- Wires carry **typed data**: CPU image, GPU image, CPU buffer, GPU buffer,
  compiled shader/pipeline, draw call, compute dispatch, bounding volume,
  scalar/vector values, etc. Both engine and plugins can add node types and
  wire types.
- Each graph is **one asset**. A graph can output any number of buffers,
  images, compiled shaders, draw/compute workloads, and CPU-side data.
  The user decides asset granularity: one texture per graph, or a whole
  material+mesh+texture uber-graph.
- Graphs can be composed: subgraphs, and "prototypes" (inheritance/prefabs)
  that derive from a parent graph and override a subsection.
- Execution is **pull/demand driven from outputs**, with a 64-bit
  `validity_hash` per output resource. A node computes its output hash from
  its local settings plus the hashes of its inputs. Heavy nodes cache results
  and skip work when the hash is unchanged. This is what makes a graph cheap
  enough to re-evaluate on parameter edits and, in some cases, per frame.
- Execution context matters: cook-time graphs (texture import, compression,
  IBL filtering) can take milliseconds; runtime graphs (skybox, GPU sim,
  dynamic paint) must fit the frame.

Machinery uses creation graphs for **the whole data pipeline**: there are no
"texture" or "material" asset types — only graphs. They are also the shader
graph (shader compiled on demand from connected inputs), the skybox/material
authoring path, and GPU workloads (draw/compute) emitted into the renderer.

### Creation graph vs render graph (frame graph)

These are different layers and the plan must keep them separate:

| | Creation graph | Render graph (frame graph) |
|---|---|---|
| Purpose | Define *what resources exist and how they are made* | Define *per-frame pass order and resource usage* |
| Lifetime | Authored data; compiled/cached across frames | Rebuilt every frame (or when the frame recipe changes) |
| Unit | Nodes = mechanisms producing resources | Passes = reads/writes of transient resources |
| Output | Images, buffers, pipelines, draw/dispatch calls, CPU data | Scheduled GPU work + aliased transient memory |
| Changes | On authoring edit / input hash change | Every frame / camera / visibility change |

A creation graph can *emit* draw calls that the render graph schedules. A
creation graph can also *use* the render graph internally (e.g. cubemap
capture = a render-graph pass whose result feeds the graph). The two systems
share resource descriptors and the GPU device abstraction, nothing else.

---

## 2. What problem it solves for *this* engine

Without creation graphs, every new material/effect/data transform is engine
C code plus a rebuild, and the editor cannot expose it. With them:

- Technical artists compose effects without engine programmers.
- Asset cooking and runtime resource creation use one mechanism.
- Shader graphs, post FX, skyboxes, compute effects, and GPU simulation share
  one authoring model.
- The editor gets one generic graph view, one undo path, one serialization
  path (if graphs live in the data model).

The cost is a new subsystem: node registry, type-checked pins, graph compiler,
cache/invalidation, graph editor UI, and a resource model that both CPU and
GPU nodes can pass around. That is the price of the "anti-feature dream".

---

## 3. The two independent decisions

Do not conflate them:

**Decision A — representation/storage**: where the authored graph lives
(object DB, dedicated flat IR, hybrid, or no graph at all).

**Decision B — role/scope**: what graphs are allowed to do (GPU/material
authoring only, or the entire asset/data pipeline).

They interact, but each can be phased separately.

---

## 4. Representation alternatives

Effort sizes are relative (S < M < L < XL) and assume one experienced
AI-assisted developer with the rest of the engine already in place.

### A. Graph as objects in the Truth-lite data model

Nodes are objects of type `graph_node` with a `node_type` and a property bag;
pins and links are sub-objects/reference arrays; the graph itself is an object.
The editor manipulates objects; undo/clone/save/inspector are generic.

**What it takes**
- Node-type registry: name, pin schema (names, types, directions), property
  schema, compile/evaluate callbacks. (M)
- Graph schema in the data model, including variable pin counts (arrays) and
  link objects. (M)
- Compiler: walk objects by ID, resolve links, type-check pins, detect cycles,
  topological sort, emit flat IR/ops. (M)
- Validity-hash + cache + invalidation on any object change in the graph. (M)
- Graph editor widget (Nuklear): pan/zoom, node boxes, pins, wire dragging,
  selection, property panel. Custom either way. (L)
- Prototypes/inheritance and subgraphs. (L each, can be deferred)

**Pros**
- One undo/clone/copy-paste/save/inspector path for graphs, scenes, and assets.
- References and dependency tracking are generic (find broken refs, unused
  nodes).
- Game module can register new node types with the same schema system.
- Matches Machinery; smooth path to collaboration later.
- Editor changes are data changes → hot reload and autosave are natural.

**Cons**
- Compile step pays ID lookups and property indirection per node. For a
  100-node graph this is roughly tens of microseconds, not per-frame cost,
  but it makes "recompile on every mouse move" something to measure.
- Requires the data model to support dynamic arrays and polymorphic property
  payloads cleanly.
- Couples graph work to the data-model decision; if the data model changes,
  the graph layer changes with it.
- Prototypes/overrides are genuinely hard on top of any object model.

**Runtime cost**
- Authoring/compile: O(nodes × properties) hash lookups; cache the compiled
  result, invalidate by change events.
- Per frame: **zero** DB access; the renderer consumes the compiled op list.
- Memory: ~150–300 B per node object plus link objects; irrelevant at graph
  scales (hundreds to low thousands of nodes).

**Effort**: L (basic graphs), XL (prototypes + subgraphs + robust caching).

---

### B. Dedicated flat graph IR (no object DB)

A standalone graph format:

```c
typedef struct cg_node {
    uint32_t type;          /* index into node registry */
    uint32_t first_prop;    /* offset into property blob */
    uint32_t first_in;      /* pin arrays */
    uint16_t in_count, out_count;
} cg_node;

typedef struct cg_edge { uint32_t from_node, from_pin, to_node, to_pin; } cg_edge;

typedef struct cg_graph {
    cg_node *nodes; uint32_t node_count;
    cg_edge *edges; uint32_t edge_count;
    uint8_t  *props; uint32_t props_size;
} cg_graph;
```

Authoring UI edits this structure directly; it is saved in its own binary or
JSON format. Asset references inside properties are IDs resolved through the
asset database.

**What it takes**
- IR + serializer + versioning. (S/M)
- Graph editor widget. (L)
- Undo/redo command stack for graph edits (add/remove/move/connect/
  disconnect/property change), plus selection/clipboard. (M)
- Property inspector for node properties (may reuse a generic reflected
  inspector if one exists). (M)
- Compiler to flat op list + topo sort + cycle/type checks. (M)
- Validity hash/cache. (M)
- Reference resolution to assets/objects. (S)

**Pros**
- Fast compile (linear scan; a 100-node graph is a few microseconds), compact,
  cache-friendly.
- Decoupled from the data model decision; can be built before the spike
  concludes.
- Easy to unit-test and to serialize deterministically (good for AI work).
- Simple ownership: one graph allocation, no per-node allocations.

**Cons**
- Duplicates undo, copy/paste, serialization, inspector, and reference
  tracking — exactly the duplication The Truth was designed to eliminate.
- Graph references to scene objects/assets need a bridge and a second
  dependency-tracking path.
- Hot-reloaded game modules defining node types still need a registry and a
  stable type ID scheme across reloads.
- Prototypes/inheritance and subgraphs must be hand-designed.

**Runtime cost**
- Compile: ~1–5 µs per 100 nodes (estimate; measure in the spike).
- Per frame: same as A — compiled ops only.
- Memory: ~32–64 B per node + property blob; smaller than A.

**Effort**: M/L (L because of the duplicated editor infrastructure).

---

### C. Hybrid: object-DB authoring + flat IR compilation

Graph structure and properties are authored in the data model (A), but every
compile flattens to a dedicated IR (B) that is cached and consumed by the
renderer. The IR can also be serialized into cooked assets.

**What it takes**: A + B + change→invalidate wiring. The compiler is the only
bridge; the editor never touches the IR.

**Pros**
- Generic editor/undo/save/references from A.
- Fast, compact compile/runtime from B.
- Clean boundary: authored data and executable form are separate; the IR is
  what gets cooked into shipped assets.
- Works whichever way the data-model spike goes: if typed structs win, the
  authoring side becomes reflected structs, IR unchanged.

**Cons**
- Two representations; invalidation bugs are the main risk (stale IR after an
  edit, or recompiling too often).
- More code than either alone.

**Runtime cost**: identical to B per frame; compile cost of A plus a flatten
pass (still editor-time only).

**Effort**: L/XL. Recommended long-term shape if graphs are central.

---

### D. Hardcoded pipelines (no graphs)

Fixed C importers and renderer passes; materials are fixed structs; new effects
are code.

**What it takes**: S. Importers + pipeline creation + material structs.

**Pros**
- Fastest route to a working renderer and asset pipeline.
- Easiest to debug, profile, and test.
- No node registry, no graph editor, no cache invalidation.

**Cons**
- No user authoring of effects; every change is a rebuild.
- Editor cannot expose new mechanisms.
- Retrofitting graphs later means re-expressing all pipelines as nodes.

**Runtime cost**: lowest compile-time cost (none), per-frame cost same once
pipelines are built. This is not the differentiator.

**Effort**: S now, but the retrofit cost is L later.

**Mitigation**: write importers and render passes as pure functions over
resource descriptors from day one; wrapping them as graph nodes later is then
mechanical.

---

### E. Offline graph compiler + runtime blobs

Graphs are authored in the editor, compiled by a tool (same compiler core,
linked into the editor for preview or run as a CLI), and shipped as cooked
blobs. The runtime contains no graph evaluator.

**What it takes**: compiler + serializer + blob versioning + editor preview
path (either link the compiler or round-trip through the CLI). M/L.

**Pros**
- Minimal runtime surface; fastest load; easy to validate shipped artifacts.
- Natural fit for console/mobile shipping and deterministic builds.
- Same compiler can serve the editor and CI.

**Cons**
- Live editing needs the compiler in the editor anyway, so the runtime saving
  is smaller than it looks.
- Slower iteration if preview requires an external tool run.
- Blob format/versioning becomes another compatibility surface.

**Runtime cost**: zero compile cost at runtime; load + deserialize only.

**Effort**: M/L. Best as a *shipping mode* of A/B/C, not a separate design.

---

## 5. Role/scope alternatives

### R1. GPU/material authoring only (scoped)

Fixed importers for meshes, textures, audio (glTF/PNG/WAV → cooked binary).
Creation graphs author materials, shaders, skyboxes, post FX, compute effects.
Graph outputs are pipelines, draw calls, dispatches, GPU resources.

- What it takes: node registry, compiler, cache, graph editor, GPU resource
  model, shader/pipeline nodes, draw/dispatch output nodes.
- Pros: delivers the visible "Machinery feel" (shader graph, material graph)
  without rebuilding the whole asset pipeline as graphs; asset cooking stays
  simple and debuggable.
- Cons: not the full Machinery vision; graph-defined asset cooking comes later.
- Effort: L.
- **Recommended for the first graph milestone.**

### R2. Graphs are the whole data pipeline

No fixed texture/material assets; graphs import and process everything, output
any number of buffers/images/shaders/workloads. Includes CPU image ops,
compression, readback, cook cache, prototypes, subgraphs.

- What it takes: R1 + CPU resource types, image/buffer op library, cook cache,
  content hashing, dependency graph, readback, prototypes, subgraph nesting.
- Pros: full anti-feature dream; user-defined asset granularity; one mechanism
  for cooking and runtime.
- Cons: large; touches asset DB, cooker, editor, renderer; cache correctness is
  the hard part (Machinery itself called it one of the most complicated areas).
- Effort: XL.
- **Recommended as a later phase, after R1 and the asset pipeline are stable.**

### R3. Defer graphs

Ship hardcoded pipelines and fixed assets; revisit graphs after the editor and
renderer are proven.

- Pros: fastest path to a usable engine; no speculative subsystem.
- Cons: the data model and asset pipeline may bake in assumptions that make
  graphs awkward later; the "Machinery-like" differentiator is delayed.
- Effort: S now, L retrofit.
- Acceptable only if the schedule is tight; the plan assumes graphs are wanted.

---

## 6. Cost comparison (summary)

| Option | Compile cost (100 nodes) | Per-frame cost | Memory | Editor infra | Effort | Main risk |
|---|---|---|---|---|---|---|
| A. Object-DB graph | ~tens of µs (ID/property lookups) | 0 (compiled ops) | ~150–300 B/node | Reuses DB undo/save/inspector | L–XL | data-model coupling; recompile frequency |
| B. Flat IR | ~1–5 µs | 0 | ~32–64 B/node | Duplicated undo/save/inspector | M–L | duplicated editor infrastructure |
| C. Hybrid | A + flatten (still editor-time) | 0 | both, small | Reuses DB + fast IR | L–XL | stale-IR invalidation bugs |
| D. Hardcoded | 0 | 0 | 0 | none | S (L retrofit) | no authoring; retrofit cost |
| E. Offline blob | tool-time | 0 | blob | needs editor preview path | M–L | iteration speed; blob versioning |

Numbers are estimates to be validated by a spike; the ordering is what matters.

---

## 7. Recommended decision rule

1. Run the Phase 0 data-model spike first (Truth-lite vs reflected structs).
2. If **Truth-lite** wins: use **C (hybrid)** — author graphs as objects, compile
   to flat IR. This is the Machinery shape with a clean executable boundary.
3. If **reflected structs** win: use **B (flat IR)** with reflected property
   inspection; the graph is a reflected type, not an object-DB citizen.
4. In both cases, implement **R1 (GPU/material authoring)** first, with fixed
   importers. Extend to **R2 (full data pipeline)** only after the asset
   pipeline, cook cache, and editor are stable.
5. Design the compiler output (op list + resource descriptors) as the stable
   interface now, so the authoring representation can change without touching
   the renderer.

This rule lets the plan proceed without committing before the spike, and keeps
the expensive part (prototypes, full data-pipeline graphs) out of the critical
path to a working editor.

---

## 8. Execution model details worth deciding early

- **Pull vs push evaluation.** Pull from output nodes is simpler to cache and
  matches validity hashes. Push in topological order is simpler to schedule.
  Recommendation: pull + memoized hashes; flatten to a topo-ordered op list for
  repeated execution.
- **Where CPU work runs.** Cook-time graphs may use the job system; runtime
  graphs must not block the frame. Recommendation: cook on worker threads,
  runtime graphs compile on the main thread but only on change.
- **Readback.** GPU→CPU readback is needed for "bake to asset" (IBL, texture
  compression). It must be async and budgeted; never a sync stall in the frame.
- **Cache key.** Hash node type + settings + input hashes + relevant external
  resource hashes. Store in a hash map keyed by node output ID. Invalidate on
  graph change and on external asset change.
- **Determinism.** Stable node IDs and topo order make cooked output
  reproducible; this matters for CI and for collaboration later.
- **Error handling.** Compile errors are data (node ID + pin + message), shown
  in the graph editor and the console; never assert on user-authored graphs.
- **Hot reload.** Node type IDs must survive game-module reloads. Register by
  stable string/name hash, not by function pointer; re-bind callbacks on load.

---

## 9. What "done" looks like for the first graph milestone (R1)

- Node registry with ~10 node types: import image, import mesh, upload image,
  filter image (compute), sample/bind texture, PBR shader, draw call,
  render target, output image, output draw call.
- A graph asset type that can be created, edited, saved, loaded, cloned, and
  undone.
- Graph editor: create/delete nodes, drag wires, edit properties, pan/zoom,
  select, frame-all.
- Compiler: cycle detection, pin type checking, topo sort, flat op emission,
  validity hashes, cache with invalidation.
- A sample: skybox graph (load equirect image → cubemap filter → draw) and a
  simple PBR material graph, both live-editable in the editor with no rebuild.
- Tests: golden op-list tests, cycle/type-error tests, cache invalidation tests,
  save/load round-trip, and a headless render test (lavapipe) producing a
  reference image.
