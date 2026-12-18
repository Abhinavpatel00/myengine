# Data model — alternatives, runtime cost, and the Phase 0 spike

Status: research / decision deferred to a measured spike
Scope: the authoritative editor data model for scenes, assets, creation graphs,
and settings. Runtime simulation uses a separate custom sparse-set ECS cooked
from this data (already decided).

Related docs: `creation-graphs-alternatives.md`, `renderer-extensibility.md`,
`shader-toolchain-alternatives.md`.

---

## 1. What the data model must do

The editor needs one authoritative in-memory representation for:

- Scene objects (entities, components, hierarchy, references).
- Assets and their metadata (meshes, textures, materials, audio, shaders).
- Creation graphs (nodes, pins, links, properties).
- Project settings and editor state.

It must provide:

1. **Stable IDs** — references survive rename/move/save/load and hot reload.
2. **Typed properties** — bool, int, float, string, buffer, reference,
   sub-object, arrays/sets of those.
3. **References and sub-objects** — dependency tracking, clone semantics
   (owned children clone; references do not), broken-reference detection.
4. **Change tracking** — undo/redo, dirty flags, editor refresh, later
   collaboration.
5. **Generic clone / copy-paste / serialize** — without per-type editor code.
6. **Hot-reloadable game types** — game module registers component/asset types;
   data survives module unload/reload.
7. **Performance** — interactive editor at 60 fps with 10k+ objects; no
   per-frame hot-loop cost because runtime cooks to ECS.

The runtime game loop must never read the editor data model. The cook step
converts it to packed runtime data.

---

## 2. The alternatives

### A. Truth-lite object database (Machinery's The Truth, simplified)

**Representation**

- An object is `{ id, type_id, payload }`. The type schema describes each
  property: name, type, offset in payload, flags, default.
- Payloads live in type-sized blocks in an object table (handle table with
  generations, or a chunked stable allocator). Properties are read/written at
  schema offsets through a generic API.
- References are typed ID properties; sub-objects are owned IDs (clone with the
  parent); arrays hold property values.
- Change tracking: every setter records `(object, property, old, new)` in a
  change list; undo applies the inverse; listeners are notified for editor
  refresh.

**What it takes to build**

- Object table with stable IDs and generations (`mu_bulk_storage`,
  `mu_id_pool`, or a custom table).
- Type registry: property schemas, defaults, flags; registration from engine
  and game module.
- Generic get/set API with type checking; string interning
  (`mu_intern.h`/`mu_string.h`).
- Change list, undo stack, transaction/batch grouping (drag = one undo).
- Reference table / dependency graph (`mu_dag.h` or custom CSR) for broken-ref
  detection and clone.
- Text serializer + binary serializer (schema-driven).
- Generic inspector data source (property list for the UI).
- Prototypes/prefabs (deferred): derived objects with overrides.

**Runtime cost (editor only)**

| Operation | Cost |
|---|---|
| Get property | ID → slot lookup (hash/table, ~1–2 cache misses) + load at offset |
| Set property | Same + change record append + listener notification |
| Spawn/destroy | Table slot alloc/free + ID generation + change record |
| Iterate all objects | Walk table slots; locality depends on table layout |
| Clone | Walk schema + copy payloads + fix references/sub-objects |
| Serialize | Walk schema + write values |
| Memory per object | Header + table slot (~32–64 B) + payload + change history |

Estimates for the spike, not commitments: get ~20–100 ns, set ~50–200 ns
(with change record), spawn/destroy ~100–300 ns, 10k-object clone ~5–20 ms,
10k-object text serialize ~10–50 ms. These are well within editor budgets if
the table is contiguous and changes are batched. The danger is per-property
allocations and per-set listener storms; the spike must catch both.

**Pros**

- One generic implementation of inspector, undo, clone, copy-paste,
  serialization, reference tracking, and dependency queries.
- Creation graphs can be objects, reusing all of the above.
- Game-module types register schemas; data is engine-owned and survives reload.
- Natural path to collaboration: changes are already `(object, property, old,
  new)` records.
- Matches Machinery's proven editor architecture.

**Cons**

- Property access is slower than a direct field and needs a stable schema.
- Dynamic arrays/strings/sub-objects add allocator and reference complexity.
- Undo/change tracking has memory and notification costs.
- Prototypes/overrides are hard.
- Thread safety is absent in Truth-lite (editor is main-thread; collaboration
  later needs a sync design).
- If the schema changes on hot reload, payload migration is required.

**Hot reload**

- Types are registered by stable type ID/name; payload layouts are engine-owned
  and re-bound on module load.
- Layout changes need a schema version + migration (add fields with defaults,
  remove fields, rename). The plan must include this from day one.

