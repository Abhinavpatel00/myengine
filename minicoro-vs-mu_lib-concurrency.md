# Stackful coroutines (minicoro) vs mu_lib concurrency

Notes on [minicoro](https://github.com/edubart/minicoro) and how it compares with the
concurrency primitives in `/home/lk/mygames/mugfx/mu_lib`.

---

## 1. What minicoro is

Single-file C library (`minicoro.h`, ~2000 lines, MIT-0 / public domain) for
**asymmetric stackful coroutines**.

- **Stackful**: each coroutine owns a real call stack, so it can yield from *anywhere*,
  including nested function calls. This is what separates it from C++20 coroutines /
  `async`/`await` (stackless).
- **Asymmetric**: `resume` (caller) / `yield` (callee), like Lua coroutines.
- Implemented with a tiny assembly context switch (inspired by Lua Coco / Mike Pall),
  falling back to `ucontext`, Windows fibers, or Emscripten/Binaryen asyncify.
- No dependencies, C89-compatible, custom allocators, per-coroutine LIFO storage,
  nested coroutines, per-thread coroutines.

Measured switch cost (minicoro README, x86_64 Linux, preallocated):

| Method   | Context switch | Create | Destroy |
|----------|----------------|--------|---------|
| assembly | ~9 cycles      | ~31    | ~14     |
| ucontext | ~352 cycles    | ~383   | ~14     |

### API summary

```c
mco_desc d = mco_desc_init(entry_fn, stack_size); /* 0 = default */
d.user_data    = ptr;      /* mco_get_user_data */
d.storage_size = 1024;     /* push/pop buffer   */
mco_coro* co;
mco_create(&co, &d);       /* created, not started (MCO_SUSPENDED) */
mco_resume(co);           /* run until entry returns or mco_yield  */
mco_yield(co);            /* inside the coroutine                */
mco_status(co);           /* SUSPENDED / RUNNING / NORMAL / DEAD  */
mco_destroy(co);          /* only when DEAD or SUSPENDED          */

/* data both ways, LIFO storage */
mco_push(co, &val, sizeof val);   /* before resume/yield */
mco_pop(co, &val, sizeof val);    /* after  yield/resume */
```

### Key caveats

- Never let C++ exceptions cross a coroutine boundary.
- RAII destructors on a suspended stack do not run on destroy: resume to completion or
  clean up deliberately.
- `mco_coro` handles are not thread-safe; one worker at a time.
- Stacks do not grow; overflow is UB. Default 56 KB, or ~2 MB with
  `MCO_USE_VMEM_ALLOCATOR` (virtual-memory backed, physical pages on demand).
- WebAssembly requires Emscripten `-s ASYNCIFY=1` (real cost).

---

## 2. What mu_lib has instead

`mu_lib` has **no stackful coroutine/fiber library**. `grep -ri "fiber|coroutine" mu/`
returns nothing. What exists:

| Thing | File | What it is |
|---|---|---|
| Job/task scheduler | `mu/mu_task_scheduler.h` (+ `mu/mu_thread_system.h`) | Priorities, counters/groups, dependency tracking, parallel-for, `mu_sched_assist()` |
| Staged job board | `mu/mu_job_board.h` | Slot reservation, job stages, post/claim/tick/release |
| Task examples | `tasks_not_threads/` | Tasks-not-threads examples |
| Scoped cleanup across `longjmp` | `mu/mu_scope_stack.h` | setjmp/longjmp-safe scope stack + `mu_scope_purge_to()` |
| Fiber benchmarks only | `perf_test/bench_multithreading_separate.c` (MT-5) | Naughty Dog-style 64 KiB fiber switch measured at 8.58 ns (18 cycles), 1301.95× faster than OS wake |
| Fiber design docs | `dodnotes.txt` §M.7, `docs/DOD_REFERENCE.md` §M.10, `.agents/skills/multithreading-dod/` | M:N fiber job system design, not implementation |

`mu_task_scheduler.h` architecture (from its header):

- Fixed 64B cache-line-aligned slot pool, ABA-tagged lock-free stack
  (0 heap allocations on submit/complete).
- Bounded Vyukov MPMC priority injector rings (HIGH/NORMAL/LOW).
- Per-worker 64B-padded Chase-Lev work-stealing deques.
- Intrusive O(1) waiter lists per `mu_sched_counter`.
- Zero-alloc stack-based `parallel_for` with worker assist on nested waits.

---

## 3. The one axis that matters

**Whose stack does the code run on, and who decides when it switches away?**

```
                    WHO OWNS THE STACK?           WHO CAN SWITCH AWAY?
  ┌──────────────────────────────────────────────────────────────────────┐
  │ OS thread      │ kernel-provided, big     │ kernel, at any instruction│
  │                │ (~8 MB, grows)           │ (preemption, syscall)     │
  ├──────────────────────────────────────────────────────────────────────┤
  │ Job / task     │ the worker thread's      │ only when the task returns │
  │ (mu scheduler) │ stack (shared pool)      │ or explicitly waits       │
  ├──────────────────────────────────────────────────────────────────────┤
  │ Stackful       │ per-coroutine buffer     │ anywhere inside the body, │
  │ coroutine      │ (56 KB .. 2 MB)          │ at an explicit yield      │
  │ (minicoro)     │                          │                           │
  ├──────────────────────────────────────────────────────────────────────┤
  │ Stackless      │ the caller's stack       │ only at co_await / await  │
  │ coroutine      │ (state lives in a heap   │ points in that function   │
  │ (C++20)        │ frame object)            │                           │
  └──────────────────────────────────────────────────────────────────────┘
```

Going down the table: cheaper to switch, smaller footprint, **less freedom about where
you can suspend**.

---

## 4. Diagram: control flow of the four models

### (1) OS thread — preemptive

```
CPU ──► thread A ──────────────────────────┬──────────► thread A
                                           │  (kernel timer IRQ:
                                           │   saves ALL registers,
                                           ▼   picks thread B)
                                         thread B
```

Cost: ~11 µs block/wake (mu_lib MT-5 baseline), full TLB/cache churn. You never wrote a
switch point; it can happen between any two instructions.

### (2) Job / task — mu_task_scheduler

```
worker ──► [ pop task ] ──► fn(ctx) ──────────────────────► return
                                                          │
           (no suspend inside fn; the stack unwinds)       ▼
                                                      [ next task ]
```

A "wait" inside a task either:

- parks the OS thread on a condvar (classic; can deadlock the pool), or
- calls `mu_sched_assist()`: the same thread re-enters the scheduler and runs other
  ready tasks on top of its own stack until the counter reaches 0.

That is "cooperative assist", mu's answer to the fiber-wait problem.

### (3) Stackful coroutine / fiber — minicoro, Naughty Dog fibers

```
main ── mco_resume(co) ──►  co stack: f1() → f2() → f3()
                                              │ mco_yield(co)
main ◄─────────────────────────────────────────┘
```

`f3`, `f2`, `f1` locals are all still alive on `co`'s stack; the next resume continues
exactly after the yield, even from inside `f3`.

Cost: ~9 cycles (minicoro asm) / ~18 cycles (Naughty Dog 64 KiB fiber) / ~352 cycles
(ucontext).

### (4) Stackless coroutine — C++20

```
caller ──► coro frame (heap) ── co_await ──► caller
              │  state machine generated by the compiler
```

You may only suspend at `co_await` in *that* function; nested ordinary calls cannot
suspend. Tiny per-task memory, no stack switch at all.

---

## 5. Diagram: what a "wait" costs

Waiting for a child job / IO event:

```
  A. Block the OS thread          B. Assist (mu_sched_assist)   C. Switch fiber
  ─────────────────────           ─────────────────────         ─────────────────
  worker ─► condvar sleep         worker ─► run other tasks     worker ─► fiber B
     │         ▲                     │          ▲                  │        (stack swap)
     │   ~11 µs │ wake               │   no OS   │                  │  ~8.6 ns
     ▼         │                    ▼  switch   │                  ▼
   kernel ─────┘                  back to wait  └── progress      fiber A sleeps,
                                                                  stack preserved
  pro: frees the core             pro: gets work done on the     pro: suspend MID-
  con: latency, cache loss,       same stack; no deadlock        FUNCTION, resume
       deadlock risk when         con: only helps if the         anywhere later
       waiting on work behind     waiter IS a worker
       yourself
```

- **A** is `mu_sched_group_wait` from a non-worker (condvar).
- **B** is what `mu_task_scheduler` does when a *worker* waits on a counter it owns:
  assist in a loop, nap 2 ms otherwise. Solves the classic fork-join deadlock
  (`worker_count=1, task A waits on its own children ⇒ hang`) without fibers.
- **C** is what fibers add: the waiter's continuation is preserved, so it can simply
  leave and be resumed later on any worker (Naughty Dog M:N design, §M.10).

**Assist is a cheaper 80% solution; fibers are the remaining 20%** (suspending an
arbitrary call stack, resuming it later, possibly on another core).

---

## 6. Diagram: memory footprint

```
OS thread (per worker, fixed pool):
  ┌──────────────────────── 8 MB virtual reservation ──────────────────────┐
  │ used ░░░░░░░░░░░░░ (guard page at the bottom)                           │
  └────────────────────────────────────────────────────────────────────────┘

Job task (mu):
  ┌── worker stack (already exists) ──┐
  │ fn frame ░░                       │   extra cost per task: ~a slot + queue entry
  └───────────────────────────────────┘   (zero-alloc slot pool, 4096 slots default)

Stackful coroutine (minicoro, default):
  ┌──── 56 KB calloc'd (or 2 MB virtual with MCO_USE_VMEM_ALLOCATOR) ────┐
  │ ░░░░░░░ actual usage grows down from the top ░░░░░                     │
  └───────────────────────────────────────────────────────────────────────┘

Stackless coroutine (C++20):
  ┌── heap frame ──┐
  │ locals + state │   tens..hundreds of bytes
  └────────────────┘
```

Rule of thumb: thousands of live suspended things ⇒ stackless or vmem stackful;
dozens/hundreds ⇒ plain fibers; runs-to-completion work ⇒ jobs.

---

## 7. Diagram: where each mu_lib piece sits (and where minicoro would sit)

```
                    ┌───────────────────────────────────────────────┐
   game / frame     │  gameplay scripts, cutscenes, AI, streaming    │
   logic layer      └──────────────────────┬────────────────────────┘
                                           │ needs suspend-mid-function?
                    ┌──────────────────────▼────────────────────────┐
                    │  [NOT PRESENT]  stackful coroutine / fiber     │  ◄── minicoro
                    │  would live here: mu_coroutine.h              │      would go here
                    └──────────────────────┬────────────────────────┘
                                           │ resume = run a job
                    ┌──────────────────────▼────────────────────────┐
   scheduling       │  mu/mu_task_scheduler.h                       │
   layer            │  priorities · counters/groups · parallel_for   │
                    │  work-stealing deques · MPMC injector rings    │
                    │  assist-on-nested-wait                        │
                    └──────────────────────┬────────────────────────┘
                    ┌──────────────────────▼────────────────────────┐
   OS substrate     │  mu/mu_thread_system.h                        │
                    │  fixed worker pool · mutex/condvar · atomics   │
                    └───────────────────────────────────────────────┘

   orthogonally:
     mu/mu_job_board.h     job lifecycle/stage bookkeeping (post→claim→tick→release)
                           NOT a continuation mechanism; pairs with the scheduler
     mu/mu_scope_stack.h   setjmp/longjmp-safe cleanup; a one-way non-local jump
                           (closest low-level cousin of a context switch, but
                            it never comes back)
     perf_test/… MT-5      measures the fiber context switch (8.58 ns) but ships
                           no fiber API
     docs §M.10            the M:N fiber design (pool, wait counters, resume) — docs only
```

---

## 8. Diagram: how minicoro + mu would compose, if added

```
mu worker thread (OS thread stack)
  │
  ├─ mu_sched runs a slot whose task is:  resume_coroutine(ctx)
  │     │
  │     ├─ mco_resume(ctx->co) ──────────────► coroutine stack (56 KB, heap)
  │     │                                         │  runs game script:
  │     │                                         │    wait_frames(2) → mco_yield
  │     │                                         │    (frames f1,f2,f3 stay alive)
  │     ◄─────────────────────────────────────────┘
  │     │  yield package read via mco_pop(co, &wait, …)
  │     └─ scheduler re-submits when wait completes (timer, event, handle)
  │
  └─ next task …

Rules that keep this legal (from docs §M.10):
  • never hold a pthread mutex across a fiber wait (fibers migrate threads)
  • a coroutine handle is resumed by one worker at a time (not thread-safe)
  • avoid thread_local in coroutine code
  • stack overflow is UB → size stacks or use vmem allocator with guard pages
```

---

## 9. Side-by-side comparison table

| | OS thread | Job task (mu) | Stackful coroutine (minicoro/fiber) | Stackless coroutine |
|---|---|---|---|---|
| Stack | kernel, ~8 MB | worker's shared stack | own 56 KB–2 MB buffer | heap frame, tiny |
| Switch cost | ~11 µs block/wake | ~0 (no switch at all) | ~9–18 cycles (asm), ~352 (ucontext) | ~0 (return, no stack swap) |
| Switch trigger | kernel, involuntary | task return / wait | explicit `mco_yield` | explicit `co_await` |
| Suspend mid-function | yes (but racy) | no | yes, anywhere in the body | no, only at await points |
| Parallelism | real | real (N workers) | cooperative; M:N if mapped to workers | cooperative |
| Per-instance memory | huge | ~slot | ~stack size | ~state size |
| Thousands of instances | no | yes | with vmem allocator, yes | yes |
| Typical mu_lib tool | `mu_thread_system.h` | `mu_task_scheduler.h` | *(nothing; docs + bench only)* | *(nothing)* |

---

## 10. When to reach for which

```
Is the work pure CPU and finite?
   └─ yes → job task (mu_task_scheduler). No coroutine needed.

Does the logic need to pause in the middle of a deep call chain
(script waiting on animation, load streaming, AI step-by-step)?
   └─ yes → stackful coroutine (vendor minicoro) mapped onto scheduler tasks.

Can the pause be restructured into a small state machine /
explicit continuation struct?
   └─ yes → prefer that; zero-cost and already expressible with
            mu_timeline.h / mu_dag.h / a plain state enum.

Is the wait inside a worker and on work queued behind it?
   └─ use mu_sched_assist (already solved) before reaching for fibers.

Need to abort a whole scope of work with cleanup?
   └─ mu_scope_stack.h + longjmp purge (one-way, not a coroutine).
```

**Bottom line:** mu_lib is fully equipped at the OS-thread and job layers, and the fiber
layer exists only as design notes and a benchmark. minicoro would fill the one empty box
in §7: a suspension mechanism for code that can't be restructured into tasks.
