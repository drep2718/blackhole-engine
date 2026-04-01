# Photon Ray Ultra — Master Build Plan

## Context

Build a real-time black hole & starfield simulation engine in C++ from scratch. The goal is to develop quant-level C++ systems engineering skills (SIMD, lock-free threading, memory layout, benchmarking) through a visually stunning physics simulation. This will be a portfolio piece targeting quant finance development roles (HRT, Citadel, etc.).

**Environment:** macOS Apple Silicon (arm64, 8 cores, 16GB, Apple Clang 17). ARM NEON for SIMD (128-bit, 4 floats). No libraries installed yet.

**Approach:** The user codes everything. I provide guidance, debugging help, and architecture decisions. Minimal external libraries (SDL2 for windowing, CMake for build).

---

## Setup: Install & Project Init

```bash
brew install cmake ninja sdl2 git
```

Project location: `~/PROJECTS/blackhole-engine/`

Directory structure:
```
blackhole-engine/
├── CMakeLists.txt
├── README.md
├── .gitignore
├── .clang-format
├── cmake/                    # Build config (warnings, sanitizers, SIMD detection)
├── include/bh/
│   ├── core/                 # types.h, allocator.h, timer.h
│   ├── math/                 # vec3.h, mat4.h, ray.h, coords.h
│   ├── render/               # camera.h, framebuffer.h, starfield.h, postprocess.h
│   ├── physics/              # schwarzschild.h, accretion_disk.h, redshift.h
│   ├── threading/            # thread_pool.h, work_queue.h, task.h
│   ├── simd/                 # simd_types.h, simd_math.h
│   └── platform/             # macos.h, linux.h
├── src/                      # Mirrors include/ structure + main.cpp
├── tests/                    # Unit tests per module
├── benchmarks/               # Perf benchmarks per component
├── docs/                     # Architecture, physics derivations, SIMD guide
├── tools/                    # Star catalog generator, benchmark plotter (Python)
└── docker/                   # x86 cross-compilation for AVX benchmarks
```

Git: conventional commits (`feat:`, `perf:`, `bench:`), tag each phase (`v0.1-phase1`, etc.).

---

## Phase 1: Scaffold, Build System & Timing Infrastructure (3-5 days)

**Learn before starting:**
- RAII, move semantics, `std::unique_ptr`, `std::span`
- `alignas`, `alignof`, placement new
- Resource: Stroustrup "A Tour of C++" Ch. 5-7, 11-13

**Build:**
1. CMakeLists.txt: C++20, `-O3 -ffast-math -flto` for Release, detect ARM via `CMAKE_SYSTEM_PROCESSOR`
2. `AlignedAllocator<T, Alignment>` — STL-compatible allocator using `std::aligned_alloc(16, size)`. Works with `std::vector<float, AlignedAllocator<float, 16>>`.
3. `Timer` class wrapping `mach_absolute_time()` — Apple Silicon ticks every ~41.67ns (numer=125, denom=3). Must call `mach_timebase_info()` once at startup for conversion.
4. `BenchmarkRunner` — runs callable N times, discards outlier 5%, reports min/max/mean/stddev.

**Verify:**
- Allocate 1M floats, confirm `ptr % 16 == 0`
- Time empty loop 10K times, stddev < 5% of mean
- Debug vs Release shows 10x+ difference on trivial loops

**Quant signal:** Measurement infrastructure from day one = systems awareness.

---

## Phase 2: Math Library (1-2 weeks)

**Learn before starting:**
- Operator overloading, `constexpr` member functions, basic templates
- 3D vector math, spherical coordinates, rotation matrices
- Resource: Wikipedia "Spherical coordinate system", "Rotation matrix"

**Build:**
1. `Vec4f` — store as 4 floats `(x,y,z,w=0)`, `alignas(16)`, fills one NEON register
2. `Mat4f` — 4x4 transform matrix
3. `Ray` — origin + direction + t_min/t_max
4. `RayBatch` — SoA layout: separate arrays for ox,oy,oz,dx,dy,dz (for future SIMD)
5. Coordinate transforms: `cartesian_to_spherical` and `spherical_to_cartesian`
6. Unit tests for everything