**Effort**: L for the core, XL with prototypes and collaboration.

---

### B. Typed C structs + reflection metadata

**Representation**

- Plain C structs: `typedef struct { mn_vec3 position; mn_quat rotation;
  mn_vec3 scale; } mn_transform;`
- Static metadata per type: name, size, field list `{name, type, offset,
  flags, range}`, generated by macros or a small generator.
- Scenes are arrays of typed records; components live in ECS tables; assets are
  typed structs. Reflection drives the inspector, serializer, and undo
  snapshots.

**What it takes to build**

- Reflection macros/generator (`MN_REFLECT_BEGIN/ FIELD/ END`) or a codegen
  step; field types, offsets, arrays, references, strings.
- Type registry and stable type IDs across hot reload.
- Generic inspector from metadata.
- Serializer/deserializer from metadata (text + binary).
- Undo: snapshot object memory or generate per-field diffs; batched
  transactions.
- Reference tagging (field is an entity/asset ID) for dependency tracking.
- Component storage: ECS tables; engine owns memory so game-module reload does
  not invalidate data.

**Runtime cost**

| Operation | Cost |
|---|---|
| Get/set field | Direct fixed-offset access; no indirection |
| Spawn/destroy | ECS table/archetype operation |
| Iterate | SoA tables; best possible |
| Clone | Per-type copy (reflection can do it if types are POD) |
| Serialize | Reflection walk; same as Truth-lite's serializer |
| Memory per object | Payload only; metadata is static per type |

Direct access is roughly 1 load/store and can be vectorized. Editor operations
are also fast, but generic undo and clone require reflection to understand
layout (which it does) or per-type hooks for non-POD fields.

**Pros**

- Fastest editor and runtime access; no ID indirection for fields.
- Simple mental model; debuggable in a C debugger.
- No per-object database overhead; memory is predictable.
- Reflection is only paid in editor/serialization paths.
- Great fit for the custom ECS and data-oriented rules.

**Cons**

- Generic clone/undo must handle pointers, strings, arrays, and references;
  reflection needs enough type information to do it safely.
- Hot reload: struct layout lives in the game module; engine-owned copies must
  be layout-stable or re-serialized on reload. This is the hidden tax.
- Creation graphs need dynamic node properties; a fixed struct per node type
  works, but graph nodes with variable pins/properties need a dynamic side
  table or a generic property bag anyway.
- References are just ID fields; dependency tracking needs metadata discipline.
- Editor extensibility for game types depends on the reflection system being
  complete and stable.

**Hot reload**

- Engine-owned POD storage with stable layout; game module registers field
  metadata and systems.
- On reload, if a struct changed, migrate or reject with a clear error. A
  schema hash per type catches mismatches.
- Simpler than Truth-lite if game code never owns the memory.

**Effort**: M/L (reflection + serializer + undo + inspector), less than
Truth-lite if the type set is small; grows with dynamic property needs.

---

### C. Full The Truth (thread-safe, collaborative)

Everything in A plus:

- Thread-safe reads/writes (locks, ownership handoff, or serialized access).
- Retained change sets and a replication protocol.
- Conflict handling, merge, and network sync.
- Memory scaling strategy for large worlds.

**Runtime cost**: adds synchronization to every access, retains history, and
adds protocol bookkeeping. Only justified if real-time multi-user editing is a
near-term goal. Machinery itself called several of these questions unresolved.

**Effort**: XL. Not recommended for v1; design A so it can grow into C.

---

### D. No generic model (hand-written per type)

Direct structs with hand-written inspector, undo, clone, and serialization per
type.

**Runtime cost**: same as B (direct access).
**Editor cost**: grows linearly with the number of types; every new component
needs four or five editor implementations. This is the imbalance Machinery set
out to fix.
**Effort**: S to start, L forever. Not recommended beyond a prototype.

---

### E. Hybrid variants

**E1. Truth-lite authoring + custom ECS runtime (recommended architecture)**

- Editor/scene/asset data in A; cook to the sparse-set ECS for play.
- Runtime hot path never touches the DB.
- Creation graphs are objects in A.
- Cost: two representations and a cook step, but each is optimized for its
  job. This is Machinery's split, simplified.

**E2. Reflected structs authoring + custom ECS runtime**

- B for editor and components; cook to the same ECS tables (or use the ECS
  storage directly for play).
- One representation, direct access, reflection for editor.
- Creation graphs need a dynamic property mechanism; use a reflected graph
  node struct per node type plus a dynamic pin array.

**E3. Mixed: Truth-lite for engine assets/graphs, reflected structs for game
components**

- Engine objects (assets, graphs, settings) use A; game components use B in
  ECS tables.
