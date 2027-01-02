# RaysHouse & Foreplay Render — 72-PR Verified Benchmark Report

> **Honest Hardware & Oracle Disclosure:**
> Unless explicitly marked **`NVIDIA RTX (x17)`** or **`CPU`**, every GPU timing and parity number in this report was measured on **Apple M5 (Metal, integrated GPU)** running `wgpu 30` with `--release --locked` builds and `non_finite == 0`.
> Matched-scene **NVIDIA RTX 3070 (`x17`)** and **Unreal Engine 5.8 Lumen + DLSS** oracle captures are wired into `scripts/real_video_scorecard.py --compare-oracle` and remain **pending live capture** — no discrete-GPU or UE 5.8 numbers are fabricated or extrapolated here.

---

## 1. Native `enable f16;` Dual-Path Compute Speedups (`f16` I/O + `f32` Accum)

All native `f16` kernels are strictly gated on `device.features().contains(wgpu::Features::SHADER_F16)`, preserve `Capabilities::empty()` / `SHADER_FLOAT16_IN_FLOAT32` fallbacks for WebGPU/lavapipe, add **`0 B` extra VRAM**, and keep all accumulations in `f32` with IEEE-754 non-finite sanitization (`non_finite == 0`).

| Kernel / Module | Resolution / Workload | `f32` / `u32` p50 | Native `f16` p50 | Speedup | Max Error | Default Policy |
|---|---|---:|---:|---:|---:|---|
| `rays_house::pixsoma_full_c64` (`CT12-B`, `22,888` params) | `256×256` (`Apple M5 Metal`) | `20.743 ms` | **`10.454 ms`** | **`1.98×`** (`1.90×` initial) | `0.000004` normal / `0.000000` extreme | Auto-enabled on `SHADER_F16` |
| `rays_house::haar_nrc` (Haar Neural Radiance Cache) | `Apple M5 Metal` | baseline | native `f16` | **`2.41×`** | `< 1e-4` | Auto-enabled on `SHADER_F16` |
| `rays_house::sun_nrc` (Sun Neural Radiance Cache) | `Apple M5 Metal` | `1.100 ms` | **`0.453 ms`** | **`2.43×`** | `0.000000` | Auto-enabled on `SHADER_F16` |
| `rays_house::sun_time_bake` (Static-Sun Pre-Pass) | `1920×1080` (`2,073,600` px) | `3.291 ms` / `2.614 ms` | `3.160 ms` / `2.458 ms` | `1.04×`–`1.06×` | `0.000448` (`normal_bin` kept in `f32`) | **Opt-in default-off** (hash-table memory-bound) |

---

## 2. 100% WebGPU `Limits::default()` & `wasm32-unknown-unknown` Compliance

Every live compute shader in `foreplay-render` now fits within WebGPU core **`wgpu::Limits::default()`** (`max_storage_buffers_per_shader_stage == 8`, `max_storage_textures_per_shader_stage == 4`, `Features::empty()`), verified by compile-time assertions, Naga `Capabilities::empty()` validation, and live strict `Limits::default()` Metal execution tests with `0` validation errors:

| Subsystem | Before | After (Per-Stage Max) | Verification |
|---|---|---:|---|
| `neural_cloth_gpu.rs` (`GRAD` / `VCYCLE` / `PLANAR_DAT`) | `25` / `28` / `18` storage bufs | **`<= 8` bufs**, `<= 1` tex (`24` modules / `49` entries) | `8/8` tests pass on strict `Limits::default()` |
| `gaussian_causal_splats.rs` (`SPLATS_LSD_RADIX` / `RELIGHT` / `CAUSAL`) | `29` / `12` / `9` storage bufs | **`<= 6` bufs**, `<= 1` tex (`17` modules incl. `WorldSplatRadianceCache`) | `15/15` tests pass on strict `Limits::default()` |
| `fluid_houdini_upgrade.rs` | `16` storage bufs | **`<= 7` bufs** (`7` reseed / `4` viscosity / `5` dual-rest) | `5/5` tests pass on strict `Limits::default()` |
| `gpu_visbuf_3dgs_sr.rs` (`CULL_RESOLVE` / `3DGS_COMPOSITE`) | `12` / `9` storage bufs | **`<= 7` bufs** (`5` cull / `7` resolve / `4` project / `5` composite) | `24/24` tests pass on strict `Limits::default()` |
| `rays_house::light_tree` (`LEAVES` / `LEVELS`) | unverified | **`4/8` & `1/8` bufs** | `5/5` tests pass on strict `Limits::default()` |
| `rays_house::sun_time_bake` | unverified | **`3/8` bufs** | `10/10` tests pass on strict `Limits::default()` |
| **`wasm32-unknown-unknown` target check** | blocked by `Instant::now()` / native-only helpers | **`0` errors, `0` warnings** (`cargo check -p foreplay-render --target wasm32-unknown-unknown --locked --lib`) | Native tests `7/7`, `10/10`, `26/26` pass |

---

## 3. 1080p VRAM Collapse (`new_external()` + Lazy Staging)

Zero-duplicate external texture seams (`new_external()`) and lazy `OnceLock` readback/blur allocations eliminate redundant full-resolution textures without altering pixel output (`0 LSB` standalone / `<= 1 LSB` fused locked-UI drift, `non_finite == 0`):

| Pipeline / Runner (`1920×1080`) | Legacy `new()` VRAM | `new_external()` VRAM | Savings |
|---|---:|---:|---:|
| `carve_live.rs` 4-runner chain (`rv` + `ps` + `fc` + `taa`, external construction) | `195.44 MiB` | **`78.77 MiB`** | **`-116.67 MiB`** (`-41.53 MiB` permanent in live capture) |
| `rays_house::pipeline` (`alpine_cinema + TAA`) | `191.49 MiB` | **`149.96 MiB`** | **`-41.53 MiB`** (`temporal: 55.39 -> 31.66 MiB`) |
| `rays_house::pipeline` (`full_3_stage + TAA`) | `223.13 MiB` | **`181.60 MiB`** | **`-41.53 MiB`** (`0 B` cut diff) |
| `cine_postprocess::RealVideoCameraGpuRunner` | `44.12 MiB` | **`0.62 MiB`** | **`-43.51 MiB`** GPU tex (+ `15.82 MiB` lazy readback + `27.69 MiB` CPU staging) |
| `cine_postprocess::FusedPixSomaCineGpuRunner` (blur off) | `28.69 MiB` | **`10.89 MiB`** | **`-17.80 MiB`** (incl. `-2.97 MiB` lazy quarter-res blur ping-pong) |
| `atmosphere::gaussian_air` (`new_external()`) | full internal | external views | **`-126.57 MiB`** @ `1080p` |
| `PackedPrevSurface16` (`PR #785`, **NVIDIA RTX `x17`**) | `32 B/px` | `16 B/px` | **`-25 MB`** VRAM @ `1080p` (save pass `0.18 -> 0.12 ms`) |

---

## 4. Cinema Stocks, World Radiance Cache & Lighting