**Performance target:** dot product < 2ns, Mat4*Vec4 < 5ns.

**Verify:**
- Dot product of perpendicular vectors = 0 within epsilon
- Coordinate round-trip within epsilon
- 1M dot products in < 5ms

**Quant signal:** Writing your own math library (not GLM) shows you build low-level numerical infrastructure.

---

## Phase 3: Software Renderer & Starfield (2-3 weeks)

**Learn before starting:**
- SDL2 event loop, `SDL_Texture`, `SDL_UpdateTexture`
- Ray generation from pinhole camera
- Peter Shirley "Ray Tracing in One Weekend" (free online)

**Build:**
1. SDL2 window (1280x720) with pixel buffer via `SDL_Texture` (ARGB8888, STREAMING)
2. Camera: position, orientation (look-at matrix), FOV, generates rays per pixel
3. Starfield: 5K-10K stars on celestial sphere. Use `theta = acos(2u-1)` to avoid pole clustering.
4. Star lookup acceleration: partition celestial sphere into grid in (theta, phi), check only local cells per ray
5. WASD + mouse camera rotation
6. FPS counter overlay

**Camera ray for pixel (i,j):**
```
dir = normalize(forward + (2i/w-1)*aspect*tan(fov/2)*right + (1-2j/h)*tan(fov/2)*up)
```

**Pipeline:** Generate rays → sample stars → write ARGB to buffer → `SDL_UpdateTexture` → `SDL_RenderPresent`

**Performance target:** 30+ FPS at 720p scalar.

**Verify:** Uniform star distribution, smooth camera, 30+ FPS consistently.

---

## Phase 4: ARM NEON SIMD Optimization (2-3 weeks)

**Learn before starting:**
- SoA vs AoS for SIMD (SoA = each `vld1q_f32` loads 4 useful values; AoS wastes 75%)
- NEON intrinsics: `vld1q_f32`, `vaddq_f32`, `vmulq_f32`, `vfmaq_f32`, `vrsqrteq_f32`, `vcgeq_f32`
- ARM guide "Optimizing C code with Neon intrinsics"
- ARM NEON Intrinsics Reference (arm-software.github.io)

**Build:**
1. NEON ray generation: process 4 horizontal pixels per iteration. Y/Z components identical, X varies linearly. Normalize with `vrsqrteq_f32` + Newton-Raphson.
2. NEON star test: 1 ray vs 4 stars in SoA — `vfmaq_f32` chain for dot products, `vcgeq_f32` for hit mask.
3. SoA `StarFieldSoA`: separate aligned arrays for x, y, z, brightness, color_r/g/b, count padded to multiple of 4.
4. Compile-time dispatch: `#ifdef __ARM_NEON` for NEON, scalar fallback otherwise.
5. Benchmark suite: scalar vs NEON, tabulated in README.

**NEON pitfalls to avoid:**
- Horizontal ops (`vaddvq_f32`) are expensive — avoid in inner loops
- No hardware float division — use `vrecpeq_f32` + Newton-Raphson
- No per-lane branching — use masks, accept wasted work on finished rays
- Avoid NEON↔scalar register transfers in loops (pipeline stall)
- Always prefer `vfmaq_f32` over separate mul+add (single rounding, one instruction)

**Performance target:** 2-3.5x speedup over scalar. (4x theoretical max reduced by memory bandwidth and masking overhead.)

**Verify:** NEON output matches scalar within float epsilon (pixel-by-pixel comparison). Use Instruments.app Time Profiler.

**Quant signal:** Hand-written SIMD with benchmarked comparisons is exactly what quant firms look for.

---

## Phase 5: Schwarzschild Black Hole Ray Tracing (3-4 weeks)