- Maximum fit per domain, but two editor models and two undo paths unless the
  inspector abstracts both.

The spike should compare A and B (E1 vs E2); E3 is a fallback if both have
clear strengths.

---

## 3. Cost comparison

| Criterion | A. Truth-lite | B. Reflected structs | C. Full Truth | D. Hand-written |
|---|---|---|---|---|
| Direct field access | No (ID + offset) | Yes | No | Yes |
| Generic inspector | Yes | Yes | Yes | No |
| Generic undo | Yes | Yes (reflection) | Yes | No |
| Generic clone/serialize | Yes | Yes (POD/reflection) | Yes | No |
| Dynamic graph properties | Natural | Needs side mechanism | Natural | No |
| Memory overhead/object | ~32–64 B + history | ~0 | ~32–64 B + history + sync | ~0 |
| Editor op speed | Good | Best | Good minus sync | Best |
| Hot reload layout risk | Low (schema) | Medium (struct layout) | Low | High |
| Collaboration path | Natural | Custom | Built-in | None |
| Implementation effort | L | M/L | XL | S now, L forever |
| Machinery fidelity | High | Medium | Highest | Low |

The runtime game loop is identical in A and B because both cook to the ECS.
The decision is about editor ergonomics, dynamic data (graphs), hot reload, and
future collaboration — not frame time.

---

## 4. Phase 0 spike

### 4.1 Scope

Implement both prototypes behind one benchmark harness, same data:

- 10,000 objects across 8 types (transform, mesh renderer, camera, light,
  material, texture, graph node, settings).
- Transforms with hierarchy (parent/children), references between objects,
  strings, arrays, sub-objects.
- A scene with 1,000 references and 100 graph-like nodes with variable pins.
- Text + binary save/load; undo/redo; clone subtree; cook to the ECS.

### 4.2 Workloads and metrics

Measure median and p95, with warmup and paired reps (`mu_bench.h`):

- get property, set property (with change tracking), batched set (transaction).
- spawn/destroy 10k objects; clone a 1k-object subtree.
- iterate all objects and collect a component list.
- serialize/deserialize the scene (text and binary); file size.
- undo/redo 1k operations; memory per undo entry.
- inspector refresh for 1k selected objects.
- cook 10k objects to ECS; play snapshot time.
- hot reload: change a field, reload module, verify data and report migration
  cost.
- peak RSS, allocations per operation, code LOC per prototype.

### 4.3 Budgets (from the decisions)

- Editor UI: 60 fps with 10k objects.
- Open scene < 250 ms.
- Property set < 1 ms.
- Undo < 1 ms.
- Spawn/destroy 10k < 50 ms.
- Cook 10k objects < 500 ms.

These are editor budgets; the runtime frame is unaffected.

### 4.4 Decision criteria

1. If both pass every budget: choose **A (Truth-lite)** for generic editor,
   creation graphs, and the collaboration path; keep B's reflection ideas for
   game component metadata.
2. If A misses budgets but B passes: choose **B**, and add a dynamic property
   side table for creation graphs.
3. If both miss: profile and fix before choosing; the budgets are generous for
   editor work.
4. If A passes but the implementation cost is far higher than B and graphs are
   not near-term: choose B and revisit A when graphs/collaboration arrive.
5. Never choose C for v1; design A's change records so C is possible later.

Record the numbers in `docs/research/data-model-spike-results.md` and make the
choice there, not in chat.

---

## 5. Decisions that follow the spike

- **ID scheme**: 64-bit `{index, generation}` for scene/object IDs vs 128-bit
  GUIDs for assets. Recommendation: 64-bit runtime IDs; 128-bit asset IDs
  (content-addressable) for files and cross-project references.
- **Change granularity**: per-property records (A) vs per-object snapshots (B).
  Affects undo memory and collaboration.
- **Undo storage**: inverse operations vs full snapshots; inverse is smaller,
  snapshots are simpler. Recommendation: inverse for A, snapshots/diffs for B.
- **Text format**: JSON-like with stable key order and short IDs, or a compact
  line format. Must diff cleanly in git.
- **Prototypes/prefabs**: when they arrive, how overrides are stored.
- **Thread safety**: editor main-thread only in v1; define the boundary now.

---

## 6. Recommendation

Keep the **architecture split** (authoring model → cook → custom sparse-set ECS)
regardless of the spike outcome. Run the spike; if Truth-lite meets the
budgets, prefer it because creation graphs, generic editor tooling, and
collaboration all become one implementation instead of many. If it misses,
reflected structs are the faster, simpler editor with a dynamic side table for
graphs.

Either way, the runtime frame is unaffected: the ECS never reads the editor
data model.
