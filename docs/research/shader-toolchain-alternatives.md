# Shader toolchain — Slang vs Shokado/Bento for creation graphs

Status: research / decision pending
Question: does choosing Slang make creation graphs (shader graphs, variants,
reflection, linking) harder, and should the engine use Slang or Shokado?

Short answer: **no, Slang does not make creation graphs harder — it makes the
shader-graph part easier, at the cost of a C++ dependency.** Shokado makes the
embedding and IR part easier, at the cost of building reflection yourself and
accepting alpha maturity. The right move is to put both behind one engine-owned
interface and settle it with a small spike.

---

## 1. What creation graphs need from a shader toolchain

A creation graph that authors materials/shaders must:

1. **Generate code from nodes** — compose functions, types, and constants into a
   shader module (source text or IR).
2. **Specialize variants** — feature flags (normal map on/off, alpha test,
   skinning, light count), material constants that must be compile-time.
3. **Link shared code** — BRDF library, std library, generated snippets,
   subgraphs, imported modules.
4. **Reflect** — entry points, stage inputs/outputs, descriptor bindings
   (set/binding), push constants, specialization constants, workgroup sizes.
5. **Compile to SPIR-V** (and later other targets) for Vulkan pipelines.
6. **Cache and hot reload** — content-hash the module + variants, recompile on
   edit, never block the frame.
7. **Report errors against graph nodes** — node ID + pin + message, not a raw
   SPIR-V dump.
8. **Optionally evaluate CPU-side graph logic** — constant folding, asset
   processing, parameter math.

The shader language choice matters most for (1), (2), (3), and (4).

---

## 2. Slang

**What it is**: a production shader language and compiler (HLSL-like) with
modules, generics, interfaces, specialization parameters, and a reflection API.
Targets include SPIR-V, HLSL, GLSL, Metal, and CUDA. Apache-2.0 (with LLVM
exceptions). Used in production by NVIDIA and several engines.

**Creation-graph fit**
- **Codegen**: emit Slang source per node/function; generated modules are
  readable and debuggable.
- **Variants**: generics and specialization parameters are exactly the
  mechanism shader graphs need; specialization can happen at runtime.
- **Linking**: module system and component-type composition link generated
  code with the std library and shared BRDF modules.
- **Reflection**: mature reflection API gives program layout, parameters,
  bindings, stage IO — directly feeds Vulkan pipeline layouts and bindless
  slots.
- **Errors**: source locations map back to generated code; we map generated
  line ranges to graph node IDs.

**Costs**
- C++ library; embedding in a C engine needs a C wrapper and a C++ runtime in
  the build (even if the public engine API stays C).
- Large binary/build; slower to compile than a small C compiler (still fine
  asynchronously for editor edits).
- The stable surface is the compiler API; the IR is not a stable public
  builder, so graph→shader is source generation, not direct IR construction.
- Runtime deployment of the compiler (if shipping runtime shader compilation)
  adds size; offline cooking avoids this.
- C API exists but the richest reflection/specialization surface is C++.

**Difficulty for creation graphs**: low. The hard parts (reflection,
specialization, linking) are solved. The hard part becomes the C++ boundary and
build integration.

---

## 3. Shokado + Bento

**What it is**: a C11 GPU compiler infrastructure — IR, verifier, optimizer,
linker, code generators (SPIR-V for Vulkan 1.0–1.4, DXIL, AIR, GLSL), and a VM.
Bento is its shader language with first-class barriers, subgroups, uniformity,
and uber-shader concepts. MIT, zero dependencies, vendorable as a single
header. Current version 0.1.1-alpha.

**Creation-graph fit**
- **Codegen**: generate Bento source, or build Shokado IR directly (the IR is
  the product, not an internal detail). Direct IR construction is a genuine
  advantage for graph compilers.
- **Variants**: modules, generics, `const` evaluation, and `const if`/`for`
  cover feature specialization; the VM can evaluate compile-time graph logic.
- **Linking**: the linker merges modules and resolves imports; designed for
  composing generated code with a std library.
- **Reflection**: **not provided as a high-level API.** Bindings, locations,
  and stages exist in the IR/AST, so we can build a reflection layer by walking
  them — but that layer is ours to write, test, and maintain.
- **Errors**: diagnostics carry locations; mapping to graph nodes is our job.

**Costs**
- Alpha: the C API is still changing (the changelog shows API reshuffles);
  pin a release and expect to patch/vendor.
- Small ecosystem and little AI training data for Bento; generated shaders may
  be harder for an AI to write correctly without examples.
- No ready reflection/pipeline-layout layer; budget real work for it.
- Fewer users means fewer bug reports; we become early adopters.
- Bento is a new language for the team and for users writing custom shaders.

**Benefits**
- C-only, no C++ dependency, small and vendorable — matches the engine's
  `mu_lib` philosophy.
- Public IR + linker + optimizer + VM: the best foundation if the engine wants
  its own shader-graph compiler and CPU-side graph evaluation.
- Safe on untrusted input (a stated design goal), which matters for modding and
  user-authored shaders.
- Multi-target codegen gives a path beyond Vulkan (DXIL, AIR, GLSL) without a
  second compiler.

**Difficulty for creation graphs**: medium. The compiler core is there; the
graph-facing layer (reflection, diagnostics mapping, variant policy) is ours.