**Learn before starting — heavy physics reading phase:**
- Schwarzschild metric: `ds² = -(1-Rs/r)c²dt² + (1-Rs/r)⁻¹dr² + r²dΩ²`
- Null geodesics (set ds²=0 for photon paths)
- Effective potential: `V_eff = (1 - Rs/r) · L²/r²`
- Photon sphere at `r = 1.5·Rs`, critical impact parameter `b_crit = 3√3/2 ≈ 2.598 Rs`
- Resources:
  - Wikipedia "Schwarzschild geodesics" (full derivation)
  - James et al. 2015 "Gravitational lensing by spinning black holes" (Interstellar paper)
  - rantonels.github.io/starless/
  - 20k.github.io — "Rendering the Schwarzschild black hole in C++"

**Build:**

Integrate full coordinate geodesic equations (not Binet — needed for disk intersection in Phase 7):
```
dr/dλ = p_r
dφ/dλ = L/r²
dp_r/dλ = -dV_eff/dr
```

RK4 integration with adaptive step size: `dφ ≈ 0.01` far from hole, `≈ 0.001` when `|r - 1.5Rs| < 0.5Rs`.

**Per-pixel algorithm:**
1. Generate ray, compute impact parameter `b` relative to black hole
2. If `b < Rs`: black pixel (well inside critical)
3. Integrate geodesic via RK4, stepping in φ
4. Termination: `r < Rs` → black | `r > r_max` → map exit direction to starfield | `φ > φ_max` → black (numerical limit)
5. For escaped rays: total deflection angle determines which celestial sphere point is seen

**Performance target:** 10+ FPS at 720p scalar (each ray = 100-500+ RK4 steps).

**Verify:**
- Uniform bright background → perfect Einstein ring for centered black hole
- Shadow radius ≈ 2.598·Rs (pixel counting)
- Stars near edge appear distorted/duplicated (secondary images)
- Hamiltonian `H = p_r² + V_eff(r)` constant along each geodesic to O(h⁵)
- Compare against Starless project images

**Quant signal:** Numerical ODE integration with adaptive stepping = core quant skill (Monte Carlo, PDE solvers for options pricing, SDEs).

---

## Phase 6: Lock-Free Thread Pool & Parallel Rendering (2-3 weeks)

**Learn before starting:**
- `std::thread`, `std::mutex`, `std::atomic`, memory orderings (relaxed, acquire, release, seq_cst)
- False sharing and cache line padding
- Anthony Williams "C++ Concurrency in Action" Ch. 1-5, 7

**Build:**

**Chase-Lev work-stealing deque** — each worker owns a bounded ring buffer:
- Owner pushes/pops from bottom, other threads steal from top
- Pad `top` and `bottom` to **128-byte** boundaries (Apple Silicon SoC-level cache line, not 64-byte L1)
- Memory ordering: relaxed on owner's bottom, release fence after buffer write, acquire on stealer's top, seq_cst CAS when pop and steal race on last element

**Thread placement:** `pthread_set_qos_class_self_np(QOS_CLASS_USER_INTERACTIVE, 0)` for render workers (prefers P-cores). `thread_policy_set` with affinity does NOT work on ARM64 macOS.

**Tile-based rendering:** 64x64 pixel tiles. Each tile = ~114KB total (16KB pixels + ~98KB ray data) → fits in Firestorm L1 (128KB). Submit all tiles at frame start, workers pop from own deque, steal from random other when empty.

**Performance target:** 4-6x speedup on 8 cores (6 P-cores full speed + 2 E-cores at ~40% = ~6.8x theoretical max).

**Verify:**
- Pixel-identical output to single-threaded
- Plot FPS vs thread count (1, 2, 4, 6, 8)
- ThreadSanitizer (`-fsanitize=thread`) shows zero data races
- Count failed CAS ops per frame (should be rare)

**Quant signal:** Custom lock-free thread pool with work-stealing is THE most interview-relevant systems component. Document memory ordering choices in code comments.

---