| Feature | Hardware | Verified Numbers |
|---|---|---|
| **4 Calibrated `FPCINE01` Film Stocks** (`AlpineDaylight`, `CoastalGoldenHour`, `TungstenLowKey`, `NightAnamorphic`) | Apple M5 Metal | Exact **`12,432 B`** (`<= 16 KiB`) binary pack with folded FNV-1a checksum; zero-alloc `FusedPixSomaCineGpuRunner::swap_stock_preset` (`200×`) **`p50 = 20.25 µs`** (`mean = 31.03 µs`, `p99 = 164.25 µs`, `< 0.1 ms` target); `0 LSB` locked-UI drift; `non_finite = 0`. |
| **`WorldSplatRadianceCache`** (`gaussian_causal_splats.rs`) | Apple M5 Metal | `4/8` storage bufs, `0` storage tex; bit-exact GPU/CPU `emissive_rg11b10`; **`0` screen-space disocclusion ghosting** and **`0.0` return drift** across a 6-frame rapid yaw/pitch sweep (`0° -> 90° -> 180° -> 270° -> +30° -> 0°`); immutable per-dispatch uniform buffer verified with 64-then-1 single-encoder batching. |
| **`LightTree`** (`rays_house/light_tree.rs`, `1,024` lights / `2,048` nodes) | Apple M5 Metal | GPU `Leaves + Levels` build **`p50 = 1.168 ms`** (incl. readback) vs CPU `0.052 ms`; **`0.000000`** max node, WGSL `eval_light_node_importance`, and defensive-PDF error; **`319.15×`** Monte Carlo variance reduction vs `PowerCdfBaseline`; `non_finite = 0`. |
| **Fernbank Dream Stack Hero (`--sun-hour` + `--dream-stack`)** | Apple M5 Metal | `96×64` proving ground (`alpine_cinema` + `haar_nrc`, `25.47 MiB` RT VRAM, `0` validation errors, `non_finite_pixels = 0`): `12:00` (`el 72.0°`, luma `0.2946`), `17:45` (`el 15.01°`, luma `0.1252`, `18.52 ms`, warmer R/B), `01:30` (`el -28.27°`, luma `0.0225`, `21.45 ms`). |
| **Open-HDR BPTT Denoiser Weights** (`denoiser.rs`, `5,472 B`) | Apple M5 MPS | Trained strictly on `allowed_for_training: true` open-licensed linear HDR datasets; **`+3.09 dB B1`** and **`+3.75 dB B2`** PSNR gain over prior baseline, `non_finite = 0`. |

---

## 5. Reliability, Verification & Tooling

- **Race-Free `AtomicU8` Idle-Safe GPU Readbacks:** Replaced blocking `device.poll`/`rx.recv().unwrap()` and unaligned `bytemuck::cast_slice` readbacks across `pipeline.rs`, `pixsoma_full_c64.rs`, `cine_postprocess.rs`, `crowd_renderer.rs`, `arbor_nanite_gpu.rs`, `arbor_workgraph_pass.rs`, `fluid_ssfr_gpu.rs`, `mst_ground_system.rs`, `persona_skin_eye_gpu.rs`, `persona_material_mips.rs`, `water/gaussian_caustics.rs`, `atmosphere/gaussian_air.rs`, `gaussian_relief.rs`, `material_test.rs`, `sun_time_bake.rs`, and `light_tree.rs` with `PENDING`/`COMPLETED`/`ABANDONED` self-unmap handshakes and alignment-safe `Pod` copies (`0` new `unsafe`, `0` new dependencies).
- **10-Gate Real-Video Scorecard + Oracle Comparison (`scripts/real_video_scorecard.py`):** Supports `--compare-oracle <oracle.json>` and `--report-md <out.md>` across 9 metrics (`frame_time_p50_ms`, `frame_time_p99_ms`, `vram_mib`, `psnr_db`, `ssim`, `halo_score`, `flicker_rms`, `ui_drift_lsb`, Gate 10 `hdr_pq_headroom_stops`), verified with `23/23` unit tests.
- **License-Gated Open-HDR Trainer (`scripts/pixsoma_open_hdr_colab_train.py`):** Enforces `docs/moonshots/pixsoma-dlss5/OPEN_SOURCE_LICENSE_LEDGER.json` (`HDR-GS`, `WildRelight`, `S2R-HDR`), refuses restricted/NC/ND datasets and 8-bit SDR clip folders, exports and validates exact `47,444 B` `PXSM` v2 weights and `4 × 12,432 B` `FPCINE01` `.lobe` cartridges, and runs a deterministic `--smoke-test` (`7/7` unit tests, zero external dependencies required for CI).
