# AGENTS.md — Machina engine rules

Read `PLAN.md` first. It is the source of truth for scope, architecture,
phases, and acceptance criteria. Read `third_party/mu_lib/AGENTS.md` before
writing any C; it is the binding coding contract. Read the relevant
`docs/research/*.md` for the subsystem you are touching.

## Prime directives

1. **Plan before code.** Work phase by phase. Do not start a phase until the
   previous acceptance criteria pass and the user approves.
2. **Measure before optimizing.** No performance claim without before/after
   numbers (median + CV, flags, CPU/GPU). No SIMD/SoA/branchless cargo cult.
3. **Own memory explicitly.** One allocator strategy per region; no scattered
   `malloc` in hot/cold any code; no allocation in the frame hot path.
4. **Data layout first.** SoA/AoS from the access pattern; existence over flags;
   IDs/handles over long-lived pointers; no pointer chasing.
5. **Small diffs.** One logical change per commit. No dead code, no
   commented-out blocks, no warnings.
6. **Locked decisions stay locked** unless an ADR in `docs/architecture/adr/`
   and the user approve a change.

## Module rules

- Dependencies point downward: `mn_core` ← `mn_platform` ← `mn_data`/`mn_ecs`/
  `mn_assets` ← `mn_render`/`mn_cook` ← `mn_editor`/`mn_runtime`. No cycles.
  `mn_render` and `mn_cook` may use layer 2; `mn_editor`/`mn_runtime` may use
  any layer 3 or below. `mn_cook` is never linked into the runtime.
- Public headers only where specified:
  - Game module: `engine/game_api/include/mn_game_api.h`.
  - Renderer: `engine/render/pipeline/include/` and `passes/include/`.
  - Internal RHI headers are private; no `Vk*` types in public headers except
    the documented `mn_rhi_native_*` escape hatch returning `void *`.
- `mn_core` knows nothing about data, ECS, renderer, or editor.
- `mn_data` and `mn_ecs` do not depend on each other; `mn_cook` bridges them.
- The runtime never reads the authoring data model.
- No Vulkan types, SDL types, or Nuklear types outside their wrapper modules.

## C rules (from mu_lib/AGENTS.md, applied to Machina)

- C11; fixed-width types in data/serialized structs; `restrict` only when true.
- Hot structs ≤ 16 B by value; larger by `const T*`; spans as `(ptr, count)`.
  Benchmark (`perf/byvalue/RESULTS.md`): confirmed on SysV x86-64/Linux —
  ≤ 16 B equal/faster by value, 24 B+ 1.1–1.75× faster by pointer. Windows
  x64 passes only ≤ 8 B in registers, so use pointers for 16 B there.
- No C bit-field structs in hot arrays, ABI/serialized data, or rows updated
  by multiple threads: layout/signedness are implementation-defined, adjacent
  bit-fields are one memory location (C11 3.14, so concurrent updates race),
  and updates are RMW. Prefer explicit `uint8_t`/`uint16_t`/`uint32_t` masks
  with named constants or SoA arrays. Benchmark: `perf/bitfields/RESULTS.md`
  (GCC 16 toggle loops ~1.6–2.25× slower; Clang equal; reads equal — the rule
  is correctness/predictability first, not a guaranteed speed win).
- No unpredictable data-dependent branches in hot loops; predictable branches
  are fine and often faster when they skip work. Prefer branchless only when
  measurement shows mispredicts dominate. Benchmark: `perf/branches/RESULTS.md`
  (50 % random branch costs 8–10× vs branchless; predictable patterns were
  2–70 % faster branchy).
- `MN_ASSERT`/`MU_ASSERT` for invariants (debug only); user data errors return
  `MnResult` with source/object/node location; init failures are fatal.
- Every tunable has a name; no magic numbers.
- Comments explain *why*; no single-use helper functions.
- `-std=c11 -O2 -Wall -Wextra -Werror -fno-strict-aliasing` is the correctness
  gate. No global `-ffast-math`.

## Hot reload rules

- Persistent state lives in engine-owned ECS/authoring data/assets. Module
  statics are per-load scratch and reset on reload.
- Stable IDs, never function pointers, in serialized data or long-lived
  structures.
- Reload sequence: load new → init/register → swap → shutdown/unload old;
  failure keeps the old module and logs.
- Stress test 100 reloads with live entities; ASan/LSan clean; no hitch > 100 ms.

## Renderer rules

- The default pipeline includes only public renderer headers. CI enforces it.
- Every user pipeline gets the same API; no private backdoors.
- Frame graph passes declare reads/writes; raw passes are barriers and use the
  escape hatch deliberately.
- Vulkan validation layers in debug; debug names for all resources.
- Cook-time shader compilation in shipping builds; no runtime compiler unless a
  later ADR says otherwise.

## Data/asset rules

- Text source is authoritative (stable key order, diffable); cooked binary is
  derived and reproducible.
- Asset IDs are 128-bit GUIDs in `.meta`; runtime references resolve to handles.
- Cook must be deterministic; no timestamps in binaries.
- Deleting referenced objects warns and never silently breaks references.

## Testing and done

A task is done when:

- It compiles under the correctness profile with no warnings.
- Unit tests pass; golden/validation tests pass for rendering changes.
- ASan/UBSan clean; TSan clean for job code.
- Hot-path changes have benchmarks with numbers.
- Public API changes are versioned and documented; ADRs updated.
- The phase acceptance demo still works.

Run the gates in `tools/test.sh`; add tests next to the module they cover.

## Decision process

When a decision is needed:

1. State the context and constraints.
2. Offer 2–4 options with trade-offs and a recommendation.
3. Ask the user; do not silently pick a direction.
4. Record the outcome in an ADR and update `PLAN.md` if it changes a locked
   decision.

## Anti-goals (do not build now)

Scripting VM, macOS/web, real-time collaboration, full The Truth replication,
engine-wide plugin DLLs, skeletal animation, rigid-body dynamics, runtime shader
compilation in shipping, custom docking UI, raw Vulkan as the primary API, full
creation-graph asset cooking. See `PLAN.md` §1.3.