## Phase 7: Accretion Disk, Doppler Effects & Visual Polish (3-4 weeks)

**Learn before starting:**
- Novikov-Thorne thin disk model, blackbody radiation (Planck's law, Wien's displacement)
- Doppler beaming, gravitational redshift
- Resource: Page & Thorne 1974 "Disk-Accretion onto a Black Hole"

**Build:**
1. **Disk intersection:** During RK4, check if ray crosses equatorial plane (θ crosses π/2). If crossing radius between ISCO (3Rs) and r_outer → disk hit.
2. **Temperature profile:** `T(r) = T_max · (Rs/r)^(3/4) · [1 - √(r_isco/r)]^(1/4)`
3. **Blackbody → RGB:** Precomputed 490-entry LUT (1000K-50000K in 100K steps) via CIE 1931 color matching functions → XYZ → sRGB.
4. **Doppler beaming:** `δ = 1/(γ(1 - v·cos(α)/c))`, intensity ∝ δ³, `T_obs = δ·T_emit`
5. **Gravitational redshift:** `T_observed = δ·T_emit·√(1 - Rs/r)`
6. **Bloom:** Threshold → separable Gaussian blur (NEON-accelerated) → additive blend
7. Runtime toggles: mass, disk radii, accretion rate, viewing angle

**Performance target:** 15+ FPS at 720p with threading.

**Verify:** Approaching disk side brighter/bluer, receding dimmer/redder. Disable Doppler → disk is symmetric. Compare against Interstellar paper images.

---

## Phase 8: AVX Cross-Compilation, Benchmarks & Portfolio (2 weeks)

**Build:**
1. **SIMD abstraction layer:** `SimdFloat4` mapping to NEON or SSE4.1 via `#ifdef`
2. Optional AVX2 `SimdFloat8` path (8 rays at once)
3. Docker Linux build for x86 compilation (note: Docker on Apple Silicon uses emulation, NOT real x86 perf — use cloud instance for true AVX numbers)
4. **Comprehensive benchmarks:** scalar vs NEON vs threaded, with FPS and rays/sec tables
5. **README:** Hero GIF, architecture diagram, benchmark table, 3-command build instructions
6. Clean git history with phase tags

**Final expected performance:**

| Config | 720p FPS (est.) |
|---|---|
| Scalar, 1 thread | ~3 |
| NEON, 1 thread | ~8-10 |
| NEON, 8 threads | ~40-50 |

---

## Key References

**Physics:**
- Wikipedia "Schwarzschild geodesics"
- James et al. 2015 — Interstellar gravitational lensing paper
- rantonels.github.io/starless/
- 20k.github.io — Schwarzschild black hole in C++
- Page & Thorne 1974 — Disk accretion

**C++ / Systems:**
- Stroustrup "A Tour of C++"
- Anthony Williams "C++ Concurrency in Action"
- ARM NEON Intrinsics Reference (arm-software.github.io)
- ARM "Optimizing C code with Neon intrinsics"

**Apple Silicon specifics:**
- Cache lines: 64B L1, 128B SoC-level (pad atomics to 128B to prevent false sharing)
- `mach_absolute_time()` ticks every ~41.67ns (numer=125, denom=3)
- Thread affinity via `thread_policy_set` does NOT work — use QoS classes instead
- `pthread_set_qos_class_self_np(QOS_CLASS_USER_INTERACTIVE, 0)` for P-core preference

---

## Phase Dependency Graph

```
Phase 1 (Scaffold) → Phase 2 (Math) → Phase 3 (Renderer) ──┐
                                                              │
                                       Phase 4 (SIMD) ──────┼→ Phase 5 (GR Physics)
                                                                       │
                                                                       ↓
                                                                 Phase 6 (Threading)
                                                                       │
                                                                       ↓
                                                                 Phase 7 (Accretion Disk)
                                                                       │
                                                                       ↓
                                                                 Phase 8 (AVX + Portfolio)
```

Total estimated timeline: ~5-6 months at a steady pace.