---

## 4. Comparison

| Criterion | Slang | Shokado/Bento |
|---|---|---|
| Language | Slang (HLSL-like) | Bento |
| Implementation | C++ | C11, zero deps, vendorable |
| License | Apache-2.0 (LLVM exceptions) | MIT |
| Maturity | Production-proven | Alpha (0.1.1) |
| Targets | SPIR-V, HLSL, GLSL, Metal, CUDA | SPIR-V (Vulkan 1.0–1.4), DXIL, AIR, GLSL |
| Modules/linking | Yes (component types) | Yes (linker) |
| Generics/specialization | Excellent | Good (generics, const eval) |
| Reflection | Mature API | Build it from IR/AST |
| Direct IR construction | No (source generation) | Yes (public IR) |
| CPU evaluation/VM | Compile-time eval only | IR evaluator + VM |
| Runtime compile footprint | Large | Small |
| AI familiarity | High (HLSL-like, widely used) | Low (new language) |
| Build integration in C engine | C++ wrapper + runtime | Drop-in C |
| Alpha/API-churn risk | Low | High |
| Graph codegen effort | Low | Medium (reflection layer) |
| Long-term control | Medium | High |

---

## 5. Direct answer to the concern

"Will Slang make creation graphs difficult?"

- **Shader graphs**: no — Slang is arguably the easier choice. Reflection and
  specialization are the two things shader graphs need most, and Slang has both.
- **Creation graphs as an asset/data pipeline**: Slang is a shader compiler; it
  does not evaluate CPU graph logic. If graphs must run CPU-side transforms,
  that logic lives in our engine regardless of shader backend. Shokado's VM is
  a convenience, not a requirement.
- **The real Slang cost** is C++ in the build and a larger deployment, not the
  graph model.
- **The real Shokado cost** is building reflection and living with alpha, not
  the graph model.

So the decision is about **embedding/build/maturity vs control/IR/VM**, not
about whether creation graphs are possible.

---

## 6. Recommended architecture: one interface, backend-swappable

No engine code outside the shader backend may include Slang or Shokado headers.

```c
typedef struct eng_shader_module eng_shader_module;

typedef struct eng_shader_desc {
    const char *source;        /* generated Bento or Slang */
    const char *entry_point;
    eng_shader_stage stage;
    const eng_shader_macro *macros;
    uint32_t macro_count;
    const char *debug_name;
} eng_shader_desc;

typedef struct eng_shader_reflection {
    eng_shader_resource *resources;   /* set, binding, type, name */
    uint32_t resource_count;
    eng_shader_io *inputs, *outputs;  /* location, type, name */
    uint32_t input_count, output_count;
    eng_shader_push_constant *push_constants;
    uint32_t push_constant_count;
    uint32_t workgroup[3];
} eng_shader_reflection;

eng_shader_module *eng_shader_compile(const eng_shader_desc *desc);
bool eng_shader_reflect(eng_shader_module *m, eng_shader_reflection *out);
void eng_shader_destroy(eng_shader_module *m);
```

The backend implements: compile to SPIR-V, reflect, link modules, cache by
content hash. The graph compiler targets this interface, not a specific
language. A backend can generate Bento or Slang source; the interface does not
care.

This also gives a migration path: start with one backend, add the other later
for shipping/runtime, or keep Slang for the editor and Shokado for lean runtime
cooking if that proves worthwhile.

---

## 7. Spike before committing

Run a Phase 0 shader spike with the same tiny creation graph implemented twice:

**Graph**: base color texture + normal map toggle + roughness + one directional
light + shadow; vertex + fragment stages; one feature variant (normal map
on/off).

**Measure**
- Integration effort: LOC, build changes, C/C++ boundary, time to first
  pipeline.
- Compile latency: cold/warm, median and p95 for a small shader and for a
  10-variant set.
- Reflection completeness: descriptors, push constants, stage IO, workgroup
  size; how much manual parsing is needed.
- Runtime: SPIR-V validates; pipeline creates; renders correctly.
- Hot reload: edit a node parameter → recompile → swap pipeline without a
  restart.
- Diagnostics: error quality and ability to map to graph nodes.
- Footprint: binary size, build time, dependency count.
- AI-friendliness: can an AI write/debug the generated shader language from the
  repo's docs and examples?

**Pass criteria**: reflection covers every resource without manual SPIR-V
patching; compile < ~100 ms for a small shader on the reference machine (p95);
errors carry source locations; Linux build works from the pinned source; hot
reload works.

**Decision rule**
- If both pass: prefer **Shokado** for the C/vendor/IR/VM fit, keep Slang as a
  second backend behind the interface.
- If Shokado fails on reflection/maturity/time: use **Slang** now, revisit
  Shokado later.
- If both fail: GLSL/glslang is the emergency fallback; creation graphs still
  work, with weaker specialization.

---

## 8. Open decisions

1. Spike both, or commit now to one?
2. If both pass, which is the default backend?
3. Is runtime shader compilation a shipping requirement, or is offline cooking
   enough? (This strongly favors Shokado if runtime compile must be small.)
4. Do users write raw Bento/Slang shaders, or only graph-authored shaders?
   (Raw shader support affects language familiarity and documentation.)
