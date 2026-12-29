+++
title = 'Debugging Vulkan Memory Aliasing and Copy-on-Write Stalls in xcx-recomp'
date = 2026-12-29T08:00:00-05:00
layout = 'case-study'
draft = false

[[glance]]
label = "Scope"
text = "37 merged C, Vulkan, Linux, and ARM64 PRs in jmars125/xcx-recomp (Dec 16–27, 2026)"

[[glance]]
label = "Crash fix"
text = "386 MiB render-target pool overflow wrapping unchecked NULL offsets into aliased memory (#720, #721)"

[[glance]]
label = "Perf win"
text = "eliminated 103.6 CoW page faults/frame and lifted 720p avg FPS +10.4% on Linux/RADV (#657)"

[[glance]]
label = "Validation"
text = "10-resolution unit suite, async mirror probes, C11 release/acquire atomics (#737), 0 validation errors at 4K"
+++

Memory bugs in graphics runtimes rarely fail where they start. A missed allocation check or a race between a worker thread and an async replay queue shows up minutes later as corrupted textures, broken lighting, or a crash during a scene transition.

Between December 16 and December 27, 2026, I contributed 37 merged pull requests to [jmars125/xcx-recomp](https://github.com/jmars125/xcx-recomp/pulls?q=is%3Apr+author%3AHK47196+is%3Amerged), a C and Vulkan static recompilation runtime for Windows and Linux. Two of those investigations show how tracing state from symptom to root cause, then locking the fix behind automated tests, prevents regressions across both correctness and performance.

{{< flow title="Investigation loop" items="symptom or regression|memory & thread trace|minimal root-cause fix|regression test suite|benchmark & 0-error validation" >}}

## 1. Tracing a Delayed 1440p/4K Crash to an Unchecked 386 MiB Pool Overflow (`#720`, `#721`)

Users running above 1080p hit delayed crashes during normal play and fast travel. The crash did not point at the allocator directly, because the corrupted objects belonged to unrelated guest systems.

### Root Cause

The guest executable hardcoded its GPU root heap at 535 MiB and its compressible render-target (`0xa4`) pool inside it at 386 MiB. Above 1080p, startup scratch render targets alone exceeded 386 MiB (438.7 MiB at 1440p, 860.7 MiB at 4K) on top of four display frames. When the guest allocator returned `NULL`, none of its callers checked the return value. One caller subtracted the pool base in 32-bit arithmetic (`0 - 0x45dc0000 = 0xba240000`), placing transient scratch render targets inside the guest's `L.alias` region. Small targets then qualified for CPU write-back and silently overwrote live guest objects once normal play expanded into those addresses.

### Fix and Defense in Depth

- **Dynamic pool sizing (`#720`):** Computed exact guest-equivalent scratch and display-frame requirements via `nvn_tex_layout()`, growing the pool in 16 MiB steps (+192 MiB at 1440p, +688 MiB at 4K, +1408 MiB at 5K) under the allocator's signed 32-bit `< 2048 MiB` ceiling, and filtering out-of-budget presets out of the display menu.
- **Null-allocation guard (`#720`):** Added an epilogue guard (`rtguard`) that fast-paths non-`NULL` returns in one branch and aborts with a clear fatal message in logs if the `0xa4` heap handle ever returns `NULL`, rather than silently corrupting memory.
- **NVN and Vulkan pool-bounds hardening (`#721`):** Checked `[off, off + size)` against pool bounds during texture initialization so out-of-pool descriptors never alias or overwrite host storage belonging to unrelated valid textures.
- **Verification:** Added unit tests across 10 golden resolutions (`tests/wide_fit_check.c`, `tests/wide_fit_test.py`) covering pool sizing, budget limits, and opt-out guards, verified a negative control catching the stock 386 MiB OOM immediately, and ran live shaded 1440p (2,221 frames) and 4K (2,189 frames) sessions with 0 Vulkan validation errors and 0 out-of-pool textures.

## 2. Replacing Lazy Copy-on-Write Page Faults with Eager Dirty-Page Snapshots (`#657`)

Under asynchronous Vulkan replay (`XCX_REPLAY_ASYNC=1`), the original lazy copy-on-write snapshot path write-protected 64 KiB blocks at submit time and copied them on write faults. In busy scenes, that produced over 100 page faults per frame and risked stalling if the 256 MiB saved-copy arena filled.

### Fix and Verification

- **Eager submit-time capture (`runtime/vk_memory.c`):** Queried write watch at submit time and copied dirty 4 KiB pages directly into reusable 8 MiB host staging chunks retired on GPU completion, while keeping `XCX_MIRROR_COW_MODE=lazy` intact as a fallback.
- **Edge-case hardening & probes:** Serialized guest copies with GPU write-back tracking, routed skipped write-back pages and failed captures through a mirror-only retry list, and added 4 new concurrency/mirror test cases in `runtime/vk_exec_probe.c` (read-before-overwrite, back-to-back async overwrites, empty post-mirror submissions, and explicit flushes around GPU-owned textures).
- **Measured result:** On paired 30-second reversed runs (1,800 pooled frames, Ryzen 7 5700X3D, Radeon RX 6700, Linux/RADV, 0 warnings, 0 fallbacks), eager mode eliminated **103.6 page faults/frame** at 720p, lifting average FPS by **+10.4% (108.72 to 119.99 FPS)** and 1% lows by **+4.8% (83.76 to 87.75 FPS)**.

## 3. Closing Lock-Free Async Replay Races (`#737`, `#647`, `#648`, `#599`, `#651`)

Alongside the memory work, I closed C11 mixed atomic/non-atomic data races where asynchronous replay read Vulkan pipeline handles and texture/sampler generation counters lock-free while worker and guest threads updated them with plain stores (`#737`, fixed with release/acquire atomics). Additional merged fixes gated read-only stencil operations so unnecessary feedback barriers wouldn't disable Early-Stencil (`#647`), pinned `NVNprogram` objects and shader control sections to remove synchronous async-replay queue drains without racing freed guest memory (`#648`), prevented recycled storage entries from hijacking newer texture slots (`#599`), and redirected sampled slots to GPU-written same-shape aliases (`#651`).
